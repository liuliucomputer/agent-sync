# Agent Sync · 多 AI Agent 对话同步工具（网页版）

自动检测本机已安装的 AI Agent（Claude Code、Codex、WorkBuddy、OpenClaw、QClaw、Gemini 等），
持续监听它们新产生的对话，并以可读格式**双向推送**到其他选中的 Agent。

网页版把后端做成一个本地 Web 服务：浏览器打开 UI，后端进程跑在你自己的电脑上，
直接访问 `~/.claude`、`~/.codex`、`~/.workbuddy` 等真实的 Agent 数据目录。

## 一、拉取并运行（推荐，本地优先）

源码已托管在 GitHub 公开仓库 `github.com/liuliucomputer/agent-sync`，国内可走 GitCode 镜像源下载：

```bash
# 主源：GitHub
git clone https://github.com/liuliucomputer/agent-sync.git

# 国内镜像：GitCode（需先在 GitCode 导入该 GitHub 仓库）
git clone https://gitcode.net/liuliucomputer/agent-sync.git

cd agent-sync
python server.py
# 浏览器打开 http://localhost:8080
```

- 仅依赖 Python 标准库，**无需** `pip install`
- 默认端口 8080，可用 `--port 9000` 修改；绑定 `0.0.0.0`
- 首次打开页面需要输入**访问 ID**（见下方说明）

## 二、访问 ID 验证

为保护实例，网页版带有访问闸门：

1. 后端每次启动会**随机生成一个访问 ID**，打印到控制台，并写入项目根目录的 `access_id.txt`
2. 浏览器打开页面后，在「🔑 访问验证」框中输入该 ID，验证成功才能进入
3. ID 也支持通过环境变量固定：`ACCESS_ID=AS-XXXX-XXXX python server.py`

> 这是轻量访问控制：确保使用的人确实运行了后端、拥有该实例的 ID。
> 云端演示实例没有你的本地 Agent 文件，打开后只能看到说明与「体验模拟同步」。

## 三、桌面版（可选）

`main.py` 是原生 tkinter 半透明桌面程序，`requirements.txt` 含打包依赖（`pyinstaller`、`pywin32`）：

```bash
pip install -r requirements.txt
python main.py
# 打包： pyinstaller build.spec
```

## 四、支持的 Agent

| Agent | 读取 | 写入 | 数据源 |
|-------|------|------|--------|
| Claude Code | ✅ | ✅ | `history.jsonl` + `projects/*.jsonl` |
| Codex (OpenAI) | ✅ | ✅ | `sessions/**/*.jsonl` |
| WorkBuddy | ✅(旧格式) | ✅ | `workspace/sessions/<uuid>/*.jsonl` |
| QClaw | ✅ | ✅ | `.qclaw/agents/main/agent/sessions` |
| OpenClaw | ✅(日志) | ❌ | SQLite |
| Gemini CLI | ✅ | ❌ | 目录（仅读取） |
| OpenCode / Mavis | ❌ | ❌ | 格式未知 |

> 自定义安装位置：在对应 Agent 卡片右侧文本框粘贴其配置目录的绝对路径即可（如
> `C:\Users\你的用户名\.claude`）。网页版因浏览器安全限制无法弹出文件夹选择，需手动粘贴。

## 五、跨平台路径检测（Linux / WSL / macOS）

**关键点：后端跑在哪个系统，就只能看到哪个系统的文件。**
在 WSL、Docker、云端实例里启动 `server.py`，它读的是那套文件系统，不会自动看到 Windows 侧
`C:/Users/.../.claude` 的数据——这是"检测不到"最常见的原因。

后端启动时会把平台信息（`HOME`、`XDG_CONFIG_HOME`、是否 WSL）和每个 Agent 的探测结果打印到
控制台与页面日志，页面顶部也会显示当前平台；鼠标悬停在「✗ 未检测到」上可看到本次探测过的全部路径。

### 自动探测的候选位置

按优先级逐个探测，取**第一个真正含对话数据**的目录（环境变量也只是候选之一，不再无条件抢占）：

| Agent | 常见位置 |
|-------|----------|
| Claude | `~/.claude`、`$XDG_CONFIG_HOME/claude`、`~/.config/Claude`(Desktop)、macOS `~/Library/Application Support/Claude`、Windows `%APPDATA%/Claude` |
| Codex | `$CODEX_HOME`、`~/.codex`、`~/.config/codex` |
| WorkBuddy | `$WORKBUDDY_CONFIG_DIR`、`~/.workbuddy`、`~/.config/WorkBuddy`、`~/.local/share/WorkBuddy` |
| Gemini | `~/.config/gemini`、`~/.gemini` |
| OpenCode | `~/.local/share/opencode`、`~/.config/opencode`、`~/.opencode` |
| OpenClaw / QClaw / Mavis | `~/.<name>`、`~/.config/<name>`、`~/.local/state/<name>` |

**WSL 特别处理**：检测到 WSL 后，会自动把 `/mnt/c/Users/<用户名>`（及 d/e 盘）加入探测基础目录，
因此 WSL 里跑后端也能读到 Windows 侧安装的 Agent 数据，例如
`/mnt/c/Users/liuliucomputer/.claude`。反过来，Windows 原生运行则读 `C:/Users/.../.claude`。

