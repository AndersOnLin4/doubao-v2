# doubao-v2

A [DeepSeek Harness (DSH)](https://github.com/deepseek-ai) skill that drives the local **Doubao desktop client** (Doubao.exe) entirely through Windows UI Automation — no mouse, no keyboard focus stealing, no API key.

You can open a new chat, switch between 快速 / 专家 / 工作任务 modes, send messages, upload file/image attachments, read replies, and pull generated originals out of the disk cache, all from one PowerShell script, while the human keeps working normally on the same machine.

This repository hosts the **v2** skill of doubao-skill (`doubao-v2` folder). v1 is preserved as fallback in the [dsh-skills collection](https://github.com/AndersOnLin4/dsh-skills). Full v1→v2 changelog: [`doubao-v2/CHANGELOG.md`](doubao-v2/CHANGELOG.md).

## What's new in v2 · v2 新特性

- **Auto-ensure · 自动就位**：every action auto-launches Doubao if it isn't running, restores a minimized window, moves an off-screen/secondary-monitor window back to the primary monitor, and maximizes it. 每个动作自动前置 ensure：未运行自动拉起、最小化自动还原、副屏/离屏自动移回主屏并最大化。
- **Probe tools · 探测三件套**：`probe-windows` / `probe-buttons` / `probe-menu` diagnostics so the agent can locate controls itself instead of trusting hardcoded coordinates. 新增三个探测动作，agent 按「锚点→候选→验证→降级」方法链自己找控件，不再依赖写死的坐标/控件名。
- **Attachment-upload fixes · 附件上传修复**：menu items searched under RootElement (popups live there, not inside the window), file-dialog polling, unambiguous `SendMessageW` string marshaling, per-candidate menu verification, stale-dialog cleanup, attach-confirmation + retry. 修复四个实测 bug：菜单项搜索范围、对话框轮询等待、WM_SETTEXT 封送歧义、误点用户菜单按钮；新增残留对话框清理与挂载验证重试。
- **Honest results · 真实反馈**：attachment success is verified against the UI instead of blindly reporting success. 附件挂载以附件条实况为准，挂不上明确告警。

## Install · 安装

1. Install the Doubao desktop client and log in once. (Not even "running" is required — v2 auto-launches it.)
   安装豆包桌面客户端并登录一次（无需保持运行——v2 会自动拉起）。
2. Copy the `doubao-v2` folder into a skills root of your DSH installation:
   - user-level (all projects): `<dshHome>\skills\` — e.g. `G:\harness\dsh-home\skills\` (typical) or `~/.dsh/skills`
   - project-level: `<project>\.dsh\skills\` or `<project>\.agents\skills\`
3. That's it. The skill is discovered automatically; no restart needed in most setups.

## Usage (inside DSH, via the pwsh tool)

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

## How it works · 工作原理

- Locates the Doubao main window by **process name** (`Doubao`), so the install path doesn't matter.
- Before every action, `Ensure-Doubao` launches the client if needed, restores it, moves it onto the primary monitor's work area (secondary/off-screen self-healing), and maximizes it.
- Wakes the Chromium accessibility tree with `WM_GETOBJECT`, then drives the UI with UIA patterns only (`InvokePattern`, `ValuePattern`, `ExpandCollapsePattern`) — the physical cursor is never moved.
- File uploads go through the native open dialog via `WM_SETTEXT` + `BM_CLICK` message injection; popup menu items are searched under the process's top-level windows (RootElement), never the whole desktop tree.
- Reply completion is detected by polling the message-area text for stability.
- Generated originals are recovered from Chromium's disk cache by file signature — lossless and display-independent.

## Notes · 备注

- This path is equivalent to the human operating the app: your Doubao account quota applies as usual; no API key is consumed.
- Requires Windows with PowerShell (5.1+ or 7+); tested with the Doubao Windows desktop client on a mixed-DPI dual-monitor setup (4K + 1080p).
- v2's ensure moves the Doubao window to the primary monitor and maximizes it before every action — that's by design (see CHANGELOG).
- UI strings (mode names, menu items) may change when Doubao updates; the probe tools + discovery chain are the intended way to re-locate them. 豆包改版导致控件变化时，用探测三件套按方法链重新定位，不要硬点坐标。

## License · 许可证

MIT — see [LICENSE](LICENSE).
