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
