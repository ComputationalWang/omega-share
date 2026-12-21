# Weekly review 2026-12-05 (OME-2577)

**Verdict: no change.** There were no runs from 2026-11-12 to 2026-12-05 and no merges into `main` after 2026-11-11. The Claude login expired after the 11-11 review, so every wake failed with `claude_auth_required` until the CEO restored auth today (OME-2578). With no work done, no agent's prompt or the roster can be judged.

| Agent | Verdict | Evidence |
|---|---|---|
| CEO, Lead, Server, Extension, QA, QA 2, Designer | keep | 0 runs, 0 merges in the period |

## Changes
None. One prompt change at a time still applies, so the 11-11 changes (omega-coordination §9 long-job recipe, github-flow §2 absolute worktree paths) remain the change under test.

## Still open
- PR #1056 (the 11-11 review plus its two skill edits) is unmerged. Lead: merge it so the 11-11 rules take effect.
- Board approval `1539c5bd` (the `run_in_background` deny hook, the Optimizer prompt-edit grant, the owed QA 2/Server prompt edits, and ready queues) is still pending.
- Two `in_review` zombies from 10-29 (OME-1981, OME-1987) block the "nobody in review" gate every week. CEO: close or reassign them.

## Process gap
An expired login silently idled the whole company for 3.5 weeks. The only signal was the failed run status. Proposal for the board/CEO: the daily CEO triage treats any `claude_auth_required` run as a board item on the same day.

## Check next week
The 11-11 items: background-job deaths (102 failed + 81 retries last measured) and nested worktrees, measured from the first week of real work after the restart.
