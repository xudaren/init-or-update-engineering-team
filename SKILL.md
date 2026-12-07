---
name: init-or-update-construction-team
description: 当用户提到“初始化工程队”“更新工程队”“初始化或更新施工队”“同步施工队技能”“搭建施工队”，或要求一句话把工作空间的技能集合初始化、更新到最新时使用；在技能集合目录克隆或更新 sync-meta-skills 并运行它同步 create-skill 与 dynamic-soft-linking-skill，在本技能目录创建并确认 construction-team.json，再委托 dynamic-soft-linking-skill 按配置创建链接，产出更新后的技能集合与执行报告。不要用于单个技能的新建、修改或评审（用 create-skill），不要用于单个目录或单个文件的临时软链接（用 dynamic-soft-linking-skill），也不要用于单独同步元技能仓库（用 sync-meta-skills）
---

# init-or-update-construction-team

## 是什么

本技能把工作空间的施工队（工程队）技能集合同步到可直接加载的状态：先让元技能仓库就位，再由元技能同步、链接与配置把分散的技能目录组织进同一个技能集合；处理对象是技能集合的组成，不是单个技能的内容

| 要素 | 说明 |
| --- | --- |
| 输入 | 工作空间根（默认当前工作目录）与本技能所在的技能集合目录；用户对施工队配置文件来源的增删确认与持续维护 |
| 输出 | 技能集合目录下更新到 main 最新提交的 sync-meta-skills、create-skill 与 dynamic-soft-linking-skill；本技能目录下的 `construction-team.json`；目的目录 `<工作空间根>/.claude/skills` 下按配置创建的技能目录链接（含集合内技能与外部技能）；含仓库版本与链接计数的执行报告 |
| 角色 | 使用者负责持续维护配置文件并验收结果；执行 Agent 负责仓库同步、配置生成与委托链接 |
| 调用方式 | 模型按 description 自动触发；运行时支持时，用户也可显式输入 `/init-or-update-construction-team` 调用 |
| 工具/资源 | git；Python 3.7+；`<技能集合目录>/sync-meta-skills/SKILL.md`（步骤 3 委托执行的技能定义）；`<技能集合目录>/dynamic-soft-linking-skill/SKILL.md`（步骤 5 委托执行的技能定义）；无本技能自有脚本或资源 |
| 状态 | 环境已确认 → sync-meta-skills 已同步 → 元技能已同步 → 配置已确认 → 链接已创建 → 复核通过 → 已交付 |

**连接关系**：工作空间根 + 技能集合目录 → 集合目录克隆或更新 sync-meta-skills → 运行 sync-meta-skills 同步 create-skill 与 dynamic-soft-linking-skill → 创建或确认本技能目录下的 `construction-team.json` → 委托 dynamic-soft-linking-skill 按配置把技能链接到 `<工作空间根>/.claude/skills` → 复核并交付；配置文件由使用者持续维护，是施工队组成与链接执行之间的唯一契约

## 为什么

帮使用 Agent 优先工作空间的开发与协作人员，在新工作空间首次搭建或日常迭代时，用一句话把施工队技能来源同步到可加载状态

- **场景**：新建项目工作空间后首次组装施工队，或团队技能仓库与元技能更新后需要把技能集合拉到最新时
- **问题**：克隆或更新元技能仓库、准备软链接配置、再调用链接技能分散在多次操作里；漏更新、配置路径写错或漏链接时，技能触发不到或加载到旧版本
- **价值**：可预测（同一配置得到同一批技能链接）、可复用（配置即施工队定义）、触发一致（元技能来源与工作空间约定保持一致）

## 怎么做

### 流程

按顺序执行；每一步的验收条件全部满足才能进入下一步；不满足时按本步转向条件与全局转向规则处理

