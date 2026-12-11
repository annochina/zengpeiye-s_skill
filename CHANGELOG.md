# Challenge Log

按本地日历日期记录 Skill 仓库的每日 challenge。每次仓库修改都在当天标题下追加记录，并与修改放在同一个提交中。

## 2026-08-11

- Challenge: 将 Skill 源码仓库接入全局发现路径，并加入可持续维护的 Streak Skill。
- Changes: 新增 `skills/common/streak/SKILL.md`，加入按日 `CHANGELOG.md` 规则，并让生成器包含 `streak`。
- Validation: 21 个 Skill 目录通过 `quick_validate.py`；`git diff --check` 通过；`create-skill-tree --dry-run` 正常。
- Follow-up: 按用户要求将日志文件名统一为 `CHANGELOG.md`，移除临时命名。
- Follow-up: 修正 Streak Skill 中残留的日志文件名引用，统一使用 `CHANGELOG.md`。
- Challenge: 将开发经验沉淀从仓库修改日志中分离出来，建立项目级 Challenge Log。
- Changes: 新增全局 `changelog` Skill、`references/log-format.md` 和 `init_changelog.py`，统一使用项目根目录 `CHANGELOG.md` 记录开发经验。
- Follow-up: 根据用户要求移除临时侧目录方案，所有项目经验统一写入根目录 `CHANGELOG.md`。
- Validation: 22 个 Skill 目录通过 `quick_validate.py`；`git diff --check` 通过；`init_changelog.py --dry-run` 保留已有项目 `CHANGELOG.md`；`create-skill-tree --dry-run` 包含 `changelog` 和 `streak`。
- Challenge: 让全新机器从 Git 拉取后可以一键恢复全局 Skill 环境。
- Changes: 新增 `scripts/bootstrap.sh`，负责全局软链接、Codex 兼容路径、维护命令和 shell PATH 初始化。
- Validation: `bash -n scripts/bootstrap.sh` 通过；临时 home 首次/重复部署通过；当前机器 `--no-shell-config` 部署通过；23 个 Skill 目录和 `git diff --check` 通过。
- Next: 每次后续 Skill、配置或脚本修改都在当天条目下追加挑战结果。
- Challenge: 让项目创建 Skill 时不必重复输入项目路径。
- Changes: `create-skill-tree --project-skill NAME` 现在默认使用当前目录，并在当前目录下自动创建 `.agents/skills/NAME/`；保留 `--project` 作为指定其他项目的选项。
- Validation: 当前目录创建、指定 `--project` 创建、命令帮助、23 个 Skill 元数据校验和 `git diff --check` 均通过。
- Challenge: 让项目 Skill 名称直接复用项目文件夹名称。
- Changes: `--project-skill` 现在允许省略名称，自动使用当前项目目录名；显式名称和 `--project` 仍然兼容。
- Validation: 省略名称自动命名、显式名称、指定项目目录、命令帮助、23 个 Skill 元数据校验和 `git diff --check` 均通过。
- Challenge: 让项目根目录直接执行 `create-skill-tree` 就能创建项目 Skill。
- Changes: 默认模式改为使用当前目录创建项目 Skill；新增 `--shared` 用于创建或更新全局共享 Skill 库；自动去除 `-master_delivery` 等发布后缀并规范化名称。
- Validation: 默认项目模式、`--shared` 模式、`observationguilite-master_delivery` 后缀清理、23 个 Skill 元数据校验和 `git diff --check` 均通过。
- Challenge: 让 `--shared` 生成的 Skill 树也位于当前项目目录内。
- Changes: `create-skill-tree --shared` 默认改为当前项目的 `.agents/skills/`；需要更新机器级全局库时可显式传入 `~/.agents/skills`。
- Validation: 当前项目路径、显式全局路径、项目 Skill 发现路径、两套生成脚本语法、23 个 Skill 元数据校验和 `git diff --check` 均通过。
- Challenge: 让 Skill 说明更符合中文使用习惯。
- Changes: 将仓库内 Skill 的 description、正文、模板、CHANGELOG 参考格式和界面提示统一改为中文优先；保留命令、代码标识、协议名和必要技术术语为英文。
- Validation: 23 个仓库 Skill、Observationguilite 项目 Skill 和 skill-tree-scaffold Skill 均通过 quick_validate；openai.yaml YAML 解析通过；残留英文模板扫描和 git diff --check 通过。
- Challenge: 修复项目本地旧版 streak Skill 仍显示英文的问题。
- Changes: 将生成器 starter 模板改为中文，并在 Observationguilite 项目中重新生成 .agents/skills 下的共享 Skill 副本。
- Validation: 当前项目共享 Skill 重新生成成功；streak 内容和全部项目副本的英文 starter 残留扫描通过。
- Challenge: 让所有项目的共享 Skill 与全局源码保持同一份内容。
- Changes: 将 `create-skill-tree` 的项目 `common/` 和 `domain/` 改为指向 `~/.agents/skills/` 的软链接；已有普通目录会备份到 `.agents/skills.backup/`，项目专属 Skill 继续保留为普通目录。
- Validation: Observationguilite 项目软链接转换、重复执行保持链接、生成器语法、Skill 元数据校验和 `git diff --check` 通过。
- Challenge: 扩充全局 common Skill，加入成熟的生产级工程工作流。
- Changes: 引入 `addyosmani/agent-skills` 的 24 个 Skill 到 `skills/common/`，同步其 7 个共享检查表到 `skills/references/`，补充 MIT 许可声明，并将 Skill 入口说明翻译为中文。生成器现在识别这些 Skill；`--force` 只覆盖本生成器产生的 starter 文件，不覆盖已引入的自定义内容。
- Validation: 24 个上游 Skill 文件、7 个共享参考文件和 MIT 声明已落盘；路径引用已适配当前目录结构；全部 Skill 通过 `quick_validate.py`，生成器语法、项目发现、`--force --dry-run` 保护和 `git diff --check` 均通过。
- Next: 后续上游工作流更新时，先审查差异，再同步到 `skills/common/` 并重新运行完整校验。
- Challenge: 将常用的 Git 推送脚本改造成可跨项目复用的安全工具。
- Changes: 新增 `scripts/git_push.sh`，保留提交、tag、分支查看和远程分支删除功能；改为使用当前仓库的 remote/branch，加入 `--staged-only`、`--force-with-lease` 和删除确认，并由 bootstrap 安装到 `~/.local/bin/`；同步在 `git-workflow` Skill 中记录使用约定。
- Validation: `bash -n scripts/git_push.sh`、帮助信息、临时 Git 仓库的安全失败路径和 `git diff --check` 通过。
- Next: 在实际项目中先使用 `--staged-only` 验证提交流程，再按需使用自动 tag。
- Challenge: 将现有 LeRobot 数据集 Skill 补充为可执行的 LeRobot Dataset v2.1 + ROS 采集转换规范。
- Changes: 完善 `skills/domain/lerobot-dataset/SKILL.md`，加入 v2.1 目录与元数据契约、ROS 1/ROS 2 rosbag 录制与回放边界、topic 到 feature 的映射规则、时间同步、episode 分段、数据校验、版本迁移和回放安全要求；基线核对 Hugging Face LeRobot `v0.3.3` 官方实现及 ROS 官方 rosbag 文档。
- Validation: 目标 Skill 通过 `quick_validate.py`；文件共 163 行，低于 Skill 500 行约束；`git diff --check` 通过。
- Next: 若项目提供实际 ROS topic mapping 或转换脚本，再用最小 bag 样本执行端到端转换与加载验证。

