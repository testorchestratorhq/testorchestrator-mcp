---
name: map-automation
description: Map automated tests to TestOrchestrator test cases with automation keys, so results uploaded from CI land on the right cases. Use when the user sets up result reporting from Playwright, JUnit, pytest or another runner, sees unmatched automated results, or asks to link automated tests to test cases.
---

# Map automated tests to test cases

An uploaded automated result is matched to a test case by its automation key: the test id the result carries, such as a Playwright title path or a JUnit `classname.name`. A result whose key no case holds stays unmatched. This skill finds those and sets the keys. All tools named here belong to the TestOrchestrator connector.

## 1. Find what is unmatched

1. Call `get_projects` and match the project by name.
2. Call `get_automated_results` with `case` set to `unmatched`, and a `since` date if the user only cares about recent uploads. Each result carries the test id it was uploaded with. That exact string is the key to set: use it as uploaded, character for character.
3. If nothing has been uploaded yet, read the test names from the user's test files instead and build the keys the way the user's reporter does. Tell the user these keys are your reading of the files and should be confirmed against the first real upload. Reporter setup is described at https://testorchestrator.com/docs/api-keys/report-automated-results.

## 2. Find the case for each test

For each test id:

1. Call `get_case_by_automation_key`. If a case already holds the key, there is nothing to do. If it answers with a deleted case, note it for step 4.
2. Otherwise call `search_test_cases` with the distinctive words of the test's name. It matches words in the case title and the case number, not meaning, so try a second wording before concluding that no case exists.
3. Decide how sure you are: the titles describe the same behavior, or they only share words.

## 3. Propose the mapping and wait

Show a table before changing anything:

| Automated test | Proposed case | Confidence | Note |
| --- | --- | --- | --- |

List separately the tests with no matching case. Wait for the user to confirm or correct the table. A wrong key sends every future result of that test to the wrong case, so do not set keys on a guess.

## 4. Set the keys

For each confirmed row, call `set_automation_key` with `project`, `caseId` and `key`.

- `AUTOMATION_KEY_TAKEN`: another case holds this key; the answer names it. Report both cases and let the user choose. Do not move the key yourself.
- A deleted case still holds the key: tell the user, and pass `releaseFromDeletedCase` `true` only when they say to take it over.
- Keys are unique in a project, at most 200 characters, with no line breaks or tabs.
- Do not clear an existing key unless the user asks for exactly that.

For tests with no case, offer to create the cases first, then set their keys.

## 5. Confirm

Report how many keys were set, how many tests are still unmatched and why. Results uploaded before a key was set are not re-read by this skill; after the next upload, calling `get_automated_results` with `case` set to the case reference shows whether results now arrive on that case.
