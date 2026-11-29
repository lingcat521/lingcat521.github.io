# 🌸 花璃 v2.19.6 更新公告

承接 v2.19.5——这轮是**修 bug**，六处，全是逻辑错。

找的、修的、补的，是三拨人。下面写清楚。

---

## 🔒 一、最严重的一处：把自己锁在门外

`is_initialized()` 判定「系统是否已初始化」时，这么写：

```python
if env_values.get("WEB_UI_PASSWORD"):   # 有密码 → 已初始化
    return True
if env_values.get("WEB_UI_USERNAME"):   # ← 有用户名也算
    return True
```

问题在于 `WEB_UI_USERNAME` 的**默认值就是 `admin`**。

于是：

```
判定已初始化 → 注册页永久关闭
但密码为空   → 拒绝一切登录
```

**两边同时成立，人就被锁在门外了。** 只能手工去改数据库才能救回来。

修法：只认密码。用户名有默认值这件事，本来就不该参与这个判断。

---

## 🔌 二、`SEND_VIA_WS` 的半个修复

这个 bug 有意思，它是两个问题叠在一起。

**第一层**：`Sender` 在 `__aenter__` 时就把 HTTP 通道建好了（`_ensure_channel`），
后面再赋值 `_ws_sender` **不会重建通道**——晚绑定完全无效。

```python
async def __aenter__(self):
    self.session = aiohttp.ClientSession()
    self._ensure_channel()      # ← 这里已经建成 HTTP 了
    return self
```

**第二层**：`bind_ws_sender` 只在 **reverse 模式**被调用。
Milky 和 forward 模式根本不绑定，`SEND_VIA_WS=true` 静默走 HTTP，日志一个字没有。

第一层修掉了（`bind_ws_sender` 里把 `_channel` 置空重建）。
第二层我补上了：给 `NapCatForwardClient` 实现 `send_action`。

它本来就握着一条**双向**的 WS 连接，只是没暴露下发能力：

```python
async def send_action(self, action, params, timeout=10.0):
    echo = uuid.uuid4().hex
    fut = loop.create_future()
    self._pending[echo] = fut
    await ws.send(json.dumps({"action": action, "params": params, "echo": echo}))
    return await asyncio.wait_for(fut, timeout)
```

配套还做了两件事：

- `_process_message` 里先判断「有 echo 无 post_type」= action 响应，不进事件处理
- 断线时让在途请求**立即失败**（而不是等 10 秒超时），调用方好回退 HTTP

Milky 协议的 action 走自己的 HTTP 通道，这是协议差异不是 bug。
所以启动时如果 `SEND_VIA_WS=true` 但协议不支持 WS，现在会打 warning：

```
SEND_VIA_WS=true（仅 WS）但 Milky 不支持 WS 发送，已回退 HTTP。
如需 WS 发送请切到 reverse 模式（NAPCAT_WS_MODE=reverse）
```

`auto` 模式只记 debug——本来就是「能用就用」，不该吵。

---

## 🧵 三、会串群的那个

工具层要记住「谁在哪个群」，原来是这么存的：

```python
self._ctx = {}                      # 实例变量，全局唯一
def bind_context(self, group_id, user_id):
    self._ctx = {...}               # 直接覆盖
```

AI 网关在**每次调用前** bind。但 LLM 要等好几秒才返回。

```
群A: bind(A) → 调模型（等 3 秒）...
群B: bind(B) → 把 A 覆盖了
群A: 模型返回，执行工具 → 读到的是 B 群的 group_id
```

**在群管理工具上，这意味着可能在 B 群执行 A 群的操作。**

改成 `ContextVar`：

```python
self._tool_context = ContextVar("ai_tool_context", default=None)

@property
def _ctx(self):
    return self._tool_context.get() or {}
```

好处是**十几处读取点一行都不用改**——`_ctx` 从字段降级成只读属性，调用方无感。

这处我认为是六处里最漂亮的修法。

---

## 🎛️ 四、画像工具挂错了开关

```python
if self.group_info_enabled():        # ← 群信息开关
    out += [GROUP_MEMBERS, MEMBER_PROFILE]   # ← 画像工具也跟着进来
```

