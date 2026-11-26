# GitHub QA Testing Sync

Automated QA task intake with **GitHub Projects, n8n, Google Sheets, and OpenAI**.

Collect every task that reaches the `TESTING` column of a GitHub Project, decide whether it needs a manual tester (`QA`) or a developer (`DEV`), translate the summary into Ukrainian, and generate a ready-to-use manual test checklist for the QA team, all in a single Google Sheet.

## 📸 Workflow Overview

### 1. GitHub TESTING <-> Google Sheets sync

![GitHub TESTING to Google Sheets sync - n8n Workflow](Doc/GitSetTicket.jpg)

### 2. QA checklist generator

![QA checklist generator - n8n Workflow](Doc/AddUADeskr.jpg)

## 📌 About the Project

In many teams, tasks land in the `TESTING` column and then nobody is sure who should check them and how. Developers get tasks that only a browser tester could verify, while manual testers receive tasks that need DevTools, API calls, or database access.

**GitHub QA Testing Sync** automates this triage:

- It pulls issues and pull requests from a GitHub Project into a Google Sheet.
- It classifies each task as `QA` (can be checked by a manual tester in the browser) or `DEV` (needs tools or has no visible behavior).
- It writes the decision back to the GitHub Project, so the board and the sheet always agree.
- It produces a short step-by-step checklist in Ukrainian for every `QA` task.

The project consists of two independent n8n workflows that share one Google Sheet.

## ✨ Key Features

- **Automated sync** - scheduled execution every 2 hours (configurable) plus manual start.
- **GitHub Projects v2 support** - reads items through the GraphQL API with pagination.
- **Rule-based pre-check** - obvious cases (docs-only, chore/CI, backend-only, existing tester) are decided without AI.
- **AI classification** - OpenAI decides `QA` or `DEV` using a strict "browser-only tester" policy and explains the decision.
- **Ukrainian translation** - title, problem summary, and assignment reason are translated for the QA team.
- **Two-way tester sync** - the `Tester` field in the GitHub Project and the sheet are kept consistent.
- **QA checklists** - numbered manual test steps and an expected result, in plain text.
- **Safety limits** - per-run limits, a dry-run mode, and automatic halt on suspicious GitHub responses.
- **Incremental processing** - only new or changed tasks are processed, so AI usage stays low.

## 🏗️ Architecture

The solution consists of two workflows:

1. **Sync workflow** - reads the GitHub Project and the sheet, plans changes, classifies tasks, and updates both sides.
2. **Checklist workflow** - reads the sheet, finds `QA` tasks without a checklist, and generates one.

```text
 GitHub Project (TESTING)
          |
          v
 +---------------------------+        +-----------------------------+
 | 1. Sync workflow          |        | 2. Checklist workflow       |
 |    every 2 hours          |        |    every 3 hours            |
 |                           |        |                             |
 |  classify QA / DEV (AI)   |        |  read QA rows w/o checklist |
 |  translate to Ukrainian   |        |  fetch task description     |
 +-------------+-------------+        |  write checklist (AI)       |
               |                      +--------------+--------------+
               v                                     |
        Google Sheet  <------------------------------+
               |
               v
   Tester field written back to GitHub Project
```

### Sync Workflow Execution Flow

```text
Schedule Trigger / Manual Start
          |
          v
        Config
          |
          v
  Read Existing Sheet Rows
          |
          v
   Map Project Fields
          |
          v
  Get Light Items  <----+
          |             | (next page)
          v             |
      Page Info --> Has Next Page?
                        |
                        v
                  Plan Changes
                        |
         +--------------+--------------+
         |              |              |
     Is detail?     Is direct?     HALT: review
         |              |
   Get Details     Direct Rows
         |              |
     Build Row          |
         |              |
    Needs AI?           |
     |       |          |
    yes      no         |
     |       |          |
 Limit AI  Finalize     |
     |      Rows        |
     v       |          |
 Loop Over   +----+-----+
  Items           |
     |            v
 Classify    Git item? (no AI) --> Set Tester in GitHub Project
 and Translate    |
     |            v
 Build Sheet  Upsert (no AI)
   Rows
     |
 Git item? (AI) --> Set Tester in GitHub Project
     |
     v
 Upsert (AI row)
```

