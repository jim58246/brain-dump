# brain-dump + voiceprint 设计文档

日期：2026-11-30（修订 2026-12-01，吸收 builder check 裁决）
状态：待用户批准
规模：两个全局 Claude Code skill（纯指令 + 一个辅助脚本，无服务端）
工作目录：`~/03_dev/01_ws/brain-dump/`（本文件所在 repo）

## 意图与为什么

用户在某个工作"实在无法完成"的时刻（被阻塞、context 耗尽、被迫中断、主动暂搁），把当前任务的**心智现场**转储为一份**纯人类文档**。未来重新拾起这件事时，这份文档的目标是**尽最大可能完整且快速地还原用户大脑中的上下文**——还原"现场"，还原"思路"。

与业界 handoff 类 skill（mattpocock/skills@handoff 等）的本质区别：handoff 是 agent→agent 的标准化交接（机读、结构化、面向立即接力）；brain-dump 是 **brain→brain** 的个人化现场——读者只有一个人：几周后的用户自己。文档第一使命是恢复**人的心智模型**：为什么做、思路走到哪、试过什么为什么放弃、卡在哪、当时怎么判断的。

核心设计原则（来自记忆研究的编码特异性原则）：**人用自己的原话编码的信息，将来用同样的原话最容易召回**。因此本文档系统的核心机制是**提取而非生成**——保留用户在对话中亲手打出的原话（判断句、卡点表达、思路转折、比喻），Claude 只负责编排位置，不负责改写措辞。AI 按模板"洗"出来的书面语恰恰会抹掉这些回忆线索。

## 目标 / 非目标 / 反目标

**目标**
- `brain-dump`：产出"写给未来自己"的现场文档；语言风格贴近用户本人（原话优先 + voiceprint 校准）
- `voiceprint`：从用户历史亲手输入中提取并维护一份持久"语言指纹"（手工触发、低频运行），供 brain-dump 消费

**非目标**
- 不服务 agent 接手：不写机读优化段（如 mattpocock handoff 的 "suggested skills"）
- 不做自动触发：两个 skill 均仅手动调用
- voiceprint 不接全局 CLAUDE.md、不向 brain-dump 之外的场景广播（用户 2026-12-01 拍板：消费关系仅限 brain-dump）
- 不维护跨会话任务状态库（无看板/TaskList 功能）；文档之间互不联动
- 不做云端同步；一切产物留在本机

**反目标（出现即失败）**
- 文档读起来像 AI 总结（风格污染 = 拾起时唤起失败）
- 用户原话被改写成书面语（线索丢失）
- voiceprint 语料混入 AI 生成内容（指纹从根上失真——宁少勿污染）

## 约束（用户已拍板的决策）

| 决策点 | 结论 |
|---|---|
| 触发方式 | **仅手动**：`/brain-dump`、`/voiceprint`，两个 SKILL.md 均设 `disable-model-invocation: true` |
| 文档归宿 | **运行时询问用户**，默认项目内 `<project>/docs/braindumps/YYYY-MM-DD-<slug>.md`；写盘时自动确保该目录进入项目 `.gitignore`（文档含个人原话与死因，push 即事实上的云同步，违背"留在本机"） |
| 依赖关系 | brain-dump **内部消费** voiceprint 的输出（指纹文件）；voiceprint 手工触发、低频运行，不随 brain-dump 重跑 |
| 指纹新鲜度 | brain-dump 读指纹时检查提取时间，落后超过阈值（默认 30 天）→ **提醒**用户可先跑 `/voiceprint` 更新，由用户选择"先更新"或"用旧指纹继续"，**不阻塞** |
| 语言 | 文档跟随用户（中文为主）；skill 内部指令可英文 |
| 数据源边界 | 见下节，仅约束**风格语料**（原话）；事实重建另见 brain-dump 章节 |
| 隐私 | 一切产物留在本机；指纹存真身 repo（git 版本化，仅本机与用户自己的远端） |
| 部署位置 | 真身 git repo `01_ws/brain-dump/`、`01_ws/voiceprint/`，**symlink 部署**到 `~/.claude/skills/`（既有惯例：clean-directory、high-performance-cpp-design 同款） |

## 数据源边界（builder check 实测后修订）

**风格语料（原话）来源，仅两类：**

1. **Claude Code 会话 JSONL**（`~/.claude/projects/<path-slug>/*.jsonl`，实测 41 会话 / 40MB，typed 语料约 190 条 / 17KB）
   - 判定规则：新版字段 `origin:{kind:"human"}` 优先；fallback `promptSource=="typed"` 或 `promptSource=="queued"` 且 `turnOrigin=="human"`（queued 是用户在 agent 运行中排队输入的真话，恰恰最口语化——**纳入**）；`turnOrigin=="human"` 作兜底
   - 自然排除：`tool_result`、`system`、`sdk`、`isMeta` 行（skill 展开等机械内容无上述标记）、`queue-operation` 等簿记事件
   - 预处理：剥离 typed 消息中混入的 `<command-name>` 等 XML 包装；同名 prompt 跨会话重复出现时**按内容去重**，防虚增高频词频次
