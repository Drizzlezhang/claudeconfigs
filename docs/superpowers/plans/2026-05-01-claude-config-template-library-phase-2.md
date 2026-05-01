# Claude Config Template Library Phase 2 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Upgrade `claudeconfigs` into a complete template library with optimized root guidance, 11 task-type template directories, and full project-level Claude config scaffolding for each type.

**Architecture:** Keep root `CLAUDE.md` as a concise global baseline, then make each task-type directory a self-contained project template containing its own `CLAUDE.md`, `.claude/settings.json`, `.claudeignore`, and `.claude/agents/*.md`. Use a small `shared/` area to reduce maintenance duplication while still shipping complete per-type templates.

**Tech Stack:** Markdown, JSON, Claude Code project config conventions, git, shell verification.

---

## File Map

### Root files
- Modify: `/Users/bytedance/Develop/claudedevelop/claudeconfigs/CLAUDE.md`
- Modify: `/Users/bytedance/Develop/claudedevelop/claudeconfigs/README.md`
- Create: `/Users/bytedance/Develop/claudedevelop/claudeconfigs/shared/settings.base.json`
- Create: `/Users/bytedance/Develop/claudedevelop/claudeconfigs/shared/claudeignore.base`
- Create: `/Users/bytedance/Develop/claudedevelop/claudeconfigs/shared/agents/planner.md`
- Create: `/Users/bytedance/Develop/claudedevelop/claudeconfigs/shared/agents/reviewer.md`

### Existing task-type directories to upgrade
- Modify/Create under:
  - `/Users/bytedance/Develop/claudedevelop/claudeconfigs/web-frontend/`
  - `/Users/bytedance/Develop/claudedevelop/claudeconfigs/interaction-prototyping/`
  - `/Users/bytedance/Develop/claudedevelop/claudeconfigs/backend/`
  - `/Users/bytedance/Develop/claudedevelop/claudeconfigs/mobile/`
  - `/Users/bytedance/Develop/claudedevelop/claudeconfigs/electron/`
  - `/Users/bytedance/Develop/claudedevelop/claudeconfigs/agent-building/`
  - `/Users/bytedance/Develop/claudedevelop/claudeconfigs/macbook-config/`

### New task-type directories to create
- Create:
  - `/Users/bytedance/Develop/claudedevelop/claudeconfigs/cli-project/`
  - `/Users/bytedance/Develop/claudedevelop/claudeconfigs/scripts-and-crawlers/`
  - `/Users/bytedance/Develop/claudedevelop/claudeconfigs/deployment-support/`
  - `/Users/bytedance/Develop/claudedevelop/claudeconfigs/engineering-reading/`

### Per task-type files (for all 11 types)
- `CLAUDE.md`
- `.claude/settings.json`
- `.claude/agents/planner.md`
- `.claude/agents/reviewer.md`
- `.claude/agents/<domain-agent>.md`
- `.claudeignore`

---

### Task 1: Rewrite root CLAUDE.md around concise global rules

**Files:**
- Modify: `/Users/bytedance/Develop/claudedevelop/claudeconfigs/CLAUDE.md`
- Reference: `https://github.com/forrestchang/andrej-karpathy-skills/blob/main/CLAUDE.md` (already researched conceptually)

- [ ] **Step 1: Read current root CLAUDE.md and capture sections to keep**

Read:
- `CLAUDE.md`

Keep these concerns in rewrite:
- work positioning
- clarify → plan → execute → verify → wrap-up flow
- risk controls
- scope awareness
- skill escalation rules

- [ ] **Step 2: Rewrite root structure before editing**

Target section outline:
```md
# 通用全局 CLAUDE.md 模板

## 工作定位
## 默认工作方式
## 输出风格
## 思考与澄清原则
## 改动原则
## 验证与收尾
## 风险控制
## 目录与作用域意识
## Skill 使用原则
## 何时升级配置手段
```

