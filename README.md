# TestOrchestrator for AI assistants

![TestOrchestrator logo](assets/logo.png)

[TestOrchestrator](https://testorchestrator.com) is a test management tool: test cases, test runs, results, cycles and the links between tests and the issues they cover. This repository holds what an AI assistant needs to work in it:

- the address of the **TestOrchestrator MCP server**, a remote server with 40 tools that acts as the signed-in user, and
- five **skills**: short written workflows that tell an assistant how to do common QA jobs well with those tools.

It contains no executable code. Everything here is JSON and Markdown.

## What you can ask

- "Write test cases for this user story and link them to ENG-123."
- "Start a regression run for the Checkout folder and record my results as I go."
- "Why did last night's run fail? Group the failures and tell me what is new."
- "Which test cases cover these five issues, and did they pass in the release run?"
- "These Playwright tests upload results but show as unmatched. Map them to our cases."

## The MCP server

| | |
| --- | --- |
| URL | `https://api.testorchestrator.com/mcp` |
| Transport | Streamable HTTP (remote; nothing to install or run) |
| Sign-in | OAuth in your browser, or a personal API key for clients without a browser |
| Works on | Every TestOrchestrator plan, Free included |

The server's 40 tools cover:

| Area | Tools |
| --- | --- |
| Discovery | `get_projects`, `get_folders`, `get_fields`, `get_tags`, `get_statuses`, `get_environments`, `get_lifecycles`, `get_cycles`, `get_external_sources`, `get_users` |
| Projects and folders | `create_project`, `create_folder`, `update_folder` |
| Test cases | `get_test_cases`, `get_test_case`, `search_test_cases`, `create_test_case`, `update_test_case` |
| Comments | `get_comments`, `add_comment`, `update_comment`, `delete_comment` |
| Test runs and results | `start_test_run`, `get_test_runs`, `get_run_results`, `get_run_case_details`, `record_test_result`, `update_test_run`, `close_test_run` |
| Cycles | `create_cycle`, `update_cycle`, `reopen_cycle` |
| Attachments | `prepare_attachment_upload`, `create_attachment_from_upload` |
| Traceability | `link_to_issue`, `get_cases_for_issue`, `get_coverage_gaps` |
| Automated results | `get_automated_results`, `get_case_by_automation_key`, `set_automation_key` |

Every tool is documented with its arguments in the [tool reference](https://testorchestrator.com/docs/mcp/tools?ref=github).

## The skills

| Skill | What the assistant does with it |
| --- | --- |
| [`write-test-cases`](skills/write-test-cases/SKILL.md) | Reads the project's templates and folders, searches for existing cases, writes cases with concrete steps and expected results, and links them to the issue they cover. |
| [`run-test-pass`](skills/run-test-pass/SKILL.md) | Starts or continues a run, records a result per case with the failing step and a note, attaches evidence, and summarises before closing. |
| [`triage-failed-run`](skills/triage-failed-run/SKILL.md) | Reads a run's failures, groups those that share a cause, separates new failures from known ones, and reports what to look at first. |
| [`traceability-report`](skills/traceability-report/SKILL.md) | For a list of issues, finds the covering cases and their latest results, and reports which are covered and passed, failing, not executed, or not covered. |
| [`map-automation`](skills/map-automation/SKILL.md) | Finds automated results that match no case, proposes the case for each test, and sets automation keys once you confirm. |

The skills ask before they create many cases, close a run or change an automation key.

## Set up

You need a TestOrchestrator account; [sign up free](https://testorchestrator.com/?ref=github). The first time a client uses the server it opens a TestOrchestrator page in your browser, where you choose the workspace and whether the client may make changes or only read.

### Claude (claude.ai, Claude Desktop, Cowork)

Add the connector from the Claude directory: [TestOrchestrator](https://claude.ai/directory/connectors/testorchestrator).

To add the skills as well, go to **Customize > Plugins > Add > Add marketplace** and enter this repository's address.

### Claude Code

Connector and skills together:

```
/plugin marketplace add testorchestratorhq/testorchestrator-mcp
/plugin install testorchestrator@testorchestrator
```

Connector only:

```
claude mcp add --transport http testorchestrator https://api.testorchestrator.com/mcp
```

Then run `/mcp`, pick `testorchestrator` and authenticate.

### Cursor

Add the server to `.cursor/mcp.json` in your project, or to `~/.cursor/mcp.json` for every project:

```json
{
  "mcpServers": {
    "testorchestrator": {
      "url": "https://api.testorchestrator.com/mcp"
    }
  }
}
```

### VS Code (GitHub Copilot)

```
code --add-mcp '{"name":"testorchestrator","type":"http","url":"https://api.testorchestrator.com/mcp"}'
```

When the server first starts, VS Code asks to sign in: choose Allow, then approve in the TestOrchestrator page that opens.

### Codex

In the Codex app's Plugins settings, under MCPs, add a server with the URL above, choose Authenticate, then approve in the TestOrchestrator page that opens.

### Other clients, scripts and CI

Any MCP client that supports OAuth 2.1 with dynamic client registration can connect with the URL alone. For clients without a browser, use a personal API key; see the [MCP server guide](https://testorchestrator.com/docs/mcp?ref=github).

This repository also follows the [Agent Plugins](https://agent-plugins.org) layout (`plugin.json`, `mcp.json` and `skills/` at the root), for tools that load plugins in that format.

## Permissions

- The server acts as you. It can see and change only what your role in TestOrchestrator allows, in the one workspace you approve.
- On the approval page you can untick "make changes" to connect read-only.
- Access tokens last one hour and renew on their own; a connection lasts at most 90 days. You can end it at any time under Connected apps in TestOrchestrator.

## What is sent, and where

This plugin runs nothing on your computer and stores nothing. It gives your assistant the server's address and five sets of written instructions.

- **Tool calls** go to `https://api.testorchestrator.com/mcp`. They carry what the job needs: project and case ids, titles, steps, results, notes, comments, issue keys and automation keys.
- **Files you ask the assistant to attach** are sent by an HTTP PUT to a short-lived upload address that TestOrchestrator issues for that file, on its file storage at Amazon Web Services.
- **`map-automation`** has the assistant read test names in your test files so it can propose matches. To find matching cases it sends each test id, and words from the test names, to TestOrchestrator. Only the ids you confirm are saved as automation keys.
- **AI features inside TestOrchestrator.** If your workspace has AI features on, linking a case to an issue has TestOrchestrator read that issue from your connected tracker and send it with the case to its AI provider, to write an insight for the link. If a workspace admin has turned on the Linear integration's QA agent, closing a run sends the run's results to that AI provider. Both are workspace settings and behave the same as in the app.

Your assistant's own provider handles your conversation under its own terms; this plugin does not change that.

[Privacy notice](https://testorchestrator.com/privacy) | [Sub-processors](https://testorchestrator.com/privacy/sub-processors) | [Terms](https://testorchestrator.com/terms)

## Support

- Documentation: [MCP server guide](https://testorchestrator.com/docs/mcp?ref=github) and [tool reference](https://testorchestrator.com/docs/mcp/tools?ref=github)
- Email: support@testorchestrator.com
- Security reports: see [security.txt](https://testorchestrator.com/.well-known/security.txt)

## License

[MIT](LICENSE). Copyright (c) 2026 Test Orchestrator Ltd. The licence covers the files in this repository; the TestOrchestrator service is covered by its own [terms](https://testorchestrator.com/terms).
