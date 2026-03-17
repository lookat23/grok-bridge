# grok-bridge 项目原理分析

## 一、项目概述

**grok-bridge** 是一个将 Grok 转换为 REST API 和 CLI 工具的项目。核心目标是**无需 API 密钥，通过 Safari 自动化与 Grok 进行交互**。

### 核心价值
- ✅ 零门槛：无需 Grok 官方 API 密钥
- ✅ 多模式：REST API（推荐）+ CLI 工具
- ✅ 无权限：不需要辅助功能权限
- ✅ 远程可用：支持 SSH 远程控制 Mac 上的 Safari

---

## 二、架构原理

```
┌──────────────────┐           ┌─────────────────────────────┐
│  HTTP 客户端      │  POST     │      macOS Safari           │
│  (任何位置)       │ ─────────→│                             │
└──────────────────┘           │  grok_bridge.py             │
                               │  ↓ osascript                │
                               │  JavaScript 注入             │
                               │  ↓ execCommand              │
                               │  grok.com textarea          │
                               │  ↓ button.click()           │
                               │  Grok 响应                   │
                               │  ↓ DOM 轮询                 │
                               │  响应提取                    │
                               └─────────────────────────────┘
```

### 关键层级

#### 1. **HTTP 层** (`grok_bridge.py`)
- 基于 Python 标准库的 `HTTPServer` 和 `ThreadingMixIn`
- REST API 端点：
  - `POST /chat` - 发送问题并等待响应
  - `POST /new` - 开始新对话
  - `GET /health` - 健康检查
  - `GET /history` - 读取当前页面对话

#### 2. **AppleScript 层** (`_osa()` 方法)
```python
def _osa(script, timeout=30):
    """通过 osascript 执行 AppleScript"""
    r = subprocess.run(['osascript', '-e', script], ...)
```
AppleScript 是 macOS 自动化的基础，`osascript` 命令行工具允许从 Python 执行 AppleScript 脚本。

#### 3. **JavaScript 注入层** (`_js()` 方法)
```python
def _js(js, timeout=30):
    """在 Safari 前台标签页执行 JS（等价于 CDP Runtime.evaluate）"""
    esc = js.replace('\\', '\\\\').replace('"', '\\"').replace('\n', '\\n')
    return _osa(f'tell application "Safari" to do JavaScript "{esc}" in current tab of front window')
```

Safari 本身不支持标准 Chrome DevTools Protocol (CDP)，但可以通过 AppleScript 注入 JavaScript 代码来读写 DOM。

#### 4. **DOM 交互层**
- **输入**：`document.execCommand('insertText', false, text)`
- **提交**：`button.click()`（或 KeyboardEvent 作为备选）
- **响应读取**：`document.body.innerText`

---

## 三、版本演变与设计突破

### v1: Peekaboo UI 自动化（最初方案）
- **输入方式**：点击 Peekaboo UI
- **提交方式**：通过 UI 点击
- **权限需求**：Peekaboo + 辅助功能权限
- **速度**：~30 秒
- **问题**：慢、脆弱、依赖第三方工具

### v2: Safari JS + System Events
- **输入方式**：pbcopy + Cmd+V (System Events keystroke)
- **提交方式**：System Events Return 键
- **权限需求**：⚠️ **辅助功能权限**（macOS 安全障碍）
- **速度**：~3 秒
- **改进**：大幅加速

### v3: Safari JS + JS 原生命令（当前方案）🎯
- **输入方式**：`document.execCommand('insertText')` ✨
- **提交方式**：`button.click()`（纯 JavaScript）
- **权限需求**：**零权限**
- **速度**：~3 秒
- **突破**：完全消除权限依赖

---

## 四、核心技术突破

### 问题：React 受控组件

**为什么 v2 需要 System Events？**

Grok 的输入框是 React 受控组件，直接修改 DOM 不生效：

```javascript
// ❌ 这些方法对 React 不生效
el.value = "user input"              // React 忽略
new InputEvent('input')              // 合成事件被 React 拦截
el.__reactProps$xyz.onChange()        // 无法访问 React internals
el.nativeInputValueSetter.call()     // React 仍然忽略
```

**解决方案：`document.execCommand('insertText')`**

```javascript
// ✅ 这个方法绕过了 React 的受控逻辑
el.focus();
document.execCommand('insertText', false, 'user input');
```

**为什么有效？**

1. `execCommand('insertText')` 是标准浏览器命令
2. 它直接修改 contenteditable 或 textarea，绕过 React 的合成事件系统
3. React 检测到真实 DOM 变化后，同步其内部状态
4. 无需系统级权限，完全是浏览器 JavaScript API

---

## 五、核心组件分析

### A. 输入处理 (`_type_and_send`)

