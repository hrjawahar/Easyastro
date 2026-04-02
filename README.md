# D1–D9 Insight Mapper

A browser-only Vedic astrology interpretation tool built as a clean static package.

## What this build includes

- D1 and D9 manual entry grids
- Report name, focus selector, and analyst notes
- Structured interpretation output for:
  - Marriage / Relationship
  - Career / Earnings
  - Health / Stability
  - Wealth / Family Stability
- Additional dedicated section for **Foreign Travel / Settlement Potential**
- **Mahadasha Watch Flags** when a karaka planet is afflicted or debilitated in a domain-sensitive house
- Reference page with house meanings, planet characteristics, karaka mapping, and logic notes
- Browser-only local save history
- Downloadable HTML report

## Files

- `index.html` — main app shell
- `app.js` — data structures, rule logic, rendering, save/load, download
- `styles.css` — full UI styling
- `README.md` — implementation notes

## Important scope notes

This build is intentionally rule-based and static.

It **does not**:

- calculate charts from birth details
- calculate actual mahadasha timelines
- replace a trained astrologer’s nuanced reading

It **does**:

- preserve the D1/D9 grid-first structure
- remove suspense wording like “ghost name” from the first page
- add India-relevant foreign travel / settlement insight
- flag caution during the relevant planet’s mahadasha when afflicted/debilitated karakas are found in sensitive houses
- keep the reference page intact as a validation anchor
- remove Tamil translation for now to keep the outcome focused and cleaner

## How to run

### Option 1 — simplest

1. Extract the zip file.
2. Open `index.html` directly in Chrome, Edge, or Firefox.
3. Start entering D1 and D9 data.

### Option 2 — local static server

If your browser blocks any local feature unexpectedly, run a local static server:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

## Suggested validation flow

1. Check the lagna sign.
2. Verify all house signs.
3. Enter planets exactly as standard names:
   - Sun
   - Moon
   - Mars
   - Mercury
   - Jupiter
   - Venus
   - Saturn
   - Rahu
   - Ketu
4. Generate the report.
5. Cross-check the reference tab.
6. Save a few sample cases.
7. Download the report and review wording quality.

## Design decisions taken to avoid patching

- Single-file entry point with no framework dependency
- No build step required
- No backend dependency
- Local storage for save/load history
- Structured but readable rule engine instead of over-compressed scoring code
- Separated styling and logic into dedicated files for easier future extension

## Good next upgrades later

- birth detail to D1/D9 automatic calculation
- aspect engine with graha drishti and rashi drishti
- house-lord relationship matrix in the report itself
- yogas and cancellation logic
- domain-specific deeper narrative templates
- PDF export instead of HTML-only download
- English/Tamil toggle after interpretation quality is stabilized

## Caution

This tool is best used for structured educational interpretation, guided review, and comparative study — not as a deterministic predictor.
