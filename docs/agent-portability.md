<a id="agent-portability"></a>
# 智能体可移植性

Ponytail 是一套可移植于多种智能体的技能分发。`skills/` 中的技能承载核心行为；各宿主专属文件是适配器，让这些行为在特定智能体中易于加载。

<a id="supported-adapters"></a>
## 支持的适配器

| 宿主 | 文件 | 说明 |
|------|-------|-------|
| Claude Code | `.claude-plugin/plugin.json`, `commands/`, `hooks/claude-codex-hooks.json`, `hooks/` | 完整插件安装，支持会话激活、模式跟踪、命令与状态栏。 |
| Codex | `.codex-plugin/plugin.json`, `hooks/claude-codex-hooks.json`, `hooks/`, `skills/` | 插件安装，提供相同的技能，外加用于激活与模式跟踪的生命周期钩子。 |
| Devin CLI | `.devin-plugin/plugin.json`, `skills/` | `devin plugins install DietrichGebert/ponytail` 会把 ponytail 安装为 Devin 插件；技能以 `/ponytail:ponytail`、`/ponytail:ponytail-review` 等形式提供。 |
| CodeBuddy | `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `hooks/claude-codex-hooks.json`, `hooks/`, `skills/` | 当不存在 `.codebuddy-plugin/` 时，CodeBuddy Code 会读取 Claude 格式的清单，并展开钩子命令中的 `${CLAUDE_PLUGIN_ROOT}`，因此 `/plugin marketplace add DietrichGebert/ponytail` 加 `/plugin install ponytail@ponytail` 可原样安装 Claude 插件。钩子通过 `CODEBUDDY_PLUGIN_ROOT` 识别它，把模式标志保存在 `$CODEBUDDY_CONFIG_DIR` 或 `~/.codebuddy`，并以 `hookSpecificOutput` JSON 应答。不注入子智能体：CodeBuddy 会丢弃 `SubagentStart` 钩子的输出。已在 CodeBuddy CLI 2.161.2 上验证。 |
| Grok Build | 根目录的 `plugin.json`, `.grok-plugin/marketplace.json`, `skills/`, `commands/` | 先执行 `grok plugin install DietrichGebert/ponytail --trust`，再启用。Grok 可以从其编码任务技能描述中自动调用 ponytail；`/ponytail` 则让激活变得显式。未使用 Grok 生命周期钩子，因为被动钩子的输出无法注入指令。 |
| Goose | `plugin.json`, `skills/`, `AGENTS.md` | `goose plugin install https://github.com/DietrichGebert/ponytail.git` 会把仓库克隆到 `~/.agents/plugins/ponytail/`，并以 `ponytail:<skill>` 的形式导入六个技能。常驻规则来自 `AGENTS.md`：goose 会从项目（git 根目录到工作目录）以及 `~/.agents/AGENTS.md` 读取它，另外还读取 `~/.config/goose/` 下的 `.goosehints`。没有生命周期钩子，因此没有持久的 `/ponytail` 级别。已在 Goose 1.53.0 上验证。 |
| Muse Code (Meta) | `AGENTS.md`, `skills/` | 工作区被信任后，Muse 会读取项目中的 `AGENTS.md`（或 `CLAUDE.md`），并对每个项目读取 `~/.config/muse/AGENTS.md`。技能：把 `skills/` 下的文件夹复制到 `~/.agents/skills/`，或按技能执行 `muse skills install ./skills/<name> --scope user`。属于指令层，没有 `/ponytail` 级别或钩子。已在 Muse Code 1.4.2 上验证。 |
| OpenCode | `.opencode/plugins/ponytail.mjs`, `.opencode/command/`, `hooks/`, `skills/` | 服务端插件在每一轮通过 `experimental.chat.system.transform` 注入规则集，并持久化 `/ponytail` 开关；复用共享的指令构建器。使用 `opencode plugin add @dietrichgebert/ponytail` 全局安装（`plugins` 条目由 OpenCode 自行写入），也可通过 `opencode.json` 中的 `plugins` 数组按项目安装。 |
| Kilo Code | `.opencode/plugins/ponytail.mjs`（npm）, `AGENTS.md` | Kilo 构建在 OpenCode 之上，原样运行 ponytail 的 OpenCode 插件：把 `{ "plugin": ["@dietrichgebert/ponytail"] }` 加到 `kilo.jsonc`（项目）或 `~/.config/kilo/kilo.jsonc`（全局）。这会在每一轮注入规则集，保留 `/ponytail` 级别切换，并注册 `/ponytail-review` 及其他命令。没有插件时，Kilo 仍会从项目根目录或 `~/.config/kilo/AGENTS.md` 加载 `AGENTS.md`（指令层）。已在 Kilo CLI 7.8.3 上验证，该版本与 VS Code 扩展共用核心。 |
| pi | `pi-extension/`, `skills/`, `hooks/` | 包扩展：通过共享的指令构建器在每一轮注入规则集，并注册 `/ponytail` 命令。 |
| Oh My Pi (omp) | `.claude-plugin/marketplace.json`, `pi-extension/`, `skills/` | 通过市场安装，原样运行 pi 扩展（omp 读取 `package.json` 中的 `pi` 键）。已在 omp 18.6.1 上验证：规则集每轮到达，技能也会被列出。 |
| Kimi Code | `.kimi-plugin/plugin.json`, `AGENTS.md`, `skills/` | 原生 Kimi 插件：`systemPromptPath` 在每一轮把 `AGENTS.md` 放入系统提示，六个技能同时充当斜杠命令。没有钩子。已在 Kimi Code 2.1.1 上通过 ACP 验证：规则集位于系统提示中，`/ponytail-review staged` 会带着目标激活该技能。 |
| Hermes Agent | `plugin.yaml`, `__init__.py`, `skills/` | 原生 Hermes 插件：通过 `pre_llm_call` 注入当前模式，把网关的 `/ponytail-*` 技能命令改写为智能体提示，注册 `/ponytail` 模式切换，并把内置技能以 `ponytail:<skill>` 的形式暴露。 |
| OpenClaw | `.openclaw/skills/`, `skills/` | `clawhub install ponytail` 从 ClawHub 安装该技能，其余五个也以同样方式安装。`.openclaw/skills/` 由 `node scripts/build-openclaw-skills.js` 从 `skills/` 生成。 |
| Gemini CLI | `gemini-extension.json`, `AGENTS.md`, `commands/`, `skills/` | 扩展清单把 `contextFileName` 指向 `AGENTS.md` 以提供常驻规则，并复用现有的 `commands/*.toml` 与 `skills/`，Gemini CLI 会自动发现它们。Claude/Codex 的钩子映射没有放在 Gemini 自动发现的 `hooks/hooks.json` 路径上。 |
| Qwen Code | `gemini-extension.json`, `AGENTS.md`, `commands/`, `skills/` | `qwen extensions install DietrichGebert/ponytail:ponytail` 通过 Qwen 对 Gemini CLI 的兼容层安装：`AGENTS.md` 成为常驻上下文，六个 `/ponytail` 命令被迁移，六个技能被注册。未使用 Claude/Codex 的生命周期钩子，因此级别不会持久化。已在 Qwen Code 0.24.7 与 ponytail 4.11.0 上验证（需要 4.11.0 或更高版本，见 #1021）。 |
| Cursor | `hooks/cursor-hooks.json`, `scripts/cursor-hooks.js`, `hooks/`, `.cursor/rules/ponytail.mdc` | 原生钩子：`node scripts/cursor-hooks.js install` 会把 `sessionStart`（通过 `additional_context` 提供默认级别规则集）与 `beforeSubmitPrompt`（`/ponytail` 级别跟踪，通过 `additional_context` 提供新级别规则集）合并进 `~/.cursor/hooks.json`，加 `--project` 则合并进 `.cursor/hooks.json`，同时保留无关的钩子。不注入子智能体（Cursor 的 `subagentStart` 只接受 `permission`/`user_message`），云智能体中也没有 `sessionStart`。`.cursor/rules/ponytail.mdc` 仍是仅指令的替代方案；当该规则位于工作区时，钩子只注入一条提示。契约与验证记录：[cursor-hooks.md](cursor-hooks.md)。 |
| Windsurf | `.windsurf/rules/ponytail.md` | 项目规则。 |
| Cline（扩展与 CLI） | `.clinerules/ponytail.md`, `skills/`, `AGENTS.md` | 把 `.clinerules/ponytail.md` 复制到项目的 `.clinerules/`，或复制到 `~/.cline/rules/`（或 `~/Documents/Cline/Rules/`）以对每个项目生效；Cline 也会从项目根目录读取 `AGENTS.md`。`cline skill add DietrichGebert/ponytail` 会把六个技能安装到 `.agents/skills/`。属于指令层，没有 `/ponytail` 级别或钩子。规则与技能已在 Cline CLI 3.0.68 上验证。 |
| GitHub Copilot | `.github/copilot-instructions.md` | 仓库指令文件。 |
| GitHub Copilot CLI | `.github/plugin/`, `AGENTS.md`, `.github/copilot-instructions.md`, `~/.copilot/copilot-instructions.md` | 支持插件（`copilot plugin marketplace add DietrichGebert/ponytail` 加 `copilot plugin install ponytail@ponytail`）。仍保留回退的指令模式：按项目来自 `AGENTS.md` 或 `.github/copilot-instructions.md`，或全局来自 `~/.copilot/copilot-instructions.md`（指令层，没有 `/ponytail` 级别或钩子）。 |
| Antigravity (IDE) | `AGENTS.md` | 把仓库根目录的 `AGENTS.md` 作为常驻规则读取（类似 `.cursorrules`/`CLAUDE.md`）；`.agents/rules/` 也可用于工作区规则。指令层。 |
| Antigravity CLI | `plugin.json`, `skills/`, `commands/`, `AGENTS.md` | `agy plugin install https://github.com/DietrichGebert/ponytail` 会安装六个技能，并把六个 `commands/` 也转换为技能，以斜杠命令调用。没有生命周期钩子，因此没有持久的 `/ponytail` 级别。项目中的 `AGENTS.md` 提供常驻规则集。安装已在 Antigravity CLI 1.3.3 上验证。 |
| CodeWhale | `AGENTS.md` | 把仓库根目录的 `AGENTS.md` 作为项目指令读取；也读取 `CLAUDE.md` 与 `.claude/instructions.md` 作为回退。指令层。 |
| VS Code + Codex 扩展 | `AGENTS.md` | Codex 扩展读取 `AGENTS.md`（仓库根目录，或全局的 `~/.codex/AGENTS.md`）。指令层；上文的完整 Codex 插件行会额外提供 `/ponytail` 级别与钩子。 |
| JetBrains Junie | `AGENTS.md` | 在 Settings → Tools → Junie → Project Settings → Guidelines Path 中指向该文件后，Junie 才会读取 `AGENTS.md`（目前尚不自动）；本仓库自带 `AGENTS.md`，`.junie/guidelines.md` 是 Junie 的旧路径。指令层。 |
| Amp (Sourcegraph) | `AGENTS.md` | Amp 会从工作目录及其上级目录直到 `$HOME` 读取 `AGENTS.md`（外加 `~/.config/amp/AGENTS.md` 之类的全局配置）；回退到 `AGENT.md`/`CLAUDE.md`。指令层。 |
| Factory Droid | `AGENTS.md`, `skills/` | Droid 会从工作目录向上直到 git 根目录读取 `AGENTS.md`（也包括其中的 `.factory/` 与 `.agents/`），并从 `~/.factory/AGENTS.md` 全局读取。它从 `.factory/skills/` 或 `~/.factory/skills/` 加载 `SKILL.md` 技能，因此请把 `skills/` 下的文件夹复制到那里，以供评审、审计及其他技能使用。指令层，没有 `/ponytail` 级别或钩子。 |
| Command Code | `skills/`, `AGENTS.md` | `cmd skills add https://github.com/DietrichGebert/ponytail` 会把六个技能安装到 `.commandcode/skills/`（加 `--global` 则安装到 `~/.commandcode/skills/`）；`.agents/skills/` 也会被自动发现。每次会话都会把 `AGENTS.md` 作为项目记忆读取。指令层，没有 `/ponytail` 级别或钩子。 |
| Freebuff CLI | `AGENTS.md`, `skills/` | Freebuff 会把项目根目录的 `AGENTS.md`（若没有则为 `CLAUDE.md`）作为项目指令放入每次会话，并全局读取 `~/.agents.md`。它从项目中的 `.agents/skills/` 或 `.claude/skills/`，以及全局的 `~/.agents/skills/` 或 `~/.claude/skills/` 加载 `SKILL.md` 技能，因此请把 `skills/` 下的文件夹复制到那里，以供评审、审计及其他技能使用。指令层，没有 `/ponytail` 级别或钩子。 |
| DeepSeek Harness (dsh) | `AGENTS.md`, `skills/` | DSH 会把 `AGENTS.md`（或 `CLAUDE.md`）从项目根目录向下直到工作目录，再加上每个项目的 `~/.dsh/AGENTS.md`（`$DSH_HOME`），加载到每次会话的第一个请求中。它从 `~/.agents/skills/` 加载 `SKILL.md` 技能，因此请把 `skills/` 下的文件夹复制到那里，以供评审、审计及其他技能使用。指令层，没有 `/ponytail` 级别或钩子。已在 dsh 0.2.0-rc.2 上验证。 |
| Jules (Google) | `AGENTS.md` | Jules 会自动从仓库根目录读取 `AGENTS.md`。指令层。 |
| Kiro | `.kiro/steering/ponytail.md` | 引导规则；可全局复制，也可复制到项目中。 |
| Qoder | `.qoder/rules/ponytail.md`, `.qoder-plugin/plugin.json`, `hooks/qoder-hooks.json`, `skills/`, `AGENTS.md` | Qoder 会自动把 `AGENTS.md` 作为常驻上下文加载；`.qoder/rules/ponytail.md` 提供按项目的规则；插件清单指向 `skills/` 以提供六个 ponytail 技能（通过 Skill 系统以 `/ponytail`、`/ponytail-review` 等调用）。完整插件层：`hooks/qoder-hooks.json` 模板注册 `UserPromptSubmit`（模式激活加规则集注入）与带 `task|Task` 匹配器的 `PreToolUse`（子智能体注入）。指令层则可通过 `AGENTS.md` 在仓库根目录零配置使用。 |
| Zed | `AGENTS.md` | 自动把工作区根目录的 `AGENTS.md` 作为 Agent Panel 的默认规则文件之一引入。指令层。 |
| 通用智能体 | `AGENTS.md` 或 `skills/*/SKILL.md` | 复制精简的规则文件，或直接加载技能文件。 |

<a id="adapter-rule"></a>
## 适配器规则

保持适配器精简。当宿主支持技能或钩子时，让它指向现有的 `skills/` 与 `hooks/` 文件。当宿主只支持项目指令时，让其复制出的规则文本与 `AGENTS.md` 保持一致。

<a id="portable-behavior"></a>
## 可移植行为

- `skills/ponytail/SKILL.md`：惰性资深开发者模式
- `skills/ponytail-review/SKILL.md`：对 diff 做质量评审
- `skills/ponytail-audit/SKILL.md`：对整个仓库做质量审计
- `skills/ponytail-debt/SKILL.md`：把 `shortcut:` 注释收集进受跟踪的账本
- `skills/ponytail-gain/SKILL.md`：来自基准测试的实测影响记分板
- `skills/ponytail-help/SKILL.md`：快速参考
- `AGENTS.md`：为不支持技能的智能体提供的精简常驻指令集