```python
def _type_and_send(text, input_sel):
    # 1. 激活 Safari
    _osa('tell application "Safari" to activate')
    time.sleep(0.3)

    # 2. 通过 JS 获得焦点并清空
    _js(f"""(()=>{{
        const el=document.querySelector('{input_sel}');
        if(!el)return'NO';
        el.focus();
        if(el.tagName==='TEXTAREA'){{el.value='';}}
        else{{el.textContent='';}}
        document.execCommand('insertText',false,'{safe}');
        return'OK';
    }})()""")

    # 3. 点击发送按钮
    _js(f"document.querySelector('{btn_sel}').click()")
```

**关键特性：**
- ✅ 支持 textarea 和 contenteditable div
- ✅ 清空原内容，确保输入干净
- ✅ 使用 IIFE (立即执行函数) 避免作用域污染
- ✅ 多层备选按钮选择器应对 UI 变化

### B. 响应等待和稳定检测 (`_chat`)

```python
def _chat(prompt, timeout):
    body_before = _get_body()
    _type_and_send(prompt, sel)

    # 轮询响应稳定性
    start = time.time()
    last = ''
    stable = 0

    while time.time() - start < timeout:
        time.sleep(2)
        body = _get_body()

        # 响应出现且稳定（三次连续读取相同）
        if body != body_before and body == last:
            stable += 1
            if stable >= 3:
                return {
                    'status': 'ok',
                    'response': _extract(body, prompt),
                    'elapsed': round(time.time() - start, 1)
                }
        else:
            stable = 0
        last = body

    # 超时
    return {
        'status': 'timeout',
        'response': _extract(last, prompt),
        'elapsed': round(time.time() - start, 1)
    }
```

**轮询策略的优势：**
- 简单可靠：检查内容是否变化
- 稳定检测：连续 3 次相同 = 响应完成
- 容错能力：处理网络延迟和流式响应

### C. 响应清理 (`_clean`)

```python
def _clean(text):
    # 移除 UI 伪影（按钮标签、菜单等）
    for m in ['\nAsk anything', '\nDeepSearch', '\nThink Harder', ...]:
        i = text.rfind(m)
        if i > 0:
            text = text[:i]

    # 移除计时标记（如 "1.3s"）
    text = re.sub(r'\n[0-9]+(\.[0-9]+)?s\n', '\n', text)

    # 移除互动按钮行
    text = re.sub(r'\n(Share|Compare|Like|Dislike).*', '', text)

    # 规范化换行
    text = re.sub(r'\n{3,}', '\n\n', text)

    return text.strip()
```

**设计原则：**
- DOM 读取包含整个页面内容（提示、按钮等）
- 需要从页面文本中提取有效响应
- 使用关键字匹配和正则表达式逐层清理

### D. 响应提取 (`_extract`)

```python
def _extract(body, prompt):
    marker = prompt[:60]  # 用问题开头作为分隔符
    parts = body.split(marker)
    after = parts[-1] if len(parts) >= 2 else body
    return _clean(after)
```

**逻辑：**
1. 取问题的前 60 个字符作为标记
2. 分割页面文本，获取问题之后的部分
3. 这部分包含 Grok 的响应 + UI 伪影
4. 调用 `_clean()` 进一步处理

---

## 六、CLI 工具 (`grok_chat.sh`)

v3 使用了不同的技术栈处理输入，展示了另一个创新方向。

### 核心流程

```bash
1. 新对话     → osascript 导航到 grok.com
2. 激活 Safari → osascript activate
3. 获得焦点    → JS 查询并 focus textarea
4. 复制到粘贴板 → pbcopy
5. 发送粘贴键  → Swift CGEvent 模拟 Cmd+V + Enter
6. 轮询响应    → JavaScript 读取 DOM
7. 提取响应    → awk/grep/sed 清理文本
```

### CGEvent 黑科技

由于 SSH 远程环境无法使用 System Events keystroke（需要本地输入上下文），v3 使用了 **CoreGraphics CGEvent**：

```swift
// /tmp/grok_keys.swift
func pressKey(_ keyCode: CGKeyCode) {
    let src = CGEventSource(stateID: .hidSystemState)
    let down = CGEvent(keyboardEventSource: src, virtualKey: keyCode, keyDown: true)!
    let up = CGEvent(keyboardEventSource: src, virtualKey: keyCode, keyDown: false)!
    down.post(tap: .cghidEventTap)
    usleep(30000)
    up.post(tap: .cghidEventTap)
}
```

**为什么 CGEvent 比 System Events 更强大？**
- CGEvent 直接操作 HID 输入事件
- 不依赖 macOS 辅助功能权限
- 能够远程通过 SSH 执行（因为编译在目标机器上）

---

## 七、线程安全设计

```python
class GrokBridge:
    def __init__(self):
        self.lock = threading.Lock()

    def chat(self, prompt, timeout=120):
        with self.lock:
            return self._chat(prompt, timeout)
```

**设计原则：**
- 互斥锁保护临界部分：输入、等待、响应读取
- 防止并发请求竞争 Safari DOM
- HTTP 服务器是多线程的，每个请求在独立线程中处理

