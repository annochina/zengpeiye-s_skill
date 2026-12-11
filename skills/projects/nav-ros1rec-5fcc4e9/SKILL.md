---
name: nav-ros1rec-5fcc4e9
description: 项目专属 Skill：维护 Naviai ROS1 MCAP recorder 的录制、contract、ROS1 service、TUI、Docker 和远程部署流程；与 Observation GUI 和 Lerobot 转换 GUI 联调时使用。
---

# Nav ROS1 Recorder

## 项目范围

本项目是 ROS1 Noetic MCAP 录制系统，核心范围包括：

- `rivercap_ros1_suite`：录制 worker、controller、TUI、CLI 和 service。
- `rivercap_ros1_interfaces`：ROS1 service 接口定义。
- `mount/contracts`：由 YAML contract 驱动的 topic、消息类型、required 和最低频率配置。
- `scripts/`、`docker/`：构建、启动、部署和压力测试入口。

它与以下两个同级项目共同组成采集到转换链路：

- `/home/zhenpeiye/source/src/observationguilite-master`：Observation GUI 主源码，后续提到“可视化”默认指这个项目。
- `/home/zhenpeiye/source/src/observationguilite-master_delivery`：Observation GUI 交付版本；目录名带 `_delivery`，不能与主源码仓库混用。
- `../naviai-manip-lerobot-cleaner-convert-gui`：清理和 LeRobot 转换 GUI。

进入本项目时优先读取本 Skill；当前项目中的 `common/`、`domain/` 和本项目 Skill 目录均为软链接，分别指向统一共享库和 `~/.agents/skills/projects/nav-ros1rec-5fcc4e9`。不要自动套用另外两个项目的专属 Skill；需要跨项目联调时，再分别读取对应项目根目录下的专属 Skill。

## 远程主机约定

- `orin`：`naviai@192.168.217.100`。
- `pico`：`nav01@192.168.217.66`。

凭据不得写入 Skill、仓库、日志、提交信息或命令行参数。使用本机 SSH config、SSH key 或私有凭据管理器；连接失败时明确报告，不使用未经授权的本地替代主机。

## 标准工作流

1. 先确认当前仓库根目录，并加载 `.agents/skills/nav-ros1rec-5fcc4e9/SKILL.md`。
2. 修改 contract、topic 或 service 前，检查 GUI 端的调用约定和录制端的接口定义。
3. 保持录制状态机和服务语义：`/ncc_record_toggle` 用于开始/停止并保留，`/ncc_record_cancel` 用于取消并删除当前录制产物。
4. 构建或部署前优先使用 README 和 `scripts/` 中已有入口；区分本地 catkin、Docker、TUI 和 Service 模式。
5. 远程操作先做只读检查和 dry-run，再执行部署；不删除任务日志、转换日志或其他运行日志。
6. 对受影响的 ROS service、topic readiness、MCAP 输出和部署脚本执行聚焦验证。
7. 不要重复造轮子：新增功能前先检查仓库里是否已有类似实现，或到网上搜索成熟开源项目，把可复用的通用内容沉淀到 `common/`。

## 可视化路径环境契约

- 本地或远程部署都必须把 recorder 的绝对路径写入系统环境变量 `REMOTE_PROJECT_ROOT`，默认系统环境文件为 `/etc/environment`，可用 `NAV_ROS1REC_SYSTEM_ENV_FILE` 覆盖。
- Observation GUI 主源码按“进程环境 > 系统环境文件 > `remote_control.yaml`”读取 `REMOTE_PROJECT_ROOT`，并以它派生远程启动脚本、控制脚本、contract、录制目录和状态文件路径。
- 更新系统环境后，重新登录或重启 Observation GUI 容器，确保新的基准路径生效。
- 默认只检查和修改 `observationguilite-master` 主源码；只有用户明确要求发布或同步交付物时，才处理带 `_delivery` 后缀的交付版本。

## 跨项目边界

- GUI 负责采集控制和状态展示，录制器负责 ROS1 录制，转换项目负责清理和数据格式转换。
- 修改共享 contract、topic、service、路径或 metadata 时，必须检查三个项目的兼容性。
- 共享 Skill 位于 `/home/zhenpeiye/.agents/skills`，当前项目的 `common/` 和 `domain/` 通过软链接接入；本目录下的项目 Skill 保持项目专属。

## 版本与发布治理

本项目的版本管理目标是：任何发布都能回答“发布了什么、谁发布、何时发布、影响哪里、如何回滚”；任何版本都能定位到代码提交、构建产物、依赖、测试结果和审批记录。版本、分支、制品和部署状态必须形成同一条可审计证据链。