## 2026-08-17

- Challenge: 为中文技术说明提供可复用的自然化改写、AI 写作检查和可选的本地检测工作流。
- Changes: 新增 `skills/common/naturalize-technical-writing/`；从 `harshaneel/humanize` 引入 `humanize` 和 `ai-check`，从 `Aboudjem/humanizer-skill` 引入 `humanizer`，从 `Shirhussain/humanize` 引入 `humanize-writing` 及其 `references/`、`scripts/`，从 `numen-tech/slopornot` 引入 `agentic-humanizer` 和 `slop-check`。外部 Skill 使用审查过的固定 commit；移除不被 Codex 校验器接受、且不影响正文执行的其他 harness frontmatter 字段。
- Validation: 7 个 Skill 目录通过 `quick_validate.py`；项目 `.agents/skills/common` 软链接可见全部 7 个 Skill；`git diff --check` 通过。
- Next: 使用这些 Skill 时，中文技术文档默认优先 `naturalize-technical-writing`；需要模式检测时再调用 `ai-check`、`humanizer` 或 `humanize-writing`；`slop-check` 仅在本机已配置 Slop or Not Pro/MCP 时使用。
- Challenge: 继续补充中文去味和前端反模板化设计相关的共享 Skill，同时避免同名 Skill 覆盖。
- Changes: 从 `blader/humanizer` 的固定 commit 引入 `humanizer-blader`，保留原有 `humanizer`；从 `Leonxlnx/taste-skill` 的固定 commit 引入其实际命名为 `design-taste-frontend` 的 Skill。用户提供的另外 8 个 GitHub 地址均返回 Repository not found，未猜测替代仓库。
- Validation: 新增 2 个 Skill 均通过 `quick_validate.py`；Codex common 发现路径可见；`git diff --check` 通过。
- Next: 如需继续安装那 8 个项目，请提供有效仓库地址或正确的 owner/repo。

