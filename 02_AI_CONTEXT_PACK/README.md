# AI Context Pack

## Pack Identity

- Upstream: https://github.com/Pimzino/spec-workflow-mcp
- Pack type: Spec Workflow MCP Pack
- Doramagic canonical: https://doramagic.ai/projects/spec-workflow-mcp/
- Relationship: independent pack; not affiliated or endorsed unless explicitly stated.

## Operating Rules

- Evidence first.
- No official endorsement claim.
- Run evals before claiming success.
- Use pitfall and risk files for recovery.

## Host Files

- `../AGENTS.md`
- `../CLAUDE.md`

## Doramagic Source Extract

# @pimzino/spec-workflow-mcp - Doramagic AI Context Pack

> 定位：安装前体验与判断资产。它帮助宿主 AI 有一个好的开始，但不代表已经安装、执行或验证目标项目。

## 充分原则

- **充分原则，不是压缩原则**：AI Context Pack 应该充分到让宿主 AI 在开工前理解项目价值、能力边界、使用入口、风险和证据来源；它可以分层组织，但不以最短摘要为目标。
- **压缩策略**：只压缩噪声和重复内容，不压缩会影响判断和开工质量的上下文。

## 给宿主 AI 的使用方式

你正在读取 Doramagic 为 @pimzino/spec-workflow-mcp 编译的 AI Context Pack。请把它当作开工前上下文：帮助用户理解适合谁、能做什么、如何开始、哪些必须安装后验证、风险在哪里。不要声称你已经安装、运行或执行了目标项目。

## Claim 消费规则

- **事实来源**：Repo Evidence + Claim/Evidence Graph；Human Wiki 只提供显著性、术语和叙事结构。
- **事实最低状态**：`supported`
- `supported`：可以作为项目事实使用，但回答中必须引用 claim_id 和证据路径。
- `weak`：只能作为低置信度线索，必须要求用户继续核实。
- `inferred`：只能用于风险提示或待确认问题，不能包装成项目事实。
- `unverified`：不得作为事实使用，应明确说证据不足。
- `contradicted`：必须展示冲突来源，不得替用户强行选择一个版本。

## 它最适合谁

- **正在使用 Claude/Codex/Cursor/Gemini 等宿主 AI 的开发者**：README 或插件配置提到多个宿主 AI。 证据：`README.md` Claim：`clm_0003` supported 0.86

## 它能做什么

- **多宿主安装与分发**（需要安装后验证）：项目包含插件或 marketplace 配置，说明它面向一个或多个 AI 宿主的安装和分发。 证据：`.claude-plugin/with-dashboard/plugin.json`, `.claude-plugin/marketplace.json`, `.claude-plugin/plugin.json` Claim：`clm_0001` supported 0.86
- **命令行启动或安装流程**（需要安装后验证）：项目文档中存在可执行命令，真实使用需要在本地或宿主环境中运行这些命令。 证据：`README.md` Claim：`clm_0002` supported 0.86

## 怎么开始

- `npx -y @pimzino/spec-workflow-mcp@latest --dashboard` 证据：`README.md` Claim：`clm_0004` supported 0.86
- `claude mcp add spec-workflow npx @pimzino/spec-workflow-mcp@latest -- /path/to/your/project` 证据：`README.md` Claim：`clm_0005` supported 0.86
- `claude mcp add spec-workflow cmd.exe /c "npx @pimzino/spec-workflow-mcp@latest /path/to/your/project"` 证据：`README.md` Claim：`clm_0006` supported 0.86

## 继续前判断卡

- **当前建议**：先做角色匹配试用
- **为什么**：这个项目更像角色库，核心风险是选错角色或把角色文案当执行能力；先用 Prompt Preview 试角色匹配，再决定是否沙盒导入。

### 30 秒判断

- **现在怎么做**：先做角色匹配试用
- **最小安全下一步**：先用 Prompt Preview 试角色匹配；满意后再隔离导入
- **先别相信**：角色质量和任务匹配不能直接相信。
- **继续会触碰**：角色选择偏差、命令执行、宿主 AI 配置

### 现在可以相信

- **适合人群线索：正在使用 Claude/Codex/Cursor/Gemini 等宿主 AI 的开发者**（supported）：有 supported claim 或项目证据支撑，但仍不等于真实安装效果。 证据：`README.md` Claim：`clm_0003` supported 0.86
- **能力存在：多宿主安装与分发**（supported）：可以相信项目包含这类能力线索；是否适合你的具体任务仍要试用或安装后验证。 证据：`.claude-plugin/with-dashboard/plugin.json`, `.claude-plugin/marketplace.json`, `.claude-plugin/plugin.json` Claim：`clm_0001` supported 0.86
- **能力存在：命令行启动或安装流程**（supported）：可以相信项目包含这类能力线索；是否适合你的具体任务仍要试用或安装后验证。 证据：`README.md` Claim：`clm_0002` supported 0.86
- **存在 Quick Start / 安装命令线索**（supported）：可以相信项目文档出现过启动或安装入口；不要因此直接在主力环境运行。 证据：`README.md` Claim：`clm_0004` supported 0.86

### 现在还不能相信

- **角色质量和任务匹配不能直接相信。**（unverified）：角色库证明有很多角色，不证明每个角色都适合你的具体任务，也不证明角色能产生高质量结果。
- **不能把角色文案当成真实执行能力。**（unverified）：安装前只能判断角色描述和任务画像是否匹配，不能证明它能在宿主 AI 里完成任务。
- **真实输出质量不能在安装前相信。**（unverified）：Prompt Preview 只能展示引导方式，不能证明真实项目中的结果质量。
- **宿主 AI 版本兼容性不能在安装前相信。**（unverified）：Claude、Cursor、Codex、Gemini 等宿主加载规则和版本差异必须在真实环境验证。
- **不会污染现有宿主 AI 行为，不能直接相信。**（inferred）：Skill、plugin、AGENTS/CLAUDE/GEMINI 指令可能改变宿主 AI 的默认行为。 证据：`.claude-plugin/marketplace.json`, `.claude-plugin/plugin.json`, `.claude-plugin/with-dashboard/plugin.json`
- **可安全回滚不能默认相信。**（unverified）：除非项目明确提供卸载和恢复说明，否则必须先在隔离环境验证。
- **真实安装后是否与用户当前宿主 AI 版本兼容？**（unverified）：兼容性只能通过实际宿主环境验证。 证据：`.claude-plugin/with-dashboard/plugin.json`, `.claude-plugin/marketplace.json`, `.claude-plugin/plugin.json`
- **项目输出质量是否满足用户具体任务？**（unverified）：安装前预览只能展示流程和边界，不能替代真实评测。

### 继续会触碰什么

