# np-finance

np-finance is a command-line Python tool that helps a small non-profit's treasurer keep the
budget in Google Sheets, review reimbursement requests that arrive by email, and turn both into
board reports that open in a browser.

[![CI](https://github.com/aberson/np-finance/actions/workflows/ci.yml/badge.svg)](https://github.com/aberson/np-finance/actions/workflows/ci.yml)
[![Python 3.12+](https://img.shields.io/badge/python-3.12%2B-blue)](pyproject.toml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

![Reimbursement review showing totals, request statuses, and next actions for a fictional non-profit](docs/screenshots/reimbursement-queue.png)

*The reimbursement review report, rendered by the real template with fictional names and
amounts.*

**In use:** on 2026-10-28 a live run built and published all five board reports from the live
budget and finance workbooks and the archived reimbursement email. The
[run record](docs/main-report-set.md#latest-operational-run-2026-10-28) also notes that the
figures are not yet signed off as financially accurate.

## Run it

Needs **Python 3.12+** and **[uv](https://docs.astral.sh/uv/)**.

```powershell
git clone https://github.com/aberson/np-finance.git
cd np-finance
uv sync --locked --extra dev
uv run np-finance --help
```

To connect your own spreadsheet, copy `config.example.toml` to `config.toml` and follow
**[SETUP.md](SETUP.md)**. Google credentials are required for anything that reads the budget;
Gmail access is optional and read-only.

## Status

**Works today**

- Budget: edit amounts in a Sheets tab, preview the changes, then save them with a backup first.
- Budget analysis and two HTML reports per fiscal year: a full internal one and a public one
  without payee or receipt details.
- Reimbursements: download request emails, sort their line items into a ledger, and build a
  review queue showing each request's status and next step, with click-to-view source receipts.
- One command builds five board reports (reimbursement queue and summary, budget snapshot,
  fundraising summary, profit-and-loss summary). It reads the finance workbook without changing
  it and replaces the previous set only when every report passes its checks.

**Not done yet**

- The five-report set runs on live data, but its numbers are not yet signed off. Spending
  categories still need a mapping table, so budget actuals show as "Unknown" for now.
- Fully automatic receipt linking for new requests. Today, new receipt images can be attached
  with suggested outlines, which stay marked for review.
- Automatic creation of the treasurer summary slide. A
  [fictional example slide](docs/examples/treasurer-snapshot.pptx) exists.
- Planned or in progress: classroom budget pages, a redesigned budget snapshot, treasurer notes, monthly
  archive pages for paid requests, and an approved-requester check for reimbursements.
- Not built: an admin web app, reimbursement totals flowing back into the budget, and Drive
  upload of reports. The tool never sends email or makes payments; a person does both.

The [project plan](docs/plans/master_plan.md) has the detailed record.

## What it does

- **Plan the budget.** Edit amounts in Google Sheets and check changes before saving.
- **Review reimbursements.** See each request, its status, and what needs to happen next.
- **Explain the numbers.** Track fundraising, spending, and progress against the budget.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/budget-workflow-dark.svg">
  <img alt="Edit the annual budget, preview changes, update the Sheet with a backup, then prepare reports and comparisons." src="docs/diagrams/budget-workflow-light.svg">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/reimbursement-workflow-dark.svg">
  <img alt="Collect receipt emails, organize the ledger and review queue, review each request, then draft a response or record a payment." src="docs/diagrams/reimbursement-workflow-light.svg">
</picture>

Each request keeps its items, decision, open questions and a draft reply together. New requests
stay **unreviewed** until a person records a decision; the tool's suggestions never authorize
payment.

![Reimbursement request with item decisions, a question to resolve, and an email draft](docs/screenshots/reimbursement-detail.png)

A one-slide treasurer summary brings together cash on hand, money raised, spending and progress
toward the year's goals. This one is a hand-made fictional example; automatic creation is not
built yet.

![Fictional treasurer snapshot showing bank balances, fundraising, spending, budget progress, and a plain-language summary](docs/screenshots/treasurer-snapshot.png)

Every workflow, with its commands, is in **[How np-finance is used](docs/workflows.md)**.

## Guides

| I want to… | Read |
|---|---|
| See every workflow and its commands | [How np-finance is used](docs/workflows.md) |
| Edit the budget or understand the spreadsheet | [Spreadsheet guide](docs/using-the-spreadsheet.md) |
| Connect Google and run the tool | [Setup guide](SETUP.md) |
| Load receipts and refresh the review queue | [Receipt guide](docs/loading-receipts.md) |
| Check the receipt behind a queue item | [Receipt viewer guide](docs/receipt-viewer.md) |
| Build and publish the five-report set | [Main Report Set guide](docs/main-report-set.md) |
| Run reports in GitHub Actions | [Monthly reports](docs/workflows.md#monthly-reports-in-github-actions-optional) |
| Ask an AI assistant for help | [Example prompts](docs/ask-an-ai-assistant.md) |

## Privacy

The repository is public; the data is private. Real configuration, credentials, emails and
financial reports stay in local files that Git ignores. Every example, test and picture here uses
fictional data, and a check in CI scans tracked files for leaked keys. The tool does not use an AI
model.

## For developers

Python, pandas and matplotlib handle the numbers and charts. Jinja2 renders the reports. Google
access uses `gspread` and Google's API client.

```powershell
uv sync --locked --extra dev --extra slides --extra web
uv run ruff check .
uv run ruff format --check .
uv run mypy --strict np_finance
uv run pytest -q
uv run python scripts/check_no_identity.py
```

Native PDF parser tests need Windows and the `slides` extra. Full-package mypy and the complete
web-enabled suite require `web`; start the loopback Firestore emulator and install Chromium as
described in the [shared-workflow runbook](docs/shared-workflow-proof.md) first. The base
installation can still run its regression suite without `web`. See [CI](.github/workflows/ci.yml)
for the Linux test split.

The project was renamed in October 2026; see the
[rename and compatibility notes](docs/project-rename.md).

## License

[MIT](LICENSE).
