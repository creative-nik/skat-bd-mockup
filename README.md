# SKAT BD Intelligence System – mockup

Clickable mockup of an AI-supported tool for scouting project opportunities and supporting bid/no-bid decisions.

**Status:** mockup v0.4 (Western Balkans WB6 pilot), scoring model v0.3. All opportunities, references and experts in this repository are fictional sample data.

## Screens

- **Opportunity register** – live tenders and early pipeline signals, with type, procurement route, eligibility risk and next action; search, filters, sorted by deadline; add a lead.
- **Assessment** – tender summary, tracking (type, procurement route, contracting authority, eligibility risk with per-donor note, partner need, next action), Pass 1 screening (0–3 × 6 criteria), knock-out checks, weighted bid/no-bid score (W1–W7), GO / CONDITIONAL GO / NO-GO recommendation (TRACK for pipeline signals), recommended role, key gaps, management decision and a generated bid/no-bid note.
- **References & experts** – reference list and anonymised expert profiles (codes only). SKAT can import its filled Excel templates; files are read in the viewer's browser only and are never uploaded or stored in this repository.
- **Automatic matching** – references and experts are matched to each opportunity by theme, country, funder, role and availability, with suggested scores that a person applies or overrides; each criterion shows whether it comes from data or is judged manually.
- **Settings** – adjustable weights and thresholds.

Edits are stored only in the viewer's browser (localStorage). The final decision always rests with management; the tool only recommends.

## Run

Open `index.html` in a browser, or view it on GitHub Pages.

## Version 0.5 (separate link)

Version 0.5 is published separately at `/v05/` (https://creative-nik.github.io/skat-bd-mockup/v05/); the main page keeps version 0.4. New in 0.5:

- **Automatic screening** – all six Pass 1 scores are calculated from the Strategy tab (theme, country and service priorities, contract thresholds); a service-layer or eligibility score of 0 stops the lead. Every score can be overwritten and reset to automatic.
- **Automatic tracking fields** – default procurement route and eligibility risk per funder, partner need built from the gaps, next action from stage and deadline.
- **Strategy tab** – theme, country and service priorities, funder defaults and contract parameters, editable; all leads are re-scored at once.
- **Quick add from text** – paste a tender notice and the tool suggests title, country, funder, theme, service type, tender or signal, deadline, value and client.
- **Positioning hint** – the bid/no-bid note suggests SECO / IFI framing for the theme.
- **Monitoring tab** – weekly and monthly sources with links, "checked" dates and overdue flags.
- **Pipeline overview** – leads by country, funder group and recommendation.

All data remains fictional sample data.

## Version 0.6 (separate link)

Version 0.6 is at `/v06/` (https://creative-nik.github.io/skat-bd-mockup/v06/). Versions 0.4 (main page) and 0.5 (`/v05/`) stay unchanged. New in 0.6:

- **Import leads from Excel** – load many leads at once with the opportunities template; duplicates are skipped.
- **Copy register as a table** – paste the register into Excel or an email.
- **Outcome and learning** – record submitted / won / lost / withdrawn with the reason; a Learning tab shows win rates by funder, country and theme and how often the tool's recommendation matched the decision.
- **Risk flags** – tick named risks; they appear in the bid/no-bid note and suggest the risk score.
- **Edit data in the tool** – add, edit or delete references, expert profiles and partners.
- **Partner list and suggestions** – import a partner list; the tool suggests partners for each lead's partner need.
- **Calendar** – deadlines, decision dates and expected signals for the next 8 weeks.

All data remains fictional sample data, including 7 fictional past leads for the learning view.

## Version 1.0 (separate link) – full mockup, waiting only for real data

Version 1.0 is at `/v10/` (https://creative-nik.github.io/skat-bd-mockup/v10/). Earlier versions stay unchanged. New in 1.0:

- **Dashboard** – pipeline value, expected value (value × likelihood of winning), funnel, deadlines by month, team workload.
- **New-leads inbox** – a simulated weekly scan; staff accept or reject each notice with a reason.
- **Tender document reader** – upload terms of reference (PDF); eligibility, turnover, similar assignments and key experts are found with page numbers and proposed as knock-out checks.
- **Expert fit matrix** – required positions against anonymised profiles; gaps flagged for an associate or partner.
- **Competitors and past awards** – likely competitors, typical values and partners from a sample awards list.
- **Decision log and note export** – who decided what and when; the note downloads as Word or prints to PDF.
- **Signal-to-tender link**, **bid preparation** (team, checklist, effort and cost, partner email drafts), **learning suggestions** and **roles** (BD staff, technical lead, management approver).
- **Data readiness** – an import route, check and gap report for every SKAT data source; templates and test files in `/v10/templates/`.

All data is fictional sample data.
