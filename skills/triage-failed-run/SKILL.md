---
name: triage-failed-run
description: Triage the failures in a TestOrchestrator test run. Use when the user asks why a run failed, wants failures grouped or summarised, asks what to fix first, or wants a failure report for a manual run or for automated results uploaded from CI.
---

# Triage a failed run

Turn a list of red results into a short account of what is actually wrong: which failures share a cause, which are new, and what to look at first. All tools named here belong to the TestOrchestrator connector. This skill reads; it writes only the two optional things in step 5, and only when the user says yes.

## 1. Pick the run

Call `get_projects`, then `get_test_runs`. Use the run the user names, or the most recent one with failures. If two runs could be meant, ask. Refer to runs as `TR-` plus the run number.

## 2. Collect the failures

1. Call `get_run_results` for the totals and the folder tree with its counts per folder. It does not contain steps.
2. Find the failed and blocked cases: call `get_run_results` again with `includeCases` set to true and `caseStatusIds` set to the ids of the failing statuses (Failed and Blocked from `get_statuses`, or every status that counts as a failure). Each entry has the case's `caseId`, `caseNumber`, `title`, `folderId` and current status; pass `cases.nextCursor` as `casesCursor` until it is null. For each case, call `get_run_case_details` and read the latest result: its status, its note (`results[].comment`), which step carries the failing status, the step notes and the attached files. In a large run, work through the list in pages and tell the user how many cases you read. For automated results, step 3 lists the failures with their fingerprints too.
3. For automated results, call `get_automated_results` with `run` set to the run reference and `outcome` set to `failed,errored,timed_out`. Each result carries a failure fingerprint; results with the same fingerprint failed the same way. Ask for `flaky_passed` separately: those passed only on retry.

## 3. Tell new from known

This works for automated results, which carry a fingerprint; results recorded by hand do not. For a case that failed, call `get_automated_results` with `case` set to the case reference (`C-` plus the case number) and `since` set to an ISO date a few weeks back. A case that has failed with the same fingerprint before is a known failure; one that passed until this run is new. Say which is which, and say when a failure has no automated history to compare with. New failures in a run that covers a recent change are the first suspects.

## 4. Group and classify

Group failures that share evidence: the same fingerprint, the same failing step, the same feature folder, the same environment. For each group, name the most likely kind of problem and the evidence for it:

- a defect in the product: the step's expected result is clear and the product did something else;
- a problem in the test: steps or data are out of date, or the expected result no longer matches an intended change;
- the environment: timeouts, sign-in or setup failures across unrelated cases;
- flaky: passes on retry, or fails with no change in between.

State each as a hypothesis with its evidence. Do not assert a root cause the results do not show, and say when the evidence is too thin to classify.

## 5. Optional follow-up, on the user's yes

- Record a defect link: when the user gives you an issue key, call `link_to_issue` with `relationType` `DEFECT`. Get the `sourceId` from `get_external_sources`. This writes the link in TestOrchestrator only; it does not create or change the issue in the tracker.
- Leave the analysis on a case: call `add_comment` with a few plain sentences.

## 6. Report

Lead with one or two sentences: how many cases failed, in how many distinct groups, and whether anything is new. Then one short entry per group, largest first: what failed, the evidence, the likely kind of problem, and a suggested next step. End with what you could not determine. Do not paste raw tool output or long logs.
