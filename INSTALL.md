<a id="install"></a>
# 安装

> **项目来源声明**
>
> 本项目原始版本来源：[DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)，原作者为 Dietrich Gebert（见 `package.json` 的 `author` 字段）。原版权方为 DietrichGebert，许可证为 MIT License（见 [LICENSE](LICENSE)）。
>
> **中文化目的**：本中文化版本仅为方便中文学习、中文语境下阅读与使用而制作，属于非官方中文化版本，与原项目作者/维护者无隶属或背书关系。译文由 AI 辅助生成，尚未经母语者逐句审校；如与英文原文有出入，以英文原文为准。仓库内已有的中文 README 见 [i18n/README.zh-CN.md](i18n/README.zh-CN.md)。
>
> 原版权声明与许可全文完整保留，未作任何修改。商标等不在开源许可范围内的内容，按其原条款处理。
>
> **本次中文化范围**：本安装指南、`after-install.md` 与 `docs/agent-portability.md` 已译为中文。`README.md` 及其各语言版本、`AGENTS.md`、`skills/` 下的技能说明、`.opencode/command/` 下的命令模板、`benchmarks/` 与 `examples/` 保留英文原文，因为智能体会在运行时读取这些文件，测试与评测脚本也依赖其中的英文结构、锚点与字面量。

在下面找到你使用的智能体。没有列出？大多数智能体都能读取 [`AGENTS.md`](AGENTS.md)：把它复制到你的项目里，或者让你的智能体把 [`skills/ponytail/SKILL.md`](skills/ponytail/SKILL.md) 作为技能安装。各文件与各智能体的对应关系见：[智能体可移植性](docs/agent-portability.md)。

Claude Code 和 Codex 插件（以及 Cursor 钩子）会运行两个很小的 Node.js 生命周期钩子，因此 `node` 必须在你的 PATH 上（Nix/nvm 用户注意：它必须在非交互式 shell 的 PATH 上）。如果不在，技能仍然可用，但每次调用钩子都会显示一个无害的 `node: command not found` 错误；安装 Node（或把它加到那个 PATH 上）就能消除这个提示。

<a id="claude-code"></a>
## Claude Code

```
/plugin marketplace add DietrichGebert/ponytail
```
```
/plugin install ponytail@ponytail
```
（你需要分两次发送提示，安装才能生效）

在 Claude Code 桌面应用的 Code 标签页里步骤相同：把上面两条 `/plugin` 命令输入提示框，或点击旁边的 **+** 按钮，选择 **插件** → **添加插件** 来浏览已配置的插件市场，并在侧边栏的 **自定义** 中管理插件市场。

CodeBuddy 用同样的两条 `/plugin` 命令安装同一个插件，并用 `/ponytail ultra` 等命令切换级别；它没有子智能体注入。

<a id="codex"></a>
## Codex

```bash
codex plugin marketplace add DietrichGebert/ponytail
codex plugin add ponytail@ponytail
```

运行 `codex` 并打开 `/hooks`，审阅并信任它的两个生命周期钩子，然后新开一个会话。

同样的安装也覆盖 Codex 桌面应用：安装后重启应用，它就会加载该插件。

<a id="github-copilot-cli"></a>
## GitHub Copilot CLI

```bash
copilot plugin marketplace add DietrichGebert/ponytail
copilot plugin install ponytail@ponytail
```

在交互式 Copilot CLI 会话中，使用对应的斜杠命令：

```
/plugin marketplace add DietrichGebert/ponytail
/plugin install ponytail@ponytail
```

Copilot CLI 会按插件名为插件命令加命名空间。例如：

```text
/ponytail:ponytail ultra
/ponytail:ponytail-review
```

<a id="pi-agent-harness"></a>
## Pi agent harness

```
pi install git:github.com/DietrichGebert/ponytail
```

<a id="kimi-code"></a>
## Kimi Code

