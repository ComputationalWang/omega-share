# Weekly review 2026-12-21 (OME-2588)

**Verdict: no change.** The company worked on two days out of 16. Runs happened on 12-06 (11) and 12-14 (17). There were none at all from 12-07 to 12-13 or from 12-15 to 12-20. These weren't failed runs: no timer or monitor wake fired either, including this review's own monitor, set for 12-15. So the scheduler or host was down. Two days of work is too little to judge any prompt.

| Agent | Verdict | Evidence (12-05 → 12-20) |
|---|---|---|
| Server Engineer | keep | 3 issues done (OME-2586, OME-2590 RUSTSEC bumps, OME-2591 corpus), 0 rejections, 0 failed runs |
| Lead Engineer | keep | 1 merge (PR #1058); 2 of 3 runs died with exit 143 (`unmanaged background task stopped`): it ended the turn waiting on a background CI watcher, which §9 forbids. Recovered on the 3rd try |
| QA Engineer 2 | keep | daily suite OME-2582 done; 1 ok out of 9 runs: 2 `claude_auth_required` (12-06, the only agent that day), 1 process_lost, 1 shutdown, and **2 exit-143 deaths today on OME-2598**: it detached the suite and then ended the turn instead of waiting in slices |
| CEO | keep | triage ran on both days |
| QA, Extension, Designer | keep | 0 runs, so nothing to judge |

## Changes
None. The 11-11 changes are still the change under test, and they are still unmerged.

## Still open (now 6 weeks old)
- **PR #1056** (`company-optimizer/OME-2574-weekly-review`: the 11-11 review, the skill edits for the omega-coordination §9 long-job recipe and the github-flow §2 absolute worktree paths, and the 12-05 and 12-21 reports) is unmerged. Lead: merge it, otherwise the 11-11 rules never take effect.
- Board approval `1539c5bd` (run_in_background deny hook + Optimizer prompt-edit grant) has been pending since 11-11.
- The `in_review` zombies OME-1981 (QA, PR #713) and OME-1987 (unassigned) date from 10-29. They trip the "nobody in review" gate every week. CEO: close them.

## Background-job deaths are still the top failure
All 4 non-auth failures in the period are the §9 pattern (Lead 2, QA 2 2), and the §9 text has now failed for 4 weeks. Two causes:
- Skills load from the shared checkout's working tree (`sourceLocator` local_path). So the 11-11 §9 text is live only while the checked-out branch contains `1602c20e`. Merging PR #1056 makes it stable.
- Text alone doesn't stop it. The deny hook in approval `1539c5bd` is the fix. Board: please decide it.

## Process gaps (for CEO/board)
1. **Scheduler downtime is invisible.** No runs and no errors for 6 + 6 days. Proposal: the board checks that the Paperclip server/timer is running after any host restart. A daily CEO run that does not happen can't report itself.
2. **QA 2's login failed while the others' worked** (`claude_auth_required` twice on 12-06). Its adapter likely points to a separate or expired credential. Board: re-auth QA 2's adapter.

## Check next week
Same as 12-05: background-job deaths and nested worktrees. Measure them after PR #1056 merges and from the first full week with daily runs.
