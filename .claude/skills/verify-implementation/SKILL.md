---
name: verify-implementation
description: Sequentially runs all verify skills in the project to generate an integrated verification report. Use after feature implementation, before PRs, or during code review.
disable-model-invocation: true
argument-hint: "[optional: specific verify skill name]"
---

# Implementation Verification

## Purpose

Sequentially runs all registered `verify-*` skills to perform integrated verification:

- Execute checks defined in each skill's Workflow
- Reference each skill's Exceptions to prevent false positives
- Present fix recommendations for discovered issues
- Apply fixes and re-verify after user approval

## When to Run

- After implementing new features
- Before creating a Pull Request
- During code review
- When auditing compliance with codebase rules

## Target Skills

List of verification skills that this skill runs sequentially. `/manage-skills` automatically updates this list when creating/deleting skills.

(No verification skills registered yet)

<!-- When skills are added, register in this format:
| # | Skill | Description |
|---|-------|-------------|
| 1 | `verify-example` | Example verification description |
-->

## Workflow

### Step 1: Introduction

Check the skills listed in the **Target Skills** section above.

If optional arguments are provided, filter to only those skills.

**When 0 skills are registered:**

```markdown
## 구현 검증

검증 스킬이 없습니다. `/manage-skills`를 실행하여 프로젝트에 맞는 검증 스킬을 생성하세요.
```

Terminate the workflow in this case.

**When 1 or more skills are registered:**

Display the contents of the Target Skills table:

```markdown
## 구현 검증

다음 검증 스킬을 순차 실행합니다:

| # | 스킬 | 설명 |
|---|------|------|
| 1 | verify-<name1> | <description1> |
| 2 | verify-<name2> | <description2> |

검증 시작...
```

### Step 2: Sequential Execution

For each skill listed in the **Target Skills** table, perform the following:

#### 2a. Read Skill SKILL.md

Read the skill's `.claude/skills/verify-<name>/SKILL.md` and parse the following sections:

- **Workflow** — Check steps and detection commands to execute
- **Exceptions** — Patterns considered non-violations
- **Related Files** — List of files to check

#### 2b. Run Checks

Execute each check defined in the Workflow section in order:

1. Use the tools specified in the check (Grep, Glob, Read, Bash) for pattern detection
2. Compare detected results against the skill's PASS/FAIL criteria
3. Exempt patterns matching the Exceptions section
4. For FAIL results, record issues:
   - File path and line number
   - Problem description
   - Fix recommendation (with code example)

#### 2c. Record Per-Skill Results

Display progress after each skill execution:

```markdown
### verify-<name> 검증 완료

- 검사 항목: N개
- 통과: X개
- 이슈: Y개
- 면제: Z개

[다음 스킬로 이동...]
```

### Step 3: Integrated Report

After all skills complete, consolidate results into a single report:

```markdown
## 구현 검증 보고서

### 요약

| 검증 스킬 | 상태 | 이슈 수 | 상세 |
|-----------|------|---------|------|
| verify-<name1> | PASS / X개 이슈 | N | 상세... |
| verify-<name2> | PASS / X개 이슈 | N | 상세... |

**발견된 총 이슈: X개**
```

**When all verifications pass:**

```markdown
모든 검증을 통과했습니다!

구현이 프로젝트의 모든 규칙을 준수합니다:

- verify-<name1>: <통과 내용 요약>
- verify-<name2>: <통과 내용 요약>

코드 리뷰 준비가 완료되었습니다.
```

**When issues are found:**

List each issue with file path, problem description, and fix recommendation:

```markdown
### 발견된 이슈

| # | 스킬 | 파일 | 문제 | 수정 방법 |
|---|------|------|------|-----------|
| 1 | verify-<name1> | `path/to/file.ts:42` | 문제 설명 | 수정 코드 예시 |
| 2 | verify-<name2> | `path/to/file.tsx:15` | 문제 설명 | 수정 코드 예시 |
```

### Step 4: User Action Confirmation

When issues are found, use `AskUserQuestion` to confirm with the user:

```markdown
---

### 수정 옵션

**X개 이슈가 발견되었습니다. 어떻게 진행할까요?**

1. **전체 수정** - 모든 권장 수정사항을 자동으로 적용
2. **개별 수정** - 각 수정사항을 하나씩 검토 후 적용
3. **건너뛰기** - 변경 없이 종료
```

### Step 5: Apply Fixes

Apply fixes according to user selection.

**When "Fix All" is selected:**

Apply all fixes in order and display progress:

```markdown
## 수정 적용 중...

- [1/X] verify-<name1>: `path/to/file.ts` 수정 완료
- [2/X] verify-<name2>: `path/to/file.tsx` 수정 완료

X개 수정 완료.
```

**When "Fix Individually" is selected:**

For each issue, show the fix and confirm approval via `AskUserQuestion`.

### Step 6: Re-verification After Fixes

When fixes have been applied, re-run only the skills that had issues and compare Before/After:

```markdown
## 수정 후 재검증

이슈가 있었던 스킬을 다시 실행합니다...

| 검증 스킬 | 수정 전 | 수정 후 |
|-----------|---------|---------|
| verify-<name1> | X개 이슈 | PASS |
| verify-<name2> | Y개 이슈 | PASS |

모든 검증을 통과했습니다!
```

**When issues remain:**

```markdown
### 잔여 이슈

| # | 스킬 | 파일 | 문제 |
|---|------|------|------|
| 1 | verify-<name> | `path/to/file.ts:42` | 자동 수정 불가 — 수동 확인 필요 |

수동으로 해결한 후 `/verify-implementation`을 다시 실행하세요.
```

---

## Exceptions

The following are **not problems**:

1. **Projects with no registered skills** — Display a guidance message and terminate, not an error
2. **Skill's own exceptions** — Patterns defined in each verify skill's Exceptions section are not reported as issues
3. **verify-implementation itself** — Does not include itself in the Target Skills list
4. **manage-skills** — Not included in target list since it does not start with `verify-`

## Related Files

| File | Purpose |
|------|---------|
| `.claude/skills/manage-skills/SKILL.md` | Skill maintenance (manages the Target Skills list in this file) |
| `CLAUDE.md` | Project instructions |