| 运转步骤（Guides） | 做什么（Action） | 验收条件（Sensors） | 转向条件（Steering） |
| --- | --- | --- | --- |
| 1. 确认工作空间、集合目录与运行环境 | 以当前工作目录为工作空间根并解析为绝对路径（用户显式给出时以用户为准）；以本次加载 `SKILL.md` 的目录为本技能目录并解析为绝对路径；确认本技能目录的上级（技能集合目录）的上级与工作空间根相同；目的目录固定为 `<工作空间根>/.claude/skills`，不存在时创建；运行 `git --version` 与 `python --version`，确认 Python ≥3.7 | 工作空间根与本技能目录均为绝对路径；本技能目录含 `SKILL.md`；技能集合目录的上级解析后等于工作空间根；目的目录存在且为目录；目的目录名为 `skills`、其上级目录名为 `.claude` 且 `.claude` 的上级解析后等于工作空间根；目的目录与技能集合目录不是同一路径；两条版本命令退出码均为 0；Python 主版本号 ≥3.7 | 通过→2；目录关系不满足→停止并说明需在工作空间根运行且本技能位于 `<工作空间根>/<集合>/<技能>`（异常终止）；用户给出正确工作空间根后重新确认（修正） |
| 2. 克隆或更新 sync-meta-skills | 目标目录固定为 `<技能集合目录>/sync-meta-skills`。不存在或为空目录时 `git clone --branch main https://github.com/xudaren/sync-meta-skills.git <目标目录>`；已存在且含 `.git` 时先确认 `git status --porcelain` 输出为空，不干净则停止；当前分支不是 main 时 `git checkout main`；再 `git fetch origin main` 与 `git merge --ff-only origin/main`；目标目录非空且不是 git 仓库时停止 | 目标目录存在且含 `SKILL.md`；`git -C <目标目录> rev-parse HEAD` 与 `git -C <目标目录> rev-parse origin/main` 输出一致；操作后 `git status --porcelain` 输出为空 | 通过→3；克隆或更新失败、非 fast-forward、目标非 git 仓库→停止并报告仓库、命令输出与原因（异常终止）；网络等临时失败→按全局重试规则换法重跑（重试） |
| 3. 运行 sync-meta-skills 技能 | 定位 `<技能集合目录>/sync-meta-skills/SKILL.md`；优先用运行时 Skill 工具调用 `sync-meta-skills`，不可用时按该文件流程执行；保持其默认仓库清单（create-skill、dynamic-soft-linking-skill）与默认目标目录（其技能目录的上级，即本技能的集合目录）；Windows 上 dynamic-soft-linking-skill 因路径过长克隆失败时，获得用户同意后清空该半克隆目录，并为本次重跑启用 `core.longpaths` 后按其重试规则只重跑该仓库一次 | sync-meta-skills 执行到其流程的“已校验并交付”状态；其报告失败计数与冲突计数均为 0；`<技能集合目录>/create-skill/SKILL.md` 与 `<技能集合目录>/dynamic-soft-linking-skill/SKILL.md` 均存在；两个仓库 `git rev-parse HEAD` 输出非空且与 `git rev-parse origin/main` 一致 | 通过→4；单个仓库失败→按 sync-meta-skills 的重试规则用 `--repo` 只重跑失败项一次；仍失败或出现冲突→停止并列出失败仓库、原因与所需人工决策（异常终止） |
| 4. 创建或确认施工队配置 | 固定配置为 `<本技能目录>/construction-team.json`。不存在时扫描技能集合目录的 `*/SKILL.md` 与工作空间根下 `*/skills/*/SKILL.md`、`*/meta-skills/*/SKILL.md`、`*/SKILL.md`，排除隐藏目录、集合目录自身、`.claude`、依赖目录与位于目的目录内的候选；按配置目录换算相对路径后写入 `destination: "../../.claude/skills"`、`source_base: "config"` 与 `sources`（自身目录写 `.`、集合内同级技能写 `../<名>`、一级子仓库技能写 `../../<仓库>/skills/<名>` 或 `../../<仓库>/meta-skills/<名>`、仓库根技能写 `../../<仓库>`）；写入前检查目的目录同名项，存在且不指向对应源的列入冲突清单；写入后向用户展示文件、来源清单与冲突清单，提醒用户持续维护该文件（技能增删后同步更新），并等待明确确认。已存在时读取并展示摘要与同样的维护提醒，列出未收录的新发现目录、已失效来源与目的目录冲突，仅在用户同意后追加或删除 | 配置文件存在且 JSON 可解析；`destination` 值为 `../../.claude/skills`；`sources` 为非空数组，每项解析后为目的目录之外、含 `SKILL.md` 的已存在目录；目的目录同名冲突计数为 0；新建或修改配置后用户已明确同意（如回复“确认”“可以”“继续”）；沿用未修改的既有配置时摘要、维护提醒与冲突检查已展示 | 通过→5；用户要求修改→按意见改配置后重新确认（修正）；`sources` 为空或用户无法提供至少 1 个技能目录→修正配置，仍无法满足则停止并请用户给出目录（异常终止）；目的目录存在无法处理的同名冲突→停止并列出冲突路径与处理建议（异常终止） |
| 5. 执行 dynamic-soft-linking-skill | 定位 `<技能集合目录>/dynamic-soft-linking-skill/SKILL.md`；优先用运行时 Skill 工具调用 `dynamic-soft-linking-skill`，不可用时按其流程执行；把 `construction-team.json` 的绝对路径作为使用者指定的配置传入，由其完成校验、预演、创建与复核 | 该技能执行到其流程的“已交付”状态；其最终报告失败计数为 0；链接总数与配置 `sources` 条目数一致 | 通过→6；配置校验失败→按反馈修改配置并在重新确认后重跑（修正）；创建失败或存在冲突→停止并列出失败项与原因（异常终止） |
| 6. 复核与交付 | 读取第 5 步复核输出；检查目的目录下配置中每个 `sources` 名称均存在，抽查 1 个链接解析到对应源目录；汇总 sync-meta-skills、create-skill、dynamic-soft-linking-skill 的 HEAD 短哈希、配置绝对路径、链接总数、跳过与失败计数、父仓库子模块指针是否有变化 | 复核创建计数为 0、失败计数为 0；目的目录下每个配置名称均存在；抽查链接的解析路径等于源目录绝对路径；报告含仓库版本、配置路径、链接计数、失败项与子模块指针提示 5 类信息 | 通过→正常终止；复核不符→定位对应链接或配置项并最小修正后复验（修正）；无法修正→异常终止并列出问题项 |

