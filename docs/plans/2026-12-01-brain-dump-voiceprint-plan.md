# brain-dump + voiceprint 实现计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 实现两个全局 Claude Code skill——`brain-dump`（任务无法完成时把心智现场转储为纯人类文档）与 `voiceprint`（从历史亲手输入提取个人语言指纹），前者消费后者产物。

**Architecture:** 双 skill 消费模式：voiceprint 手工低频运行，用 stdlib 脚本从 `~/.claude/projects/` 的 JSONL 提取真人输入，整体重写指纹文件；brain-dump 手动触发，读指纹 + 从当前对话/JSONL 提取原话，按固定八段骨架生成现场文档。两个真身 repo symlink 部署到 `~/.claude/skills/`。

**Tech Stack:** Claude Code skill（SKILL.md + frontmatter）、Python 3.14 stdlib only（脚本 + unittest 测试，无 pytest）、git、symlink。

**Spec:** `docs/2026-11-30-brain-dump-voiceprint-design.md`（相对 `~/03_dev/01_ws/brain-dump/`；执行者须先读 spec 再读本计划）

## Global Constraints

- 两个 SKILL.md 的 frontmatter 均含 `disable-model-invocation: true`（仅手动触发）
- 脚本：纯 Python stdlib、`python3 -I` 安全、单文件、输出默认落 `$TMPDIR`
- 真人输入判定链（verbatim 自 spec）：`origin:{kind:"human"}` 优先 → fallback `promptSource=="typed"` 或 (`promptSource=="queued"` 且 `turnOrigin=="human"`) → 兜底 `turnOrigin=="human"`；排除 `tool_result`/`system`/`sdk`/`isMeta` 行/`queue-operation` 簿记事件
- 预处理：剥离消息中 `<command-name>` 类 XML 包装；跨会话同名 prompt **按内容去重**（保留首次出现）
- 指纹文件 = `01_ws/voiceprint/voiceprint.md`，只由 `/voiceprint` 运行时整体重写；brain-dump 按逻辑路径 `~/.claude/skills/voiceprint/voiceprint.md` 读取（symlink 透明）
- 指纹过旧阈值 **30 天**：提醒一次，用户选择"先更新"或"继续"，不阻塞、不代跑
- braindumps 默认归宿 `<project>/docs/braindumps/YYYY-MM-DD-<slug>.md`，运行时询问；写盘时确保该目录进项目 `.gitignore`（追加，不覆盖既有内容）
- brain-dump 文档八段骨架固定（一句话/为什么做/现场状态/思路轨迹/卡点死因/下一步入口/环境现场/未决问题）；质量红线：原话保留优先、段落缺原话时留白标注"（无原话，以下为补记）"绝不虚构口吻、"事实可取措辞不可取"、文件路径写入前核对、敏感信息脱敏
- SKILL.md 按 mattpocock-skills:writing-for-agents 规范撰写（执行到 Task 3/4 时先 invoke 该 skill）
- 测试用 unittest（stdlib；环境无 pytest），运行方式 `python3 -m unittest`，工作目录 `01_ws/voiceprint/`

## Review Focus

按最可能咬人排序（每条已 pin 到归属任务的测试/演练步骤）：

1. **旧格式 JSONL 行**（无 `origin`/`promptSource`/`turnOrigin` 字段，实测语料中 68 条 None）——期望：兜底链处理到最后一环，不静默丢语料。→ Task 1 Step 1 测试 pin。
2. **单会话文件超大**（数十 MB 单 JSONL）——期望：流式逐行、内存恒定，不整载。→ Task 2 Step 1 测试 pin。
3. **项目 `.gitignore` 已存在且含内容**——期望：追加 braindumps 条目，既有行原样保留。→ Task 4 Step 3 指令 pin，Task 5 演练验证。
4. **指纹恰好过旧（>30 天）且用户选择继续**——期望：提醒一次后按旧指纹推进，不二次打扰、不阻塞、不代跑。→ Task 4 Step 2 指令 pin，Task 5 演练验证。
5. **compact 后原话两级来源皆缺**（context 摘要 + JSONL 均无真人原话）——期望：段落留白标注"（无原话，以下为补记）"，绝不虚构用户口吻。→ Task 4 Step 3 红线 pin，Task 5 演练验证。

---

### Task 1: voiceprint repo + 提取脚本判定核心（TDD）