2. **用户本人写的日志**（路径运行时询问；Obsidian 中 AI 代写文章为污染源，绝不纳入）

**绝不纳入**：assistant 消息、任何 AI 代写内容。宁少勿污染。

## 已考虑并否掉的方案

- **方案 B：单 skill 内置提取**——低频 skill 背高频基础设施，指纹无法被其他场景复用。否。
- **命名**：coredump（隐喻主体是进程，非人脑，被用户否）、checkpoint/savepoint（机器味）、recall（业界撞名 3 个 agent-memory skill）、retrace/deja-vu/engram（备选，未选）。落定 **brain-dump + voiceprint**：dump=把现场倒出来，print=把声纹印下来，成对且都属"人"的隐喻。
- **mtime 增量提取机制**——活跃会话文件 mtime 一直变、"新增文件"定义不成立；LLM 写的指纹增量合并无法自我修正；全量重扫仅数秒。v1 否决增量，voiceprint 每次运行**全量重扫 + 指纹整体重写**；频率控制靠"手工低频触发"实现（用户 2026-12-01 确认）。
- **架构上复用 mattpocock handoff**：语义相反（它面向立即接力、存 /tmp、机读），仅借鉴其两点好设计：`disable-model-invocation` 机制、脱敏意识。

## Skill 1: voiceprint（提取器）

**职责**：扫描历史手打输入 + 用户日志 → 归纳"语言指纹" → 维护 `01_ws/voiceprint/voiceprint.md`（真身 repo 内，git 版本化——指纹演进史即语言习惯变迁史；经 symlink 以 `~/.claude/skills/voiceprint/voiceprint.md` 逻辑路径恒定可读，其他 Agent 工具也可按此路径使用）。

**触发**：仅手工 `/voiceprint`，低频运行（首次建立 + 用户主动刷新）。brain-dump 在指纹缺失/过旧时**提醒**用户运行，绝不代跑（扫描历史须用户知情）。

**流程**：
1. 运行辅助脚本 `scripts/extract_typed.py` 导出手打消息（纯 stdlib，`python3 -I` 运行）
   - 输入：`~/.claude/projects/`（默认全量）
   - 输出：按时间排序、按内容去重的纯文本流（每条带时间、项目名），落盘到临时目录
   - 过滤与预处理：见"数据源边界"节
   - 容错：损坏行跳过；流式读取不整载
2. 询问用户日志目录（若 `voiceprint.md` 已记录路径则跳过询问）；日志仅作风格旁证，标记为"个人手写区"；读入策略自适应：小语料全读，大语料（数百 KB 级）抽样
3. Claude 阅读导出文本，归纳指纹 → **整体重写** `~/.claude/voiceprint.md`

**指纹文件结构**（`01_ws/voiceprint/voiceprint.md`，自包含；逻辑路径经 symlink）：
- **元信息段**：提取时间（YYYY-MM-DD，供 brain-dump 新鲜度检查）；语料范围（项目目录清单、消息条数）；日志目录路径（若有，供下次跳过询问）
- **高频词与惯用短语**（含中文口头禅）
- **缩写与领域黑话**（如 DPDK、epoll 类，按用户实际语料）
- **句式与语气偏好**（长短句、标点习惯、表情符号有无）
- **比喻习惯**
- **禁用词清单**：AI 腔中用户语料从未出现的表达（从语料反推，不臆造）
- **原话样本**：摘录若干真实原话片段，作风格校准锚点

## Skill 2: brain-dump（现场冻结）

**职责**：把当前对话压缩为"写给未来自己"的现场文档。

**触发**：仅手动。可带参数（argument-hint）：一句话说明搁置原因或下次重点，融入文档"卡点"与"下一步"段。

**流程**：
1. 读指纹 `~/.claude/skills/voiceprint/voiceprint.md`（逻辑路径，symlink 透明指向真身 `01_ws/voiceprint/voiceprint.md`）：
   - 不存在 → 提示"可先运行 /voiceprint 建立指纹"，**本次降级为纯现场提取，不阻塞**
   - 存在但提取时间落后超过 30 天（默认阈值）→ 提醒"指纹已 N 天未更新，可先运行 /voiceprint 刷新"，**用户选择**：先去更新，或用旧指纹继续。不阻塞，不代跑
2. 收集用户原话（两级来源）：
   - 当前对话 context 中用户亲口说的关键句
   - **兜底**：若会话已被 compact，原话在 context 里可能只剩摘要——用 `CLAUDE_CODE_SESSION_ID` 环境变量定位当前会话 JSONL（`~/.claude/projects/<slug>/<session>.jsonl`），提取该 session 的真人消息（复用 extract_typed.py，按 session 过滤）。**context 会被压缩，原始 JSONL 不会**——这是原话的可靠来源