### Checklist Workflow Execution Flow

```text
Schedule Trigger / Manual Start
          |
          v
        Config
          |
          v
    Read Sheet Rows
          |
          v
Pick Rows Without Checklist
          |
          v
   Loop Over Items <-------------------+
          |                            |
          v                            |
   Get Description (GitHub)            |
          |                            |
          v                            |
   Write Checklist (OpenAI)            |
          |                            |
          v                            |
     Build Update                      |
          |                            |
          v                            |
       Skipped? --yes-----------------+
          | no                         |
          v                            |
 Write Checklist to Sheet -------------+
```

## ⚙️ How It Works

### Workflow 1: GitHub TESTING <-> Google Sheets sync

#### 1. Triggers and configuration

The workflow starts every 2 hours or manually. The `Config` node holds all run settings:

| Parameter | Default | Description |
|---|---|---|
| `dryRun` | `false` | If `true`, the sheet is updated but nothing is written to the GitHub Project. |
| `forceReclassify` | `false` | Ignores existing `QA`/`DEV` values for tasks in `TESTING` and classifies them again. |
| `targetRepo` | empty | Process only one repository (`owner/repo`). |
| `targetIssueNumber` | empty | Process only one issue or pull request number. |
| `maxAiPerRun` | `100` | Maximum number of AI classifications per run. |
| `maxGitWrites` | `100` | Maximum number of `Tester` updates pushed to GitHub per run. |
| `maxDetailsPerRun` | `100` | Maximum number of detail requests (body and changed files) per run. |
| `maxLeavePerRun` | `100` | Safety limit for tasks leaving `TESTING` in a single run. |

#### 2. Read the sheet and the GitHub Project

- `Read Existing Sheet Rows` loads the current sheet.
- `Map Project Fields` stores the GitHub Project ID, the `Tester` field ID, and the option IDs for `QA` and `DEV`.
- `Get Light Items` runs a GraphQL query against `https://api.github.com/graphql` and fetches 100 items per page: status, tester, title, URL, dates, repository, and labels.
- `Page Info` and `Has Next Page?` loop until all pages are loaded.

#### 3. Plan changes

The `Plan Changes` Code node compares GitHub with the sheet and produces one of three results per task:

- **detail** - the task is new, its title or update time changed, or it has no classification yet. Full details are needed.
- **direct** - only light fields changed (status, labels, tester). The sheet is updated without any further requests.
- **halt** - a safety stop.

It also marks sheet rows that no longer exist in the project as `REMOVED`.

Safety guards:

- If GitHub returns 0 tasks while the sheet is not empty, nothing is changed.
- If more tasks than `maxLeavePerRun` leave `TESTING` at once, the run stops for manual review.

#### 4. Get details and build a row

`Get Details` fetches the task body and the list of changed files. `Build Row` cleans the text and applies rule-based pre-checks, in this order:

1. The tester is already set in the GitHub Project or in the sheet - keep it.
2. All changed files are docs or fixtures - `DEV`.
3. `docs` / `chore` / `ci` / `test` / `refactor` prefix without UI files - `DEV`.
4. Czech localization - `DEV`.
5. AI / assistant / MCP / LLM work - `DEV`.
6. Backend-only files - `DEV`.
7. UI files changed or an `[FE]` prefix - `QA` as a **hint only**.

Tasks that are already classified skip the AI step.

#### 5. AI classification and translation

The `Classify and Translate` node sends the task to OpenAI and expects strict JSON:

```json
{
  "tester": "QA",
  "summaryUa": "...",
  "problemSummary": "...",
  "problemSummaryUa": "...",
  "assignmentReason": "...",
  "assignmentReasonUa": "..."
}
```

The prompt defines the tester as a person with only a browser: no DevTools, API clients, database, logs, or code. A task is `QA` only if every important result is visible on screen. `DEV` is the default.

