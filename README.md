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
