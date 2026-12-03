# AGENTS.md

本文件是本仓库给 AI 编码代理的唯一项目说明。用户以中文沟通，代码、命令、标识符保持英文。

## 项目

个人主页 + Windows / WSL2 Shell 环境脚本的**公开**仓库，部署在 GitHub Pages，自定义域名 `wenbingkun.com`（经 Cloudflare 代理，HTTP→HTTPS 跳转由 Cloudflare 负责，GitHub 侧无法签发证书）。无构建系统。

| 文件 | 用途 |
|---|---|
| `index.html` | 终端风格主页与项目导航（单文件，CSS/JS 内嵌） |
| `setup-wsl2.sh` | WSL2 Ubuntu 初始化，生成 `~/.zshrc`、`~/.zshenv` |
| `setup-pwsh.ps1` | Windows PowerShell 7 增强，生成 `$PROFILE` |
| `favicon.svg`、`CNAME` | 站点静态文件 |

已拆分 / 下线，不要再加回来：歌词播放器 → `led-lyrics-player` 仓库；Clash / QX 配置 → `proxy-config` 仓库；`cat-test.html`、`lovecan-lottery.html`、`fix-wsl2.sh` 已删除。

## 真值源：本机实际配置

脚本里的模板（`setup-wsl2.sh` 的 `.zshrc`/`.zshenv` heredoc、`setup-pwsh.ps1` 的 `$PROFILE` here-string）要与作者本机正在用的配置一致。本机配置变了就同步回脚本，不要在脚本里另起一套。

本机环境要点（改模板前先核对）：
- WSL2：Ubuntu 24.04，`.wslconfig` 为 `networkingMode=mirrored`、`dnsTunneling=true`、`autoProxy=false`，systemd 开启。
- XDG 布局：p10k 配置 `~/.config/zsh/p10k.zsh`，fzf 集成 `~/.config/zsh/fzf.zsh`，zsh 历史 / z 数据 `~/.local/state/zsh/`，补全缓存 `~/.cache/zsh/`，less / wget 状态 `~/.local/state/{less,wget}/`。
- 代理：Clash Verge，端口 7897。WSL 侧 `proxyon`/`proxyoff`、Windows 侧 `proxy-on`/`proxy-off`/`proxy-status`，都只影响当前会话；不写注册表系统代理，不写 `git config --global` 代理。mirrored 模式下 WSL 访问 Windows 代理用 `127.0.0.1`，不是默认网关。
- Node 走 nvm；Rust 由 `~/.zshenv` 加载 `~/.cargo/env`。
- 各工具安装器自行追加到 `~/.zshrc` 的行不进模板。

## 提交前检查

- `bash -n setup-wsl2.sh`
- 抽出 `.zshrc` heredoc 跑 `zsh -n`，并与本机 `~/.zshrc` 做 diff，确认只剩有意的差异。
- PowerShell：用 `[System.Management.Automation.Language.Parser]::ParseFile` 解析脚本；再把 profile here-string 展开后用 `ParseInput` 解析。从 WSL 调用 `pwsh.exe` 跑 UNC 路径上的脚本需加 `-ExecutionPolicy Bypass`（仅本进程）。
- 改了 `index.html`：浏览器打开检查桌面与移动端布局、外链是否有效。
- 删除或改名文件后，`grep` 确认 `index.html`、`README.md` 没有残留引用。

## 约定

- 4 空格缩进；不要重排无关代码，没有配置 lint / 格式化工具。
- 页面保持单文件、无框架；不引入新的外部依赖（CDN、字体、图片），确需引入时在 `README.md` 写明。
- `setup-pwsh.ps1` 的 profile 模板在 `@"..."@` 里：要留给生成后 profile 的 `$` 一律写成 `` `$ ``，否则会在生成时被提前展开。
- 两个脚本都会备份后重写用户的 Shell 配置，凡是会覆盖的文件都要在 `README.md` 写明。
- UI 文案与文档用简体中文。
- 提交信息用 Conventional Commits（`feat:`、`fix:`、`docs:`、`chore:`、`refactor(scope):`）。
- 协作流程：方案、实现、审核、合并和部署动态分配，任何 AI 代理均可接手。同一工作区仅允许单一写者，**默认直接在主工作区操作**（需分支隔离时直接切分支）；仅在并行写入、主工作区有不可打断未提交改动或用户明确要求时才新建 `git worktree`，用完清理。中高风险改动在 commit/push 前须经独立只读会话审核通过（`APPROVE`），低风险明确改动完成验证即可；合并须经用户当次明确授权。

## 隐私与安全（公开仓库）

- 不要把本机特有的路径、用户名、token、内网地址写进脚本模板，一律用 `$HOME`、`$env:USERPROFILE` 这类变量。
- 脚本里有 `sudo apt`、`git clone`、`wget`、`winget`、`Install-Module` 等操作，新增下载源时优先用发行版仓库或官方源，并做校验。
- 私有临时材料与本地敏感配置放 `.local/`（不纳入 Git），严禁写入本文件或提交至公开仓库。
