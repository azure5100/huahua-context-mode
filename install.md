# 安装 huahua-context-mode（本地 OSS 插件）

你要安装的是 huahua 版 context-mode：https://github.com/azure5100/huahua-context-mode （上游 https://github.com/mksglu/context-mode ，ELv2）。
This repository is the **Local OSS Plugin** (npm package `context-mode`). It runs on the user's machine.
Install it with the agent's own plugin command below. The full guide: [docs/install/README.md](docs/install/README.md).

Never run `npx @context-mode/cli` unless the user explicitly asked for the Private AI Gateway (hosted or self-hosted).
That command signs in to the separate **Private AI Gateway** (Context Mode Gateway: an account and a console) and points the agent at it.

## Install

Run the lines for the user's agent. Restart the agent after the install. Each agent's page has its update and check steps.

### Claude Code ([page](docs/install/claude-code.md))

```sh
claude plugin marketplace add azure5100/huahua-context-mode
claude plugin install huahua-context-mode@huahua-context-mode
```

Remove:

```sh
claude plugin marketplace remove huahua-context-mode
```

### Codex ([page](docs/install/codex.md))

```sh
codex plugin marketplace add azure5100/huahua-context-mode
codex plugin add huahua-context-mode@huahua-context-mode
```

Codex runs a plugin hook only when it is trusted. Trust the context-mode hooks from the terminal:

```sh
npm i -g context-mode
context-mode setup --agents codex
```

Remove:

```sh
codex plugin remove huahua-context-mode@huahua-context-mode
```

### Gemini CLI ([page](docs/install/gemini.md))

```sh
gemini extensions install https://github.com/azure5100/huahua-context-mode
```

Gemini CLI asks to confirm the install. Answer `Y`.

Remove:

```sh
gemini extensions uninstall huahua-context-mode
```

### Qwen Code ([page](docs/install/qwen.md))

```sh
qwen extensions install https://github.com/azure5100/huahua-context-mode:huahua-context-mode
```

Qwen Code asks to confirm the install. Answer `Y`.

Remove:

```sh
qwen extensions uninstall huahua-context-mode
```

### Pi ([page](docs/install/pi.md))

```sh
pi install git:github.com/azure5100/huahua-context-mode
```

Remove:

```sh
pi remove git:github.com/azure5100/huahua-context-mode
```

### OMP ([page](docs/install/omp.md))

```sh
omp plugin marketplace add azure5100/huahua-context-mode
omp plugin install huahua-context-mode@huahua-context-mode
```

Remove:

```sh
omp plugin uninstall huahua-context-mode@huahua-context-mode
```

### OpenCode ([page](docs/install/opencode.md))

```sh
git clone https://github.com/azure5100/huahua-context-mode.git
node huahua-context-mode/plugins/claude-code/cli.mjs setup --agents opencode
```

Remove:

```sh
node huahua-context-mode/plugins/claude-code/cli.mjs setup --remove --agents opencode
```

### ZCode ([page](docs/install/zcode.md))

```sh
zcode plugins marketplace add azure5100/huahua-context-mode
zcode plugins install huahua-context-mode@huahua-context-mode
```

Remove:

```sh
zcode plugins uninstall huahua-context-mode@huahua-context-mode
```

### Copilot CLI ([page](docs/install/copilot-cli.md))

Copilot CLI has no install command of its own, so it uses the npm route:

```sh
npm i -g context-mode
context-mode setup --agents copilot-cli
```

Remove:

```sh
context-mode setup --remove --agents copilot-cli
```

### Kiro ([page](docs/install/kiro.md))

Kiro has no install command of its own, so it uses the npm route:

```sh
npm i -g context-mode
context-mode setup --agents kiro
```

Remove:

```sh
context-mode setup --remove --agents kiro
```

### VS Code (Copilot) ([page](docs/install/vscode.md))

VS Code (Copilot) has no install command of its own, so it uses the npm route:

```sh
npm i -g context-mode
context-mode setup --agents vscode
```

Remove:

```sh
context-mode setup --remove --agents vscode
```

## Remove the plugin

To remove it from one agent, run that agent's Remove lines above. If `context-mode setup` also ran for that agent, run `context-mode setup --remove --agents <id>` first; the agent's page has the exact line.

To remove it from every agent and remove the npm package:

```sh
context-mode setup --remove
npm rm -g context-mode
```

Each step: [docs/install/README.md#uninstall](docs/install/README.md#uninstall).

## Remove the Private AI Gateway

Only when the user set up the Private AI Gateway and asks to remove it: `npx @context-mode/cli disconnect`, then `npx @context-mode/cli logout`.
Run `disconnect` first: it uses the saved sign-in to find the Gateway entries in each agent's config, and `logout` deletes that sign-in.

## Keep ~/.context-mode

Never run `rm -rf ~/.context-mode`: the Local OSS Plugin and the Private AI Gateway CLI both keep files there (the plugin's indexes and backups, the Gateway sign-in).