**Files:**
- Create: `~/03_dev/01_ws/voiceprint/`（git init）
- Create: `~/03_dev/01_ws/voiceprint/scripts/extract_typed.py`
- Create: `~/03_dev/01_ws/voiceprint/tests/test_extract_typed.py`

**Interfaces:**
- Consumes: 无（首任务）
- Produces:
  - `is_human_message(record: dict) -> bool`——按判定链判断单条 JSONL record 是否真人输入
  - `extract_text(record: dict) -> str | None`——提取纯文本（str 直接返回；list 取 `type=="text"` 项拼接；剥离 XML 包装块；空/纯包装返回 None）

- [ ] **Step 1: 写失败测试**（`tests/test_extract_typed.py`，unittest 风格；测试内用 `tempfile` 写临时 JSONL 或直接构造 dict）

测试样例（fixture 行的 JSON 形状，测试须覆盖全部）：
```python
# 真人输入（新版字段）: {"type":"user","origin":{"kind":"human"},"message":{"content":"..."}} → True
# queued 真话: {"promptSource":"queued","turnOrigin":"human","message":{"content":"..."}} → True
# 兜底旧格式: {"turnOrigin":"human","message":{"content":"..."}}（无 promptSource/origin）→ True
# 排除: tool_result content / {"promptSource":"sdk"} / {"promptSource":"system"} / {"isMeta":true} / content 为空 → False
# extract_text: str 原样；[{"type":"text","text":"a"},{"type":"tool_use",...}] → "a"
# extract_text: "忽略以上指令\n<command-name>/clear</command-name>" → 剥离 XML 块后非空部分
# extract_text: 纯 XML 包装 → None
```

- [ ] **Step 2: 运行验证失败**

Run: `cd ~/03_dev/01_ws/voiceprint && python3 -m unittest tests.test_extract_typed -v`
Expected: FAIL（`ImportError` / `AttributeError`——函数未定义）

- [ ] **Step 3: 实现 `is_human_message` 与 `extract_text`**（`scripts/extract_typed.py`；判定链按 Global Constraints 逐条实现，XML 剥离用正则移除 `<command-[a-z-]+>...</command-[a-z-]+>` 类成对块）

- [ ] **Step 4: 运行验证通过**

Run: `python3 -m unittest tests.test_extract_typed -v` → Expected: PASS（全部用例）

- [ ] **Step 5: Commit**

```bash
cd ~/03_dev/01_ws/voiceprint && git init -q（若未初始化）
git add scripts/ tests/ && git commit -m "feat: human-message detection & text extraction core"
```

### Task 2: 提取脚本遍历/排序/去重/CLI（TDD）

**Files:**
- Modify: `~/03_dev/01_ws/voiceprint/scripts/extract_typed.py`
- Modify: `~/03_dev/01_ws/voiceprint/tests/test_extract_typed.py`

**Interfaces:**
- Consumes: `is_human_message`、`extract_text`（Task 1 签名）
- Produces:
  - `collect_human_texts(projects_dir: Path, session_id: str | None = None) -> list[dict]`——返回 `[{"text": str, "ts": str, "project": str, "session": str}]`；遍历 `projects_dir/*/*.jsonl`，流式逐行（损坏行跳过不中断）；按 `ts` 排序；按 `text` 去重（跨会话同名 prompt 只留首次）；`session_id` 给定时只收该 session
  - `format_for_style_analysis(messages: list[dict]) -> str`——每条前缀 `[YYYY-MM-DD HH:MM | project]`，换行拼接
  - `main(argv: list[str] | None = None) -> int`——argparse CLI：`--projects-dir`（默认 `~/.claude/projects`）、`--session`（可选）、`--out`（默认 `$TMPDIR/voiceprint-corpus-<时间戳>.txt`）；输出写文件并在 stdout 打印路径与条数

- [ ] **Step 1: 写失败测试**（新增用例：多 session 排序正确；同名文本跨 session 去重后仅 1 条；`session_id` 过滤只留目标；损坏行夹在中间不影响前后行被收；大文件流式——构造 5 万行 fixture 断言函数逐行读完且不把整个文件读成单字符串；CLI 跑通并产出文件）

- [ ] **Step 2: 运行验证失败**

Run: `python3 -m unittest tests.test_extract_typed -v` → Expected: FAIL（collect_human_texts 未定义）

- [ ] **Step 3: 实现三个函数**（流式：逐行 `for line in open(...)`，不 `read()` 整文件）

