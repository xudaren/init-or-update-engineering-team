---
name: init-or-update-engineering-team
description: 当用户提到“初始化工程队”“更新工程队”“初始化或更新工程队”“同步工程队技能”“搭建工程队”“把技能集合更新到最新”，或要求把工作空间技能集合初始化、更新到最新时使用；在本技能同级目录维护 sync-meta-skills 并运行它同步元技能，同级目录在 git 工作树内用 git subtree add/pull 更新到上游 main，否则独立 clone 后快进；再检查本技能目录的 dynamic-soft-linking 配置，满足时委托 dynamic-soft-linking-skill 创建链接并交付报告，缺失时创建空模板并升级提醒使用者填写后继续。不要用于单个技能的新建、修改或评审（用 create-skill），不要用于单个目录或单个文件的临时软链接（用 dynamic-soft-linking-skill），也不要用于单独同步元技能仓库（用 sync-meta-skills）
---

# init-or-update-engineering-team

## 是什么

本技能把工作空间的工程队技能集合同步到可直接加载的状态：先让元技能仓库以宿主仓库 subtree 或独立克隆的方式就位，再由元技能同步与配置驱动链接把技能目录组织进同一个技能集合；处理对象是技能集合的组成，不是单个技能的内容

| 要素 | 说明 |
| --- | --- |
| 输入 | 工作空间根（默认当前工作目录）；本技能目录及其同级目录；宿主 git 仓库（可能不存在）；本技能目录下的 `engineering-team.json`（可能尚不存在） |
| 输出 | 同级目录下更新到上游 main 最新的 sync-meta-skills（subtree 或独立克隆）、create-skill 与 dynamic-soft-linking-skill；本技能目录下的 `engineering-team.json`（缺失时创建空模板，存在时原样复用）；配置 `destination` 下由 dynamic-soft-linking-skill 创建的链接；含维护方式、仓库版本、配置路径、目的目录、链接计数与配置维护提醒的执行报告 |
| 角色 | 使用者提出请求并填写、持续维护配置文件；执行 Agent 负责仓库同步、配置检查或创建与委托链接 |
| 调用方式 | 模型按 description 自动触发；运行时支持时，用户也可显式输入 `/init-or-update-engineering-team` 调用 |
| 工具/资源 | git 2.x（同级目录在 git 工作树内时需含 git subtree）；Python 3.7+；`<同级目录>/sync-meta-skills/SKILL.md`、`<同级目录>/dynamic-soft-linking-skill/SKILL.md`；无本技能自有脚本或资源 |
| 状态 | 环境已确认 → sync-meta-skills 已更新 → 元技能已同步 → 配置已确认（新建时等待使用者填写） → 链接已创建 → 复核通过 → 已交付 |

**连接关系**：工作空间根 + 同级目录 → 按同级目录的 git 归属选择 subtree 或独立克隆并更新 sync-meta-skills → 运行 sync-meta-skills 同步 create-skill 与 dynamic-soft-linking-skill → 检查本技能目录下的 `engineering-team.json`（缺失则创建空模板并暂停等待使用者填写）→ 委托 dynamic-soft-linking-skill 按配置创建链接 → 复核并交付；配置文件是使用者维护的工程队组成与链接执行之间的唯一契约

## 为什么

帮使用 Agent 工作空间的开发与协作人员，在新工作空间首次搭建或日常迭代时，用一句话把工程队技能来源同步到可加载状态

- **场景**：新建项目工作空间后首次组装工程队，或团队技能仓库与元技能更新后需要把技能集合拉到最新时
- **问题**：克隆或更新元技能仓库、准备软链接配置、再调用链接技能分散在多次操作里；配置由 Agent 猜写时容易写错来源或混淆目的目录与源目录；漏更新或漏链接时，技能触发不到或加载到旧版本；宿主不干净或克隆位置错误会让元技能版本失准
- **价值**：可预测（同一配置得到同一批技能链接）、可追溯（subtree 模式随宿主仓库提交）、可复用（配置即工程队定义，既有配置不被改写）

## 怎么做

### 流程

按顺序执行；每一步的验收条件全部满足才能进入下一步；不满足时按本步转向条件与全局转向规则处理

