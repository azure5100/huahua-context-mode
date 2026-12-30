# huahua-context-mode

**huahua 的本地上下文抽屉：把工具输出和会话数据留在自己机器上，用的时候按需取回，不往上下文窗口里灌。**

基于 [context-mode](https://github.com/mksglu/context-mode)（作者 Mert Koseoglu，Elastic License 2.0）整理的中文版：原许可证与版权保留，改动见 [NOTICE.md](NOTICE.md)。

> 就像一间本地存储柜 / 抽屉：日常会话里的数据存到本地，并建立检索；下次用到，自动从抽屉里拿出来，而不是一味地向大模型索取。
> ——《让 MobiInfer 成为真正的本地生产力》

## 它是什么

agent 读一个文件、跑一条命令、抓一个网页，整段输出都会灌进上下文窗口。这个插件把这些活放到本地沙箱里干：

- 完整输出留在本机的 SQLite 索引里（`~/.context-mode/context.db`，一个项目一个库）
- 只把 agent 要的那一段还回上下文（`ctx_search` 按需检索）
- 对话被压缩后，用一条 ≤2,048 B 的本地状态块接着聊（`ctx_resume`）

**数据全部留在你自己机器上，零遥测。**

上游 2026-11 的 bench（36 行 ≥10 KB 的原始输出，取中位数）：**99.4%** 的输出字节没有进上下文；一整场调试会话 281,261 B → 3,266 B；压缩后恢复会话 442,893 B → 2,019 B。

## 为什么 huahua 用它

- **上下文是钱**：省掉的每个字节，都是省掉的 token。
- **本地模型更要省**：手机上的 Qwen4-35B-A3B（MobiInfer 本地 API）算力有限、长上下文的解析贵；把重输出留在本地、只回小结果，长任务会顺很多。
- **会话之间有记忆**：它建的是本地会话数据库——像抽屉、像存储柜，从大模型那里得到的东西存起来，要用时随时从本地拿，不用每次都交学费。

## 支持的 11 个 agent

Claude Code · Codex · Gemini CLI · Qwen Code · Pi · OMP · OpenCode · Copilot CLI · Kiro · VS Code (Copilot) · ZCode

要求：

- **Node ≥ 24.15.0**（v2 用内置 `node:sqlite`）
- Windows 需要 **Git for Windows**（shell 工具跑在 Git Bash 里；没装会报 `NO_GIT_BASH`）
- 命令名与数据目录沿用上游：`context-mode` 命令 / `~/.context-mode` 目录；**插件名与包名是 `huahua-context-mode`**

## Install

下面的折叠块是 11 个 agent 各自的安装 / 更新 / 检查 / 卸载命令，命令由 `docs/install/<id>.md` 生成（和文档永远一致）。装完 **重启 agent**，然后跑 `context-mode doctor`，或在 agent 里运行 `/ctx-doctor`。

要求：**Node ≥ 24.15.0**（v2 用内置 `node:sqlite`）；Windows 需要 **Git for Windows**（shell 工具跑在 Git Bash 里，没装会报 `NO_GIT_BASH`）。

命令名与数据目录沿用上游（`context-mode` 命令 / `~/.context-mode` 目录）；插件名与包名是 `huahua-context-mode`。上游 v2 的 npm 两命令路径（`npm i -g context-mode` 再 `context-mode setup`）见下方备选。

<details id="install-claude-code"><summary><b>Claude Code</b></summary>

```sh
claude plugin marketplace add azure5100/huahua-context-mode
claude plugin install huahua-context-mode@huahua-context-mode
```

```sh
# update
claude plugin update huahua-context-mode@huahua-context-mode
# check
claude plugin list
# remove
claude plugin marketplace remove huahua-context-mode
```

Hooks ✓ (package) · MCP ✓ · Skills ✓

</details>

<details id="install-codex"><summary><b>Codex</b></summary>

```sh
codex plugin marketplace add azure5100/huahua-context-mode
codex plugin add huahua-context-mode@huahua-context-mode
# trust the plugin hooks (Codex asks again after each plugin update)
npm i -g context-mode
context-mode setup --agents codex
```

```sh
# update
codex plugin marketplace upgrade huahua-context-mode
# check
codex mcp list
# remove
codex plugin remove huahua-context-mode@huahua-context-mode
```

Hooks ✓ (hook file) · MCP ✓ · Skills ✓

</details>

<details id="install-copilot-cli"><summary><b>Copilot CLI</b></summary>

```sh
npm i -g context-mode
context-mode setup --agents copilot-cli
```

```sh
# update
context-mode upgrade
# check
context-mode doctor --agents copilot-cli
copilot mcp list
# remove
context-mode setup --remove --agents copilot-cli
```

Hooks ✓ (hook file) · MCP ✓ · Skills ✓

</details>

<details id="install-gemini"><summary><b>Gemini CLI</b></summary>

```sh
gemini extensions install https://github.com/azure5100/huahua-context-mode
```

```sh
# update
gemini extensions update huahua-context-mode
# check
GEMINI_CLI_TRUST_WORKSPACE=true gemini mcp list
# remove
gemini extensions uninstall huahua-context-mode
```

Hooks ✓ (package) · MCP ✓ · Skills ✓

</details>

<details id="install-kiro"><summary><b>Kiro</b></summary>

```sh
npm i -g context-mode
context-mode setup --agents kiro
```

```sh
# update
context-mode upgrade
# check
context-mode doctor --agents kiro
# remove
context-mode setup --remove --agents kiro
```

Hooks ✓ (hook file) · MCP ✓ · Skills ✓

</details>

<details id="install-omp"><summary><b>OMP</b></summary>

```sh
omp plugin marketplace add azure5100/huahua-context-mode
omp plugin install huahua-context-mode@huahua-context-mode
```

```sh
# update
omp plugin upgrade huahua-context-mode@huahua-context-mode
# check
omp plugin list
# remove
omp plugin uninstall huahua-context-mode@huahua-context-mode
```

Hooks ✓ (the plugin's own event handlers) · MCP ✓ (ctx tools built into the plugin) · Skills ✓

</details>

<details id="install-opencode"><summary><b>OpenCode</b></summary>

```sh
git clone https://github.com/azure5100/huahua-context-mode.git
node huahua-context-mode/plugins/claude-code/cli.mjs setup --agents opencode
```

```sh
# update
git -C huahua-context-mode pull
node huahua-context-mode/plugins/claude-code/cli.mjs setup --agents opencode
# check
context-mode doctor --agents opencode
opencode mcp list --pure          # OpenCode 1.19
opencode mcp list --standalone    # OpenCode 2
# remove
node huahua-context-mode/plugins/claude-code/cli.mjs setup --remove --agents opencode
```

Hooks ✓ (the plugin's own event handlers) · MCP ✓ · Skills ✓

</details>

<details id="install-pi"><summary><b>Pi</b></summary>

```sh
pi install git:github.com/azure5100/huahua-context-mode
```

```sh
# update
pi update --extensions
# check
pi list
# remove
pi remove git:github.com/azure5100/huahua-context-mode
```

Hooks ✓ (the plugin's own event handlers) · MCP ✓ (ctx tools built into the plugin) · Skills ✓

</details>

<details id="install-qwen"><summary><b>Qwen Code</b></summary>

```sh
qwen extensions install https://github.com/azure5100/huahua-context-mode:huahua-context-mode
```

```sh
# update
qwen extensions update huahua-context-mode
# check
qwen extensions list
# remove
qwen extensions uninstall huahua-context-mode
```

Hooks ✓ (package) · MCP ✓ · Skills ✓

</details>

<details id="install-vscode"><summary><b>VS Code (Copilot)</b></summary>

```sh
npm i -g context-mode
context-mode setup --agents vscode
```

```sh
# update
context-mode upgrade
# check
context-mode doctor --agents vscode
# remove
context-mode setup --remove --agents vscode
```

Hooks ✓ (hook file) · MCP ✓ · Skills ✓

</details>

<details id="install-zcode"><summary><b>ZCode</b></summary>

```sh
zcode plugins marketplace add azure5100/huahua-context-mode
zcode plugins install huahua-context-mode@huahua-context-mode
```

```sh
# update
zcode plugins update huahua-context-mode@huahua-context-mode
# check
zcode plugins list
# remove
zcode plugins uninstall huahua-context-mode@huahua-context-mode
```

Hooks ✓ (hook file) · MCP ✓ · Skills ✓

</details>

### 没有原生命令的四个 agent：OpenCode / Copilot CLI / Kiro / VS Code

这几个 agent 没有自己的 GitHub 安装命令：clone 仓库，让自带的 cli 从本地目录装（**不用 npm**）：

```sh
git clone https://github.com/azure5100/huahua-context-mode.git
node huahua-context-mode/plugins/claude-code/cli.mjs setup --agents opencode
```

> `--agents` 换成 `copilot-cli` / `kiro` / `vscode` 即可；不带 `--agents` 即所有检测到的 agent。

**备选（npm 两命令路径）**：npm 上的包名是上游的 `context-mode`（同一份代码），不想 clone 时用：

```sh
npm i -g context-mode
context-mode setup
```

> 注：`npm i -g context-mode` 装的是上游发布的包；huahua 版走 GitHub（上面那些命令）。
> 各 agent 的详细安装 / 卸载步骤见 [docs/install/README.md](docs/install/README.md)；卸载见 [Uninstall](docs/install/README.md#uninstall)。

Report a defect on [Discord](https://discord.gg/DCN9jUgN5v) with the `/ctx-doctor` report: run `context-mode doctor` (or `/ctx-doctor` inside the agent) and paste the report file it names.

## 试一试

装完往 agent 里发一句：

```text
Fetch https://jsonplaceholder.typicode.com/photos. Which photo has the longest title (give its id and title), and how many photos have a title that contains the word "est"?
```

agent 会在本地沙箱里过一遍 5,000 条 JSON，只把两个答案带回来（上游实测 1,039,898 B → 393 B，省 99.96%）。然后看省了多少：`/ctx-stats`。

## 9 个工具

| 工具 | 干什么 |
|---|---|
| `ctx_execute` | 在沙箱里跑代码或 shell 命令，只返回它打印出来的东西 |
| `ctx_batch` | 一次跑很多命令、索引输出，并在一次调用里检索 |
| `ctx_index` | 把文件、文本或 URL 收进项目数据库 |
| `ctx_search` | 在本地索引里搜，返回命中的片段 |
| `ctx_resume` | 返回本地状态块（≤2,048 B），或按 `seq` 取某一整行 |
| `ctx_stats` | 看省下了多少上下文 |
| `ctx_doctor` | 体检：每一项给出通过 / 修复命令 |
| `ctx_upgrade` | 安装 / 升级 / 卸载 |
| `ctx_purge` | 按 session / source / project 删掉已索引的数据 |

## 数据在哪

- `~/.context-mode/`：每个项目一个 `context.db`（SQLite + FTS5）
- 卸载前想留着就留着；**别 `rm -rf ~/.context-mode`**（索引和备份都在里面）

## 安全与隐私

- **零遥测**：用量、事件、崩溃报告都留在本机
- 只在你或 agent 发起时才联网（抓 URL、查一次 npm 上的最新版本号等，详见上游 README 的 Security and privacy）
- `ctx_index` 抓 URL 时会拦私有 / 链路本地地址

## 目录

```
src/                    TypeScript 源码（core / adapters / cli / entries）
plugins/claude-code/    构建产物：11 个 agent 的插件包
skills/                 三个 skill：ctx-doctor / ctx-stats / ctx-upgrade
hooks/                  Gemini / Qwen 的 hook 定义
docs/                   架构文档与安装指南
bench/ tests/ e2e/ scripts/ build/   基准、测试、构建
```

## 来自上游 / 许可

- 上游：[context-mode](https://github.com/mksglu/context-mode)，作者 Mert Koseoglu
- 许可证：**Elastic License 2.0**（见 [LICENSE](LICENSE)，原版权声明保留）
- huahua 版改动：README / install.md / CONTRIBUTING.md 中文重写；包名、插件名、安装命令、仓库地址改为 `huahua-context-mode` / `azure5100/huahua-context-mode`；安装、升级、issue 链接指到本仓库。其余代码与上游 v2.2.24 一致，详见 [NOTICE.md](NOTICE.md)

## 关注 huahua

- GitHub：[github.com/azure5100](https://github.com/azure5100)
- 公众号：龙虾硅基进化 ｜ 抖音：花花AGI（84855019462）