## 2026-08-19

- Challenge: 让项目 Skill 的改动按独立变更立即交付，避免未上传改动累积。
- Changes: 在 `naviai-manip-lerobot-cleaner-convert-gui` 项目 Skill 中加入每个独立逻辑改动都要先写 `CHANGELOG.md`、单独 commit 并立即 push 的约定；明确隔离已有脏改动，push 失败时停止继续修改。
- Validation: `skill-creator` 的 `quick_validate.py` 通过；Skill 内容检查通过。

- Challenge: 让 `create-skill-tree` 初始化项目时自动建立 Skill 检查入口。
- Changes: 项目模式现在会在项目根目录幂等创建或更新带标记的 `AGENTS.md` Skill-discovery 提示；保留已有项目规则，拒绝修改软链接指向的共享 `AGENTS.md`；显式更新全局 Skill 库时不触碰项目指令文件。
- Validation: Python 编译、帮助命令、`git diff --check` 和临时项目首次创建/已有文件保护/重复执行/`--directories-only`/全局 `--shared` 隔离测试通过。

## 2026-08-25

- Challenge: 将程序说明整理需求沉淀为专门的飞书文档输出 Skill，避免与通用 Markdown 排版或代码分析混用。
- Changes: 新增 `skills/common/feishu-software-docs/`，支持程序使用文档、功能表、模块说明、ROS/CLI 接口与部署说明；约束事实保真、命令和代码原样、未知状态标记为“待确认”、按内容选择章节并输出标准飞书友好 Markdown；新增 `agents/openai.yaml` 界面元数据。
- Validation: `quick_validate.py` 通过；当前项目 `.agents/skills/common` 发现路径可见；Skill 252 行，未包含 TODO 占位；13 项触发、边界和七类输入场景标记覆盖检查通过；`openai.yaml` 元数据检查和目标文件 `git diff --check` 通过。
- Next: 使用真实 README、ROS、CLI、信息不完整和已有 Markdown 样本进行一次端到端人工复核，再按反馈收敛触发边界。

## 2026-09-04

- Challenge: 为跨项目 Git 推送建立按目录后缀选择远程仓库的规则。
- Changes: 更新主项目 Skill：`_delivery` 目录默认推送到 `naviai_delivery_push`，无 `_delivery` 后缀的目录默认推送到 `naviai_data_collection`；完整历史迁移需先核对目标 tip，授权强制更新使用 `--force-with-lease`。该规则覆盖三个关联项目的推送场景。
- Validation: 主项目 Skill 通过 `quick_validate.py`；`git diff --check` 通过。
- Next: 后续跨项目推送先核对目录后缀、远程地址和目标分支，再执行 dry-run。

- Challenge: 把项目开工前的需求确认、接口检查和防返工流程沉淀为可复用的知识库入口。
- Changes: 新增 `skills/common/project-start-checklist/`，包含开工门禁、项目要求记录模板、阶段检查规则和用户提供的 10 条标准提问模板，并加入硬件、软件和复盘专用检查。
- Validation: `quick_validate.py`、`git diff --check`、引用路径检查通过；Skill 正文 58 行，配套模板和提问库共 139 行。
- Next: 在各项目的 `.agents/skills/<项目名>/references/project-requirements.md` 中逐项补齐真实项目要求，缺失项确认前不开始实现。
- Challenge: 让项目 CHANGELOG 的每条新增记录都能对应明确的软件版本。
- Changes: 更新通用 `changelog` Skill、Naviai Manip 项目 Skill 和项目仓库规则，要求新增记录使用 `vMAJOR.MINOR.PATCH` 版本标题；版本必须来自 tag、包发布配置或用户确认，历史无版本号记录不回写。
- Validation: 目标 Skill 元数据和正文检查、`git diff --check` 通过。
- Next: 后续项目变更先确认版本号，再写入带版本标题的 CHANGELOG 记录。