3. 收集**事实**（与原话分离）：八段中的客观事实（现场状态、跑过哪些命令、动过哪些分支、服务状态）可用两类来源——当前 session JSONL 的非 typed 事件（tool_use / assistant 消息中的操作记录）+ **现场重新核实**（git status、ls、试跑命令确认）。纪律一句话："**事实可取，措辞不可取**"——事实重建的结果只允许进入事实段落，绝不允许化作行文措辞；原话仍严格来自真人输入
4. 询问归宿地（带默认值 `<project>/docs/braindumps/YYYY-MM-DD-<slug>.md`，用户可直接回车接受）；写盘时确保该目录已进项目 `.gitignore`（无则追加并告知）
5. 生成文档：**骨架固定，措辞留给用户原话**。Claude 的输出规则：
   - 用户说过的判断/卡点/转折 → 尽量原文引用（引号保留），Claude 只补过渡与结构
   - 客观事实 → Claude 写，但路径必须真实存在（写入前核对，防幻觉路径）
   - Claude 自己的分析性语言 → 用 voiceprint 校准，规避禁用词
   - 敏感信息（密钥/密码）脱敏

**文档骨架**（固定八段，标题措辞可依 voiceprint 调整）：
1. **一句话**：这是什么事、现在什么状态
2. **为什么做**：动机与目标
3. **现场状态**：做到哪了（已完成 / 未完成清单）
4. **思路轨迹**：试过什么、为什么放弃、当时的判断（原话区）
5. **卡点/死因**：为什么现在无法继续（用用户的表达）
6. **下一步入口**：回来时的第一动作
7. **环境现场**：文件路径、命令、分支、服务、环境状态
8. **未决问题**：当时没想清楚的

**质量红线**（写入 SKILL.md 作为硬约束）：
- 原话保留度优先于结构完整性：找不到用户原话的段落，宁可留白标注"（无原话，以下为补记）"，也不虚构用户口吻
- "事实可取，措辞不可取"：事实重建永远不越界进入措辞层
- 不写机读内容
- 拾起入口明确：第 6 段必须是具体到"打开什么文件/跑什么命令"的第一动作

## 实现边界（留给 builder）

- skill 目录结构：真身 `01_ws/voiceprint/{SKILL.md, scripts/extract_typed.py}`（voiceprint.md 为运行时产物，随 repo 版本化）；`01_ws/brain-dump/SKILL.md`；均 symlink 至 `~/.claude/skills/`
- SKILL.md 用 mattpocock-skills:writing-for-agents 规范撰写（用户全局约定：写 skill 主选该 skill）
- 脚本要求：Python 3 stdlib only；`-I` 安全；单文件；输出临时目录（`$TMPDIR`）；支持两种模式——全量导出（voiceprint 用）与按 session 过滤导出（brain-dump 兜底用）
- 当前会话定位：`CLAUDE_CODE_SESSION_ID` 环境变量
- **指纹文件是用户数据**：`voiceprint.md` 只由 `/voiceprint` 运行时整体重写（这是它唯一的更新方式）。部署采用 symlink，无拷贝动作，覆盖风险天然不存在；若未来某环境必须复制部署，须排除 `voiceprint.md`（升级程序不得格式化数据库）
- 验收标准：
  1. extract_typed.py 对真实历史跑通：真人消息全保留（typed + queued+human），tool_result/system/sdk/isMeta/簿记事件零泄漏（抽验）；XML 包装剥离干净；跨会话同名 prompt 去重生效
  2. voiceprint.md 产出可读，含元信息段（提取时间/范围），禁用词清单来自语料反推
  3. brain-dump 全流程演练一次（在本会话模拟搁置场景），检查：骨架八段齐、原话引用未被改写、事实段与措辞层分离、路径真实、归宿询问与 gitignore 保护行为正确、指纹缺失与过旧两种提醒行为正确
  4. 两个 skill 的 frontmatter 均含 `disable-model-invocation: true`

## 决策记录（brainstorming + builder check 过程）

1. 纯给人用，不考虑 agent 恢复；高度个人化（用户原话）
2. 个人化来源：历史对话的亲手输入 + 个人日志；Obsidian 中 AI 代写文章为污染源，排除
3. 用户提出"专门的提取技能"→ 采纳为 voiceprint（方案 A 双 skill）
4. 命名：brain-dump（用户拍板）+ voiceprint
5. 触发：仅手动调用
6. 归宿：运行时询问，默认项目内
7. builder check 四项裁决（2026-12-01）：queued+human 纳入语料；compact 后事实重建允许（事实可取措辞不可取）；删 mtime 增量改全量重扫；braindumps 自动进 .gitignore
8. 依赖与新鲜度（用户 2026-12-01）：brain-dump 内部消费 voiceprint 输出；voiceprint 手工低频运行；指纹过旧（默认 30 天）提醒刷新、用户选择、不阻塞；voiceprint 不接全局 CLAUDE.md
9. 指纹存储位置演进（用户 2026-12-01）：`.claude` 根不放个人数据 → 技能部署目录（数据混代码，弃）→ 最终落定**真身 repo 内** `01_ws/voiceprint/voiceprint.md`：git 版本管理（用户诉求），逻辑路径 `~/.claude/skills/voiceprint/voiceprint.md` 经 symlink 恒定可达
10. 部署形态（2026-12-01，依现状侦察）：沿用既有惯例——真身 git repo + `~/.claude/skills/` symlink（clean-directory、high-performance-cpp-design 同款）；symlink 无拷贝动作，数据/代码覆盖问题不存在