**全局转向规则**：正常终止=元技能仓库 HEAD 与 origin/main 一致、配置已确认、链接复核失败计数为 0 且报告已交付，结束；异常终止=工作空间根或技能目录无法确定、git 或 Python 3.7+ 不可用、目标目录被非 git 内容占用、拉取无法 fast-forward、用户无法提供有效配置、链接创建失败时，停止并列出待确认问题、已执行项与失败原因；重试=克隆或拉取因网络等临时原因失败且有明确新假设时，换法重试并重新验收；修正=配置校验、预演或复核结果与预期不符且问题明确时，只做最小修正后重验；升级=同一问题连续 3 轮修正仍不通过时，停止并报告阻塞原因、已尝试方案与需用户决策的事项

### 约束

- 不得加载或写入全局 skills、全局配置；所需技能与资源只能来自当前工作空间
- 不得覆盖、删除或替换目的目录或技能集合目录下不是本流程创建的内容；sync-meta-skills 目标目录非空且不是 git 仓库时必须停止
- 不得在用户未明确确认新建或修改后的配置文件时执行真实链接创建
- 不得把 `construction-team.json` 写到本技能目录之外；该文件必须与 `SKILL.md` 同目录并原位维护
- 不得把目的目录内部或与其互为祖先、后代的目录写入 `sources`
- 不得手工创建、复制、移动、删除或重命名技能目录与链接；仅本流程克隆失败产生且经用户明确同意清理的半克隆目录可以清空
- create-skill 与 dynamic-soft-linking-skill 只由 sync-meta-skills 同步；链接只由 dynamic-soft-linking-skill 创建
- 不得对任何仓库执行 `git commit`、`git push`、`git reset` 或清理操作；只允许 clone、fetch、必要的 checkout main 与 `merge --ff-only`
- 不得修改三个元技能仓库中由 origin/main 快进之外的内容
- 运行环境必须提供 git 与 Python 3.7+；缺失时必须停止，不得改用其他下载或链接方式
- 不得写入密钥、Token 或真实个人信息

