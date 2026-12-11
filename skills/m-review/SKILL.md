---
name: m-review
description: Review the current branch in any repository. Use when asked for a branch or code review, including review of bugs, requirements, tests, code quality, or performance.
---

# Review the current branch

Perform a read-only review of the current branch and report only actionable, newly introduced findings.

1. Establish the repository, current branch, and relevant change set. Compare the branch with its merge base against the appropriate target branch; include staged and unstaged changes when they are part of the requested review. Do not review unrelated files or pre-existing behavior as if the branch introduced it.
2. Before reviewing implementation, look for `review_<branchName>/review-file.md`, replacing `/` and `\` in the branch name with `-`. Read the governing file and relevant linked TODO, follow-up, FAQ, or detail files for the ticket, acceptance criteria, design decisions, and known issues. Do not create files during a read-only review; if it does not exist, proceed using available repository and change context.
3. Trace changed behavior through relevant code and tests. Check for bugs, regressions, inconsistent behavior, missed acceptance criteria, and important code-quality or performance problems. Keep recommendations focused; do not report subjective style preferences or speculative improvements as defects.
4. Assess every new or modified test for meaningful setup, execution of the intended behavior, and assertions that would fail if the behavior regressed. Check important boundary, error, and alternate-path cases, and identify material test gaps. Do not call a test ineffective merely because it does not duplicate coverage already provided elsewhere.
5. Compare potential findings with the review workspace. Do not repeat an issue or follow-up already recorded there unless you have a distinct, newly evidenced finding beyond the documented item.
6. Report findings first, ordered by severity and then confidence. For each, include severity, file and line(s), the concrete failure or risk, and why the changed code causes it. Include only findings supported by code or test evidence. Separate optional improvements from bugs, and omit them unless they are consequential and clearly actionable.
7. Briefly state any important test-quality gaps and checks that could not be completed. Do not claim tests were run unless you actually ran them.

Do not modify code or files during a review. If the user asks to fix findings, treat that as a separate implementation task.