| 运转步骤（Guides） | 做什么（Action） | 验收条件（Sensors） | 转向条件（Steering） |
| --- | --- | --- | --- |
| 1. 确认工作空间、技能目录与运行环境 | 以当前工作目录为工作空间根并解析为绝对路径（用户显式给出时以用户为准）；以本次加载 `SKILL.md` 的路径解析符号链接后的真实目录为本技能目录；以本技能目录的上级为同级目录；运行 `git --version` 与 `python --version`，确认 Python ≥3.7 | 工作空间根与本技能目录均为真实绝对路径；本技能目录含 `SKILL.md`；同级目录存在且为目录；两条版本命令退出码均为 0；Python 主版本号 ≥3.7 | 通过→2；本技能目录或 `SKILL.md` 无法确定→停止并列出待确认路径（异常终止）；git 或 Python 缺失、Python 低于 3.7→停止并说明依赖（异常终止） |
| 2. 克隆或更新 sync-meta-skills | 目标目录固定为 `<同级目录>/sync-meta-skills`，URL 固定为 `https://github.com/xudaren/sync-meta-skills.git`。宿主仓库根 `<宿主根>` 取 `git -C <同级目录> rev-parse --show-toplevel`；前缀 `<前缀>` 取同级目录 `--show-prefix` 输出拼接 `sync-meta-skills`（正斜杠）。目标不存在：有宿主时 `git -C <宿主根> subtree add --prefix=<前缀> --squash <URL> main`，否则 `git clone --branch main <URL> <目标目录>`。目标存在且为空目录：无宿主直接 clone，有宿主先 `rmdir <目标目录>` 再 add。目标存在且自身就是 git 仓库根：校验 origin 等于固定 URL，非 main 先 `git checkout main`，再 `git pull --ff-only origin main`。目标存在且位于宿主工作树：确认 HEAD 可解析且 `git -C <宿主根> ls-tree -r --name-only HEAD -- <前缀>` 输出非空后，运行 `git -C <宿主根> subtree pull --prefix=<前缀> --squash <URL> main`。subtree 执行前要求 `git -C <宿主根> status --porcelain --untracked-files=no` 为空且 `git config user.name`、`user.email` 非空；冲突或失败不自动解决 | 维护模式已判定并在回复中展示；目标目录存在且含 `SKILL.md`；subtree 模式：执行前已跟踪改动为空、身份字段非空、pull 前 HEAD 与 `<前缀>` 跟踪检查通过、命令退出码 0，执行后 `git fetch <URL> main` 退出码 0 且 `rev-parse “HEAD:<前缀>”` 与 `rev-parse “FETCH_HEAD^{tree}”` 输出一致；clone 模式：origin URL 等于固定 URL，HEAD 与 origin/main 输出一致 | 通过→3；宿主有已跟踪改动，或 `user.name`/`user.email` 缺失→停止并请使用者提交或暂存、配置 git 身份后重跑（升级）；目标非空、不是仓库且无宿主，或 `<前缀>` 有内容但 HEAD 未跟踪→停止并列出路径与所需人工决策（异常终止）；subtree 冲突或失败、git subtree 不可用、origin 不符、非 fast-forward→停止并报告命令、输出与冲突文件（异常终止）；网络等临时失败→按全局重试规则换法重跑（重试） |
| 3. 运行 sync-meta-skills 技能 | 定位 `<同级目录>/sync-meta-skills/SKILL.md`；优先用运行时 Skill 工具调用 `sync-meta-skills`，不可用时按该文件流程执行；不额外传参，沿用其默认仓库清单与默认目标目录（其技能目录的上级，即本技能的同级目录）；Windows 上 dynamic-soft-linking-skill 因路径过长克隆失败时，获得用户同意后清空该半克隆目录，启用 `core.longpaths` 后按其重试规则只重跑一次 | sync-meta-skills 执行到其流程的“已校验并交付”状态；其报告失败计数与冲突计数均为 0；`<同级目录>/create-skill/SKILL.md` 与 `<同级目录>/dynamic-soft-linking-skill/SKILL.md` 均存在；两个仓库 `git rev-parse HEAD` 输出非空且与 `git rev-parse origin/main` 一致 | 通过→4；单个仓库失败→按 sync-meta-skills 的重试规则用 `--repo` 只重跑失败项一次；仍失败或出现冲突→停止并列出失败仓库、原因与所需人工决策（异常终止） |
| 4. 检查或创建链接配置 | 固定配置为 `<本技能目录>/engineering-team.json`。存在时读取并解析 JSON，核对 `destination` 为非空字符串、`sources` 为非空数组，不修改文件内容；不存在时创建空配置：`destination` 默认写 `<工作空间根>/.claude/skills` 的绝对路径（正斜杠），`source_base` 写 `config`，`sources` 写空数组，文件用 UTF-8 编码并复读校验 | 配置文件存在且 JSON 可解析；存在时 `destination` 为非空字符串、`sources` 为非空数组；新建时文件含 `destination`、`source_base`、`sources` 三个顶层字段，`destination` 为非空字符串，`source_base` 为 `config`，`sources` 为空数组；配置路径、目的目录与下一步已在回复中展示 | 通过→5；文件存在但 JSON 不可解析、`destination` 或 `sources` 不满足→停止并列出出错字段与改法，等使用者修正后从本步重跑（升级）；文件不存在且空配置写入失败→停止并列出失败路径（异常终止）；文件不存在且空配置创建成功→停止并提醒使用者按实际情况填写 `destination` 与 `sources`（至少 1 个含 `SKILL.md` 的技能目录，且位于目的目录之外），填写后回复继续，确认后从本步重跑（升级） |
| 5. 执行 dynamic-soft-linking-skill | 定位 `<同级目录>/dynamic-soft-linking-skill/SKILL.md`；优先用运行时 Skill 工具调用 `dynamic-soft-linking-skill`，不可用时按其流程执行；把 `engineering-team.json` 的绝对路径作为使用者指定的配置传入，由其完成校验、预演、创建与复核 | 该技能执行到其流程的“已交付”状态；其最终报告失败计数为 0；链接总数与配置 `sources` 条目数一致 | 通过→6；配置校验失败→停止并列出出错字段与改法，修正后重跑本步（升级）；创建失败或存在冲突→停止并列出失败项与原因（异常终止） |
| 6. 复核与交付 | 读取第 5 步复核输出；按配置的 `destination` 检查每个 `sources` 的链接名均存在，抽查 1 个链接解析到对应源目录；汇总 sync-meta-skills 的维护方式与版本（subtree 模式：宿主仓库根、`<前缀>`、宿主 HEAD 与上游树哈希；clone 模式：HEAD 与 origin/main）、create-skill 与 dynamic-soft-linking-skill 的 HEAD 短哈希、配置绝对路径、目的目录绝对路径、链接总数、跳过与失败计数；subtree 模式下运行 `git -C <宿主根> status --porcelain --untracked-files=no` 确认无已跟踪改动；工作空间根是 git 仓库时，运行 `git -C <工作空间根> status --short` 并记录与 `sources` 和 `<前缀>` 相关的条目；报告末尾附 `engineering-team.json` 的持续维护提醒（技能增删或本技能目录移动后同步更新） | 复核创建计数为 0、失败计数为 0；目的目录下每个配置链接名均存在；抽查链接的解析路径等于源目录绝对路径；报告含维护方式与版本、配置路径、目的目录、链接计数与维护提醒 5 类信息；subtree 模式下宿主已跟踪改动为空；工作空间根是 git 仓库时，`git status --short` 退出码为 0 且相关条目已记录 | 通过→正常终止；复核不符→定位对应链接或配置项并最小修正后复验（修正）；无法修正→异常终止并列出问题项 |