在 Kimi Code 中运行 `/plugins install https://github.com/DietrichGebert/ponytail`，然后执行 `/reload` 或新开一个会话。该插件每一轮都会把 [`AGENTS.md`](AGENTS.md) 放进系统提示，并添加六个技能，Kimi 还会把它们提供为 `/ponytail`、`/ponytail-review`、`/ponytail-audit`、`/ponytail-debt`、`/ponytail-gain` 和 `/ponytail-help`。切换级别（`/ponytail lite`）只为该轮加载技能；Kimi 中没有持久化的模式开关。

<a id="oh-my-pi-omp"></a>
## Oh My Pi (omp)

```bash
omp plugin marketplace add DietrichGebert/ponytail
omp plugin install ponytail@ponytail
```

omp 原样运行 ponytail 的 Pi 扩展，因此规则集每轮都会注入，与 Pi 中一致（已用 omp 18.6.1 验证）。安装后请新开一个会话。

<a id="opencode"></a>
## OpenCode

```bash
opencode plugin add @dietrichgebert/ponytail
```

或者把它加到项目的 `opencode.json` 中：

```json
{ "plugins": ["@dietrichgebert/ponytail"] }
```

也可以改为从检出目录运行（该插件复用了 `hooks/` 和 `skills/`）：

```json
{ "plugins": ["./.opencode/plugins"] }
```

