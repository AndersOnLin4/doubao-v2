> [!WARNING]
> **本仓库已归档（2026-08-22，只读，不再更新）。**
> 全部有效内容已统一整理并入 **[andersonlin4-skills](https://github.com/AndersOnLin4/andersonlin4-skills)** ——12 个 skill、4 大分类、仅保留最新版本并完成一轮内容优化（失效路径修复、命名规范统一、元数据补齐、可移植化）。
> 
> 本仓库是豆包通道 v2 独立仓库；最新 v3 版本（更名 `doubao`）已收录于新仓库 `01-AI协作与委派\doubao`。

---

# doubao-v2

一个 [DeepSeek Harness (DSH)](https://github.com/deepseek-ai) skill：通过 Windows UI 自动化驱动本机**豆包桌面客户端**（Doubao.exe）——不移动鼠标、不抢键盘焦点、不消耗 API Key。

**中文说明在上，English below.**

---

## 这是什么（中文）

用一个 PowerShell 脚本即可：开新会话、切换快速 / 专家 / 工作任务模式、发消息、上传文件/图片附件、读取回复、从磁盘缓存提取生成的原图与文档——全程不打扰同一台机器上正在办公的人。

本仓库是 **v2** 版（`doubao-v2` 目录）；v1 原版保留在 [dsh-skills 合集](https://github.com/AndersOnLin4/dsh-skills) 作回退。v1→v2 完整差异见 [`doubao-v2/CHANGELOG.md`](doubao-v2/CHANGELOG.md)。

### v2 新特性

- **自动就位**：每个动作自动前置 ensure——豆包没运行自动拉起、最小化自动还原、副屏/离屏自动移回主屏并最大化。
- **探测三件套**：`probe-windows` / `probe-buttons` / `probe-menu` 三个诊断动作，agent 按「锚点→候选→验证→降级」方法链自己找控件，不再依赖写死的坐标/控件名。
- **附件上传修复**：菜单项改在 RootElement 下搜索（弹层挂载在根下）、文件对话框轮询等待、`SendMessageW` 字符串封送无歧义、附件按钮逐个候选验证（防误点用户菜单）、残留对话框自动清理、挂载验证 + 失败重试。
- **真实反馈**：附件是否挂上以附件条实况为准，挂不上明确告警，不盲目报成功。

### 安装

1. 安装豆包桌面客户端并登录一次（无需保持运行——v2 会自动拉起）。
2. 把 `doubao-v2` 目录复制到 DSH 的 skills 根目录：
   - 用户级（所有项目）：`<dshHome>\skills\` — 例如 `G:\harness\dsh-home\skills\`（典型）或 `~/.dsh/skills`
   - 项目级：`<project>\.dsh\skills\` 或 `<project>\.agents\skills\`
3. 完成。技能会被自动发现（多数情况下无需重启）。

### 用法（DSH 内通过 pwsh 工具）

```powershell
$s = Join-Path $env:DSH_HOME 'skills\doubao-v2\scripts\doubao.ps1'   # 或 <skill目录>\scripts\doubao.ps1
Set-ExecutionPolicy -Scope Process Bypass -Force

& $s -Action status                                        # 窗口/当前模式/输入框内容（自动先 ensure）
& $s -Action ensure                                        # 手动确保：启动 + 移回主屏 + 最大化
& $s -Action newchat                                       # 开新会话
& $s -Action mode -Mode 快速                               # 快速 | 专家 | 工作任务 Auto | 工作任务 Turbo | 工作任务 Pro
& $s -Action send -Text '你好' -WaitSec 30 -MaxLines 10     # 发消息，等回复稳定后打印
& $s -Action send -Text '描述这张图' -Files 'C:\a.png','C:\b.txt' -WaitSec 40   # 带附件发送
& $s -Action send -Text '...' -NewChat                     # 开新会话再发
& $s -Action attach -Files 'C:\x.pdf'                      # 只加附件不发送（挂载自动验证）
& $s -Action read -MaxLines 15                             # 只读会话最后15行
& $s -Action wait -WaitSec 60                              # 等生成结束再打印
& $s -Action extract -OutDir 'C:\out' -MinutesBack 10 -MinKB 100   # 从磁盘缓存提取生成的原文件（无损）

# 探测三件套（UI 发现方法链：锚点→候选→验证→降级）
& $s -Action probe-windows                                 # 主屏工作区 + 豆包全部顶层窗口
& $s -Action probe-buttons                                 # 输入框锚点 + 全部按钮（名称/矩形/模式）
& $s -Action probe-menu -ButtonAt '1355,2015'              # 展开坐标处按钮并 dump 可见菜单项
```

skill 主体见 `doubao-v2/SKILL.md`，v1→v2 差异见 `doubao-v2/CHANGELOG.md`，机制细节与排障见 `doubao-v2/references/troubleshooting.md`。

### 工作原理

- 按**进程名**（`Doubao`）定位豆包主窗口，与安装路径无关。
- 每个动作前 `Ensure-Doubao`：未运行拉起、最小化还原、窗口中心不在主屏工作区就移回主屏、最后最大化。
- `WM_GETOBJECT` 唤醒 Chromium 无障碍树，只用 UIA 模式（Invoke/Value/ExpandCollapse）驱动——物理光标永不移动。
- 文件上传走系统「打开」对话框的 `WM_SETTEXT` + `BM_CLICK` 消息注入；菜单弹层在进程顶层窗口下搜索（RootElement 范围），绝不遍历整个桌面树。
- 回复完成判定 = 消息区文本稳定性轮询。
- 生成的原文件按文件签名从 Chromium 磁盘缓存提取——无损、与显示器无关。

### 备注

- 该通道等同于人工操作客户端：豆包账户配额照常消耗，不消耗 API Key。
- 需要 Windows + PowerShell 5.1+ 或 7+；在混 DPI 双屏（4K + 1080p）实测通过。
- v2 的 ensure 每次动作前会把豆包窗口移回主屏并最大化，属设计行为（见 CHANGELOG）。
- 豆包改版导致控件变化时，用探测三件套按方法链重新定位，不要硬点坐标。

### 许可证

MIT — 详见 [LICENSE](LICENSE)。

---

## English

A [DeepSeek Harness (DSH)](https://github.com/deepseek-ai) skill that drives the local **Doubao desktop client** (Doubao.exe) entirely through Windows UI Automation — no mouse, no keyboard focus stealing, no API key.

You can open a new chat, switch between 快速 / 专家 / 工作任务 modes, send messages, upload file/image attachments, read replies, and pull generated originals out of the disk cache, all from one PowerShell script, while the human keeps working normally on the same machine.

This repository hosts the **v2** skill (`doubao-v2` folder). v1 is preserved as fallback in the [dsh-skills collection](https://github.com/AndersOnLin4/dsh-skills). Full v1→v2 changelog: [`doubao-v2/CHANGELOG.md`](doubao-v2/CHANGELOG.md).

### What's new in v2

- **Auto-ensure**: every action auto-launches Doubao if it isn't running, restores a minimized window, moves an off-screen/secondary-monitor window back to the primary monitor, and maximizes it.
- **Probe tools**: `probe-windows` / `probe-buttons` / `probe-menu` diagnostics, so the agent can locate controls itself via the anchor → candidate → verify → fallback discovery chain instead of trusting hardcoded coordinates and control names.
- **Attachment-upload fixes**: menu items searched under RootElement (popups live there, not inside the window), file-dialog polling, unambiguous `SendMessageW` string marshaling, per-candidate menu verification (prevents misclicking the user-menu button), stale-dialog cleanup, attach confirmation + retry.
- **Honest results**: attachment success is verified against the UI instead of blindly reporting success.

### Install

1. Install the Doubao desktop client and log in once. (Not even "running" is required — v2 auto-launches it.)
2. Copy the `doubao-v2` folder into a skills root of your DSH installation:
   - user-level (all projects): `<dshHome>\skills\` — e.g. `G:\harness\dsh-home\skills\` (typical) or `~/.dsh/skills`
   - project-level: `<project>\.dsh\skills\` or `<project>\.agents\skills\`
3. That's it. The skill is discovered automatically; no restart needed in most setups.

### Usage (inside DSH, via the pwsh tool)

```powershell
$s = Join-Path $env:DSH_HOME 'skills\doubao-v2\scripts\doubao.ps1'   # or <skill-dir>\scripts\doubao.ps1
Set-ExecutionPolicy -Scope Process Bypass -Force

& $s -Action status                                        # window title / current mode / input content (auto-ensure first)
& $s -Action ensure                                        # force: launch + move to primary screen + maximize
& $s -Action newchat                                       # start a new chat
& $s -Action mode -Mode 快速                               # 快速 | 专家 | 工作任务 Auto | 工作任务 Turbo | 工作任务 Pro
& $s -Action send -Text '你好' -WaitSec 30 -MaxLines 10     # send and wait for the reply to finish
& $s -Action send -Text '描述这张图' -Files 'C:\a.png','C:\b.txt' -WaitSec 40   # send with attachments
& $s -Action send -Text '...' -NewChat                     # new chat, then send
& $s -Action attach -Files 'C:\x.pdf'                      # attach only (verified)
& $s -Action read -MaxLines 15                             # read the last 15 lines of the conversation
& $s -Action wait -WaitSec 60                              # wait until generation finishes
& $s -Action extract -OutDir 'C:\out' -MinutesBack 10 -MinKB 100   # pull generated originals from disk cache (lossless)

# probe tools (UI discovery chain: anchor -> candidate -> verify -> fallback)
& $s -Action probe-windows                                 # primary work area + all Doubao top-level windows
& $s -Action probe-buttons                                 # input-box anchor + all buttons (name/rect/patterns)
& $s -Action probe-menu -ButtonAt '1355,2015'              # expand the button at x,y and dump visible menu items
```

See `doubao-v2/SKILL.md` for the skill body, `doubao-v2/CHANGELOG.md` for the v1→v2 diff, and `doubao-v2/references/troubleshooting.md` for mechanism details and troubleshooting.

### How it works

- Locates the Doubao main window by **process name** (`Doubao`), so the install path doesn't matter.
- Before every action, `Ensure-Doubao` launches the client if needed, restores it, moves it onto the primary monitor's work area (secondary/off-screen self-healing), and maximizes it.
- Wakes the Chromium accessibility tree with `WM_GETOBJECT`, then drives the UI with UIA patterns only (`InvokePattern`, `ValuePattern`, `ExpandCollapsePattern`) — the physical cursor is never moved.
- File uploads go through the native open dialog via `WM_SETTEXT` + `BM_CLICK` message injection; popup menu items are searched under the process's top-level windows (RootElement), never the whole desktop tree.
- Reply completion is detected by polling the message-area text for stability.
- Generated originals are recovered from Chromium's disk cache by file signature — lossless and display-independent.

### Notes

- This path is equivalent to the human operating the app: your Doubao account quota applies as usual; no API key is consumed.
- Requires Windows with PowerShell (5.1+ or 7+); tested with the Doubao Windows desktop client on a mixed-DPI dual-monitor setup (4K + 1080p).
- v2's ensure moves the Doubao window to the primary monitor and maximizes it before every action — that's by design (see CHANGELOG).
- UI strings (mode names, menu items) may change when Doubao updates; the probe tools + discovery chain are the intended way to re-locate them.

### License

MIT — see [LICENSE](LICENSE).
