---
name: traceability-report
description: Report requirement traceability and release readiness from TestOrchestrator. Use when the user asks which test cases cover an issue, whether a ticket, feature or release has been tested, how much of the repository is linked to requirements, or for a coverage or readiness summary.
---

# Traceability and readiness report

Answer "is this tested, and did it pass?" for a set of issues, with the evidence behind each answer. All tools named here belong to the TestOrchestrator connector. This skill only reads.

## What the tools can and cannot tell you

- `get_cases_for_issue` answers the question for one issue: the test cases linked to it, whatever the kind of link.
- `get_coverage_gaps` returns counts: per object type, how many objects in the project are not linked to any external issue. It is a number, not a list.
- The tools do not list the issues in the team's tracker. The issue keys come from the user: a list, a release note, a pull request description. If the user gives none, ask for them.

Say so plainly when a question goes beyond this, rather than estimating.

## 1. Set up

1. Call `get_projects` and match the project by name.
2. Call `get_external_sources` to get the source id for the tracker and the relation options. If the project has no source, traceability is not set up there: report that and stop.

## 2. For each issue, find the cases and their latest result

1. Call `get_cases_for_issue` with the `sourceId` and the `issueKey`. It needs the "View external references" permission and looks only in projects where the user has it. It returns every case linked to the issue, but it does not say what kind each link is.
2. Decide which of those cases cover the issue. A link can mean the case covers the issue (`COVERS`), that the issue is a defect the case found (`DEFECT`), or neither. `get_cases_for_issue` identifies each case by `testCaseId`, which is the case's id, not the case number people see. For each linked case:
   - Call `get_test_case` with that id to get its `caseNumber` and title. If the answer says the record is deleted, leave the case out.
   - Call `search_test_cases` with the case number as the query and take the result whose `id` equals the `testCaseId`. Read its `coversIssueKeys`: only a case that lists this issue key there counts as coverage. Do not use any other field to decide.
3. To know whether the coverage passed, find the run that matters. Call `get_test_runs` and pick the run the user names, or the latest run of the release's cycle (`get_cycles` lists cycles). Then call `get_run_case_details` for each covering case in that run and read the latest result's status. A case that is still untested has no result, and for a case that is not in the run the tool answers "not found or access denied": report both as not executed, not as passed.

## 3. Project-wide picture

Call `get_coverage_gaps` for the project, with the `sourceId` when the user cares about one tracker. Report the counts as the tool gives them, for example "41 test cases have no linked issue". Do not turn a count into a list of names.

## 4. Report

Give one table, one row per issue:

| Issue | Covering cases | Latest result | Verdict |
| --- | --- | --- | --- |

Use these verdicts and no others:

- **Covered and passed**: at least one covering case, all executed in the chosen run, all passed.
- **Covered, failing**: a covering case failed or is blocked. Name the case and the failing step.
- **Covered, not executed**: covering cases exist but have no result in the chosen run.
- **No test case linked**: nothing covers the issue.

Below the table, state which run the results come from, the project-wide count from step 3, and anything you could not check. A readiness summary is a statement of these facts; the decision to release stays with the user.