## 2026-10-15

- Challenge: 将前端简洁文案规范沉淀到跨项目共用的 Skill。
- Changes: 在 `frontend-ui-engineering` 中加入禁止冗余提示与防御性文案的规则，保留必要状态、错误和风险提示；补充文案自检项，并删除空状态示例中与创建按钮重复的教学提示。
- Validation: 目标 Skill 通过 `quick_validate.py`；目标文件 `git diff --check` 通过；项目 `.agents/skills/common` 软链接可见更新。
- Next: 后续前端页面修改按文案自检项检查新增及受影响文本。

## 2026-10-30

- Challenge: 让程序文案与技术报告面向最终使用者，避免将开发对话和修改经过写入成品。
- Changes: 新增 `skills/common/user-facing-writing/SKILL.md`；技术文本自然化与前端文案 Skill 引用同一规则，覆盖最终状态表述、历史比较边界、独立阅读和证据保真。
- Validation: 3 个 Skill 的 `quick_validate.py`、规则引用及全局发现路径检查通过；仅检查本次增量的空白与差异；实际报告保留有效数值、矩阵和测试限制并清除对话式叙述。
- Next: 后续程序文案与报告交付前，按最终读者视角检查全部受影响文字。

## 2026-11-23

- Challenge: 将 Matt Pocock 的工程与效率 Skills 纳入个人共享 Skill 库。
- Changes: 从 `mattpocock/skills` `abeeaf95660ba9e8b7c753eb38f441ca707a8823` 导入 29 个稳定 Skill 至 `skills/common/`，保留已有同名 `code-review`；跳过 Claude Code 专用 hooks Skill 和 `in-progress`/`deprecated` 内容；附带上游 MIT 许可证。
- Validation: 29 个导入 Skill 均通过 `quick_validate.py`；`git diff --check` 通过。
- Next: 根据实际使用反馈决定是否同步上游更新。
- Challenge: 整理已积累的共享 Skill 更新，并让 MCAP 项目约定满足全局 Skill 元数据规范。
- Changes: 纳入待提交的共享 Skill、工具 Skill 和 LeRobot v2.1 + ROS 数据集规范；为 Naviai Manip 项目 Skill 补齐合法元数据；移除不受支持的 Skill frontmatter 字段，并用 `agents/openai.yaml` 保留手动调用限制。
- Validation: 全库 102 个 `SKILL.md` 均通过 `quick_validate.py`；45 个 `agents/openai.yaml` 均可解析；`git diff --check` 通过；密钥特征扫描未发现命中。
- Next: 后续按需拆分独立 Skill 更新并同步上游。

## 2026-12-11

- Challenge: 为跨项目任务固化 Luna、DeepSeek 与 Sol 的调用规则。
- Changes: 新增 `skills/common/model-task-routing/SKILL.md`，明确任务分流、委派范围、回退和调用示例。
- Validation: 新增 Skill 通过 `quick_validate.py`；Behavior_Tree 项目可通过共享 Skill 软链接访问该文件。
- Next: 根据实际的端到端耗时和结果复核情况调整分流边界。

- Challenge: 让分流规则适用于使用 Sol 或 Astra 的主会话。
- Changes: 复杂任务和回退均交给当前主会话，沿用已选模型。
- Validation: `model-task-routing` 通过 `quick_validate.py`，复杂任务与回退规则均指向当前主会话。
- Next: 在不同主模型的会话中观察分流结果。

- Challenge: 支持通过全局 `AGENTS.md` 启用默认分流，省去在提示词中指定执行方。
- Changes: `model-task-routing` 支持自动匹配已启用默认分流的会话，保留用户明确要求的优先级，补充可直接输入的任务示例。
- Validation: Skill 校验通过。新会话已加载全局规则，脱敏报错示例自动调用 DeepSeek 成功。单文件修复示例自动发起子代理调用，独立验收通过，测试会话在 90 秒时超时，未取得最终回执。
- Next: 后续使用中观察子代理耗时和最终回执。