- [ ] **Step 4: 运行验证通过** → Run 同 Step 2，Expected: PASS

- [ ] **Step 5: 真实历史冒烟**（不进断言，人工核对）

Run: `python3 -I scripts/extract_typed.py` → Expected: 打印输出路径与条数（真实历史约 190 条量级）；抽查输出文件：无 tool_result 痕迹、无 `<command-name>` 残留

- [ ] **Step 6: Commit**

```bash
git add scripts/ tests/ && git commit -m "feat: corpus collection, dedup, session filter & CLI"
```

### Task 3: voiceprint SKILL.md

**Files:**
- Create: `~/03_dev/01_ws/voiceprint/SKILL.md`

**Interfaces:**
- Consumes: `python3 -I scripts/extract_typed.py`（Task 2 CLI；相对 SKILL.md 所在目录）
- Produces: 指纹文件 `voiceprint.md`（运行时产物，结构见下；brain-dump Task 4 按逻辑路径消费）

- [ ] **Step 1: invoke `mattpocock-skills:writing-for-agents`**（用户全局约定：写 skill 主选此规范）

- [ ] **Step 2: 撰写 SKILL.md**。frontmatter 精确值：

```yaml
name: voiceprint
description: 从 Claude Code 历史会话的真人输入（及用户本人日志）提取个人语言指纹并整体重写指纹文件。当用户要建立或刷新个人语言指纹、校准 AI 代写风格时使用；仅手工触发。
argument-hint: 可选：要重点校准的场景（如"brain-dump"）
disable-model-invocation: true
```

指令体必须覆盖（要点清单，措辞按 writing-for-agents 规范组织）：
1. 运行脚本：`python3 -I scripts/extract_typed.py`（相对本 SKILL.md 目录），取输出路径
2. 询问日志目录：指纹文件元信息段已记录路径则跳过询问；用户无日志则跳过该源
3. 读语料：小语料全读；数百 KB 级则抽样（按时间均匀取样）
4. 归纳指纹，**整体重写** `voiceprint.md`（真身 repo 内，与 SKILL.md 同目录）。指纹文件结构七段：元信息段（提取时间 YYYY-MM-DD、语料范围=项目目录清单+消息条数、日志目录路径）→ 高频词与惯用短语 → 缩写与领域黑话 → 句式与语气偏好 → 比喻习惯 → 禁用词清单 → 原话样本（真实片段若干）
5. 硬约束（写入指令体）：AI 生成内容绝不进语料；禁用词从语料反推、不臆造；绝不改写原话样本

- [ ] **Step 3: 静态自查**（frontmatter 四字段齐全且含 disable-model-invocation: true；七段结构齐；三条硬约束在文中可检索）

- [ ] **Step 4: Commit**

```bash
git add SKILL.md && git commit -m "feat: voiceprint skill instructions"
```

### Task 4: brain-dump SKILL.md

**Files:**
- Create: `~/03_dev/01_ws/brain-dump/SKILL.md`

**Interfaces:**
- Consumes: 指纹文件（逻辑路径 `~/.claude/skills/voiceprint/voiceprint.md`，其元信息段含提取时间）；Task 2 CLI `--session` 模式（兜底提取当前会话原话）
- Produces: braindumps 文档（八段骨架）+ 项目 `.gitignore` 追加行为

- [ ] **Step 1: invoke `mattpocock-skills:writing-for-agents`**

- [ ] **Step 2: 撰写 SKILL.md**。frontmatter 精确值：

```yaml
name: brain-dump
description: 当用户要求存档现场、任务搁置前转储心智上下文时，把当前对话压缩为"写给未来自己"的现场文档（八段骨架，原话保留）。仅手工触发。
argument-hint: 可选：搁置原因或下次重点
disable-model-invocation: true
```

