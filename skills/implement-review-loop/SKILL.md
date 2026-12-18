---
name: implement-review-loop
description: Implement a change with an independent review and fix loop. Use when the user asks to implement with a review loop or review group, requests repeated review and fixes, or requires independent approval before completion. Not for standalone reviews or ordinary implementation.
---

# Implement Review Loop

**Done:** the requested behavior is implemented, required checks pass, and an independent reviewer approves the exact current scoped change. The implementer owns edits. The reviewer is read-only.

## Set the bounds

Identify the acceptance criteria, relevant repository rules, verification, and starting state, including pre-existing staged, unstaged, and untracked changes. Preserve unrelated work. Make routine implementation decisions within scope; ask only for consequential decisions you cannot resolve from the available evidence.

Before editing, confirm that the host can run a separate reviewer with access to the work. Use the host’s supported review mechanism. If no compatible reviewer is available, try safe recovery; if still unavailable, report the blocker and stop before editing. Honor explicit reviewer model, reasoning effort, and mode on every pass; an unqualified model refers to the reviewer, not the implementer. Report unsupported settings rather than substituting silently. Otherwise use the strongest compatible configured reviewer or role, falling back to the configured default if ranking is unknown. Prefer high reasoning where available and standard mode unless fast mode is explicitly requested. A separate agent may use the same model.

## Implement and review

Implement the scoped change, run the required and relevant checks, and inspect the scoped diff. Give the reviewer a neutral brief: requirements, repository rules, baseline, current diff (including new files), and check results. Point it to the actual files and surrounding code; do not bias the verdict or resend unchanged material it can still access.

On every pass the reviewer checks the whole current change, including regressions introduced by fixes. Check correctness, requirements, tests, failure handling, security, maintainability, and repo conventions where relevant. Use only checks that do not modify the reviewed work. Findings need severity, evidence (file and line when applicable), impact, and a concrete correction. Unmet requirements, defects introduced or exposed by the change, and existing defects that prevent it from working are in scope regardless of severity. List unrelated issues and optional improvements separately.

Return exactly one verdict:

- `APPROVED`: full review complete, no actionable in-scope findings; say `clean`.
- `CHANGES_REQUIRED`: full review complete with actionable in-scope findings.
- `BLOCKED`: essential access, capability, or evidence is missing; name it and report any established findings.

## Fix and finish

Validate findings, fix every valid in-scope issue, and rerun affected checks. Give the same reviewer the updated state and concise evidence for any disputed findings; request another full pass. If that session cannot be resumed, disclose the replacement and hand over the same configuration, current evidence, and open findings. Never replace a working reviewer to seek a different verdict.

Continue until the current state passes or a real blocker remains after safe recovery. Respect cancellation and user budgets. Do not substitute self-review or old approval for current independent approval. Report any required check that did not run or technical disagreement that remains unresolved; do not claim completion in either case.

Report the change, checks actually run, final verdict and number of passes, significant fixes, and any reviewer replacement. Approval means the final reviewer found no actionable in-scope issues, not that the software has no bugs.