- **角色选择偏差**：用户对任务应该由哪个专家角色处理的判断。 原因：选错角色会让 AI 从错误专业视角回答，浪费时间或误导决策。
- **命令执行**：包管理器、网络下载、本地插件目录、项目配置或用户主目录。 原因：运行第一条命令就可能产生环境改动；必须先判断是否值得跑。 证据：`README.md`
- **宿主 AI 配置**：Claude/Codex/Cursor/Gemini/OpenCode 等宿主的 plugin、Skill 或规则加载配置。 原因：宿主配置会改变 AI 后续工作方式，可能和用户已有规则冲突。 证据：`.claude-plugin/marketplace.json`, `.claude-plugin/plugin.json`, `.claude-plugin/with-dashboard/plugin.json`
- **本地环境或项目文件**：安装结果、插件缓存、项目配置或本地依赖目录。 原因：安装前无法证明写入范围和回滚方式，需要隔离验证。 证据：`.claude-plugin/marketplace.json`, `.claude-plugin/plugin.json`, `.claude-plugin/with-dashboard/plugin.json`, `README.md`
- **宿主 AI 上下文**：AI Context Pack、Prompt Preview、Skill 路由、风险规则和项目事实。 原因：导入上下文会影响宿主 AI 后续判断，必须避免把未验证项包装成事实。

### 最小安全下一步

- **先跑 Prompt Preview**：先用交互式试用验证任务画像和角色匹配，不要先导入整套角色库。（适用：任何项目都适用，尤其是输出质量未知时。）
- **只在隔离目录或测试账号试装**：避免安装命令污染主力宿主 AI、真实项目或用户主目录。（适用：存在命令执行、插件配置或本地写入线索时。）
- **先备份宿主 AI 配置**：Skill、plugin、规则文件可能改变 Claude/Cursor/Codex 的默认行为。（适用：存在插件 manifest、Skill 或宿主规则入口时。）
- **安装后只验证一个最小任务**：先验证加载、兼容、输出质量和回滚，再决定是否深用。（适用：准备从试用进入真实工作流时。）

### 退出方式

- **保留安装前状态**：记录原始宿主配置和项目状态，后续才能判断是否可恢复。
- **准备移除宿主 plugin / Skill / 规则入口**：如果试装后行为异常，可以把宿主 AI 恢复到试装前状态。
- **保留原始角色选择记录**：如果输出偏题，可以回到任务画像阶段重新选择角色，而不是继续沿着错误角色推进。
- **记录安装命令和写入路径**：没有明确卸载说明时，至少要知道哪些目录或配置需要手动清理。
- **如果没有回滚路径，不进入主力环境**：不可回滚是继续前阻断项，不应靠信任或运气继续。

## 哪些只能预览

- 解释项目适合谁和能做什么
- 基于项目文档演示典型对话流程
- 帮助用户判断是否值得安装或继续研究

## 哪些必须安装后验证

- 真实安装 Skill、插件或 CLI
- 执行脚本、修改本地文件或访问外部服务
- 验证真实输出质量、性能和兼容性

## 边界与风险判断卡

- **把安装前预览误认为真实运行**：用户可能高估项目已经完成的配置、权限和兼容性验证。 处理方式：明确区分 prompt_preview_can_do 与 runtime_required。 Claim：`clm_0007` inferred 0.45
- **宿主 AI 插件或 Skill 规则冲突**：新规则可能改变用户现有宿主 AI 的工作方式。 处理方式：安装前先检查插件 manifest 和 Skill 文件，必要时隔离测试。 证据：`.claude-plugin/with-dashboard/plugin.json`, `.claude-plugin/marketplace.json`, `.claude-plugin/plugin.json` Claim：`clm_0008` supported 0.86
- **命令执行会修改本地环境**：安装命令可能写入用户主目录、宿主插件目录或项目配置。 处理方式：先在隔离环境或测试账号中运行。 证据：`README.md` Claim：`clm_0009` supported 0.86
- **待确认**：真实安装后是否与用户当前宿主 AI 版本兼容？。原因：兼容性只能通过实际宿主环境验证。
- **待确认**：项目输出质量是否满足用户具体任务？。原因：安装前预览只能展示流程和边界，不能替代真实评测。
- **待确认**：安装命令是否需要网络、权限或全局写入？。原因：这影响企业环境和个人环境的安装风险。

## 开工前工作上下文

### 加载顺序

- 先读取 how_to_use.host_ai_instruction，建立安装前判断资产的边界。
- 读取 claim_graph_summary，确认事实来自 Claim/Evidence Graph，而不是 Human Wiki 叙事。
- 再读取 intended_users、capabilities 和 quick_start_candidates，判断用户是否匹配。
- 需要执行具体任务时，优先查 role_skill_index，再查 evidence_index。
- 遇到真实安装、文件修改、网络访问、性能或兼容性问题时，转入 risk_card 和 boundaries.runtime_required。

### 任务路由

- **多宿主安装与分发**：先说明这是安装后验证能力，再给出安装前检查清单。 边界：必须真实安装或运行后验证。 证据：`.claude-plugin/with-dashboard/plugin.json`, `.claude-plugin/marketplace.json`, `.claude-plugin/plugin.json` Claim：`clm_0001` supported 0.86
- **命令行启动或安装流程**：先说明这是安装后验证能力，再给出安装前检查清单。 边界：必须真实安装或运行后验证。 证据：`README.md` Claim：`clm_0002` supported 0.86

### 上下文规模

- 文件总数：381
- 重要文件覆盖：40/381
- 证据索引条目：80
- 角色 / Skill 条目：73

### 证据不足时的处理

- **missing_evidence**：说明证据不足，要求用户提供目标文件、README 段落或安装后验证记录；不要补全事实。
- **out_of_scope_request**：说明该任务超出当前 AI Context Pack 证据范围，并建议用户先查看 Human Manual 或真实安装后验证。
- **runtime_request**：给出安装前检查清单和命令来源，但不要替用户执行命令或声称已执行。
- **source_conflict**：同时展示冲突来源，标记为待核实，不要强行选择一个版本。

## Prompt Recipes

### 适配判断

- 目标：判断这个项目是否适合用户当前任务。
- 预期输出：适配结论、关键理由、证据引用、安装前可预览内容、必须安装后验证内容、下一步建议。

```text
请基于 @pimzino/spec-workflow-mcp 的 AI Context Pack，先问我 3 个必要问题，然后判断它是否适合我的任务。回答必须包含：适合谁、能做什么、不能做什么、是否值得安装、证据来自哪里。所有项目事实必须引用 evidence_refs、source_paths 或 claim_id。
```

### 安装前体验

- 目标：让用户在安装前感受核心工作流，同时避免把预览包装成真实能力或营销承诺。
- 预期输出：一段带边界标签的体验剧本、安装后验证清单和谨慎建议；不含真实运行承诺或强营销表述。

```text
请把 @pimzino/spec-workflow-mcp 当作安装前体验资产，而不是已安装工具或真实运行环境。

请严格输出四段：
1. 先问我 3 个必要问题。
2. 给出一段“体验剧本”：用 [安装前可预览]、[必须安装后验证]、[证据不足] 三种标签展示它可能如何引导工作流。
3. 给出安装后验证清单：列出哪些能力只有真实安装、真实宿主加载、真实项目运行后才能确认。
4. 给出谨慎建议：只能说“值得继续研究/试装”“先补充信息后再判断”或“不建议继续”，不得替项目背书。

硬性边界：
- 不要声称已经安装、运行、执行测试、修改文件或产生真实结果。
- 不要写“自动适配”“确保通过”“完美适配”“强烈建议安装”等承诺性表达。
- 如果描述安装后的工作方式，必须使用“如果安装成功且宿主正确加载 Skill，它可能会……”这种条件句。
- 体验剧本只能写成“示例台词/假设流程”：使用“可能会询问/可能会建议/可能会展示”，不要写“已写入、已生成、已通过、正在运行、正在生成”。
- Prompt Preview 不负责给安装命令；如用户准备试装，只能提示先阅读 Quick Start 和 Risk Card，并在隔离环境验证。
- 所有项目事实必须来自 supported claim、evidence_refs 或 source_paths；inferred/unverified 只能作风险或待确认项。

```