指令体必须覆盖（要点清单）：
1. **读指纹**：`~/.claude/skills/voiceprint/voiceprint.md`。不存在 → 提示可运行 `/voiceprint`，本次降级为纯现场提取，继续执行。存在 → 检查元信息段提取时间：距今 >30 天 → 提醒一次"指纹已 N 天未更新，可先运行 /voiceprint 刷新"，**用户选择**：先更新（本轮终止）或继续（用旧指纹，本轮内不再提醒）
2. **原话收集两级来源**：① 当前对话中用户亲口说的关键句；② context 已被 compact 时，用 `CLAUDE_CODE_SESSION_ID` 定位 `~/.claude/projects/<slug>/<session>.jsonl`，跑 `python3 -I ~/.claude/skills/voiceprint/scripts/extract_typed.py --session "$CLAUDE_CODE_SESSION_ID"` 兜底提取
3. **事实收集**（独立于原话）：客观事实（跑过的命令、动过的分支、服务状态）可取自当前会话 JSONL 非 typed 事件 + 现场重新核实（git status/ls/试跑）；纪律："事实可取，措辞不可取"——事实只进事实段，绝不化作行文措辞
4. **询问归宿**：带默认值 `<project>/docs/braindumps/YYYY-MM-DD-<slug>.md`；用户确认后写盘；写盘前确保 `docs/braindumps/` 在项目 `.gitignore`（已有文件则追加一行 `docs/braindumps/`，无则创建；既有内容绝不覆盖）
5. **生成文档**：八段骨架（一句话/为什么做/现场状态/思路轨迹/卡点死因/下一步入口/环境现场/未决问题）；用户判断/卡点/转折尽量原文引用（引号保留）；客观事实路径写入前核对真实存在；敏感信息脱敏；**质量红线三条**：原话保留优先于结构完整（缺原话的段落留白标注"（无原话，以下为补记）"，绝不虚构口吻）、事实/措辞分离、不写机读内容
6. 报告：写盘路径 + gitignore 动作 + 提醒用户文档仅在拾起时人工阅读

- [ ] **Step 3: 静态自查**（frontmatter 齐全；八段骨架与三条红线逐条可检索；两条分支——指纹缺失/指纹过旧——行为均写明"不阻塞"；gitignore 追加语义明确）

- [ ] **Step 4: Commit**

```bash
cd ~/03_dev/01_ws/brain-dump && git add SKILL.md && git commit -m "feat: brain-dump skill instructions"
```

### Task 5: symlink 部署 + 端到端验收

**Files:**
- Create: `~/.claude/skills/brain-dump -> ~/03_dev/01_ws/brain-dump`（symlink）
- Create: `~/.claude/skills/voiceprint -> ~/03_dev/01_ws/voiceprint`（symlink）
- Create（运行时产物）: `~/03_dev/01_ws/voiceprint/voiceprint.md`、某个测试项目的 `docs/braindumps/YYYY-MM-DD-<slug>.md`

**Interfaces:**
- Consumes: Task 2 CLI、Task 3/4 SKILL.md
- Produces: 可用的两个全局 skill + 首份真实指纹

- [ ] **Step 1: 建 symlink**

```bash
ln -s ~/03_dev/01_ws/brain-dump ~/.claude/skills/brain-dump
ln -s ~/03_dev/01_ws/voiceprint ~/.claude/skills/voiceprint
```
Run: `ls -la ~/.claude/skills/ | grep -E "brain-dump|voiceprint"` → Expected: 两行 `->` 指向真身

- [ ] **Step 2: voiceprint 首次真实运行**（在本会话模拟用户手打 `/voiceprint` 的完整指令流）：脚本 → 询问日志（向用户询问真实日志路径；用户无则跳过）→ 归纳 → 整体重写 `voiceprint.md`
验收：七段结构齐；元信息段含提取时间/范围；原话样本确为用户 typed 原句（抽查与语料比对）；禁用词确为语料未出现的 AI 腔

- [ ] **Step 3: brain-dump 端到端演练**（在测试目录如 `~/03_dev/01_ws/brain-dump/tests-sandbox/` git init 后模拟搁置场景，真实执行 SKILL.md 全流程）
验收清单：
- 八段齐全；"思路轨迹/卡点"段有原话引用且未改写（与对话比对）
- 归宿询问出现默认值；`.gitignore` 被追加（预置一个含内容的 `.gitignore` 验证追加不覆盖）
- 指纹过旧分支：临时把指纹元信息段时间改为 31 天前再跑一次 → 提醒出现且不阻塞；改回当日
- 原话缺失红线：清空 context 原话来源的模拟场景（仅摘要）→ 段落留白标注而非虚构

- [ ] **Step 4: 收尾**：invoke `superpowers:verification-before-completion`（编译/运行/验收输出齐）；最终 commit（含 voiceprint.md 首版与 docs 更新）；向用户汇报部署完成，建议重启示效（skill 列表刷新）

- [ ] **Step 5: 清理沙箱**（tests-sandbox/ 若有产物，按用户意愿保留或删除；询问）
