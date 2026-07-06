---
name: executing-plans
description: Use when you have a written implementation plan to execute in a separate session with review checkpoints
---

# Executing Plans

## Overview

Load plan, review critically, execute all tasks, report when complete. This skill is for sessions WITHOUT subagent support — if subagents are available, use superpowers:subagent-driven-development instead.

**Announce at start:** "I'm using the executing-plans skill to implement this plan."

## The Process

```dot
digraph executing_plans {
    rankdir=TB;
    "Load plan" [shape=box];
    "Critical review: gaps or concerns?" [shape=diamond];
    "Raise with partner" [shape=box];
    "Create todos" [shape=box];
    "Next task" [shape=doublecircle];
    "Mark in_progress, execute" [shape=box];
    "Run verifications" [shape=box];
    "Verification passed?" [shape=diamond];
    "Debug and fix" [shape=box];
    "Mark completed" [shape=box];
    "All tasks done?" [shape=diamond];
    "Invoke finishing-a-development-branch" [shape=box];

    "Load plan" -> "Critical review: gaps or concerns?";
    "Critical review: gaps or concerns?" -> "Raise with partner" [label="yes"];
    "Critical review: gaps or concerns?" -> "Create todos" [label="no"];
    "Raise with partner" -> "Load plan" [label="plan updated"];
    "Create todos" -> "Next task";
    "Next task" -> "Mark in_progress, execute";
    "Mark in_progress, execute" -> "Run verifications";
    "Run verifications" -> "Verification passed?";
    "Verification passed?" -> "Debug and fix" [label="no"];
    "Debug and fix" -> "Run verifications";
    "Verification passed?" -> "Mark completed" [label="yes"];
    "Mark completed" -> "All tasks done?";
    "All tasks done?" -> "Next task" [label="no"];
    "All tasks done?" -> "Invoke finishing-a-development-branch" [label="yes"];
}
```

### Step 1: Load and Review Plan
1. Read plan file
2. Review critically — identify any questions or concerns
3. If concerns: Raise them with your human partner before starting
4. If no concerns: Create todos for the plan items and proceed

### Step 2: Execute Tasks

For each task:
1. Mark as in_progress
2. Follow each step exactly (plan has bite-sized steps)
3. Run verifications as specified — **never skip this**
4. Mark as completed only after verification passes

### Step 3: Complete Development

After all tasks complete and verified:
- Announce: "I'm using the finishing-a-development-branch skill to complete this work."
- **REQUIRED SUB-SKILL:** Use superpowers:finishing-a-development-branch

## Common Mistakes

| Mistake | Why it happens | Fix |
|---------|---------------|-----|
| Skipping plan review | Eagerness to start coding | Read the whole plan first; it takes 30 seconds |
| Skipping verification | "Looks right" confidence | Run the verification command — eyes lie, output doesn't |
| Marking done before verifying | Task feels complete | Verdict: only mark completed AFTER verification output confirms success |
| Guessing through blockers | Not wanting to interrupt | Ask immediately — guessing wastes more time than asking |
| Continuing after repeated failures | Sunk cost fallacy | After 3 failed fix attempts, stop and re-examine root cause |
| Executing on main/master branch | Forgot to check branch | Check `git branch` before first edit |
| Silently deviating from plan | "I know a better way" | Discuss deviations with your partner FIRST |

## Rationalization Prevention

| Excuse | Reality |
|--------|---------|
| "The plan is clear, I can skip review" | Even clear plans have hidden assumptions. Review catches them. |
| "This verification is just a formality" | Every verification in the plan exists because something broke without it. |
| "I fixed it, I'm sure it works now" | Confidence is not evidence. Run the command. |
| "I'll verify everything at the end" | Batch verification hides which step broke. Verify per task. |
| "It's a tiny change, no need to verify" | Tiny changes cause big breaks. Verifications are proportional to risk, not code size. |
| "The blocker is probably nothing" | If it blocked you, it's not nothing. Ask. |
| "I can adapt the plan as I go" | Deviations without discussion invalidate the plan's design. Talk first. |
| "This is taking too long, let me skip ahead" | Rushing creates rework. Each skipped step costs 10x later. |

## Red Flags — STOP and Reassess

- "I'll just read the plan quickly" — actually read it
- "This step feels optional" — it's not; plan authors put it there intentionally
- "Same error again, let me try one more thing" — after 3 failures, change approach
- "I know what the plan means, I don't need to check" — assumptions cause bugs
- "Let me just finish this and verify later" — verify now or risk compounding errors
- "The plan says to use X but Y is better here" — discuss before deviating
- "I'm on main... it'll be fine" — never implement on main without explicit permission

**All of these mean: Stop. Follow the plan. Verify before proceeding.**

## When to Stop and Ask for Help

**STOP executing immediately when:**
- Hit a blocker (missing dependency, test fails, instruction unclear)
- Plan has critical gaps preventing starting
- You don't understand an instruction
- Verification fails repeatedly (3+ times for same task)

## When to Revisit Earlier Steps

**Return to Review (Step 1) when:**
- Partner updates the plan based on your feedback
- Fundamental approach needs rethinking
- A fix requires changes that cascade across multiple tasks

## Quick Reference

| Situation | Action |
|-----------|--------|
| Starting | Load plan → Review → Create todos |
| Per task | in_progress → Execute → Verify → Complete |
| Verification fails | Debug (max 3 attempts) → Escalate if unresolved |
| Blocked | Stop immediately, ask partner |
| All tasks done | Invoke finishing-a-development-branch |
| Plan gap found | Raise concern, wait for update |
| On main branch? | Stop, ask for explicit permission |

## Integration

**Required workflow skills:**
- **superpowers:using-git-worktrees** — Ensures isolated workspace
- **superpowers:writing-plans** — Creates the plan this skill executes
- **superpowers:finishing-a-development-branch** — Complete development after all tasks

**If subagents are available:** Use superpowers:subagent-driven-development instead — it provides parallel execution, code review, and faster iteration. This skill is the fallback for single-agent sessions.