**全局转向规则**：正常终止=subtree 模式下 `<前缀>` 树与上游 main 树一致（clone 模式下 HEAD 与 origin/main 一致）、配置通过检查、链接复核失败计数为 0 且报告已交付，结束；异常终止=工作空间根、技能目录、同级目录或宿主无法确定，git 2.x（含 subtree）或 Python 3.7+ 不可用，目标目录非空、不是 git 仓库且不属于宿主工作树、`<前缀>` 有内容但未被 HEAD 跟踪、origin 不符、subtree 冲突或失败、拉取无法 fast-forward、空配置写入失败，或链接创建失败时，停止并列出待确认问题、已执行项与失败原因；重试=克隆、拉取或 subtree 操作因网络等临时原因失败且有明确新假设时，换法重试并重新验收；修正=配置校验、预演或复核结果与预期不符且问题明确时，只做最小修正后重验；升级=宿主仓库有已跟踪改动或 git 身份缺失需使用者先处理，新建空配置后需使用者按实际情况填写，或同一问题连续 3 轮修正仍不通过时，停止并报告配置路径、待填写字段、已尝试方案与需用户决策的事项，待使用者完成配置或决策后从对应步骤重新进入

### 约束

- 不得加载或写入全局 skills、全局配置；所需技能与资源只能来自当前工作空间
- 不得覆盖、删除或替换目的目录或同级目录下不是本流程创建的内容；sync-meta-skills 目标目录非空、不是 git 仓库且无宿主仓库时必须停止，独立克隆的 origin 与固定 URL 不符时同样停止
- 不得修改既有的 `engineering-team.json`；该文件由使用者持续维护，本技能只在文件缺失时创建空配置，配置无效时只报告并要求使用者修正
- 不得把 `engineering-team.json` 写到本技能目录之外；该文件必须与 `SKILL.md` 同目录
- 不得在配置文件 `sources` 为空或配置检查未通过时执行 dynamic-soft-linking-skill；空配置创建后必须停下等待使用者填写
- 不得由本技能自行填写或猜测 `sources` 的来源清单；空配置的默认 `destination` 只是占位，由使用者按实际情况修改
- 不得手工创建、复制、移动、删除或重命名技能目录与链接；仅本流程克隆失败产生且经用户明确同意清理的半克隆目录，以及 subtree add 前确认为空的目标目录可以删除
- create-skill 与 dynamic-soft-linking-skill 只由 sync-meta-skills 同步；链接只由 dynamic-soft-linking-skill 创建
- 不得执行 `git push`、`git reset`、`git clean`、`git merge`、`git rebase` 或 `git stash`；只允许 clone、fetch、必要的 checkout main、独立克隆的 `pull --ff-only`，以及宿主仓库内的 `git subtree add/pull --squash` 及其自动产生的提交
- 不得覆盖本地未提交改动；宿主有已跟踪改动、git 身份缺失或 `<前缀>` 未被 HEAD 跟踪时不得执行 subtree 操作；fast-forward 失败或 subtree 冲突时必须停止并报告，不得代使用者暂存或提交其改动，也不得解决冲突或改用 merge、rebase、强制方式继续
- 不得把宿主仓库内已被 HEAD 跟踪的 `<前缀>` 改为独立克隆，也不得把已存在的独立克隆自动转换为 subtree；不匹配时停止并交由使用者决定
- 运行环境必须提供 git 2.x（宿主仓库内维护时含 git subtree）与 Python 3.7+；缺失时必须停止，不得改用其他下载、链接或更新方式
- 不得写入密钥、Token 或真实个人信息