每轮以当前生效级别注入规则集；添加 `/ponytail` 命令（见 [命令](README.md#commands)）。OpenCode 还会自动加载本仓库的 `AGENTS.md`，所以即使不装插件规则也生效。该插件添加 `lite/full/ultra/off` 这几个级别。

`./` 路径是相对于你项目的 `opencode.json` 解析的；若要在多个项目间共享同一份检出目录，请把它指向该检出目录下 `.opencode/plugins` 目录的绝对路径。`plugins` 条目必须指向一个**目录**，而不是文件：OpenCode 2 会拒绝指向 `ponytail.mjs` 的路径，并报出 `configured plugin path must be a directory`。在 OpenCode 2 中打开本仓库完全不需要任何条目：它会自行加载 `.opencode/plugins/index.js`。

Kilo Code 构建在 OpenCode 之上，通过它的 `plugin` 键运行同一个插件：把 `{ "plugin": ["@dietrichgebert/ponytail"] }` 加到 `kilo.jsonc`（或加到 `~/.config/kilo/kilo.jsonc` 以便对所有项目生效）。

OpenCode 1 没有 `plugin add`，用的是较早的 `plugin` 键：`{ "plugin": ["@dietrichgebert/ponytail"] }`，或者从检出目录使用时写文件路径：`{ "plugin": ["./.opencode/plugins/ponytail.mjs"] }`。

<a id="gemini-cli"></a>
## Gemini CLI

```bash
gemini extensions install https://github.com/DietrichGebert/ponytail
```

每个会话都把规则集作为常驻上下文加载，并注册 `/ponytail` 命令；`skills/` 也会一并提供，在任务需要时激活。
Gemini 适配器有意不提供根目录的 `hooks/hooks.json`：Gemini 会自动加载该路径，而 Ponytail 的生命周期钩子使用的是 Claude/Codex 的事件名。

Qwen Code 安装的是同一个扩展：`qwen extensions install DietrichGebert/ponytail:ponytail`。它把 `AGENTS.md` 作为常驻上下文加载，并注册 `/ponytail` 命令和这些技能；由于没有使用生命周期钩子，级别不会跨会话保留。

<a id="qoder"></a>
## Qoder

Qoder 会自动把仓库根目录的 `AGENTS.md` 作为常驻上下文加载，因此从检出目录运行 ponytail 无需任何配置。若需要按项目设置规则，请把 [`.qoder/rules/ponytail.md`](.qoder/rules/ponytail.md) 复制到你项目的 `.qoder/rules/` 中。六个 ponytail 技能（`/ponytail`、`/ponytail-review`、`/ponytail-audit`、`/ponytail-debt`、`/ponytail-gain`、`/ponytail-help`）可通过 Qoder 的技能系统使用；位于 [`.qoder-plugin/plugin.json`](.qoder-plugin/plugin.json) 的插件清单指向 `skills/` 目录。

若需要完整的插件级支持（自动激活模式，并在每次提示时注入规则集），请把 ponytail 作为 Qoder 插件安装（`qodercli plugins install <path-to-ponytail>`）：清单会加载 [`hooks/qoder-hooks.json`](hooks/qoder-hooks.json)，并由 Qoder 填入 `${QODER_PLUGIN_ROOT}`。不装插件的话，请把这些钩子复制到你的 `.qoder/settings.json`，并把 `${QODER_PLUGIN_ROOT}` 替换为你的 ponytail 检出目录路径。Qoder 的 `UserPromptSubmit` 钩子会在首次提示时激活默认模式，并在每轮注入规则集；带 `task|Task` 匹配器的 `PreToolUse` 会把规则集注入子智能体。级别切换（`/ponytail lite|full|ultra|off`）自动生效。

<a id="antigravity-cli"></a>
## Antigravity CLI

```bash
agy plugin install https://github.com/DietrichGebert/ponytail
```

安装六个技能，Antigravity 还会把 `/ponytail` 命令也转成技能，因此你可以[把它们当作斜杠命令调用](https://www.antigravity.google/docs/skills#slash-command-conversion)，例如 `/ponytail-review`。没有生命周期钩子，所以级别不会保留。若需要常驻规则集，请把 [`AGENTS.md`](AGENTS.md) 复制到你的项目中；Antigravity 会[把它作为工作区规则读取](https://www.antigravity.google/docs/rules)。安装已用 Antigravity CLI 1.3.3 验证。

<a id="hermes-agent"></a>
## Hermes Agent

```bash
hermes plugins install DietrichGebert/ponytail --enable
```

如果该命令以 `plugin.json declares an unsupported or missing Agent Plugins schema` 中断，那是 Hermes 的安装检查（修复待合入 [NousResearch/hermes-agent#125937](https://github.com/NousResearch/hermes-agent/pull/125937)）。在它合入之前，请手动克隆插件；Hermes 会照常从 `plugin.yaml` 加载它（已用 Hermes Agent v0.21.7 验证）：

```bash
git clone https://github.com/DietrichGebert/ponytail.git ~/.hermes/plugins/ponytail
hermes plugins enable ponytail
```

安装后重启 Hermes。该插件会在每次 LLM 调用前注入当前生效的 Ponytail 模式，把内置技能注册为 `ponytail:<skill>`，并添加 `/ponytail`、`/ponytail-review`、`/ponytail-audit`、`/ponytail-debt`、`/ponytail-gain` 和 `/ponytail-help`。在共享网关中，请用 Hermes 的斜杠命令访问控制把 `/ponytail` 限制给受信任的用户；运行时模式是进程内局部的。

<a id="codewhale"></a>
## CodeWhale

从项目根目录读取 `AGENTS.md`，无需任何配置。把 [`AGENTS.md`](AGENTS.md) 复制到你的项目中，或者从本仓库的检出目录运行 `codewhale`。就这样。

<a id="devin-cli"></a>
## Devin CLI

```bash
devin plugins install DietrichGebert/ponytail
```

把 ponytail 安装为 Devin 插件；技能以 `/ponytail:ponytail`、`/ponytail:ponytail-review` 等形式提供。

<a id="openclaw"></a>
## OpenClaw

```bash
clawhub install ponytail
```

从 ClawHub 把 ponytail 安装为 OpenClaw 技能；review、audit、debt、gain 和 help 技能也以同样方式安装（`clawhub install ponytail-review` 等）。OpenClaw 会在编码任务上应用它，同时也把它作为 `/ponytail` 命令暴露出来。没有 ClawHub 的话，请把 [`.openclaw/skills/ponytail`](.openclaw/skills/) 复制到 `~/.openclaw/skills/`。

<a id="grok-build"></a>
## Grok Build

```bash
grok plugin install DietrichGebert/ponytail --trust
```

启用插件（默认关闭）：`/plugins` → Plugins → 在 `ponytail` 上按空格，或在 `~/.grok/config.toml` 中：

```toml
[plugins]
enabled = ["ponytail"]
```

新开一个会话（或重新加载插件）。技能显示为 `/ponytail`、`/ponytail-review`、`/ponytail-audit`、`/ponytail-debt`、`/ponytail-gain`、`/ponytail-help`。用 `grok inspect` 验证。Grok 可以根据技能描述在编码任务中自动调用 ponytail；若需要显式激活，请使用 `/ponytail`（或 `/ponytail lite`、`/ponytail full`、`/ponytail ultra`）。不使用 Grok 的生命周期钩子，因为它们的 SessionStart 输出无法注入指令。

从检出目录使用时，即使不装插件，`AGENTS.md` 仍能以纯指令方式生效。

<a id="goose"></a>
## Goose

```bash
goose plugin install https://github.com/DietrichGebert/ponytail.git
```

这会把六个技能导入为 `ponytail:ponytail`、`ponytail:ponytail-review` 等。若需要常驻规则，请把 [`AGENTS.md`](AGENTS.md) 复制到 `~/.agents/AGENTS.md`（或复制到你的项目中；`~/.config/goose/.goosehints` 也可以）。Goose 没有生命周期钩子，所以级别不会保留。

<a id="cursor"></a>
## Cursor

```bash
git clone https://github.com/DietrichGebert/ponytail
node ponytail/scripts/cursor-hooks.js install
```

把两个原生钩子合并进 `~/.cursor/hooks.json`（加上 `--project` 则改为写入 `<project>/.cursor/hooks.json`），并保留你原本已有的钩子。这些条目会从该检出目录运行 `node`，所以请把它留在原处，或者在移动后重新运行安装。Cursor 会在保存时重新加载该文件；打开一个新聊天，你默认级别的规则集就会通过 `sessionStart` 到达。把 `/ponytail lite`、`/ponytail full`、`/ponytail ultra` 或 `/ponytail off` 作为普通消息发送，即可为本次对话的剩余部分切换级别；`/ponytail` 会报告当前级别。Cursor 的 `subagentStart` 无法注入上下文，所以子智能体在没有规则集的情况下运行，而云端智能体从不触发 `sessionStart`。常驻规则（`.cursor/rules/ponytail.mdc`）与钩子是互斥的替代方案：工作区中存在该规则时，钩子不注入任何内容，模式命令只返回一条提示，因此请删除该规则，让钩子来管理级别。约定、验证记录与限制见：[docs/cursor-hooks.md](docs/cursor-hooks.md)。卸载：`node ponytail/scripts/cursor-hooks.js uninstall`。

<a id="settings"></a>
## 设置

用 `PONYTAIL_DEFAULT_MODE` 环境变量（`lite`/`full`/`ultra`/`off`）为每个新会话设定级别，或在 `~/.config/ponytail/config.json` 中设置 `defaultMode` 字段（Windows 上为 `%APPDATA%\ponytail\config.json`）。默认是 `full`。

激活期间，规则集也会注入到通过 Agent 工具派生出的每个子智能体。若要把它限定到特定智能体类型（比如让只读的搜索智能体不注入），请把 `PONYTAIL_SUBAGENT_MATCHER` 环境变量设为一段正则，用于匹配子智能体的 `agent_type`。它不锚定且不区分大小写：`explore|general` 匹配其中任一，`^general$` 为精确匹配，而插件智能体类型形如 `plugin:name`。不设置表示注入到每个子智能体（这是默认行为）；正则无效，或平台不上报某个子智能体的类型时，也会回退为注入。

<a id="skills-cli"></a>
## Skills CLI

[skills CLI](https://skills.sh) 会把六个 ponytail 技能复制到许多智能体的技能文件夹中：

```bash
npx skills add DietrichGebert/ponytail
```

用 `--agent` 选择智能体（对 IBM Bob 使用 `--agent bob`），用 `--skill '*'` 不经询问直接取全部六个，加上 `--global` 则为你的用户安装而不是为项目安装。这只安装技能；若需要常驻规则集，还需加上 [`AGENTS.md`](AGENTS.md)，或使用上面任一插件。

<a id="other-agents-rules-file-only"></a>
## 其他智能体（仅规则文件）

Cursor（替代 [钩子安装](#cursor) 的纯规则方案）、Windsurf、Cline、GitHub Copilot Chat（VS Code、JetBrains 和 Visual Studio 的编辑器扩展，不是独立的 [Copilot CLI](#github-copilot-cli)）、Aider、Kiro、Zed、CodeWhale、Qoder：从本仓库复制对应的规则文件（[`.cursor/rules/`](.cursor/rules/)、[`.windsurf/rules/`](.windsurf/rules/)、[`.clinerules/`](.clinerules/)、[`.github/copilot-instructions.md`](.github/copilot-instructions.md)、[`AGENTS.md`](AGENTS.md)、[`.kiro/steering/`](.kiro/steering/)、[`.qoder/rules/`](.qoder/rules/)）。

Kiro：把 `.kiro/steering/ponytail.md` 复制到 `~/.kiro/steering/`（全局）或你项目中的 `.kiro/steering/`。

GitHub Copilot CLI 回退方案（纯指令模式）：它会读取项目中的 `AGENTS.md` 和 `.github/copilot-instructions.md`，或者把规则复制到 `~/.copilot/copilot-instructions.md`，以在每个项目中运行 ponytail。这种方式保留常驻指引，但不添加插件模式开关或钩子。

装有 Codex 扩展的 VS Code 会读取 `AGENTS.md`，本仓库已提供该文件，因此从仓库根目录即可使用，无需任何配置（`~/.codex/AGENTS.md` 可让 Codex 全局生效）。

JetBrains Junie 可以在 Settings → Tools → Junie → Project Settings → Guidelines Path 中指向 `AGENTS.md` 后读取它（目前还不是自动的）。本仓库提供 `AGENTS.md`；`.junie/guidelines.md` 是 Junie 的旧路径。

Amp（Sourcegraph）会从工作目录及其向上直到 `$HOME` 的各级父目录读取 `AGENTS.md`，本仓库已提供该文件，因此无需任何配置即可使用（`~/.config/amp/AGENTS.md` 可全局生效）。

Jules（Google）会从仓库根目录读取 `AGENTS.md`，本仓库已提供该文件，因此它无需任何配置就能加载规则集。

<a id="uninstall"></a>
## 卸载

| 宿主 | 命令 |
|------|---------|
| Claude Code | `/plugin remove ponytail` |
| Codex | `codex plugin remove ponytail` |
| Devin CLI | `devin plugins remove ponytail` |
| Grok Build | `grok plugin uninstall ponytail` |
| Pi agent | `pi uninstall ponytail` |
| Kimi Code | 在 Kimi Code 中执行 `/plugins`，然后移除 ponytail |
| Skills CLI | `npx skills remove ponytail ponytail-audit ponytail-debt ponytail-gain ponytail-help ponytail-review`（与安装时相同的 `--agent` / `--global` 标志） |
| Oh My Pi (omp) | `omp plugin uninstall ponytail@ponytail`，然后 `omp plugin marketplace remove ponytail` |
| OpenCode | `opencode plugin remove @dietrichgebert/ponytail` |
| Cursor hooks | `node scripts/cursor-hooks.js uninstall`（项目级安装请加上 `--project`）；只移除 ponytail 在 `hooks.json` 中的条目 |
| Cursor 规则 / Windsurf / Cline / Qoder / 等 | 删除复制过去的规则文件 |

这些命令只移除插件自身的文件。它们会留下少量 ponytail 写在插件文件夹之外的状态：模式标志（`~/.claude/.ponytail-active`，Cursor 上为 `~/.cursor/.ponytail-active`）、`~/.config/ponytail/config.json`、状态栏脚本副本（`~/.claude/ponytail-statusline.sh` 或 `.ps1`）、ponytail 在 `~/.cursor/hooks.json` 中的条目，以及（如果你接受了安装提示）`~/.claude/settings.json` 中的一个 `statusLine` 条目。在它们被移除之前，状态栏徽标会一直显示上次的模式。运行 `node scripts/uninstall.js` 也能清理这些内容。**请在上面宿主移除命令之前运行它**：该脚本本身就是插件文件，所以先移除插件会把它删掉（或者从本仓库的另一份克隆中运行它）。只有当 `statusLine` 条目指向 ponytail 自己的脚本时，它才会移除该条目，因此你自己设置的状态栏不会被改动。
