# 🌸 花璃 v2.19.7 更新公告

承接 v2.19.6——这轮两件事：**测试提速一倍**、**拆掉一个 312 行的函数**。

第一件事有个意外：真凶不是我以为的那个。

---

## ⏱️ 一、先说结论：10 分钟 → 4 分 49 秒

```
改动前（串行分批）    约 10 分钟
改动后 -n 4           4 分 49 秒（2697 passed）
改动后 -n 2           6 分 53 秒（2699 passed，零失败）
```

你说的目标是「10 分钟变 2 分钟」。**没做到 2 分钟**，做到了 2 倍。

瓶颈在哪下面讲。

---

## 🔍 二、真凶不是 pytest

我一开始以为是没并行，装了 `pytest-xdist`。

但先测了一批 40 个文件：

```
串行      32 秒
-n 4      27 秒     ← 只快了 15%
-n 2      85 秒     ← 反而更慢
```

**并行收益这么差，说明瓶颈不在 CPU 争抢。**

于是跑 `--durations` 看最慢的用例：

```
17.16s  test_plugin_event_inbound_is_acked[rust]
16.15s  test_storage_roundtrip_matches_vector[rust]
15.92s  test_plugin_cancel_is_acknowledged[rust]
15.71s  test_non_matching_event_yields_no_action[rust]
...
```

**全部是 `[rust]`，每个 15 秒左右。**

---

## 🦀 三、每个 rust 用例都在重新编译

看示例插件的入口脚本：

```sh
BUILD_DIR="${FLOWERIE_RUST_BUILD_DIR:-$(mktemp -d)}"
cp ... "$BUILD_DIR/flowerie/mod.rs"
rustc --edition 2021 -O -o "$BUILD_DIR/plugin" "$BUILD_DIR/main.rs"
exec "$BUILD_DIR/plugin"
```

`mktemp -d` —— **每次都是新目录，每次都全量 `rustc -O`**。

测试里每个 rust 用例都要启动一次这个入口脚本，20 个用例就是 **5 分钟**。

全量 10 分钟里，一半耗在重复编译同一份代码。

对比 Go：

```sh
# Go 有 GOCACHE，增量编译，几乎不耗时
go build -o "$BUILD_DIR/plugin" .
```

**Rust 没有等价机制，`rustc` 是纯全量编译。**

---

## 🔧 四、修法：产物缓存 + mtime 比对

```sh
BUILD_DIR="${FLOWERIE_RUST_BUILD_DIR:-${TMPDIR:-/tmp}/flowerie-rust-build}"
BIN="$BUILD_DIR/plugin"

# 产物存在且比三个源码都新 -> 直接跑
if [ -f "$BIN" ] && [ "$BIN" -nt "$LIB" ] \
   && [ "$BIN" -nt "$JSON" ] && [ "$BIN" -nt "$MAIN" ]; then
    exec "$BIN"
fi
```

两个细节值得说：

**① 构建目录不能放仓库。**

我第一版放在 `examples/rust-plugin/.build`，结果：

```
15 failed, 63 deselected in 3.05s
```

因为 `/storage/emulated` 是 **noexec** 挂载：

```
/dev/fuse on /storage/emulated type fuse (rw,nosuid,nodev,noexec,...)
                                                       ^^^^^^
```

产物写进去了，但**不能执行**。改成 `$TMPDIR/flowerie-rust-build` 才行。

**② 并发编译要用原子替换。**

`-n 4` 时四个 worker 可能同时发现缓存缺失，一起编译到同一个路径：

```sh
TMPBIN="$BIN.$$"
rustc -o "$TMPBIN" ...
mv -f "$TMPBIN" "$BIN"    # 原子替换，不会有人捡到半成品
```

### 效果

```
rust 单例      15s  ->  0s
15 个 rust 用例 225s  ->  1.12s
```

Java 是同一个毛病（每次 `javac`），一并修了：`1s -> 0s`。

---

## ⚠️ 五、并行还有个坑

修完缓存，`-n 4` 全量：

```
2 failed, 2697 passed in 289s

FAILED test_plugin_crash_isolated
FAILED test_plugin_timeout_kills_process
```

单独串行跑这两个：

```
13 passed in 13.50s
```

**并行时 CPU 争抢会让「超时判定」失准。** 这两个用例测的正好是「子进程崩溃」和「超时被杀」，属于对时序极其敏感的一类。

所以推荐命令是这个：

```bash
pytest -n 4 --ignore=tests/e2e --ignore=tests/test_plugin_runtime.py
pytest tests/test_plugin_runtime.py       # 13s，单独串行
```

不想拆就用 `-n 2`：

```
-n 2   6 分 53 秒   2699 passed，零失败
```

慢两分钟，但一次到位。

还有一条环境限制：**Android 可用内存低于 3GB 时，整机会被系统 kill**（不是测试失败）。这台机器上有一次跑到 45% 就被杀了，日志停在半截，进程数为 0。

---

## 🧩 六、拆那个 312 行的函数

`PluginManager._run_action` —— 插件 API v1 的**唯一副作用出口**，所有 action 都从这里走。

原来 40 个 action 分支内联在 312 行里，从头 `if` 到尾。

按已有边界拆成 5 个 mixin：

| 模块 | 行数 | 管什么 |
| :--- | ---: | :--- |
| `action_comm.py` | 83 | 消息下行：send / delete / get / history / context |
| `action_group.py` | 98 | 群管理：ban / kick / admin / 成员查询 / 审批 |
| `action_storage.py` | 67 | KV + 沙箱文件 |
| `action_ai_memory.py` | 72 | ai_chat + 记忆读写 |
| `_act_matcher_register` | — | matcher 注册（原 22 行内联） |

结果：

```
manager.py      2462  ->  2310 行
_run_action      312  ->  136 行
```

现在 `_run_action` 只剩：分派到 8 个 `_ext_*` + 调用 5 个 mixin + 少量工具动作（random / now / format_time）。

### 拆的时候守住的底线

**行为逐字保留。** 不是「重构优化」，是「搬移」：

- 参数校验顺序不变
- 错误文案一字不改（`"group_ban duration 0~2592000 秒"` 这种）
- 发送记录窗口仍是 200 条
- 记忆写入仍然先过 `validate_memory_content`（防注入）

验证靠测试：插件协议 / 运行时 / 工具 / HTTP 四条线 89 passed，全量 2699 passed。

---

## 🧪 七、测试

```
全量 -n 4     2697 passed（2 例并行竞争，串行复跑通过）
全量 -n 2     2699 passed / 0 failed
插件相关       89 passed
ruff          全过
架构门禁       通过
```

---

## 八、两句实话

**第一句**：你给的目标是「10 分钟变 2 分钟」。我到 4 分 49 秒就卡住了。

剩下的时间去哪了——`test_web_search.py::test_search_all_fail_returns_error` 一个用例 24 秒，那是在等网络超时。这类「等」不能靠并行压缩，除非改测试本身。

**第二句**：这轮真正省时间的不是加了个插件，是**跑 `--durations` 看了一眼**。

如果不看那一眼，我会一直在「调并行度」上打转——`-n 8` 试过了，13.75 秒，比串行还慢。方向从一开始就错了。

先量，再改。这轮就是这句话的注脚。

