# How np-finance is used

The full workflows, with commands, behind the short summary in the [README](../README.md).
All examples use fictional data.

- [Update the budget](#update-the-budget)
- [Tell the financial story](#tell-the-financial-story)
- [Work through reimbursements](#work-through-reimbursements)
- [Produce the Main Report Set](#produce-the-main-report-set)
- [Monthly reports in GitHub Actions (optional)](#monthly-reports-in-github-actions-optional)
- [Shared request queue web proof (optional)](#shared-request-queue-web-proof-optional)
- [Updating the README pictures](#updating-the-readme-pictures)

## Update the budget

Edit the **`FY<year> Budget`** tab in Google Sheets. Preview your changes, then apply them.
The tool saves a backup first and leaves actual spending and other years alone.
If your editable tab has a different name, set `budget_tab_template` under `[sheets]` in
private `config.toml`, for example `"FY{fy} - Editable Internal Budget"`. The same commands
then use that tab; `{fy}` is replaced with the requested fiscal year.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="diagrams/budget-workflow-dark.svg">
  <img alt="Edit the annual budget, preview changes, update the Sheet with a backup, then prepare reports and comparisons." src="diagrams/budget-workflow-light.svg">
</picture>

Reports read **Budget Timeseries**, the sheet's table of budget and actual amounts.
The [spreadsheet guide](using-the-spreadsheet.md) explains which tabs to edit.

<details>
<summary><strong>Budget and report commands</strong></summary>

```powershell
uv run np-finance sync-budget --fy 2027          # preview changes
uv run np-finance sync-budget --fy 2027 --apply  # back up, then save
uv run np-finance analyze --fy 2027             # show totals and comparisons
uv run np-finance report --fy 2027 --variant both
```

The last command saves two HTML reports in `reports/output/` and records the run in the
sheet's `report_log`:

- **Internal:** totals, grade allocations, category comparisons, and source rows for the board.
- **Public:** summary figures, with payee, receipt, and individual source details omitted.

Reports cover the selected fiscal year's available data. Leave out `--fy` on `report` to use
the current fiscal year. The source rows are annual summaries, not an itemized bank ledger.

</details>

## Tell the financial story

A single slide brings together cash on hand, money raised, spending, and progress toward the
annual goals. The short summary explains why the balance changed.

![Fictional treasurer snapshot showing bank balances, fundraising, spending, budget progress, and a plain-language summary](screenshots/treasurer-snapshot.png)

*Fictional copy of the approved treasurer snapshot prototype.
[Download the editable PowerPoint](examples/treasurer-snapshot.pptx).
Automatic slide creation is still in development.*

## Work through reimbursements

Fetch receipt emails from Gmail, or use an existing email export. The tool sorts line items,
checks totals, and prepares the review queue.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="diagrams/reimbursement-workflow-dark.svg">
  <img alt="Collect receipt emails, organize the ledger and review queue, review each request, then draft a response or record a payment." src="diagrams/reimbursement-workflow-light.svg">
</picture>

Each request shows its items, decision, payment status, and next step. New requests stay
**unreviewed** until a decision is recorded. Suggestions help with review; they do not authorize
payment. The treasurer sends replies and handles payments.

Emailed check photos do not automatically mark requests paid. Verified checks can be recorded
through a private audited operator payment after matching the approved request and amount.
See [check-payment handling](loading-receipts.md#checks-and-emailed-payment-evidence).

Manually flagged email and check-review cases can appear in the same report, with open/resolved
statuses and click-to-view source images. The end-to-end run preserves them; automatic discovery
of non-form email actions remains unfinished. See [follow-ups](main-report-set.md#email-follow-ups-and-check-review-in-the-queue).

![Reimbursement request with item decisions, a question to resolve, and an email draft](screenshots/reimbursement-detail.png)

*The items, open question, and draft reply stay together.*

Follow-up receipts and replies can be linked to the original request. Unclear matches remain
visible for review. If evidence behind an existing review changes or disappears, the refresh
stops so it can be checked.

Click an item in the queue to open its source receipt with a red outline around the matching
lines. Receipt pages and verified locations live in an optional private file beside the report;
items without one show **Receipt not linked**. See the
[receipt viewer guide](receipt-viewer.md).

<details>
<summary><strong>Receipt and review commands</strong></summary>

These commands assume the setup in the [receipt guide](loading-receipts.md) is complete,
including a category map and private review data file.

```powershell
# Download emails. Gmail access is read-only.
uv run np-finance fetch-mail --since 2026-07-01

# Check the complete local archive before updating the Sheet.
uv run np-finance ingest-receipts --source mail_samples --profile --originals-only
uv run np-finance map-receipts --source mail_samples

# Optional: back up and replace the Reimbursements tab.
uv run np-finance map-receipts --source mail_samples --write-tab Reimbursements

# Preview a review-queue refresh, then run it.
uv run np-finance update-reimbursements --dry-run
uv run np-finance update-reimbursements

# Rebuild the HTML from saved review data, without checking email.
uv run np-finance report-reimbursements
```

The Sheet ledger and private review report are separate. Refreshing the report does not update
Sheets or send email. Add `--fetch-since` to `update-reimbursements` to fetch mail first.
Configure `[receipt_refresh]` to attach future receipt images and suggested red outlines during
updates; uncertain matches remain visibly review-needed. See [receipt setup](receipt-viewer.md).
Both report commands also write `reports/output/reimbursement-queue-breakdown.copy.txt`,
with copyable six-line blocks for payments recorded in the last 30 days and active Approved and
Clarification item subtotals (Clarification is grouped by each request's recorded next step).
These labels follow the report recommendations; they do not record a payment approval.

</details>

## Produce the Main Report Set

One command builds five private reports from the same captured inputs: the reimbursement queue,
a reimbursement summary, a budget snapshot and a fundraising summary for the school year, and a
calendar-year CFO P&L summary. It reads the CFO workbook read-only, refreshes reimbursements as
`update-reimbursements` does, applies recorded adjustments, and publishes the new set only after
every report checks out. A failed run leaves the previous set in place.

Check first; the dry run validates everything and writes nothing:

```powershell
uv run np-finance end-to-end-run --as-of 2030-08-15 --dry-run
```

Then build and publish:

```powershell
uv run np-finance end-to-end-run --as-of 2030-08-15
```

Open `reports/output/main-report-set.html`. Setup, adjustments and recovery are in the
[Main Report Set guide](main-report-set.md).

## Monthly reports in GitHub Actions (optional)

The [monthly workflow](../.github/workflows/monthly-report.yml) builds both HTML reports in
GitHub Actions. It runs only when started by hand (**Actions** tab, **Monthly report**, **Run
workflow**). This public repository has no report secrets, so the workflow has no schedule.

To use it in your own copy, add two repository secrets: `GOOGLE_SA_KEY_B64` (the
service-account JSON, base64-encoded) and `PTA_CONFIG_B64` (your private `config.toml`,
base64-encoded). The run stops with a clear message if either is missing. Mail fetching stays on
your computer. To run it every month, add back the `schedule:` block described at the top of the
workflow file.

The workflow uploads **both reports**, including the internal version, as downloadable GitHub
files. Anyone signed in with repository read access can
[download them](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/download-workflow-artifacts).
For confidential data, use a private repository or change where the reports are delivered.
Private Drive upload is not built yet.

## Shared request queue web proof (optional)

The `web` extra adds an authenticated service for fixed
fictional requests, shared comments, and a reviewer-to-processor handoff. The reviewer approves
or does not approve; only the processor can complete an approved handoff. Completion does
not record a payment. Local checks use signed identities, real HTTP, Chromium, and Firestore
emulator transactions. Real two-account comments acceptance (M6) passed; hosted handoff
acceptance (M7) has passed. Opt-in `queue` mode adds six fixed fictional requests with independent
histories, current workflow counts, title/reference search, status/owner filters and direct detail
links. Reload or return to the queue to see shared changes. The queue build passed its tests,
independent reviews, and feature/main CI; its cloud image passed inspection. Hosted queue
acceptance (M8) remains pending. Ticket creation follows M8 and a separate engineering plan.
See the [delivery evidence](shared-request-queue-sync.md) and [shared-workflow runbook](shared-workflow-proof.md)
for startup, packaging, and the cloud acceptance procedures.

## Updating the README pictures

Capture the two reimbursement screenshots with fictional data:

```powershell
uv run --with playwright==1.58.0 python -m playwright install chromium
uv run --with playwright==1.58.0 python scripts/capture_readme.py
```

The [capture script](../scripts/capture_readme.py) renders the real report template without reading
private data or connecting to Google.

The [snapshot source](examples/treasurer-snapshot.pptx) is an editable, fictional slide.
After editing it, export its screenshot with desktop PowerPoint on Windows:

```powershell
powershell -NoProfile -File scripts/export_example_snapshot.ps1
```

Workflow diagrams are editable SVGs in [docs/diagrams](diagrams/), with light and dark
versions in the style of [skill-mesh](https://github.com/aberson/skill-mesh).
