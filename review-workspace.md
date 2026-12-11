# Review workspace structure

1. Create a review workspace in the project root named `review_<branchName>`, replacing `/` and `\` in the branch name with `-`. Use the branch being reviewed.
2. The workspace's main file is `review-file.md`. It is a concise index of the ticket and the supporting files relevant to the review.
3. Add supporting files only as needed:
   1. `FAQ.md` for reusable answers and review findings.
   2. `TODO.md` for unresolved work that has no created follow-up ticket.
   3. `follow-up-jira-tasks.md` for follow-up items with created Jira tickets.
   4. `manual-tests.md` for manual test procedures, results, and remaining gaps.
   5. `detail-<topic>.md` for detailed investigation linked from the relevant FAQ, TODO, or follow-up entry.
4. Put file-specific instructions at the top of that file under the heading `Instructions for creating and maintaining this file, not part of the actual sample content`. A sample workspace showing this structure is in <a href="review_feature-EXAMPLE-123-example-change/review-file.md" style="color: #0969da"><code style="color: #0969da">review_feature-EXAMPLE-123-example-change\review-file.md</code></a>.
5. Use numbered headings and kebab-case filenames. Keep each piece of information in one authoritative place and link to it rather than duplicating it.
6. Use clickable HTML anchors for workspace file and code references, with URLs relative to the file containing the link and inline-code labels showing project-relative paths. Link ticket keys to their issue trackers.
7. The workspace should give a new agent the information needed to understand, review, or continue the work, building on prior agents' useful findings and reducing repeated investigation.
8. Exclude historical material unless a specific part is necessary to understand the current code, decisions, known risks, or next steps.
