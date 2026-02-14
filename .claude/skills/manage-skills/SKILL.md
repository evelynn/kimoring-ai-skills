---
name: manage-skills
description: Analyzes session changes to detect missing verification skills. Dynamically explores existing skills, creates new skills or updates existing ones, then manages CLAUDE.md.
disable-model-invocation: true
argument-hint: "[optional: specific skill name or area to focus on]"
---

# Session-Based Skill Maintenance

## Purpose

Analyzes changes in the current session to detect and fix verification skill drift:

1. **Missing coverage** — Changed files not referenced by any verify skill
2. **Invalid references** — Skills referencing deleted or moved files
3. **Missing checks** — New patterns/rules not covered by existing checks
4. **Stale values** — Configuration values or detection commands that no longer match

## When to Run

- After implementing features that introduce new patterns or rules
- When modifying existing verify skills and wanting a consistency check
- Before PR to confirm verify skills cover changed areas
- When expected issues are missed during verification runs
- Periodically to align skills with codebase changes

## Registered Verification Skills

List of verification skills currently registered in the project. This list is updated when creating/deleting skills.

(No verification skills registered yet)

<!-- When skills are added, register in this format:
| Skill | Description | Covered File Patterns |
|-------|-------------|-----------------------|
| `verify-example` | Example verification | `src/example/**/*.ts` |
-->

## Workflow

### Step 1: Analyze Session Changes

Collect all files changed in the current session:

```bash
# Uncommitted changes
git diff HEAD --name-only

# Commits on current branch (when branched from main)
git log --oneline main..HEAD 2>/dev/null

# All changes since branching from main
git diff main...HEAD --name-only 2>/dev/null
```

Merge into a deduplicated list. If optional arguments specify a skill name or area, filter to only relevant files.

**Display:** Group files by top-level directory (first 1-2 path segments):

```markdown
## 세션 변경사항 감지

**이 세션에서 N개 파일 변경됨:**

| 디렉토리 | 파일 |
|----------|------|
| src/components | `Button.tsx`, `Modal.tsx` |
| src/server | `router.ts`, `handler.ts` |
| tests | `api.test.ts` |
| (루트) | `package.json`, `.eslintrc.js` |
```

### Step 2: Map Changed Files to Registered Skills

Reference the **Registered Verification Skills** section above to build a file-to-skill mapping.

#### Sub-step 2a: Check Registered Skills

Read each skill's name and covered file patterns from the **Registered Verification Skills** table.

When 0 skills are registered, jump directly to Step 4 (CREATE vs UPDATE Decision). All changed files are treated as "UNCOVERED".

When 1 or more skills are registered, read each skill's `.claude/skills/verify-<name>/SKILL.md` and extract additional file path patterns from:

1. **Related Files** section — Parse table to extract file paths and glob patterns
2. **Workflow** section — Extract file paths from grep/glob/read commands

#### Sub-step 2b: Match Changed Files to Skills

For each changed file collected in Step 1, match against registered skill patterns. A file matches a skill when:

- It matches the skill's covered file patterns
- It is located within a directory referenced by the skill
- It matches regex/string patterns used in the skill's detection commands

#### Sub-step 2c: Display Mapping

```markdown
### 파일 → 스킬 매핑

| 스킬 | 트리거 파일 (변경된 파일) | 액션 |
|------|--------------------------|------|
| verify-api | `router.ts`, `handler.ts` | CHECK |
| verify-ui | `Button.tsx` | CHECK |
| (스킬 없음) | `package.json`, `.eslintrc.js` | UNCOVERED |
```

### Step 3: Analyze Coverage Gaps for Affected Skills

For each AFFECTED skill (skills with matched changed files), read the full SKILL.md and check:

1. **Missing file references** — Changed files related to this skill's domain but not listed in Related Files section?
2. **Stale detection commands** — Do the skill's grep/glob patterns still match the current file structure? Run sample commands to test.
3. **Uncovered new patterns** — Read changed files and identify new rules, configurations, or patterns that the skill doesn't check. Look for:
   - New type definitions, enum variants, or exported symbols
   - New registrations or configurations
   - New file naming or directory conventions