If the model returns invalid JSON, only metadata is saved and the task is retried on the next run.

#### 6. Write results

- `Upsert (AI row)` and `Upsert (no AI)` use **Append or Update** in Google Sheets, matching rows by `Key`.
- `Set Tester in GitHub Project` calls the `updateProjectV2ItemFieldValue` GraphQL mutation to set the `Tester` field (only when it is empty and `dryRun` is `false`).

### Workflow 2: QA checklist generator

#### 1. Pick rows

The workflow runs every 3 hours or manually. `Pick Rows Without Checklist` selects sheet rows where:

- `Tester (QA/DEV)` is `QA`;
- `In TESTING` is `TRUE`;
- `QA checklist (UA)` is empty.

The `Config` node limits the batch (`maxPerRun`, default 200) and can target a single task (`targetKey`).

#### 2. Fetch the description

`Get Description` loads the title and body of the issue or pull request (and the changed files for pull requests) through the GitHub GraphQL API.

#### 3. Generate the checklist

`Write Checklist` asks OpenAI (low temperature) to produce:

- 3 to 8 short numbered steps;
- one final line `Очікуваний результат: ...`;
- plain text only, written for a browser-only tester, with no file or component names;
- extra steps for reload, direct URL, and the Back button when routes are mentioned;
- a warning line if the description has no testing steps.

The task text is treated as untrusted input, not as instructions.

#### 4. Save

`Build Update` trims the text to 4000 characters. If the model returned nothing, the row is skipped and retried later. Otherwise `Write Checklist to Sheet` updates the `QA checklist (UA)` column for the matching `Key`.

## 📊 Google Sheet Structure

Create a sheet named **`Testing`** with these columns in the first row:

| Column | Description |
|---|---|
| `Key` | Unique task key, e.g. `your-org/frontend#123`. Used for matching. |
| `Date` | Creation date. |
| `URL` | Link to the issue or pull request. |
| `Tester (QA/DEV)` | Classification result. |
| `Repository` | Repository name with owner. |
| `Issue` | Issue or pull request number. |
| `Summary` | Original title. |
| `Problem summary` | Short English summary of the problem. |
| `Assignment reason` | Why the task is `QA` or `DEV`. |
| `Paths` | Changed files (pull requests). |
| `Status` | Status in the GitHub Project (or `REMOVED`). |
| `Priority` | Priority label, if any. |
| `Labels` | Comma-separated labels. |
| `Updated` | Last update time. |
| `Tester name` | Optional, for manual use. |
| `Summary (UA)` | Ukrainian title. |
| `Problem summary (UA)` | Ukrainian problem summary. |
| `Assignment reason (UA)` | Ukrainian assignment reason. |
| `In TESTING` | `TRUE` / `FALSE`. |
| `QA checklist (UA)` | Generated checklist (written by workflow 2). |

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and scheduling |
| GitHub GraphQL API | Reading Projects v2 items, issues, pull requests; updating the `Tester` field |
| Google Sheets | Shared task table |
| OpenAI | QA/DEV classification, translation, checklist generation |
| JavaScript | Change planning, rule-based pre-checks, row building |

## 🔐 Configuration

The exported workflows contain placeholders instead of real values. Replace them before activating:

| Placeholder | Where | Description |
|---|---|---|
| `YOUR_GOOGLE_SHEET_ID` | All Google Sheets nodes | ID of your spreadsheet (from its URL). |
| `YOUR_GOOGLE_SHEETS_CREDENTIAL` | All Google Sheets nodes | Select your Google Sheets OAuth2 credential. |
| `YOUR_GITHUB_HEADER_AUTH_CREDENTIAL` | All GitHub GraphQL nodes | Select your Header Auth credential for GitHub. |
| `YOUR_OPENAI_CREDENTIAL` | `OpenAI Chat Model` nodes | Select your OpenAI credential and choose a model. |
| `YOUR_GITHUB_PROJECT_ID` | `Map Project Fields` | GraphQL node ID of your GitHub Project (starts with `PVT_`). |
| `YOUR_TESTER_FIELD_ID` | `Map Project Fields` | ID of the single-select `Tester` field (starts with `PVTSSF_`). |
| `YOUR_QA_OPTION_ID` / `YOUR_DEV_OPTION_ID` | `Map Project Fields` | Option IDs of the `QA` and `DEV` values in the `Tester` field. |