### 规则

- 工作空间根取当前工作目录（用户显式给出时以用户为准）；本技能目录取加载 `SKILL.md` 的路径解析符号链接后的真实绝对目录；同级目录为本技能目录的上级；报告一律使用绝对路径
- 维护方式按同级目录的 git 归属决定：`rev-parse --show-toplevel` 成功且目标不是独立仓库时用 subtree，否则用独立 clone；已存在的模式不自动转换
- subtree add 用于目标缺失或为空目录且存在宿主，pull 用于目标已存在且 `<前缀>` 已被 HEAD 跟踪，两者都使用 `--squash`；`<宿主根>` 与 `<前缀>` 的取法见流程第 2 步
- subtree 操作前宿主已跟踪文件必须无改动且 `user.name`、`user.email` 非空；不满足时停止，不代使用者提交、暂存或配置身份
- 验收基准：subtree 模式比较 `HEAD:<前缀>` 与 `FETCH_HEAD^{tree}` 的树哈希，clone 模式比较 HEAD 与 origin/main；不根据本地提交数量或分支名推断
- 配置文件固定为与本技能 `SKILL.md` 同目录的 `engineering-team.json`；新配置顶层只写 `destination`、`sources`、`source_base`，`source_base` 固定 `config`；`destination` 默认写 `<工作空间根>/.claude/skills` 的绝对路径（正斜杠），作为占位
- 空配置即 `sources` 为空数组的模板，只保证顶层字段可解析，补齐至少 1 个有效来源前不能通过 dynamic-soft-linking-skill 的校验；创建后只展示内容与填写要求，不执行链接；使用者确认后从配置检查步骤进入
- 配置检查以 `destination` 为非空字符串、`sources` 为非空数组为准；更细的路径存在性、重名与递归检查由 dynamic-soft-linking-skill 在其校验与预演阶段完成，本技能不重复实现
- 配置文件由使用者持续维护：本技能只在缺失时创建空模板，已存在时原样复用，不覆盖、不追加、不删除；配置无效时在报告中提示字段与改法，由使用者修正后重跑
- 调用 dynamic-soft-linking-skill 时必须传入配置绝对路径；其报告中的平台、目的目录、链接总数与各项计数逐项取自其输出，本技能不根据配置推断
- 报告中的维护方式、仓库版本、链接计数与配置路径逐项取自命令或技能输出，不根据配置推断