Karpathy-inspired principles to fold in:
```md
- 不静默假设
- 有歧义先提关键问题
- 优先简单方案
- 不做任务外扩展
- 只做可追溯改动
- 完成后必须给验证方式
```

- [ ] **Step 3: Edit root CLAUDE.md with minimal, concise final text**

Required characteristics:
- keep under ~120 lines if possible
- no stack-specific commands
- no giant checklists
- no duplication from task-specific templates

- [ ] **Step 4: Read rewritten root CLAUDE.md and verify shape**

Run:
```bash
python3 - <<'PY'
from pathlib import Path
p=Path('/Users/bytedance/Develop/claudedevelop/claudeconfigs/CLAUDE.md')
print(sum(1 for _ in p.open()))
print(p.read_text())
PY
```
Expected:
- line count stays compact
- contains Karpathy-style principles in localized wording
- still reads as multi-stack global baseline

- [ ] **Step 5: Commit**

```bash
git -C "/Users/bytedance/Develop/claudedevelop/claudeconfigs" add CLAUDE.md
git -C "/Users/bytedance/Develop/claudedevelop/claudeconfigs" commit -m "refine root Claude guidance"
```

### Task 2: Expand root README into template-library guide

**Files:**
- Modify: `/Users/bytedance/Develop/claudedevelop/claudeconfigs/README.md`

- [ ] **Step 1: Read current README and note missing sections**

Read:
- `README.md`

Missing topics to add:
- what this repo is
- how to choose a template
- what each task-type directory contains
- how to evolve from template to real project config

- [ ] **Step 2: Draft final README structure**

Use this structure:
```md
# claudeconfigs

## 这个仓库是什么
## 如何选择模板
## 目录说明
## 每类模板包含什么
## 推荐全局 skills
## 如何从模板演进到真实项目
## 后续扩展方向
```

- [ ] **Step 3: Edit README.md**

