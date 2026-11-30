---
name: write-test-cases
description: Write test cases in TestOrchestrator from a requirement, user story, issue, bug report or code change. Use when the user asks to create, draft or add test cases, or to cover a feature, a ticket or a pull request with tests.
---

# Write test cases

Turn a requirement into test cases that a tester who has never seen the feature can execute, filed where the team expects them and linked to the issue they cover. All tools named here belong to the TestOrchestrator connector.

## 1. Find the project and learn its shape

1. Call `get_projects` and match the project by name. The other tools take the numeric project id, never the name. If several projects could fit, ask which one.
2. Call `get_fields` for the project. It lists the templates and, for each, the fields with their ids, types and options. Pick the template that has a STEPS field unless the user names another. Note the field ids you will fill: the steps field, priority, and any required field.
3. Call `get_folders` and choose the folder whose name fits the feature. If none fits, propose a new folder name; do not file cases in an unrelated folder.
4. If the work comes from an issue, call `get_external_sources` to get the source id and the relation options for linking.
5. Only if the user wants tags, call `get_tags`. Tags must already exist; these tools do not create them. If a tag is missing, say so and continue without it.

## 2. Check what already exists

Search before you write. Call `search_test_cases` two or three times with different short phrases from the requirement. It matches text in the case title and the case number, not meaning, and several unrelated words in one query can find nothing, so search for one word or two adjacent words at a time. If you have an issue key, also call `get_cases_for_issue`.

Tell the user which existing cases you found. When one already covers a behavior, propose updating it with `update_test_case` instead of creating a duplicate, and ask before you change an existing case.

## 3. Design the cases

- One behavior per case. The title states the condition and the expected outcome, for example "Checkout rejects an expired card and keeps the cart".
- Cover the main path first, then boundaries, invalid input, and permission or role differences the requirement mentions. Leave out cases the requirement gives no basis for.
- Each step has an action and an expected result. Write the exact value to enter and the exact thing to observe, not "verify it works". Put the data to use in the action text, unless the project's steps field has its own Data column (see step 4).
- Use made-up test data. Never put real passwords, keys or personal data into a case.
- Set priority from the options `get_fields` lists, by impact if the behavior breaks.

## 4. Show the plan, then create

Before creating more than three cases, or any new folder, show the list of titles with folder and priority, and wait for the user's go-ahead. Skip this only if the user already said to create without review.

Then:

1. If needed, call `create_folder` and use the id it returns.
2. Call `create_test_case` once per case with `project`, `title`, `folder`, `templateId` and `fieldValues`. Each entry in `fieldValues` is `{ fieldId, value }`. A select takes one of its options. A STEPS field takes a list of rows, one per step, keyed `step_1` (step), `step_2` (data), `step_3` (expected result) and `step_4` (notes). Use only the keys `get_fields` shows as enabled for that field: by default these are `step_1` and `step_3`, and a row that carries a key that is switched off is refused with `CASE_STEP_SUBFIELD_NOT_ALLOWED`.
3. Link each case to its issue with `link_to_issue` and `relationType` `COVERS`, so the case counts as coverage. A link is written in TestOrchestrator only; the tracker is not changed. Linking needs a tracker source in the project (step 1.4).

## 5. Report

Give a short table: case reference, title, folder, priority, linked issue. Refer to a case the way the app shows it, `C-` plus the `caseNumber` the tools return, not by its internal id. Then list what you deliberately did not cover and why. Do not paste raw tool output.

## When a call is refused

- `PLAN_QUOTA_EXCEEDED`: the workspace is at a plan limit. Stop creating and tell the user what was and was not created.
- An answer whose `errorCode` ends in `_BUSY`: nothing was written. Send the same call again after a few seconds, once.
- "not found or access denied", or a permission error: the user's role does not allow it. Say so; do not try another route.
- `NO_ISSUE_TRACKER_SOURCE`: the project has no issue tracker source. A workspace admin connects one in the app. Create the cases without links and say the links are missing.
- When editing a text field that holds images, send back the field's `value` with your change, never its `displayValue`; otherwise the edit is refused so the images are not lost.