4. **Orphaned file references** — Files listed in the skill's Related Files that no longer exist in the codebase?
5. **Changed values** — Specific values (identifiers, config keys, type names) that the skill checks have been modified in changed files?

Record each discovered gap:

```markdown
| 스킬 | 갭 유형 | 상세 |
|------|---------|------|
| verify-api | 파일 누락 | `src/server/newHandler.ts`가 Related Files에 없음 |
| verify-ui | 새 패턴 | 새 컴포넌트가 검사되지 않는 규칙을 사용 |
| verify-test | 오래된 값 | 설정 파일의 테스트 러너 패턴이 변경됨 |
```

### Step 4: CREATE vs UPDATE Decision

Apply the following decision tree:

```
For each group of uncovered files:
    IF files are related to an existing skill's domain:
        → Decision: UPDATE existing skill (expand coverage)
    ELSE IF 3 or more related files share common rules/patterns:
        → Decision: CREATE new verify skill
    ELSE:
        → Mark as "exempt" (no skill needed)
```

Present results to the user:

```markdown
### 제안 액션

**결정: 기존 스킬 UPDATE** (N개)
- `verify-api` — 누락된 파일 참조 2개 추가, 탐지 패턴 업데이트
- `verify-test` — 새 설정 패턴에 대한 탐지 명령어 업데이트

**결정: 새 스킬 CREATE** (M개)
- 새 스킬 필요 — <패턴 설명> 커버 (X개 미커버 파일)

**액션 불필요:**
- `package.json` — 설정 파일, 면제
- `README.md` — 문서, 면제
```

Use `AskUserQuestion` to confirm:
- Which existing skills to update
- Whether to create proposed new skills
- Option to skip entirely

### Step 5: Update Existing Skills

For each skill the user approved for update, read the current SKILL.md and apply targeted edits:

**Rules:**
- **Add/modify only** — Never remove existing checks that still work
- Add new file paths to **Related Files** table
- Add new detection commands for patterns found in changed files
- Add new Workflow steps or sub-steps for uncovered rules
- Remove references to files confirmed deleted from the codebase
- Update specific values (identifiers, config keys, type names) that have changed

**Example — Adding file to Related Files:**

```markdown
## Related Files

| File | Purpose |
|------|---------|
| ... existing entries ... |
| `src/server/newHandler.ts` | New request handler with validation |
```

**Example — Adding detection command:**

````markdown
### Step N: New Pattern Verification

**File:** `path/to/file.ts`

**Check:** Description of what to verify.

```bash
grep -n "pattern" path/to/file.ts
```

**Violation:** What it looks like when incorrect.
````

### Step 6: Create New Skills

**Important:** When creating a new skill, the skill name must be confirmed with the user.

For each new skill to create:

1. **Explore** — Read related changed files to deeply understand the patterns

2. **Confirm skill name with user** — Use `AskUserQuestion`:

   Present the patterns/domain the skill will cover and ask the user to provide or confirm a name.

   **Naming rules:**
   - Name must start with `verify-` (e.g., `verify-auth`, `verify-api`, `verify-caching`)
   - If user provides a name without the `verify-` prefix, automatically prepend it and inform the user
   - Use kebab-case (e.g., `verify-error-handling`, not `verify_error_handling`)

3. **Create** — Create `.claude/skills/verify-<name>/SKILL.md` using this template:

```yaml
---
name: verify-<name>
description: <one-line description>. Use after <trigger condition>.
---
```

Required sections:
- **Purpose** — 2-5 numbered verification categories
- **When to Run** — 3-5 trigger conditions
- **Related Files** — Table of actual file paths from codebase (verified with `ls`, no placeholders)
- **Workflow** — Check steps, each specifying:
  - Tool to use (Grep, Glob, Read, Bash)
  - Exact file paths or patterns
  - PASS/FAIL criteria
  - Fix method on failure
- **Output Format** — Markdown table for results
- **Exceptions** — At least 2-3 realistic "not a violation" cases