### 版本规则

- 正式版本统一使用 `MAJOR.MINOR.PATCH`，候选版本使用 `MAJOR.MINOR.PATCH-rc.N`。
- 破坏性修改（ROS service、topic、contract、配置契约或关键行为不兼容）升级 `MAJOR`。
- 向后兼容的新能力升级 `MINOR`。
- 缺陷修复、性能优化和兼容性增强升级 `PATCH`。
- 同一目标正式版本的验收只递增 `rc.N`；阻断问题修复后必须重新回到 `test` 完成回归，再生成下一个候选版本。
- 正式 tag（例如 `v1.8.0`）只允许落在 `main` 合并后的发布提交；候选 tag（例如 `v1.8.0-rc.1`）落在 `release/*`。

本仓库目前存在多个版本来源：两个 ROS `package.xml`、`scripts/build.sh` 的默认 Debian 版本和 Git tag 并未统一。不要假设它们已经是单一版本源，也不要只修改其中一个文件就宣称完成发版。首次版本治理应作为独立的 `chore` 提交，明确 canonical version source，以及 ROS 包版本、Debian 版本、镜像 tag 和 Git tag 的映射；在此之前，发布说明必须列出实际使用的每个版本值。

项目现有 `CHANGES.md` 作为 changelog 使用，不要无理由再创建第二份 `CHANGELOG.md`。每个发布版本必须有独立条目，记录行为变化、影响范围、验证结果和回滚目标，而不是只罗列文件名。

### 分支与环境

标准分支职责如下：

| 分支 | 职责 | 环境 |
| --- | --- | --- |
| `feature/*` | 新功能开发 | DEV |
| `fix/*` | 常规缺陷修复和测试阶段修复 | DEV/FAT |
| `dev` | 日常集成 | DEV |
| `test` | 联调、回归和验收 | FAT |
| `release/*` | 候选发布、预生产演练和必要修复 | FAT/PRE |
| `main` | 生产稳定基线 | PROD |
| `hotfix/*` | 生产紧急修复 | 临时验证后进入 PROD |

标准流转为：

```text
feature/* 或 fix/* -> dev -> test -> release/* -> main
hotfix/* -> main，并回灌 dev
```

治理要求：

- `main` 只接收 `release/*` 和 `hotfix/*`。
- `release/*` 只允许版本、changelog、发布配置和必要阻断修复。
- `test` 阶段发现的问题统一从 `fix/*` 修复，修复后先在 `test` 回归，再推进 release。
- DEV 之外的 FAT、PRE、PROD 不进行源码开发；交付机只接收已构建的镜像或 Debian 制品。
- 当前仓库已有 `source/*` 形式的运行或交付分支时，不要直接把它当成 `dev`、`test` 或 `main`；先确认其来源、保护规则和发布用途，不要通过改名掩盖分支职责。

## 提交规范

遵循 Conventional Commits：

```text
<type>(<scope>): <subject>

<body>

<footer>
```

- `subject` 使用祈使、具体描述，结尾不加句号，建议不超过 50 个字符；`body` 说明原因、行为差异和影响，建议每行不超过 72 个字符。
- 一个 commit 只表达一个逻辑变化。功能、重构、格式化、批量权限变化、依赖升级和发布准备必须分开。
- `feat` 通常对应 `MINOR`，`fix`、`perf` 和不改变外部行为的 `refactor` 通常对应 `PATCH`；`docs`、`test` 和普通 `chore` 是否升版必须按实际影响判断。
- 修改公开的 service、topic、contract、配置字段、默认值、镜像内容或部署入口时，commit body/footer 必须写明兼容性影响、迁移要求和验证范围；不兼容修改使用 `BREAKING CHANGE:`。
- 不把密码、Token、真实 `credentials.yaml`、私有 `.env`、SSH 私钥或含敏感值的日志放入 Git、commit message、Skill 或测试夹具。

推荐的提交主题示例：

```text
feat(security): protect deployment credentials
feat(build): add protected deb packaging
feat(monitoring): integrate topic clock diagnostics
feat(audio): add distinct diagnostic alerts
fix(storage): preserve recordings after upload failure
refactor(deploy): use packaged runtime dependencies
docs(release): document version evidence and rollback
```

## 当前工作区的提交策略

当工作区出现大量只改变 executable mode 的文件，或 `third_party/mcap` 混入大范围权限噪声时，不能直接执行 `git add . && git commit`；这会掩盖真实业务变更，降低审查、回滚和发布追踪的可靠性。

提交前必须：