### 规则

- 工作空间根取当前工作目录（用户显式给出时以用户为准）；本技能目录取本次加载 `SKILL.md` 的目录；技能集合目录取其上级；目的目录固定为 `<工作空间根>/.claude/skills`；配置内相对路径以配置文件所在目录为基准，报告一律使用绝对路径
- 本技能目录必须位于工作空间根下第二层（`<工作空间根>/<集合>/<技能>`）；目的目录固定为 `<工作空间根>/.claude/skills`（上级目录名为 `.claude`，`.claude` 的上级为工作空间根），且目的目录与技能集合目录不得相同；不满足时停止并说明正确摆放位置
- 元技能仓库固定处理顺序：sync-meta-skills（本技能直接克隆或更新，URL `https://github.com/xudaren/sync-meta-skills.git`）→ 由 sync-meta-skills 同步 create-skill 与 dynamic-soft-linking-skill；分支固定为 main，目标目录名取仓库名
- 已存在仓库更新成功以 HEAD 与 origin/main 指向同一提交为准；存在未提交修改、非 fast-forward 或分支切换失败时停止，不覆盖本地内容
- 配置文件固定为与本技能 `SKILL.md` 同目录的 `construction-team.json`；顶层只允许 `destination`、`sources`、`source_base`，`destination` 固定 `../../.claude/skills`，`source_base` 固定 `config`
- 配置内路径按配置目录换算：自身目录写 `.`、集合内同级技能写 `../<名>`、一级子仓库技能写 `../../<仓库>/skills/<名>` 或 `../../<仓库>/meta-skills/<名>`、仓库根技能写 `../../<仓库>`；所有源目录必须位于目的目录之外
- 自动发现范围只到技能集合目录的 `*/SKILL.md` 与工作空间根下 `*/skills/*/SKILL.md`、`*/meta-skills/*/SKILL.md`、`*/SKILL.md`，排除隐藏目录、集合目录自身、`.claude`、`node_modules`、`.venv`、`target`、`__pycache__` 与目的目录内候选；同名候选（不区分大小写）只保留 1 个并提示用户，需要并存时用 `name` 区分
- 已存在的配置不覆盖；该文件由使用者持续维护，本技能只按用户同意增删条目，保留其余条目、顺序与 `name`；后续运行直接复用该文件
- `sources` 中的每个目录在进入链接执行前必须存在、包含 `SKILL.md` 且位于目的目录之外；不满足时先修正配置
- 目的目录已存在同名项且不指向对应源时视为冲突，不覆盖、不跳过；列出路径并由用户处理后再执行
- Windows 上元技能仓库因路径过长克隆失败时，仅在确认目标目录是本次流程产生的半克隆目录且用户同意清空后，为本次命令设置 `GIT_CONFIG_COUNT=1`、`GIT_CONFIG_KEY_0=core.longpaths`、`GIT_CONFIG_VALUE_0=true` 并重跑该仓库一次；仍失败则停止
- 报告中的版本、链接计数与链接类型逐项取自命令或技能输出，不根据配置推断
- 执行结束不提交任何 git 变更；父仓库以子模块跟踪元技能目录时，报告提醒子模块指针已变化