### 角色 / Skill 选择

- 目标：从项目里的角色或 Skill 中挑选最匹配的资产。
- 预期输出：候选角色或 Skill 列表，每项包含适用场景、证据路径、风险边界和是否需要安装后验证。

```text
请读取 role_skill_index，根据我的目标任务推荐 3-5 个最相关的角色或 Skill。每个推荐都要说明适用场景、可能输出、风险边界和 evidence_refs。
```

### 风险预检

- 目标：安装或引入前识别环境、权限、规则冲突和质量风险。
- 预期输出：环境、权限、依赖、许可、宿主冲突、质量风险和未知项的检查清单。

```text
请基于 risk_card、boundaries 和 quick_start_candidates，给我一份安装前风险预检清单。不要替我执行命令，只说明我应该检查什么、为什么检查、失败会有什么影响。
```

### 宿主 AI 开工指令

- 目标：把项目上下文转成一次对话开始前的宿主 AI 指令。
- 预期输出：一段边界明确、证据引用明确、适合复制给宿主 AI 的开工前指令。

```text
请基于 @pimzino/spec-workflow-mcp 的 AI Context Pack，生成一段我可以粘贴给宿主 AI 的开工前指令。这段指令必须遵守 not_runtime=true，不能声称项目已经安装、运行或产生真实结果。
```


## 角色 / Skill 索引

- 共索引 73 个角色 / Skill / 项目文档条目。