`profiles_enabled()` 明明存在，却没人用。

结果是：**画像关着、群信息开着**的时候，工具照样暴露给模型，模型一调就报错。

拆成两个判断，并在工具实现内部各加一道守卫——因为工具一旦被注册，
后续的开关变化不会回收它，得在执行时再检查一次。

---

## 🖼️ 五、路径解析了，却没用

```python
for base in (os.getcwd(), "/storage/emulated/0/Android/data"):
    candidate = os.path.join(base, fp.lstrip("/"))
    if os.path.exists(candidate):
        fp = candidate              # ← 解析出绝对路径了
        break

size = os.path.getsize(fp)          # ← 用的是新路径 ✓
...
with open(file_path, "rb") as f:    # ← 用的却是原始值 ✗
```

相对路径场景下必抛 `FileNotFoundError`。判了大小，读的却是另一个文件。

改成 `open(fp)`。顺手把读取改成 `read(cap + 1)`——原来先 `getsize` 再读，
中间文件可能变大（TOCTOU），现在读到超限直接拒。

---

## 🏗️ 六、生命周期：从线性脚本到能收尾的栈

这轮还合了一个更大的改动：`main.py` 的资源清理。

原来启动是线性脚本，第 10 行出错，前 9 行占的资源就泄漏了（WS 服务、插件子进程、
SQLite 连接池、Web UI 的 runner 都在列）。

改成 `AsyncExitStack`，按依赖分三层：

```
ingress  → web_ui, ws_server           （入口最后关）
workers  → message_router, plugin_manager
services → web_search, file_parser, 各种 repo
```

再加上这句：

```python
async def _close_owned(close):
    """一个资源清理失败，不能拖死后面的资源。"""
```

配套测了四种失败路径：端口被占、构造到一半失败、关闭本身抛异常、启动超时。

---

## 🙏 七、分工

说清楚这六处是谁发现的——**不是我**。

我收到修复包后，自己先找了一轮。40 分钟，扫了 192 个文件、查了资源配对、
事务嵌套、锁覆盖、参数顺序，找到 2 个「配置声明了但没人用」。

然后 Astra 给的清单来了，**一处都不重合**。

它找的是另一类东西：

```
我找的：声明 vs 引用（静态可见）
它找的：控制流覆盖、共享状态、时序（要跨文件推演）
```

比如 `_ctx` 那个：得同时看 `ai_gateway` 的调用时机和 `ai_tools` 的状态存储，
才能推出「两个群并发会互相覆盖」。

这跟上下文窗口有关——它能把整个仓库装进去读，我一次只看一个文件。

分工是这么定的：

| 角色 | 干什么 |
| :--- | :--- |
| Astra | 通读全仓库找 bug（跨文件推理） |
| Sol | 按清单定点修（成本低） |
| 我 | 验收、补完 SEND_VIA_WS、写文档发版 |

这个组合其实挺高效：找 bug 要全局视野，修 bug 只要明确指令。

---

## 🐛 八、我自己也漏了两次

一次是上个版本合并时 `git add` 用了白名单，漏掉 `plugin_sdk/` 和 `sdk/`——
本地测试全过，CI 挂在「attribute 不存在」，因为测试会从仓库复制 SDK。

这次是改完版本号忘了徽章和 `docs/README` 顶部，还是你提醒的。

两次都不是能力问题，是**收尾清单没走完**。以后发版前过一遍：

```
□ pyproject 版本
□ CHANGELOG 条目
□ README 徽章（测试数要用 collect-only 实测，不能估）
□ docs/README 头部
□ 所有「当前版本」
□ 提交前 git status 全量看一眼
```

---

## 🧪 九、测试

```
2849 tests collected
修复相关        75 passed
生命周期 + 配置  47 passed
ruff check      全过
CI / Acceptance 全绿
```

新增 `test_ws_forward_action.py`（4 条）：echo 往返、action 响应不误判成事件、
断线抛错、断线时在途请求立即失败。

---

六处 bug，四处是「逻辑对了但边界错」，一处是「架构上不可能对」，
还有一处是「两个 bug 叠在一起」。

这类东西跑测试跑不出来，因为测试写的时候就是照着错误的理解写的。