1. 用 `git status --short`、`git diff --summary` 和 `git diff --check` 建立变更快照。
2. 对 `mode change` 逐项判断是否为误改。只有确认是误改后才能单独提交 `chore(repo): normalize accidental file modes`；不要自动覆盖用户有意设置的脚本执行权限。
3. 特别检查 `third_party/mcap` 是否只有权限变化；没有实质内容变化时，不应把它带入业务提交。
4. 用 `git add <path>`、`git add -p` 或等价的精确暂存方式按逻辑组装提交，禁止用 `git add .` 把未分类变化全部纳入。
5. 每个提交完成后检查 `git diff --cached --check`、暂存文件清单、commit diff 和对应测试结果。

对于一次同时包含凭据、打包、监测、音频、OSS 和部署变更的组合工作区，优先采用以下逻辑提交顺序；如实际 diff 证明两个边界不可分，再在 commit body 中明确说明耦合原因：

1. `chore(repo): normalize accidental file modes`：仅处理确认无业务意义的权限位变化，不包含代码内容。
2. `feat(security): protect deployment credentials`：凭据 YAML、读取与权限校验、初始化、远程传递和对应测试；不混入监测功能。
3. `feat(build): add protected deb packaging`：独立构建容器、Debian 打包、镜像依赖预装、安装校验、打包文档和测试。
4. `feat(monitoring): integrate topic clock diagnostics`：Topic 时间戳监测、Orin/Pico 时钟同步、配置、Service 生命周期、状态命令和对应测试。
5. `feat(audio): add distinct diagnostic alerts`：`sensor_error.wav`、`pico_orin_error.wav`、音频同步和调用逻辑及测试。
6. `fix(storage): harden MCAP OSS upload behavior`：OSS 配置读取、上传失败保留本地文件、取消行为、清单和上传测试；不要与音频告警混在一起。
7. `refactor(deploy): align remote deployment with packaged runtime`：镜像内容检查、依赖版本校验、旧监测服务清理、远程脚本适配和部署回归；如果凭据传递是该提交不可分的前置条件，必须在 body 交代依赖关系。
8. `chore(release): establish canonical version source`：只在版本映射和发布规则实际确定后提交版本源、构建 manifest 生成约定和 changelog 结构。
9. `docs(release): document release evidence and rollback`：补充发布流程、产物清单、checksum、测试结果和回滚目标；不要用文档提交掩盖尚未完成的版本治理。

## 发布证据与回滚

一次正式发布至少归档以下内容：

- 版本号和 Git tag。
- `CHANGES.md` 对应版本条目。
- 构建清单，例如 `build_manifest.json`。
- Debian、Docker 或其他实际交付制品的唯一标识和 SHA256。
- 完整 Git commit、分支、构建时间、依赖/镜像信息和测试结果。
- 发布环境、部署目标、审批记录和明确的上一稳定版本。

构建清单最小字段如下：

```json
{
  "version": "1.4.2",
  "git_commit": "<full-sha>",
  "git_branch": "release/<name>",
  "build_time": "<RFC3339>",
  "artifact_name": "<artifact>",
  "artifact_sha256": "<sha256>"
}
```

发布准入顺序：从 `dev` 推进 `test` 并完成回归，创建 `release/*`，更新 canonical version source 和 `CHANGES.md`，执行编译、测试、静态检查、安全扫描和制品构建，归档 manifest/checksum，合并 `main` 并打正式 tag，部署后验证 recorder、service、监测 topic、MCAP 输出和上传行为。任何一步缺少证据，都不能标记为正式发布。

回滚必须使用上一份已验证制品或版本 tag，不在 PROD 现场临时编译源码。回滚后要保留失败版本、部署时间、错误表现、回滚版本和验证结果，并将必要修复回灌 `dev`，避免主开发线再次引入同一问题。

## 变更专项门禁

- 修改 `mount/contracts`、ROS service/topic、状态 JSON、路径或 metadata 时，必须做跨项目影响分析，并检查 recorder、Observation GUI、转换 GUI、部署脚本和测试。
- 修改镜像或 Debian 打包时，必须同时验证镜像内容、实际架构、依赖版本、安装空间和运行时所需脚本；Debian 去除源码或符号只是交付保护，不得表述为密码学加密。
- 修改远程部署时，先只读检查和 dry-run，再进行实际部署；验证失败时保留部署日志，不删除任务日志、转换日志或录制产物。
- 修改凭据处理时，验证文件权限、空格密码原样传递、日志脱敏、容器只读挂载和旧配置迁移；不得为了测试把真实密码写入仓库。
- 新增监测 Topic 时，必须同步检查发布者唯一性、schema/version、超时语义、GUI 订阅、Service stop 清理、镜像打包和部署回归。
