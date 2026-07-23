# SKY REI - Loans (standalone)

Standalone Loans dashboard + QuickBooks export. Self-contained: this repo has everything it needs.

Files: index.html (the Loans page), support.js, loans-data.json, pl-data.json (loans-only - Interest Cost rows only, no other P&L data), qbo_map.json + xlsx.full.min.js (Export to QuickBooks), .nojekyll.

Entry: index.html. Needs internet (loads React + the xlsx library from CDN). LTV cards show '-' (balance-sheet data intentionally not included).
