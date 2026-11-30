---
name: run-test-pass
description: Run a manual test pass in TestOrchestrator and record the results. Use when the user wants to start a test run, walk through test cases, record pass, fail or blocked results with notes or screenshots, or close a run.
---

# Run a test pass

Help the user execute a test run and leave a record a teammate can trust: one result per case, the failing step marked, a note that says what was seen, and evidence where it helps. All tools named here belong to the TestOrchestrator connector.

## The one rule

Record only what was observed. A result comes from the user telling you what happened, or from something you ran and saw yourself in this session. Never mark a case passed because it probably works, and never fill in results for cases nobody executed. Leave those untested.

## 1. Find or start the run

1. Call `get_projects` and match the project by name; the tools take the numeric id.
2. Call `get_test_runs`. If the user means a run that is already open, use it. Refer to runs by the reference shown to people (`TR-` plus the run number), not the internal id.
3. Otherwise call `start_test_run`. Give it a `title` that says what is being tested and when. Scope it with `folderIds` or `caseIds` when the user wants part of the repository; without them the run includes all the project's cases. If the user names a cycle or an environment, get the id from `get_cycles` or `get_environments` and pass `cycleId` or `environmentId`.
4. Call `get_statuses` once and keep the ids for the statuses you will record. Untested is the state before any result and cannot be recorded.

## 2. Work through the cases

Know which cases are in the run: call `get_run_results` with `includeCases` set to true. It lists the run's cases with their `caseId`, `caseNumber`, `title`, `folderId` and current status, one page at a time; pass `cases.nextCursor` as `casesCursor` until it is null. To list only the cases still to do, pass the Untested status id from `get_statuses` in `caseStatusIds`. `get_run_case_details` answers "not found or access denied" for a case that is not in the run.

For each case, in the order the user prefers:

1. Call `get_run_case_details` to read the steps. `steps[].position` is the step number.
2. Present the steps and let the user execute them, or execute them yourself only if the user asked you to and you have the means.
3. Call `record_test_result` with `statusId` and a `comment` that states what was seen, not just "failed". When a step failed or was blocked, also pass `steps`: one entry per step you have a result for, each with `position`, `statusId` and an optional `comment`. Steps you leave out stay unmarked, which is correct for steps that were not reached.
4. Pass `elapsedSeconds` when the user tells you how long it took.

If the answer is `RESULT_BUSY`, nothing was recorded: send the same call again after a few seconds.

## 3. Attach evidence

When the user gives you a screenshot or a log file for a result:

1. Call `prepare_attachment_upload` with `objectType` `TEST_RUN_RESULT`, the `runId`, the `resultId` (the `id` in the answer of the `record_test_result` call that recorded the result), and the file's name, content type and size.
2. Send the file's bytes with an HTTP PUT to the upload address it returns.
3. Call `create_attachment_from_upload` with the same target and the `fileKey`.

Add `stepPosition` to put an image on a specific step's note. Attach only files the user gave you for this purpose.

## 4. Summarise and close

1. Call `get_run_results` and report the totals by status. To name the failed and blocked cases, call it with `includeCases` set to true and `caseStatusIds` set to the Failed and Blocked status ids; read each one's failing step and note with `get_run_case_details`, or take them from the results you recorded in this session.
2. Ask before closing. A closed run can no longer be edited, and closing can start follow-up automation the workspace's admin has turned on, such as the Linear integration reviewing the results. Call `close_test_run` only when the user confirms.

Keep the summary short: what passed, what failed and where, what was not executed, and what the user should look at first.