- **Technical Documentation**（project_doc）：Quick Reference : Jump to what you need most → Tools API api-reference.md Architecture architecture.md Developer Guide developer-guide.md Troubleshooting troubleshooting.md 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/technical-documentation/README.md`
- **Contributing Guidelines**（project_doc）：Welcome! This guide will help you contribute effectively to the Spec Workflow MCP project. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/technical-documentation/contributing.md`
- **Spec Workflow MCP**（project_doc）：! npm version https://img.shields.io/npm/v/@pimzino/spec-workflow-mcp https://www.npmjs.com/package/@pimzino/spec-workflow-mcp ! VSCode Extension https://vsmarketplacebadges.dev/version-short/Pimzino.spec-workflow-mcp.svg https://marketplace.visualstudio.com/items?itemName=Pimzino.spec-workflow-mcp 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`README.md`
- **Spec-Workflow MCP Docker Setup**（project_doc）：This directory contains Docker configuration files to run the Spec-Workflow MCP dashboard in a containerized environment. This setup provides isolation and easy deployment for the dashboard service. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`containers/README.md`
- **Spec Workflow MCP Extension**（project_doc）：A VSCode extension that provides an integrated dashboard for managing Spec-Workflow MCP projects directly in your workspace. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`vscode-extension/README.md`
- **دليل التكوين**（project_doc）：يغطي هذا الدليل جميع خيارات التكوين لـ Spec Workflow MCP. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/CONFIGURATION.ar.md`
- **Konfigurationsanleitung**（project_doc）：Diese Anleitung deckt alle Konfigurationsoptionen für Spec Workflow MCP ab. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/CONFIGURATION.de.md`
- **Guía de Configuración**（project_doc）：Esta guía cubre todas las opciones de configuración para Spec Workflow MCP. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/CONFIGURATION.es.md`
- **Guide de configuration**（project_doc）：Ce guide couvre toutes les options de configuration pour Spec Workflow MCP. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/CONFIGURATION.fr.md`
- **Guida alla Configurazione**（project_doc）：Questa guida copre tutte le opzioni di configurazione per Spec Workflow MCP. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/CONFIGURATION.it.md`
- **設定ガイド**（project_doc）：このガイドは、Spec Workflow MCPのすべての設定オプションをカバーしています。 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/CONFIGURATION.ja.md`
- **구성 가이드**（project_doc）：이 가이드는 Spec Workflow MCP의 모든 구성 옵션을 다룹니다. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/CONFIGURATION.ko.md`
- **Configuration Guide**（project_doc）：This guide covers all configuration options for Spec Workflow MCP. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/CONFIGURATION.md`
- **Guia de Configuração**（project_doc）：Este guia cobre todas as opções de configuração para Spec Workflow MCP. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/CONFIGURATION.pt.md`
- **Руководство по конфигурации**（project_doc）：Это руководство охватывает все параметры конфигурации для Spec Workflow MCP. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/CONFIGURATION.ru.md`
- **配置指南**（project_doc）：选项 描述 示例 -------- ------------- --------- --help 显示详细使用信息 npx -y @pimzino/spec-workflow-mcp@latest --help --dashboard 运行纯仪表板模式（默认端口：5000） npx -y @pimzino/spec-workflow-mcp@latest --dashboard --port 指定自定义仪表板端口（1024-65535） npx -y @pimzino/spec-workflow-mcp@latest --dashboard --port 8080 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/CONFIGURATION.zh.md`
- **دليل التطوير**（project_doc）：يغطي هذا الدليل إعداد بيئة التطوير، وبناء المشروع، والمساهمة في الكود، وفهم هندسة Spec Workflow MCP. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/DEVELOPMENT.ar.md`
- **Entwicklungsanleitung**（project_doc）：Diese Anleitung behandelt die Einrichtung einer Entwicklungsumgebung, das Erstellen des Projekts, das Beisteuern von Code und das Verständnis der Architektur von Spec Workflow MCP. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/DEVELOPMENT.de.md`
- **Guía de Desarrollo**（project_doc）：Esta guía cubre la configuración de un entorno de desarrollo, construcción del proyecto, contribución de código y comprensión de la arquitectura de Spec Workflow MCP. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/DEVELOPMENT.es.md`
- **Guide de développement**（project_doc）：Ce guide couvre la configuration d'un environnement de développement, la compilation du projet, la contribution de code et la compréhension de l'architecture de Spec Workflow MCP. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/DEVELOPMENT.fr.md`
- **Guida allo Sviluppo**（project_doc）：Questa guida copre la configurazione di un ambiente di sviluppo, la compilazione del progetto, il contributo al codice e la comprensione dell'architettura di Spec Workflow MCP. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/DEVELOPMENT.it.md`
- **開発ガイド**（project_doc）：このガイドでは、開発環境のセットアップ、プロジェクトのビルド、コードへの貢献、およびSpec Workflow MCPのアーキテクチャの理解について説明します。 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/DEVELOPMENT.ja.md`
- **개발 가이드**（project_doc）：이 가이드는 개발 환경 설정, 프로젝트 빌드, 코드 기여 및 Spec Workflow MCP의 아키텍처 이해를 다룹니다. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/DEVELOPMENT.ko.md`
- **Development Guide**（project_doc）：This guide covers setting up a development environment, building the project, contributing code, and understanding the architecture of Spec Workflow MCP. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/DEVELOPMENT.md`
- **Guia de Desenvolvimento**（project_doc）：Este guia cobre a configuração de um ambiente de desenvolvimento, construção do projeto, contribuição de código e compreensão da arquitetura do Spec Workflow MCP. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/DEVELOPMENT.pt.md`
- **Руководство по разработке**（project_doc）：Это руководство охватывает настройку среды разработки, сборку проекта, внесение вклада в код и понимание архитектуры Spec Workflow MCP. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/DEVELOPMENT.ru.md`
- **开发指南**（project_doc）：本指南涵盖设置开发环境、构建项目、贡献代码以及理解 Spec Workflow MCP 的架构。 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/DEVELOPMENT.zh.md`
- **دليل الواجهات**（project_doc）：يغطي هذا الدليل الواجهتين الأساسيتين لـ Spec Workflow MCP: لوحة تحكم الويب وإضافة VSCode. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/INTERFACES.ar.md`
- **Oberflächen-Leitfaden**（project_doc）：Dieser Leitfaden behandelt die beiden primären Oberflächen für Spec Workflow MCP: das Web-Dashboard und die VSCode Extension. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/INTERFACES.de.md`
- **Guía de Interfaces**（project_doc）：Esta guía cubre las dos interfaces principales para Spec Workflow MCP: el Panel de Control Web y la Extensión para VSCode. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/INTERFACES.es.md`
- **Guide des interfaces**（project_doc）：Ce guide couvre les deux interfaces principales de Spec Workflow MCP : le tableau de bord web et l'extension VSCode. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/INTERFACES.fr.md`
- **Guida alle Interfacce**（project_doc）：Questa guida copre le due interfacce principali per Spec Workflow MCP: la Dashboard Web e l'Estensione VSCode. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/INTERFACES.it.md`
- **インターフェースガイド**（project_doc）：このガイドは、Spec Workflow MCPの2つの主要インターフェースについて説明します：WebダッシュボードとVSCode拡張機能。 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/INTERFACES.ja.md`
- **인터페이스 가이드**（project_doc）：이 가이드는 Spec Workflow MCP의 두 가지 주요 인터페이스인 웹 대시보드와 VSCode 확장 프로그램을 다룹니다. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/INTERFACES.ko.md`
- **Interfaces Guide**（project_doc）：This guide covers the two primary interfaces for Spec Workflow MCP: the Web Dashboard and the VSCode Extension. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/INTERFACES.md`
- **Guia de Interfaces**（project_doc）：Este guia cobre as duas interfaces principais para Spec Workflow MCP: o Dashboard Web e a Extensão VSCode. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/INTERFACES.pt.md`
- **Руководство по интерфейсам**（project_doc）：Это руководство охватывает два основных интерфейса для Spec Workflow MCP: веб-панель управления и расширение VSCode. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/INTERFACES.ru.md`
- **界面指南**（project_doc）：本指南涵盖 Spec Workflow MCP 的两个主要界面：Web 仪表板和 VSCode 扩展。 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/INTERFACES.zh.md`
- **دليل الأوامر**（project_doc）：دليل شامل مع أمثلة وأفضل الممارسات للتفاعل مع Spec Workflow MCP من خلال مساعدي الذكاء الاصطناعي. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/PROMPTING-GUIDE.ar.md`
- **Prompting-Leitfaden**（project_doc）：Ein umfassender Leitfaden mit Beispielen und Best Practices für die Interaktion mit Spec Workflow MCP durch AI-Assistenten. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/PROMPTING-GUIDE.de.md`
- **Guía de Prompts**（project_doc）：Una guía completa con ejemplos y mejores prácticas para interactuar con Spec Workflow MCP a través de asistentes de IA. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/PROMPTING-GUIDE.es.md`
- **Guide de Prompting**（project_doc）：Un guide complet avec des exemples et des meilleures pratiques pour interagir avec Spec Workflow MCP via les assistants IA. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/PROMPTING-GUIDE.fr.md`
- **Guida ai Prompt**（project_doc）：Una guida completa con esempi e best practice per interagire con Spec Workflow MCP tramite assistenti AI. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/PROMPTING-GUIDE.it.md`
- **プロンプティングガイド**（project_doc）：AIアシスタントを通じてSpec Workflow MCPと対話するための包括的なガイドで、例とベストプラクティスを掲載しています。 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/PROMPTING-GUIDE.ja.md`
- **프롬프팅 가이드**（project_doc）：AI 어시스턴트를 통해 Spec Workflow MCP와 상호작용하기 위한 예제와 모범 사례가 포함된 종합 가이드입니다. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/PROMPTING-GUIDE.ko.md`
- **Prompting Guide**（project_doc）：A comprehensive guide with examples and best practices for interacting with Spec Workflow MCP through AI assistants. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/PROMPTING-GUIDE.md`
- **Guia de Prompts**（project_doc）：Um guia abrangente com exemplos e melhores práticas para interagir com Spec Workflow MCP através de assistentes de IA. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/PROMPTING-GUIDE.pt.md`
- **Руководство по запросам**（project_doc）：Подробное руководство с примерами и лучшими практиками для взаимодействия с Spec Workflow MCP через AI-ассистентов. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/PROMPTING-GUIDE.ru.md`
- **提示指南**（project_doc）：一个全面的指南，包含通过 AI 助手与 Spec Workflow MCP 交互的示例和最佳实践。 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/PROMPTING-GUIDE.zh.md`
- **مرجع الأدوات**（project_doc）：وثائق كاملة لجميع أدوات MCP المقدمة من Spec Workflow MCP. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/TOOLS-REFERENCE.ar.md`
- **Tools-Referenz**（project_doc）：Vollständige Dokumentation für alle MCP-Tools, die von Spec Workflow MCP bereitgestellt werden. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/TOOLS-REFERENCE.de.md`
- **Referencia de Herramientas**（project_doc）：Documentación completa para todas las herramientas MCP proporcionadas por Spec Workflow MCP. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/TOOLS-REFERENCE.es.md`
- **Référence des Outils**（project_doc）：Documentation complète pour tous les outils MCP fournis par Spec Workflow MCP. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/TOOLS-REFERENCE.fr.md`
- **Riferimento Strumenti**（project_doc）：Documentazione completa per tutti gli strumenti MCP forniti da Spec Workflow MCP. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/TOOLS-REFERENCE.it.md`
- **ツールリファレンス**（project_doc）：Spec Workflow MCPが提供するすべてのMCPツールの完全なドキュメント。 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/TOOLS-REFERENCE.ja.md`
- **도구 참조**（project_doc）：Spec Workflow MCP에서 제공하는 모든 MCP 도구에 대한 완전한 문서입니다. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/TOOLS-REFERENCE.ko.md`
- **Tools Reference**（project_doc）：Complete documentation for all MCP tools provided by Spec Workflow MCP. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/TOOLS-REFERENCE.md`
- **Referência de Ferramentas**（project_doc）：Documentação completa para todas as ferramentas MCP fornecidas pelo Spec Workflow MCP. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/TOOLS-REFERENCE.pt.md`
- **Справочник инструментов**（project_doc）：Полная документация для всех инструментов MCP, предоставляемых Spec Workflow MCP. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/TOOLS-REFERENCE.ru.md`
- **工具参考**（project_doc）：Spec Workflow MCP 提供的所有 MCP 工具的完整文档。 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/TOOLS-REFERENCE.zh.md`
- **دليل استكشاف الأخطاء وإصلاحها**（project_doc）：يساعدك هذا الدليل في حل المشكلات الشائعة مع Spec Workflow MCP. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/TROUBLESHOOTING.ar.md`
- **Fehlerbehebungsanleitung**（project_doc）：Diese Anleitung hilft Ihnen, häufige Probleme mit Spec Workflow MCP zu lösen. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/TROUBLESHOOTING.de.md`
- **Guía de Solución de Problemas**（project_doc）：Esta guía te ayuda a resolver problemas comunes con Spec Workflow MCP. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/TROUBLESHOOTING.es.md`
- **Guide de Dépannage**（project_doc）：Ce guide vous aide à résoudre les problèmes courants avec Spec Workflow MCP. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/TROUBLESHOOTING.fr.md`
- **Guida alla Risoluzione Problemi**（project_doc）：Questa guida ti aiuta a risolvere problemi comuni con Spec Workflow MCP. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/TROUBLESHOOTING.it.md`
- **トラブルシューティングガイド**（project_doc）：Spec Workflow MCPに関する一般的な問題を解決するためのガイドです。 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/TROUBLESHOOTING.ja.md`
- **문제 해결 가이드**（project_doc）：이 가이드는 Spec Workflow MCP의 일반적인 문제를 해결하는 데 도움이 됩니다. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/TROUBLESHOOTING.ko.md`
- **Troubleshooting Guide**（project_doc）：This guide helps you resolve common issues with Spec Workflow MCP. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/TROUBLESHOOTING.md`
- **Guia de Solução de Problemas**（project_doc）：Este guia ajuda você a resolver problemas comuns com Spec Workflow MCP. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/TROUBLESHOOTING.pt.md`
- **Руководство по устранению неполадок**（project_doc）：Руководство по устранению неполадок 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/TROUBLESHOOTING.ru.md`
- **故障排除指南**（project_doc）：检查安装 bash 验证 npm 包是否可访问 npx -y @pimzino/spec-workflow-mcp@latest --help 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/TROUBLESHOOTING.zh.md`
- **دليل المستخدم**（project_doc）：دليل شامل لاستخدام Spec Workflow MCP للتطوير البرمجي بمساعدة الذكاء الاصطناعي. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/USER-GUIDE.ar.md`
- **Benutzerhandbuch**（project_doc）：Ein umfassender Leitfaden zur Verwendung von Spec Workflow MCP für KI-gestützte Softwareentwicklung. 激活提示：当用户需要理解项目结构、安装方式或边界时参考。 证据：`docs/USER-GUIDE.de.md`