4. **Update related skill files** — After creating a new skill, the following 3 files must be updated:

   **4a. Update this file itself (`manage-skills/SKILL.md`):**
   - Add a new skill row to the **Registered Verification Skills** section table
   - On first skill addition, remove the "(No verification skills registered yet)" text and HTML comment, replace with table
   - Format: `| verify-<name> | <description> | <covered file patterns> |`

   **4b. Update `verify-implementation/SKILL.md`:**
   - Add a new skill row to the **Target Skills** section table
   - On first skill addition, remove the "(No verification skills registered yet)" text and HTML comment, replace with table
   - Format: `| <number> | verify-<name> | <description> |`

   **4c. Update `CLAUDE.md`:**
   - Add a new skill row to the `## Skills` table
   - Format: `| verify-<name> | <one-line description> |`

### Step 7: Validation

After all edits:

1. Re-read all modified SKILL.md files
2. Verify markdown format is correct (no unclosed code blocks, consistent table columns)
3. Confirm no broken file references — for each path in Related Files, verify file exists:

```bash
ls <file-path> 2>/dev/null || echo "MISSING: <file-path>"
```

4. Dry-run one detection command from each updated skill to validate syntax
5. Verify the **Registered Verification Skills** table and **Target Skills** table are in sync

### Step 8: Summary Report

Display the final report:

```markdown
## 세션 스킬 유지보수 보고서

### 분석된 변경 파일: N개

### 업데이트된 스킬: X개
- `verify-<name>`: N개의 새 검사 추가, Related Files 업데이트
- `verify-<name>`: 새 패턴에 대한 탐지 명령어 업데이트

### 생성된 스킬: Y개
- `verify-<name>`: <패턴> 커버

### 업데이트된 연관 파일:
- `manage-skills/SKILL.md`: Registered Verification Skills 테이블 업데이트
- `verify-implementation/SKILL.md`: Target Skills 테이블 업데이트
- `CLAUDE.md`: Skills 테이블 업데이트

### 영향없는 스킬: Z개
- (관련 변경사항 없음)

### 미커버 변경사항 (적용 스킬 없음):
- `path/to/file` — 면제 (사유)
```

---

## Quality Standards for Created/Updated Skills

All created or updated skills must have:

- **Actual file paths from codebase** (verified with `ls`), not placeholders
- **Working detection commands** — Using actual grep/glob patterns that match current files
- **PASS/FAIL criteria** — Clear conditions for pass and fail on each check
- **At least 2-3 realistic exceptions** — Descriptions of what is not a violation
- **Consistent formatting** — Same as existing skills (frontmatter, section headers, table structure)

---

## Related Files

| File | Purpose |
|------|---------|
| `.claude/skills/verify-implementation/SKILL.md` | Integrated verification skill (this skill manages the Target Skills list) |
| `.claude/skills/manage-skills/SKILL.md` | This file itself (manages the Registered Verification Skills list) |
| `CLAUDE.md` | Project instructions (this skill manages the Skills section) |

## Exceptions

The following are **not problems**:

1. **Lock files and generated files** — `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `Cargo.lock`, auto-generated migration files, and build outputs do not need skill coverage
2. **One-off config changes** — Version bumps in `package.json`/`Cargo.toml`, minor linter/formatter config changes do not need new skills
3. **Documentation files** — `README.md`, `CHANGELOG.md`, `LICENSE`, etc. are not code patterns requiring verification
4. **Test fixture files** — Files in directories used as test fixtures (e.g., `fixtures/`, `__fixtures__/`, `test-data/`) are not production code
5. **Unaffected skills** — Skills marked UNAFFECTED do not need review; most skills fall into this category in most sessions
6. **CLAUDE.md itself** — Changes to CLAUDE.md are documentation updates, not code patterns requiring verification
7. **Vendor/third-party code** — Files in `vendor/`, `node_modules/`, or copied library directories follow external rules
8. **CI/CD configuration** — `.github/`, `.gitlab-ci.yml`, `Dockerfile`, etc. are infrastructure, not application patterns requiring verification skills