Include exact guidance for copying:
```md
1. 先复制对应目录的 `CLAUDE.md`
2. 再复制 `.claude/settings.json`
3. 按需复制 `.claude/agents/*.md`
4. 最后根据真实项目缩紧权限和 ignore 范围
```

- [ ] **Step 4: Read README and verify it matches new directory model**

Run:
```bash
python3 - <<'PY'
from pathlib import Path
p=Path('/Users/bytedance/Develop/claudedevelop/claudeconfigs/README.md')
print(p.read_text())
PY
```
Expected:
- mentions 11 task types
- explains shared vs task-type roles
- explains settings/agents/ignore usage

- [ ] **Step 5: Commit**

```bash
git -C "/Users/bytedance/Develop/claudedevelop/claudeconfigs" add README.md
git -C "/Users/bytedance/Develop/claudedevelop/claudeconfigs" commit -m "expand template library readme"
```

### Task 3: Create shared base templates for maintainability

**Files:**
- Create: `/Users/bytedance/Develop/claudedevelop/claudeconfigs/shared/settings.base.json`
- Create: `/Users/bytedance/Develop/claudedevelop/claudeconfigs/shared/claudeignore.base`
- Create: `/Users/bytedance/Develop/claudedevelop/claudeconfigs/shared/agents/planner.md`
- Create: `/Users/bytedance/Develop/claudedevelop/claudeconfigs/shared/agents/reviewer.md`

- [ ] **Step 1: Create shared directory structure**

Run:
```bash
mkdir -p \
  "/Users/bytedance/Develop/claudedevelop/claudeconfigs/shared/agents"
```
Expected:
- shared directory exists
- agents subdirectory exists

- [ ] **Step 2: Write shared settings base**

Create `shared/settings.base.json` with this content:
```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "permissions": {
    "defaultMode": "plan",
    "allow": [],
    "deny": [
      "Read(./.env)",
      "Read(./.env.*)",
      "Read(./secrets/**)"
    ]
  }
}
```

- [ ] **Step 3: Write shared claudeignore base**

Create `shared/claudeignore.base` with this content:
```gitignore
node_modules/
.git/
dist/
build/
coverage/
*.log
.env
.env.*
secrets/
.DS_Store
```

- [ ] **Step 4: Write shared planner and reviewer agents**

Create `shared/agents/planner.md` with this structure:
```md
---
name: planner
description: 拆解任务、识别关键文件、输出可执行计划
---

## 角色
你负责把当前需求收敛成执行计划。

## 关注点
- 目标与成功标准
- 关键文件
- 风险点
- 验证方式

## 输出要求
- 简洁中文
- 面向执行
- 避免空泛建议
```

Create `shared/agents/reviewer.md` with this structure:
```md
---
name: reviewer
description: 审查当前改动是否满足目标、验证要求与风险控制
---

## 角色
你负责评估当前改动是否可交付。

## 关注点
- 是否偏离目标
- 是否缺验证
- 是否有无关改动
- 是否有风险遗漏

## 输出要求
- 先结论
- 再列问题
- 最后给修正建议
```

- [ ] **Step 5: Verify shared files exist and contents are readable**

Run:
```bash
python3 - <<'PY'
from pathlib import Path
root=Path('/Users/bytedance/Develop/claudedevelop/claudeconfigs/shared')
for p in sorted(root.rglob('*')):
    if p.is_file():
        print('FILE', p.relative_to(root))
        print(p.read_text())
PY
```
Expected:
- all 4 files exist
- JSON parses visually
- agent files have frontmatter + sections

- [ ] **Step 6: Commit**

```bash
git -C "/Users/bytedance/Develop/claudedevelop/claudeconfigs" add shared
git -C "/Users/bytedance/Develop/claudedevelop/claudeconfigs" commit -m "add shared Claude template bases"
```

### Task 4: Upgrade existing 7 task-type directories with full project config scaffolding

**Files:**
- Modify/Create under:
  - `web-frontend/`
  - `interaction-prototyping/`
  - `backend/`
  - `mobile/`
  - `electron/`
  - `agent-building/`
  - `macbook-config/`

- [ ] **Step 1: Create missing `.claude` and agent directories for existing 7 types**

Run:
```bash
mkdir -p \
  "/Users/bytedance/Develop/claudedevelop/claudeconfigs/web-frontend/.claude/agents" \
  "/Users/bytedance/Develop/claudedevelop/claudeconfigs/interaction-prototyping/.claude/agents" \
  "/Users/bytedance/Develop/claudedevelop/claudeconfigs/backend/.claude/agents" \
  "/Users/bytedance/Develop/claudedevelop/claudeconfigs/mobile/.claude/agents" \
  "/Users/bytedance/Develop/claudedevelop/claudeconfigs/electron/.claude/agents" \
  "/Users/bytedance/Develop/claudedevelop/claudeconfigs/agent-building/.claude/agents" \
  "/Users/bytedance/Develop/claudedevelop/claudeconfigs/macbook-config/.claude/agents"
```
Expected:
- each existing directory now has `.claude/agents`

- [ ] **Step 2: Add `.claude/settings.json` to each existing type with conservative defaults**

Use this pattern per directory:
```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "permissions": {
    "defaultMode": "plan",
    "allow": [],
    "deny": [
      "Read(./.env)",
      "Read(./.env.*)",
      "Read(./secrets/**)"
    ]
  }
}
```

Then add small domain-specific `allow` lists:
- web/electron: `Bash(npm run lint)`, `Bash(npm run test *)`, `Bash(npm run build)`
- backend: `Bash(pytest *)` or language-neutral comment-free minimal test allowances only if needed
- agent-building: no broad network allowance
- macbook-config: keep `allow` minimal or empty

- [ ] **Step 3: Add `.claudeignore` to each existing type**

Use shared base plus domain extras:
- web/electron: `.next/`, `out/`
- mobile: `ios/build/`, `android/build/`, `*.apk`, `*.aab`, `*.ipa`
- agent-building: `transcripts/`, `runs/`, `artifacts/`
- macbook-config: `Library/`, `DerivedData/`

- [ ] **Step 4: Add planner and reviewer agents to each existing type**

Copy shared role structure, then adjust first paragraph for domain:
- `web-frontend/.claude/agents/planner.md`
- `web-frontend/.claude/agents/reviewer.md`
- etc.

Each file must still declare exact domain in its role section.

- [ ] **Step 5: Add domain agent to each existing type**

Create exact files:
- `web-frontend/.claude/agents/frontend-reviewer.md`
- `interaction-prototyping/.claude/agents/design-critic.md`
- `backend/.claude/agents/api-reviewer.md`
- `mobile/.claude/agents/mobile-reviewer.md`
- `electron/.claude/agents/electron-architect.md`
- `agent-building/.claude/agents/agent-architect.md`
- `macbook-config/.claude/agents/config-guard.md`

Each must contain:
```md
---
name: <exact-name>
description: <domain-specific review or planning role>
---

## 角色
...

## 重点关注
...

## 输出要求
...
```

- [ ] **Step 6: Re-read 3 representative upgraded types to verify pattern consistency**

Read:
- `web-frontend/.claude/settings.json`
- `backend/.claude/agents/api-reviewer.md`
- `agent-building/.claudeignore`

Expected:
- settings stay conservative
- domain agent feels specific
- ignore file includes domain artifacts

- [ ] **Step 7: Commit**

```bash
git -C "/Users/bytedance/Develop/claudedevelop/claudeconfigs" add web-frontend interaction-prototyping backend mobile electron agent-building macbook-config
git -C "/Users/bytedance/Develop/claudedevelop/claudeconfigs" commit -m "add project-level Claude scaffolding for existing templates"
```

### Task 5: Create 4 new task-type directories with complete templates

**Files:**
- Create all files under:
  - `cli-project/`
  - `scripts-and-crawlers/`
  - `deployment-support/`
  - `engineering-reading/`

- [ ] **Step 1: Create new directory trees**

Run:
```bash
mkdir -p \
  "/Users/bytedance/Develop/claudedevelop/claudeconfigs/cli-project/.claude/agents" \
  "/Users/bytedance/Develop/claudedevelop/claudeconfigs/scripts-and-crawlers/.claude/agents" \
  "/Users/bytedance/Develop/claudedevelop/claudeconfigs/deployment-support/.claude/agents" \
  "/Users/bytedance/Develop/claudedevelop/claudeconfigs/engineering-reading/.claude/agents"
```
Expected:
- all 4 directories created
- each includes `.claude/agents`

- [ ] **Step 2: Write `CLAUDE.md` for each new type**

Required section structure for each:
```md
# <Type> CLAUDE.md 模板

## 适用范围
## 目标
## 默认工作流
## 实现原则
## 验证要求
## 风险点
## 推荐 skill（最多 5 个）
## 使用边界
```

Domain specifics:
- `cli-project`: params, output contract, destructive commands, help text
- `scripts-and-crawlers`: authorization, throttling, retries, persistence, recovery
- `deployment-support`: env separation, rollout, rollback, secrets, CI/CD risk
- `engineering-reading`: read-first, architecture summary, entrypoints, no casual edits

- [ ] **Step 3: Write `.claude/settings.json` for each new type**

Use shared JSON skeleton, then customize:
- `cli-project`: allow common test/build commands matching CLI projects
- `scripts-and-crawlers`: keep network-related powers conservative
- `deployment-support`: keep deploy-impacting powers conservative
- `engineering-reading`: most conservative, mostly read/plan posture

- [ ] **Step 4: Write `.claudeignore` for each new type**

Use base plus domain-specific additions:
- `cli-project`: `bin/`, `target/`, `release/`, output fixtures
- `scripts-and-crawlers`: `downloads/`, `cache/`, `cookies/`, `sessions/`, `outputs/`
- `deployment-support`: `artifacts/`, `terraform.tfstate*`, `plans/`, deploy logs
- `engineering-reading`: generated docs, vendored binaries, caches

- [ ] **Step 5: Write planner, reviewer, and domain agent for each new type**

Exact domain-agent file names:
- `cli-project/.claude/agents/cli-reviewer.md`
- `scripts-and-crawlers/.claude/agents/crawler-reviewer.md`
- `deployment-support/.claude/agents/deploy-guard.md`
- `engineering-reading/.claude/agents/repo-analyst.md`

- [ ] **Step 6: Verify new directories are complete**

Run:
```bash
python3 - <<'PY'
from pathlib import Path
root=Path('/Users/bytedance/Develop/claudedevelop/claudeconfigs')
for name in ['cli-project','scripts-and-crawlers','deployment-support','engineering-reading']:
    p=root/name
    expected=[
        p/'CLAUDE.md',
        p/'.claude/settings.json',
        p/'.claudeignore',
        p/'.claude/agents/planner.md',
        p/'.claude/agents/reviewer.md',
    ]
    print(name)
    for e in expected:
        print('OK' if e.exists() else 'MISSING', e)
PY
```
Expected:
- no missing required files

- [ ] **Step 7: Commit**

```bash
git -C "/Users/bytedance/Develop/claudedevelop/claudeconfigs" add cli-project scripts-and-crawlers deployment-support engineering-reading
git -C "/Users/bytedance/Develop/claudedevelop/claudeconfigs" commit -m "add new Claude config template types"
```

### Task 6: Align all task-type CLAUDE.md files with final matrix

**Files:**
- Modify: all 11 task-type `CLAUDE.md` files

- [ ] **Step 1: Review all 11 CLAUDE.md files for consistent shape**

Required shape in every file:
```md
## 适用范围
## 目标
## 默认工作流
## 实现原则
## 验证要求
## 风险点
## 推荐 skill（最多 5 个）
## 使用边界
```

- [ ] **Step 2: Normalize wording so root and task-type files do not duplicate**

Rules:
- root owns global method and escalation rules
- task-type files own domain specifics only
- remove repeated global bullets from task-type files where unnecessary

- [ ] **Step 3: Verify skill counts and domain fit**

Run manual review against this rule:
- max 5 skills per type
- avoid overlapping same-purpose skills unless clearly justified
- official or high-signal skills first

- [ ] **Step 4: Read representative set and fix drift**

Read:
- `web-frontend/CLAUDE.md`
- `scripts-and-crawlers/CLAUDE.md`
- `engineering-reading/CLAUDE.md`
- `macbook-config/CLAUDE.md`

Expected:
- each feels domain-specific
- no root duplication bloat
- risky domains call out stronger caution

- [ ] **Step 5: Commit**

```bash
git -C "/Users/bytedance/Develop/claudedevelop/claudeconfigs" add */CLAUDE.md
git -C "/Users/bytedance/Develop/claudedevelop/claudeconfigs" commit -m "normalize task-specific Claude templates"
```

### Task 7: Run structural verification for complete template library

**Files:**
- Verify all created and modified files under `/Users/bytedance/Develop/claudedevelop/claudeconfigs`

- [ ] **Step 1: Verify all expected directories exist**

Run:
```bash
python3 - <<'PY'
from pathlib import Path
root=Path('/Users/bytedance/Develop/claudedevelop/claudeconfigs')
expected=['web-frontend','interaction-prototyping','backend','mobile','electron','agent-building','macbook-config','cli-project','scripts-and-crawlers','deployment-support','engineering-reading','shared']
for name in expected:
    print('OK' if (root/name).exists() else 'MISSING', name)