### 检测不到时的三种解决方式

1. **页面里填路径**（最省事）：在对应 Agent 卡片右侧粘贴配置目录的绝对路径后勾选。
   读写都会走这个路径，不会出现"读 A 写 B"。
   - Linux：`/home/你的用户名/.claude`
   - WSL 读 Windows 侧：`/mnt/c/Users/你的用户名/.claude`
   - macOS：`/Users/你的用户名/.claude`
   - Windows：`C:/Users/你的用户名/.claude`
2. **环境变量覆盖**（启动后端前设置）：

   | Agent | 变量 |
   |-------|------|
   | Claude | `CLAUDE_CONFIG_DIR` |
   | Codex | `CODEX_HOME` |
   | WorkBuddy | `WORKBUDDY_CONFIG_DIR` |
   | OpenClaw | `OPENCLAW_STATE_DIR` |
   | QClaw | `QCLAW_CONFIG_DIR` |
   | Gemini | `GEMINI_CONFIG_DIR` |
   | OpenCode | `OPENCODE_CONFIG_DIR` |
   | Mavis | `MAVIS_CONFIG_DIR` |

   ```bash
   CLAUDE_CONFIG_DIR=/home/me/.config/claude python server.py
   ```
3. **检查是不是跑错了用户**：`sudo python server.py` 会让 `HOME` 变成 `/root`，
   从而找不到你自己的 Agent 目录。请用普通用户运行（后端会尝试回退到 `$SUDO_USER` 的家目录）。

### 命令行自查

```bash
python -c "import engine; print(engine.platform_info()); [print(a['name'], a['exists'], a['root']) for a in engine.detect_agents()]"
```

## 六、工作原理

选中多个 Agent 后，后端会：
1. 读取每个选中 Agent 的新对话记录（统一为 `{role, text, ts}`）
2. 用 MD5(role+text前100字+ts) 去重
3. 把每个源 Agent 的新消息，以目标 Agent 的原生 JSONL 格式追加写入

数据全程只在本机处理，不会上传。

## 目录结构

```
agent-sync/
├── engine.py            # 检测 / 读取 / 写入 / 同步核心逻辑（零依赖）
├── server.py            # 网页版后端（Python 内置 http.server）
├── main.py              # 桌面版（tkinter）
├── web/index.html       # 前端界面（含访问闸门 + 拉取说明）
├── push_to_github.bat   # 维护者：一键推送到 GitHub（Windows）
├── push_to_github.sh    # 维护者：一键推送到 GitHub（macOS/Linux）
└── requirements.txt     # 桌面版打包依赖
```

## 七、维护者：如何把代码推送到 GitHub（离线 bundle 方式）

仓库已上线：https://github.com/liuliucomputer/agent-sync （公开，分支 `master`）。
网络可达且 `gh` 已登录时，日常更新直接 `git push` 即可。

源码另通过离线 `agent-sync.bundle` 分发。若要把代码推到 GitHub 上的
`liuliucomputer/agent-sync`，在**能访问 github.com** 的机器上（必要时开 VPN）：

1. 把 `agent-sync.bundle` 与 `push_to_github.bat` / `push_to_github.sh` 拷到同一目录
2. 运行对应脚本：
   - Windows：双击 `push_to_github.bat`
   - macOS/Linux：在终端执行 `bash push_to_github.sh`
3. 脚本会依次：从 bundle 还原仓库 → 检查 `gh` 登录 → 创建 `agent-sync` 公开仓库 → 推送 `master`

前提：目标机器已 `gh auth login -h github.com`（仓库已存在则自动跳过创建直接推送）。

### 用 Token 登录 / 推送（无需浏览器，适合受限网络）

Token（PAT）只解决**认证**，不解决**网络**——运行脚本的机器仍需能访问 github.com。

1. **拿 Token**：GitHub 网页 → 头像 → Settings → Developer settings →
   Personal access tokens → Generate new token，勾选 `repo` 权限，生成后复制 `ghp_xxx`
2. **选一种方式让脚本用上 Token**：
   - **方式 A（推荐，纯 git，无需装 gh）**：在同目录放一个 `token.txt`，
     第一行写 token；或运行前 `set GIT_TOKEN=ghp_xxx`（Windows）/ `export GIT_TOKEN=ghp_xxx`（mac/Linux）
   - **方式 B（走 gh 自动建库）**：`set GH_TOKEN=ghp_xxx` / `export GH_TOKEN=ghp_xxx`
   - 脚本检测到 token 后会自动跳过交互登录直接推送
3. **纯 git 方式需先建库**：若用 `GIT_TOKEN` / `token.txt`（方式 A），GitHub 上需先手动建一个
   名为 `agent-sync` 的**公开**空仓库，再运行脚本；`GH_TOKEN` 方式（B）脚本会自动建库

> 安全：Token 等同于账号密码，不要写进代码或截图，用完可在 GitHub 撤销；
> 若用 `token.txt`，请勿将其提交或分享。