---

## 八、错误处理与容错

### 多层备选方案

#### 输入框选择器
```python
INPUT_SELECTORS = [
    'textarea',
    'div[contenteditable="true"]',
    '[data-testid="text-input"]',
    '[role="textbox"]'
]
```
Grok 可能随时更新 UI，多个选择器确保兼容性。

#### 发送按钮选择器
```python
SEND_SELECTORS = [
    'button[aria-label="Send"]',
    'button[data-testid="send-button"]'
]
# 备选方案 1：通过 textContent 匹配
buttons = document.querySelectorAll('button');
send = buttons.find(x => /send|发送|submit/i.test(x.textContent));
# 备选方案 2：派遣 KeyboardEvent（最后手段）
el.dispatchEvent(new KeyboardEvent('keydown', {key:'Enter', ...}))
```

### 超时和状态跟踪
```python
return {
    'status': 'ok' | 'timeout' | 'error',
    'response': '...',
    'elapsed': 12.5,
    'error': '...'  # 仅当 status='error' 时
}
```

---

## 九、权限模型演变

| 版本 | 输入 | 提交 | 权限需求 | 难度 |
|------|------|------|---------|------|
| v1 | UI 自动化 | UI 点击 | Peekaboo + 辅助功能 | ⭐⭐⭐⭐⭐ |
| v2 | pbcopy + 系统事件 | 系统事件 Return | **辅助功能** ⚠️ | ⭐⭐⭐ |
| v3 | `execCommand` | JS `click()` | **无** ✅ | ⭐ |

**v3 是质的飞跃**：
- 不需要用户授予任何权限
- Safari > 开发菜单 > 允许 Apple Events 足矣（默认关闭但易启用）
- 即插即用体验

---

## 十、安全考虑

### 什么被自动化了？
1. **您自己的 Safari**（需要手动启用 Apple Events）
2. **您登录的 Grok 账户**
3. **您的问题和 Grok 的响应**

### 安全防线
- 需要本地 macOS 访问（通过 SSH 也需要远程访问 Mac）
- 没有凭证以明文形式传输
- 响应 JSON 可通过 HTTPS 加密传输到远程客户端

### 潜在的风险点
- Safari 开发者 JavaScript 权限不受限制（信任 macOS 系统安全）
- HTTP 服务器默认绑定 `0.0.0.0`（网络上任何人可访问）
  - **建议**：仅在受信的网络中使用，或通过 SSH 隧道

---

## 十一、设计决策的智慧

### 为什么选择 Safari 而不是 Chrome？
- **跨平台性**：Safari 是 macOS 和 iOS 的标准浏览器
- **系统集成**：AppleScript 与 Safari 深度整合
- **权限友好**：不需要像 Chrome/Puppeteer 那样的远程调试端口
- **隐私**：用户的真实 Grok 会话，不在隐藏进程中

### 为什么采用轮询而不是 WebSocket？
- **简洁**：不需要修改网页或注入持久脚本
- **健壮**：Grok 的 HTML 可能更改，轮询仍然有效
- **安全**：没有额外的网络连接，所有内容通过 Safari 的安全上下文

### 为什么用 `execCommand` 而不是合成事件？
- **React 兼容性**：`execCommand` 是标准 API，React 无法拦截
- **用户友好**：不需要 System Events 或 CGEvent 权限
- **跨浏览器**：原则上在任何现代浏览器中工作

---

## 十二、扩展性考虑

### 当前限制
1. **macOS 专有**：需要 Safari 和 AppleScript
2. **单会话**：一次只能与一个 Grok 实例交互
3. **文本模式**：无法上传文件或处理富媒体
4. **手动登录**：需要预先登录 Grok 账户

### 潜在改进方向
1. **多标签页支持**：修改 JavaScript 命令以指定特定标签页
2. **会话管理**：保存和恢复对话上下文
3. **流式响应**：通过 SSE 或 WebSocket 实时推送响应
4. **自动登录**：集成登录流程（安全影响需评估）

---

## 十三、总结：核心原理

### 三个层级的突破

1. **权限突破**（v3 vs v2）
   - ❌ 旧：System Events keystroke → 需要辅助功能权限
   - ✅ 新：`document.execCommand` → 零权限

2. **接口突破**（REST API vs CLI）
   - 从 bash 脚本 → 正式 HTTP 服务
   - 支持多语言客户端、网络调用

3. **技术突破**（绕过 React）
   - 直接 DOM 修改失效
   - 需要理解浏览器的原始输入机制
   - `execCommand` 是关键洞察

### 哲学

> **最好的自动化是不需要权限的自动化。**

grok-bridge 的成功在于找到了一种方式，在零系统权限的前提下，通过标准浏览器 API 和 AppleScript 来完成复杂的用户交互仿真。这是系统自动化的理想状态：安全、可靠、透明。