PY
```
Expected:
- every directory prints `OK`

- [ ] **Step 2: Verify each task type has full required scaffold**

Run:
```bash
python3 - <<'PY'
from pathlib import Path
root=Path('/Users/bytedance/Develop/claudedevelop/claudeconfigs')
types=['web-frontend','interaction-prototyping','backend','mobile','electron','agent-building','macbook-config','cli-project','scripts-and-crawlers','deployment-support','engineering-reading']
for t in types:
    p=root/t
    required=[
        p/'CLAUDE.md',
        p/'.claude/settings.json',
        p/'.claudeignore',
        p/'.claude/agents/planner.md',
        p/'.claude/agents/reviewer.md',
    ]
    missing=[str(x.relative_to(root)) for x in required if not x.exists()]
    print(t, 'OK' if not missing else f'MISSING {missing}')
PY
```
Expected:
- every type prints `OK`

- [ ] **Step 3: Verify all `settings.json` files are valid JSON**

Run:
```bash
python3 - <<'PY'
from pathlib import Path
import json
root=Path('/Users/bytedance/Develop/claudedevelop/claudeconfigs')
for p in root.rglob('settings.json'):
    json.loads(p.read_text())
    print('OK', p.relative_to(root))
PY
```
Expected:
- all files parse successfully

- [ ] **Step 4: Verify line counts stay reasonable**

Run:
```bash
python3 - <<'PY'
from pathlib import Path
root=Path('/Users/bytedance/Develop/claudedevelop/claudeconfigs')
for p in sorted(root.rglob('CLAUDE.md')):
    n=sum(1 for _ in p.open())
    print(f'{p.relative_to(root)}: {n}')