Also set the **timezone** in the workflow settings (the exports use `UTC`).

### GitHub requirements

- A GitHub Project (v2) with a `Status` field that has a **`TESTING`** value, and a single-select `Tester` field with `QA` and `DEV` options.
- A Header Auth credential in n8n: header name `Authorization`, value `Bearer YOUR_GITHUB_TOKEN`. The token needs access to the repositories and the `project` scope to update the `Tester` field.

To find the project and field IDs, you can query the GitHub GraphQL API (for example in the GitHub GraphQL Explorer) for your project's `id`, `fields`, and single-select `options`.

### Security Recommendations

- Store tokens and API keys only in n8n Credentials, never inside node parameters or Code nodes.
- Never commit GitHub tokens, OpenAI keys, or Google credentials to GitHub.
- Remove IDs and internal names from exported workflow JSON files before publishing.
- Start with `dryRun = true` and `targetRepo` / `targetIssueNumber` to test on a single task.
- Use a dedicated GitHub token with the minimum required permissions.

## 🎯 Customization

The classification rules were written for a specific team. Adapt them to yours:

- **Prompt** - the `Classify and Translate` node contains the QA/DEV policy and examples (for example, the "AI work is DEV" and "Czech localization is DEV" rules).
- **Rule-based pre-checks** - the `Build Row` node contains path and title patterns (`isDoc`, `isUi`, `isBe`, prefixes, keywords).
- **Languages** - the output is Ukrainian. Change the prompts in `Classify and Translate` and `Write Checklist` to use another language.
- **Status name** - the `TESTING` status is hard-coded in `Plan Changes`.
- **Comments and messages** - some code comments and safety messages are in Russian.

## ⚠️ Limitations

- Classification quality depends on how well the issue or pull request describes expected results and verification steps.
- The AI decision is a recommendation: a human should review borderline cases.
- Task keys must follow the `owner/repo#number` format.
- Checklists are based only on the description text, so poorly described tasks get a draft with a warning line.
- The workflows write into the same sheet; avoid running them manually at the same time.

## 📁 Repository Structure

```text
github-qa-testing-sync/
│
├── README.md
├── LICENSE
│
├── Doc/
│   ├── GitSetTicket.jpg
│   └── AddUADeskr.jpg
│
└── Workflow/
    ├── github-testing-sheet-sync.json
    └── qa-checklist-generator.json
```

The repository contains:

- `README.md` - project documentation.
- `LICENSE` - license file.
- `Doc/GitSetTicket.jpg` - screenshot of the sync workflow.
- `Doc/AddUADeskr.jpg` - screenshot of the checklist workflow.
- `Workflow/github-testing-sheet-sync.json` - exported n8n sync workflow.
- `Workflow/qa-checklist-generator.json` - exported n8n checklist workflow.

## 🚀 Import Workflows

1. Create the Google Sheet and the GitHub Project fields described above.
2. Download both JSON files from the `Workflow/` directory.
3. In n8n, create a new workflow and select **Import from File**. Import `github-testing-sheet-sync.json` first, then `qa-checklist-generator.json`.
4. Replace all placeholders described in the [Configuration](#-configuration) section.
5. Set `dryRun = true` in the `Config` node and run the sync workflow manually.
6. Check the sheet, then set `dryRun = false`.
7. Run the checklist workflow manually once to verify the output.
8. Activate both workflows (the exported files are inactive by default).

## 🎯 Project Goal

Remove the guesswork from the `TESTING` stage: every task is routed to the right person, explained in the QA team's language, and, when it is a manual check, comes with a ready checklist.

## 📄 License

This project is licensed under the MIT License - see the `LICENSE` file for details.