## 证据索引

- 共索引 80 条证据。

- **Technical Documentation**（documentation）：Quick Reference : Jump to what you need most → Tools API api-reference.md Architecture architecture.md Developer Guide developer-guide.md Troubleshooting troubleshooting.md 证据：`docs/technical-documentation/README.md`
- **Contributing Guidelines**（documentation）：Welcome! This guide will help you contribute effectively to the Spec Workflow MCP project. 证据：`docs/technical-documentation/contributing.md`
- **Spec Workflow MCP**（documentation）：! npm version https://img.shields.io/npm/v/@pimzino/spec-workflow-mcp https://www.npmjs.com/package/@pimzino/spec-workflow-mcp ! VSCode Extension https://vsmarketplacebadges.dev/version-short/Pimzino.spec-workflow-mcp.svg https://marketplace.visualstudio.com/items?itemName=Pimzino.spec-workflow-mcp 证据：`README.md`
- **Spec-Workflow MCP Docker Setup**（documentation）：This directory contains Docker configuration files to run the Spec-Workflow MCP dashboard in a containerized environment. This setup provides isolation and easy deployment for the dashboard service. 证据：`containers/README.md`
- **Spec Workflow MCP Extension**（documentation）：A VSCode extension that provides an integrated dashboard for managing Spec-Workflow MCP projects directly in your workspace. 证据：`vscode-extension/README.md`
- **Package**（package_manifest）：{ "name": "@pimzino/spec-workflow-mcp", "version": "2.2.7", "description": "MCP server for spec-driven development workflow with real-time web dashboard", "main": "dist/index.js", "type": "module", "bin": { "spec-workflow-mcp": "dist/index.js" }, "files": "dist/ / ", "README.md", "CHANGELOG.md", "LICENSE" , "scripts": { "build": "npm run validate:i18n && npm run clean && tsc && npm run build:dashboard", "copy-static": "node scripts/copy-static.cjs", "dev": "tsx src/index.ts", "start": "node dist/index.js", "dev:dashboard": "vite --config src/dashboard frontend/vite.config.ts", "build:dashboard": "vite build --config src/dashboard frontend/vite.config.ts && npm run copy-static", "clean": "ri… 证据：`package.json`
- **Package**（package_manifest）：{ "name": "spec-workflow-mcp", "displayName": "%displayName%", "description": "%description%", "version": "1.1.7", "publisher": "Pimzino", "license": "GPL-3.0", "icon": "icon.png", "repository": { "type": "git", "url": "https://github.com/Pimzino/spec-workflow-mcp.git" }, "engines": { "vscode": "^1.99.0" }, "categories": "Other" , "keywords": "spec", "workflow", "mcp", "dashboard", "project management" , "activationEvents": "onStartupFinished" , "main": "./dist/extension.js", "contributes": { "commands": { "command": "spec-workflow.openDashboard", "title": "%command.openDashboard%", "category": "Spec Workflow" }, { "command": "spec-workflow.refreshData", "title": "%command.refreshData%", "c… 证据：`vscode-extension/package.json`
- **Marketplace**（structured_config）：{ "name": "spec-workflow-mcp-marketplace", "owner": { "name": "Pimzino" }, "metadata": { "description": "Spec Workflow MCP provides structured spec-driven development with a sequential workflow Requirements → Design → Tasks , real-time web dashboard, and VSCode extension support. Includes human approval gates at each stage and project steering guidance." }, "plugins": { "name": "spec-workflow-mcp", "version": "2.2.6", "description": "MCP server for structured spec-driven development with real-time web dashboard and VSCode extension.", "author": { "name": "Pimzino" }, "license": "GPL-3.0", "homepage": "https://github.com/Pimzino/spec-workflow-mcp", "source": "./.claude-plugin" }, { "name": "… 证据：`.claude-plugin/marketplace.json`
- **Plugin**（structured_config）：{ "name": "spec-workflow-mcp", "version": "2.2.6", "description": "MCP server for structured spec-driven development with real-time web dashboard and VSCode extension.", "author": { "name": "Pimzino" }, "homepage": "https://github.com/Pimzino/spec-workflow-mcp", "license": "GPL-3.0" } 证据：`.claude-plugin/plugin.json`
- **Plugin**（structured_config）：{ "name": "spec-workflow-mcp-with-dashboard", "version": "2.2.6", "description": "MCP server with auto-started dashboard for structured spec-driven development.", "author": { "name": "Pimzino" }, "homepage": "https://github.com/Pimzino/spec-workflow-mcp", "license": "GPL-3.0" } 证据：`.claude-plugin/with-dashboard/plugin.json`
- **License**（source_file）：GNU GENERAL PUBLIC LICENSE Version 3, 29 June 2007 证据：`LICENSE`
- **License**（source_file）：GNU GENERAL PUBLIC LICENSE Version 3, 29 June 2007 证据：`vscode-extension/LICENSE`
- **دليل التكوين**（documentation）：يغطي هذا الدليل جميع خيارات التكوين لـ Spec Workflow MCP. 证据：`docs/CONFIGURATION.ar.md`
- **Konfigurationsanleitung**（documentation）：Diese Anleitung deckt alle Konfigurationsoptionen für Spec Workflow MCP ab. 证据：`docs/CONFIGURATION.de.md`
- **Guía de Configuración**（documentation）：Esta guía cubre todas las opciones de configuración para Spec Workflow MCP. 证据：`docs/CONFIGURATION.es.md`
- **Guide de configuration**（documentation）：Ce guide couvre toutes les options de configuration pour Spec Workflow MCP. 证据：`docs/CONFIGURATION.fr.md`
- **Guida alla Configurazione**（documentation）：Questa guida copre tutte le opzioni di configurazione per Spec Workflow MCP. 证据：`docs/CONFIGURATION.it.md`
- **設定ガイド**（documentation）：このガイドは、Spec Workflow MCPのすべての設定オプションをカバーしています。 证据：`docs/CONFIGURATION.ja.md`
- **구성 가이드**（documentation）：이 가이드는 Spec Workflow MCP의 모든 구성 옵션을 다룹니다. 证据：`docs/CONFIGURATION.ko.md`
- **Configuration Guide**（documentation）：This guide covers all configuration options for Spec Workflow MCP. 证据：`docs/CONFIGURATION.md`
- **Guia de Configuração**（documentation）：Este guia cobre todas as opções de configuração para Spec Workflow MCP. 证据：`docs/CONFIGURATION.pt.md`
- **Руководство по конфигурации**（documentation）：Это руководство охватывает все параметры конфигурации для Spec Workflow MCP. 证据：`docs/CONFIGURATION.ru.md`
- **配置指南**（documentation）：选项 描述 示例 -------- ------------- --------- --help 显示详细使用信息 npx -y @pimzino/spec-workflow-mcp@latest --help --dashboard 运行纯仪表板模式（默认端口：5000） npx -y @pimzino/spec-workflow-mcp@latest --dashboard --port 指定自定义仪表板端口（1024-65535） npx -y @pimzino/spec-workflow-mcp@latest --dashboard --port 8080 证据：`docs/CONFIGURATION.zh.md`
- **دليل التطوير**（documentation）：يغطي هذا الدليل إعداد بيئة التطوير، وبناء المشروع، والمساهمة في الكود، وفهم هندسة Spec Workflow MCP. 证据：`docs/DEVELOPMENT.ar.md`
- **Entwicklungsanleitung**（documentation）：Diese Anleitung behandelt die Einrichtung einer Entwicklungsumgebung, das Erstellen des Projekts, das Beisteuern von Code und das Verständnis der Architektur von Spec Workflow MCP. 证据：`docs/DEVELOPMENT.de.md`
- **Guía de Desarrollo**（documentation）：Esta guía cubre la configuración de un entorno de desarrollo, construcción del proyecto, contribución de código y comprensión de la arquitectura de Spec Workflow MCP. 证据：`docs/DEVELOPMENT.es.md`
- **Guide de développement**（documentation）：Ce guide couvre la configuration d'un environnement de développement, la compilation du projet, la contribution de code et la compréhension de l'architecture de Spec Workflow MCP. 证据：`docs/DEVELOPMENT.fr.md`
- **Guida allo Sviluppo**（documentation）：Questa guida copre la configurazione di un ambiente di sviluppo, la compilazione del progetto, il contributo al codice e la comprensione dell'architettura di Spec Workflow MCP. 证据：`docs/DEVELOPMENT.it.md`
- **開発ガイド**（documentation）：このガイドでは、開発環境のセットアップ、プロジェクトのビルド、コードへの貢献、およびSpec Workflow MCPのアーキテクチャの理解について説明します。 证据：`docs/DEVELOPMENT.ja.md`
- **개발 가이드**（documentation）：이 가이드는 개발 환경 설정, 프로젝트 빌드, 코드 기여 및 Spec Workflow MCP의 아키텍처 이해를 다룹니다. 证据：`docs/DEVELOPMENT.ko.md`
- **Development Guide**（documentation）：This guide covers setting up a development environment, building the project, contributing code, and understanding the architecture of Spec Workflow MCP. 证据：`docs/DEVELOPMENT.md`
- **Guia de Desenvolvimento**（documentation）：Este guia cobre a configuração de um ambiente de desenvolvimento, construção do projeto, contribuição de código e compreensão da arquitetura do Spec Workflow MCP. 证据：`docs/DEVELOPMENT.pt.md`
- **Руководство по разработке**（documentation）：Это руководство охватывает настройку среды разработки, сборку проекта, внесение вклада в код и понимание архитектуры Spec Workflow MCP. 证据：`docs/DEVELOPMENT.ru.md`
- **开发指南**（documentation）：本指南涵盖设置开发环境、构建项目、贡献代码以及理解 Spec Workflow MCP 的架构。 证据：`docs/DEVELOPMENT.zh.md`
- **دليل الواجهات**（documentation）：يغطي هذا الدليل الواجهتين الأساسيتين لـ Spec Workflow MCP: لوحة تحكم الويب وإضافة VSCode. 证据：`docs/INTERFACES.ar.md`
- **Oberflächen-Leitfaden**（documentation）：Dieser Leitfaden behandelt die beiden primären Oberflächen für Spec Workflow MCP: das Web-Dashboard und die VSCode Extension. 证据：`docs/INTERFACES.de.md`
- **Guía de Interfaces**（documentation）：Esta guía cubre las dos interfaces principales para Spec Workflow MCP: el Panel de Control Web y la Extensión para VSCode. 证据：`docs/INTERFACES.es.md`
- **Guide des interfaces**（documentation）：Ce guide couvre les deux interfaces principales de Spec Workflow MCP : le tableau de bord web et l'extension VSCode. 证据：`docs/INTERFACES.fr.md`
- **Guida alle Interfacce**（documentation）：Questa guida copre le due interfacce principali per Spec Workflow MCP: la Dashboard Web e l'Estensione VSCode. 证据：`docs/INTERFACES.it.md`
- **インターフェースガイド**（documentation）：このガイドは、Spec Workflow MCPの2つの主要インターフェースについて説明します：WebダッシュボードとVSCode拡張機能。 证据：`docs/INTERFACES.ja.md`
- **인터페이스 가이드**（documentation）：이 가이드는 Spec Workflow MCP의 두 가지 주요 인터페이스인 웹 대시보드와 VSCode 확장 프로그램을 다룹니다. 证据：`docs/INTERFACES.ko.md`
- **Interfaces Guide**（documentation）：This guide covers the two primary interfaces for Spec Workflow MCP: the Web Dashboard and the VSCode Extension. 证据：`docs/INTERFACES.md`
- **Guia de Interfaces**（documentation）：Este guia cobre as duas interfaces principais para Spec Workflow MCP: o Dashboard Web e a Extensão VSCode. 证据：`docs/INTERFACES.pt.md`
- **Руководство по интерфейсам**（documentation）：Это руководство охватывает два основных интерфейса для Spec Workflow MCP: веб-панель управления и расширение VSCode. 证据：`docs/INTERFACES.ru.md`
- **界面指南**（documentation）：本指南涵盖 Spec Workflow MCP 的两个主要界面：Web 仪表板和 VSCode 扩展。 证据：`docs/INTERFACES.zh.md`
- **دليل الأوامر**（documentation）：دليل شامل مع أمثلة وأفضل الممارسات للتفاعل مع Spec Workflow MCP من خلال مساعدي الذكاء الاصطناعي. 证据：`docs/PROMPTING-GUIDE.ar.md`
- **Prompting-Leitfaden**（documentation）：Ein umfassender Leitfaden mit Beispielen und Best Practices für die Interaktion mit Spec Workflow MCP durch AI-Assistenten. 证据：`docs/PROMPTING-GUIDE.de.md`
- **Guía de Prompts**（documentation）：Una guía completa con ejemplos y mejores prácticas para interactuar con Spec Workflow MCP a través de asistentes de IA. 证据：`docs/PROMPTING-GUIDE.es.md`
- **Guide de Prompting**（documentation）：Un guide complet avec des exemples et des meilleures pratiques pour interagir avec Spec Workflow MCP via les assistants IA. 证据：`docs/PROMPTING-GUIDE.fr.md`
- **Guida ai Prompt**（documentation）：Una guida completa con esempi e best practice per interagire con Spec Workflow MCP tramite assistenti AI. 证据：`docs/PROMPTING-GUIDE.it.md`
- **プロンプティングガイド**（documentation）：AIアシスタントを通じてSpec Workflow MCPと対話するための包括的なガイドで、例とベストプラクティスを掲載しています。 证据：`docs/PROMPTING-GUIDE.ja.md`
- **프롬프팅 가이드**（documentation）：AI 어시스턴트를 통해 Spec Workflow MCP와 상호작용하기 위한 예제와 모범 사례가 포함된 종합 가이드입니다. 证据：`docs/PROMPTING-GUIDE.ko.md`
- **Prompting Guide**（documentation）：A comprehensive guide with examples and best practices for interacting with Spec Workflow MCP through AI assistants. 证据：`docs/PROMPTING-GUIDE.md`
- **Guia de Prompts**（documentation）：Um guia abrangente com exemplos e melhores práticas para interagir com Spec Workflow MCP através de assistentes de IA. 证据：`docs/PROMPTING-GUIDE.pt.md`
- **Руководство по запросам**（documentation）：Подробное руководство с примерами и лучшими практиками для взаимодействия с Spec Workflow MCP через AI-ассистентов. 证据：`docs/PROMPTING-GUIDE.ru.md`
- **提示指南**（documentation）：一个全面的指南，包含通过 AI 助手与 Spec Workflow MCP 交互的示例和最佳实践。 证据：`docs/PROMPTING-GUIDE.zh.md`
- **مرجع الأدوات**（documentation）：وثائق كاملة لجميع أدوات MCP المقدمة من Spec Workflow MCP. 证据：`docs/TOOLS-REFERENCE.ar.md`
- **Tools-Referenz**（documentation）：Vollständige Dokumentation für alle MCP-Tools, die von Spec Workflow MCP bereitgestellt werden. 证据：`docs/TOOLS-REFERENCE.de.md`
- **Referencia de Herramientas**（documentation）：Documentación completa para todas las herramientas MCP proporcionadas por Spec Workflow MCP. 证据：`docs/TOOLS-REFERENCE.es.md`
- **Référence des Outils**（documentation）：Documentation complète pour tous les outils MCP fournis par Spec Workflow MCP. 证据：`docs/TOOLS-REFERENCE.fr.md`
- 其余 20 条证据见 `AI_CONTEXT_PACK.json` 或 `EVIDENCE_INDEX.json`。

## 宿主 AI 必须遵守的规则

- **把本资产当作开工前上下文，而不是运行环境。**：AI Context Pack 只包含证据化项目理解，不包含目标项目的可执行状态。 证据：`docs/technical-documentation/README.md`, `docs/technical-documentation/contributing.md`, `README.md`
- **回答用户时区分可预览内容与必须安装后才能验证的内容。**：安装前体验的消费者价值来自降低误装和误判，而不是伪装成真实运行。 证据：`docs/technical-documentation/README.md`, `docs/technical-documentation/contributing.md`, `README.md`

## 用户开工前应该回答的问题

- 你准备在哪个宿主 AI 或本地环境中使用它？
- 你只是想先体验工作流，还是准备真实安装？
- 你最在意的是安装成本、输出质量、还是和现有规则的冲突？

## 验收标准

- 所有能力声明都能回指到 evidence_refs 中的文件路径。
- AI_CONTEXT_PACK.md 没有把预览包装成真实运行。
- 用户能在 3 分钟内看懂适合谁、能做什么、如何开始和风险边界。

---

## Doramagic Context Augmentation

下面内容用于强化 Repomix/AI Context Pack 主体。Human Manual 只提供阅读骨架；踩坑日志会被转成宿主 AI 必须遵守的工作约束。

## Human Manual 骨架

使用规则：这里只是项目阅读路线和显著性信号，不是事实权威。具体事实仍必须回到 repo evidence / Claim Graph。

宿主 AI 硬性规则：
- 不得把页标题、章节顺序、摘要或 importance 当作项目事实证据。
- 解释 Human Manual 骨架时，必须明确说它只是阅读路线/显著性信号。
- 能力、安装、兼容性、运行状态和风险判断必须引用 repo evidence、source path 或 Claim Graph。

- **项目概述**：importance `high`
  - source_paths: README.md, src/index.ts, package.json
- **快速开始**：importance `high`
  - source_paths: docs/USER-GUIDE.md, docs/PROMPTING-GUIDE.md, containers/example.mcp.json
- **安装配置**：importance `high`
  - source_paths: docs/CONFIGURATION.md, src/config.ts, src/core/global-dir.ts
- **系统架构**：importance `high`
  - source_paths: src/server.ts, src/dashboard/multi-server.ts, src/dashboard/watcher.ts, src/dashboard_frontend/src/modules/ws/WebSocketProvider.tsx
- **文件结构**：importance `medium`
  - source_paths: docs/technical-documentation/file-structure.md, src/markdown/templates/design-template.md, src/markdown/templates/requirements-template.md, src/markdown/templates/tasks-template.md
- **规格工作流程**：importance `high`
  - source_paths: docs/WORKFLOW.md, src/prompts/create-spec.ts, src/prompts/implement-task.ts, src/core/task-parser.ts
- **审批系统**：importance `high`
  - source_paths: src/tools/approvals.ts, src/dashboard/approval-storage.ts, src/tools/steering-guide.ts, src/dashboard_frontend/src/modules/approvals
- **任务管理**：importance `high`
  - source_paths: src/core/task-parser.ts, src/core/task-validator.ts, src/dashboard/implementation-log-manager.ts, src/tools/log-implementation.ts, src/dashboard_frontend/src/modules/components/KanbanBoard.tsx

## Repo Inspection Evidence / 源码检查证据

- repo_clone_verified: true
- repo_inspection_verified: true
- repo_commit: `b63e6cd8d6ed53bbc48fe93d634f7b548285762f`
- inspected_files: `package.json`, `README.md`, `docs/TROUBLESHOOTING.ar.md`, `docs/INTERFACES.zh.md`, `docs/DEVELOPMENT.ko.md`, `docs/PROMPTING-GUIDE.es.md`, `docs/DEVELOPMENT.it.md`, `docs/WORKFLOW.ar.md`, `docs/DEVELOPMENT.de.md`, `docs/TOOLS-REFERENCE.ar.md`, `docs/PROMPTING-GUIDE.md`, `docs/USER-GUIDE.ru.md`, `docs/TOOLS-REFERENCE.md`, `docs/PROMPTING-GUIDE.de.md`, `docs/TROUBLESHOOTING.es.md`, `docs/TOOLS-REFERENCE.ru.md`, `docs/TROUBLESHOOTING.md`, `docs/CONFIGURATION.zh.md`, `docs/PROMPTING-GUIDE.ar.md`, `docs/TROUBLESHOOTING.ko.md`

宿主 AI 硬性规则：
- 没有 repo_clone_verified=true 时，不得声称已经读过源码。
- 没有 repo_inspection_verified=true 时，不得把 README/docs/package 文件判断写成事实。
- 没有 quick_start_verified=true 时，不得声称 Quick Start 已跑通。

## Doramagic Pitfall Constraints / 踩坑约束

这些规则来自 Doramagic 发现、验证或编译过程中的项目专属坑点。宿主 AI 必须把它们当作工作约束，而不是普通说明文字。

### Constraint 1: 来源证据：[Bug]: approval categoryName path traversal writes outside approvals directory

- Trigger: GitHub 社区证据显示该项目存在一个安装相关的待验证问题：[Bug]: approval categoryName path traversal writes outside approvals directory
- Host AI rule: 来源显示可能已有修复、规避或版本变化，说明书中必须标注适用版本。
- Why it matters: 可能增加新用户试用和生产接入成本。
- Evidence: community_evidence:github | cevd_8fb00e0913ae49789f067cb7a367e967 | https://github.com/Pimzino/spec-workflow-mcp/issues/220 | 来源讨论提到 windows 相关条件，需在安装/试用前复核。
- Hard boundary: 不要把这个坑点包装成已解决、已验证或可忽略，除非后续验证证据明确证明它已经关闭。

### Constraint 2: 可能修改宿主 AI 配置

- Trigger: 项目面向 Claude/Cursor/Codex/Gemini/OpenCode 等宿主，或安装命令涉及用户配置目录。
- Host AI rule: 列出会写入的配置文件、目录和卸载/回滚步骤。
- Why it matters: 安装可能改变本机 AI 工具行为，用户需要知道写入位置和回滚方法。
- Evidence: capability.host_targets | github_repo:1033865617 | https://github.com/Pimzino/spec-workflow-mcp | host_targets=mcp_host, claude, claude_code
- Hard boundary: 不要把这个坑点包装成已解决、已验证或可忽略，除非后续验证证据明确证明它已经关闭。

### Constraint 3: 来源证据：[Bug]: Bug Report for spec-workflow-mcp

- Trigger: GitHub 社区证据显示该项目存在一个配置相关的待验证问题：[Bug]: Bug Report for spec-workflow-mcp
- Host AI rule: 来源显示可能已有修复、规避或版本变化，说明书中必须标注适用版本。
- Why it matters: 可能增加新用户试用和生产接入成本。
- Evidence: community_evidence:github | cevd_2224eccf9467459da3e19254a796753a | https://github.com/Pimzino/spec-workflow-mcp/issues/218 | 来源类型 github_issue 暴露的待验证使用条件。
- Hard boundary: 不要把这个坑点包装成已解决、已验证或可忽略，除非后续验证证据明确证明它已经关闭。

### Constraint 4: 能力判断依赖假设

- Trigger: README/documentation is current enough for a first validation pass.
- Host AI rule: 将假设转成下游验证清单。
- Why it matters: 假设不成立时，用户拿不到承诺的能力。
- Evidence: capability.assumptions | github_repo:1033865617 | https://github.com/Pimzino/spec-workflow-mcp | README/documentation is current enough for a first validation pass.
- Hard boundary: 不要把这个坑点包装成已解决、已验证或可忽略，除非后续验证证据明确证明它已经关闭。

### Constraint 5: 维护活跃度未知

- Trigger: 未记录 last_activity_observed。
- Host AI rule: 补 GitHub 最近 commit、release、issue/PR 响应信号。
- Why it matters: 新项目、停更项目和活跃项目会被混在一起，推荐信任度下降。
- Evidence: evidence.maintainer_signals | github_repo:1033865617 | https://github.com/Pimzino/spec-workflow-mcp | last_activity_observed missing
- Hard boundary: 不要把这个坑点包装成已解决、已验证或可忽略，除非后续验证证据明确证明它已经关闭。

### Constraint 6: 下游验证发现风险项

- Trigger: no_demo
- Host AI rule: 进入安全/权限治理复核队列。
- Why it matters: 下游已经要求复核，不能在页面中弱化。
- Evidence: downstream_validation.risk_items | github_repo:1033865617 | https://github.com/Pimzino/spec-workflow-mcp | no_demo; severity=medium
- Hard boundary: 不要把这个坑点包装成已解决、已验证或可忽略，除非后续验证证据明确证明它已经关闭。

### Constraint 7: 存在安全注意事项

- Trigger: No sandbox install has been executed yet; downstream must verify before user use.
- Host AI rule: 转成明确权限清单和安全审查提示。
- Why it matters: 用户安装前需要知道权限边界和敏感操作。
- Evidence: risks.safety_notes | github_repo:1033865617 | https://github.com/Pimzino/spec-workflow-mcp | No sandbox install has been executed yet; downstream must verify before user use.
- Hard boundary: 不要把这个坑点包装成已解决、已验证或可忽略，除非后续验证证据明确证明它已经关闭。

### Constraint 8: 存在评分风险

- Trigger: no_demo
- Host AI rule: 把风险写入边界卡，并确认是否需要人工复核。
- Why it matters: 风险会影响是否适合普通用户安装。
- Evidence: risks.scoring_risks | github_repo:1033865617 | https://github.com/Pimzino/spec-workflow-mcp | no_demo; severity=medium
- Hard boundary: 不要把这个坑点包装成已解决、已验证或可忽略，除非后续验证证据明确证明它已经关闭。

### Constraint 9: 来源证据：[Bug]: Improper Validation of FilePaths Enabling Arbitrary File Reads

- Trigger: GitHub 社区证据显示该项目存在一个安全/权限相关的待验证问题：[Bug]: Improper Validation of FilePaths Enabling Arbitrary File Reads
- Host AI rule: 来源显示可能已有修复、规避或版本变化，说明书中必须标注适用版本。
- Why it matters: 可能影响授权、密钥配置或安全边界。
- Evidence: community_evidence:github | cevd_763384ba6d384832ada894b2c653b77b | https://github.com/Pimzino/spec-workflow-mcp/issues/201 | 来源讨论提到 node 相关条件，需在安装/试用前复核。
- Hard boundary: 不要把这个坑点包装成已解决、已验证或可忽略，除非后续验证证据明确证明它已经关闭。

### Constraint 10: issue/PR 响应质量未知

- Trigger: issue_or_pr_quality=unknown。
- Host AI rule: 抽样最近 issue/PR，判断是否长期无人处理。
- Why it matters: 用户无法判断遇到问题后是否有人维护。
- Evidence: evidence.maintainer_signals | github_repo:1033865617 | https://github.com/Pimzino/spec-workflow-mcp | issue_or_pr_quality=unknown
- Hard boundary: 不要把这个坑点包装成已解决、已验证或可忽略，除非后续验证证据明确证明它已经关闭。