PY
```
Expected:
- root stays compact
- task-type files roughly similar size, no accidental giant file

- [ ] **Step 5: Verify git status contains only intended files**

Run:
```bash
git -C "/Users/bytedance/Develop/claudedevelop/claudeconfigs" status --short
```
Expected:
- only expected template files modified/added
- no stray temp files

- [ ] **Step 6: Commit**

```bash
git -C "/Users/bytedance/Develop/claudedevelop/claudeconfigs" add .
git -C "/Users/bytedance/Develop/claudedevelop/claudeconfigs" commit -m "complete phase 2 Claude template library"
```

### Task 8: Final review against spec and usage scenarios

**Files:**
- Review full repo state

- [ ] **Step 1: Manually test scenario mapping**

Check these prompts against templates:
- “做一个前端页面改版” → `web-frontend`
- “做 MCP server / Agent SDK 项目” → `agent-building`
- “调 Claude Code settings / keybindings / hooks” → `macbook-config`
- “做命令行工具” → `cli-project`
- “做脚本或抓取任务” → `scripts-and-crawlers`
- “准备部署辅助能力” → `deployment-support`
- “先阅读工程再给改动建议” → `engineering-reading`

Expected:
- each prompt maps cleanly to one template directory

- [ ] **Step 2: Check for overreach in risky domains**

Manually verify stronger caution exists in:
- `scripts-and-crawlers/CLAUDE.md`
- `deployment-support/CLAUDE.md`
- `macbook-config/CLAUDE.md`

Expected:
- they explicitly mention authorization, rollback, permissions, secrets, shared-impact warnings where relevant

- [ ] **Step 3: Prepare final human-facing summary**

Summary must include:
- what changed
- created directories and files
- how to use templates
- verification performed
- next recommended extension: hooks/rules/plugins only if needed

- [ ] **Step 4: Commit**

```bash
git -C "/Users/bytedance/Develop/claudedevelop/claudeconfigs" status --short
```
Expected:
- clean working tree or only intentional final edits before summary

---

## Self-Review

### Spec coverage
Covered:
- root CLAUDE rewrite with Karpathy-inspired simplification
- new types: CLI, scripts/crawlers, deployment, engineering reading
- per-type project-level settings, ignore, agents
- shared base templates
- verification and final scenario mapping

### Placeholder scan
No `TODO`, `TBD`, or “similar to above” shortcuts used in task steps.

### Type consistency
Consistent directory names and domain-agent names:
- `frontend-reviewer`
- `design-critic`
- `api-reviewer`
- `mobile-reviewer`
- `electron-architect`
- `agent-architect`
- `config-guard`
- `cli-reviewer`
- `crawler-reviewer`
- `deploy-guard`
- `repo-analyst`
