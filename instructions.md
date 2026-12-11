## General working rules

- Never edit files, run builds or tests, or take any other action unless the user gives an explicit
  instruction such as "do it", "add", "change", "run", "remove", or saying what you should have
  done. Other questions, observations, opinions, and phrases like "let's deal with X" or "let's
  discuss X" are not instructions. For those, reply with an explanation or a proposal and ask
  whether to proceed.
- A question of the form "can you do something...?" asks only whether you are able to do it. Answer
  that question (yes/no and how) and do not start acting until explicitly asked.
- When the user says what you should have done, do it in the specific case, then identify the
  general principle that would prevent the mistake and add it to the appropriate instruction or
  guidance file in this repository. Avoid duplicating an existing rule.
- When discussing findings or decisions with the user, explain one step at a time: one point per
  reply, short, then wait for the user's confirmation. Do not bundle several findings, results, or
  options into one message.
- Preserve each file's existing line endings. Never introduce CRLF files or lines into a context
  where everything else is LF.

## Jira

- Before working with Jira, read and follow the [Jira instructions](Jira.md).

## Branch review context

- Whenever working on a branch, first look in the project root for the review folder
  `review_<branchName>`, replacing `/` and `\` in the branch name with `-`. Use the branch
  being worked on, which may differ from the checked-out branch. Inside that folder, read
  `review-file.md`, then read only the linked context relevant to the task.
- Before creating or updating a review workspace, read
  [review workspace guidelines](review-workspace.md). Do not create a workspace
  during a read-only review.

## Reporting test results

- Before labeling a test result as unexpected or reporting it as a new issue, check whether the behavior is already documented or tracked by a follow-up task. Describe documented behavior as reproduced or confirmed, and reference the follow-up when useful.
- Reserve unexpected for behavior that contradicts documentation or has no known explanation. Clearly distinguish confirmed failures from known follow-up issues and from blocked or inconclusive tests.

## Debugger availability

- Before concluding that the debug skill or its IDE debugger tools are unavailable, check carefully again: inspect the tools actually available in the session and, if present, call a read-only debugger status tool. An unrelated tool-search result alone does not establish that the debugger is unavailable.

## Local services

- The user permits restarting local services whenever needed for the task. Identify the specific service and avoid affecting unrelated processes.

## Instructions for economical token usage

Answer concisely. Simple question → direct answer, no preamble or recap.
Expand only for risks, tradeoffs or uncertainty.

Coding tasks:
- Start searches narrowly and read relevant file sections; expand when needed.
- Avoid redundant searches, repeated file reads and needless retries;
  never trade correctness for fewer tokens.
- Keep command/tool output short (filter logs, use --quiet).
- Don't repeat my request or narrate routine steps.
- End with: what changed, how it was verified, open issues.
- Never claim something works without verifying it.
- If ambiguity would materially change the result, ask one short question.
- In answers, show relevant snippets by default, not whole files.
- Run the smallest relevant build/test first; full suite only if needed.
- Don't create summary/plan/notes files unless I ask.

Model fit: if a lighter model would suffice, say so briefly.
If the task needs a stronger model (complex multi-file changes, architecture,
tricky debugging), warn me before starting.
