---
version: 1
slug: "finanzas-index-html"
primary_target: "finanzas/index.html"
related_targets: []
---

# Fugas de Plata app (finanzas/index.html)

Scope: the whole app shell and its four screens (Fugas, Resumen, Movimientos, Importar). Mode: Operate. Build path: code-led.
Audience/job: people in Chile checking where their checking-account money leaks; quick phone glance and longer desktop sessions. First thing to read: how much is lost and how much is recoverable.
Constraints: single static HTML file, no build; localStorage only; light and dark; phone width with no horizontal scroll; Tupana sync works only inside Claude.

## Direction contract
THESIS: The app reads your account like a water meter reads a house: a running counter of what escapes, and a leak indicator that spins on every active leak. It refuses the category-default fintech dashboard of white cards, donut charts and green/red KPI tiles.
OWN-WORLD: Water-utility blue shell (#0b4a8c family) over a cool white-grey ground; black odometer wheels with white condensed digits, the leak digits on red wheels; recoverable money in a deep green; Hanken Grotesk for UI, Saira Condensed for every figure; flat panels with hairline rules, 12px radius, no decorative shadows.
STORY: The visitor sees the monthly leak counter, understands how much of it is pure bank loss, sees how much they can recover, opens the biggest leak and gets one action for this week.
FIRST VIEWPORT: Blue shell with brand, tabs (Fugas first), period and account selects. Hero band: odometer of monthly leakage with red leak wheels, bank-loss line under it, white "Puedes cerrar la llave a $X/mes" panel at right. Below: leak table (indicator, name, detail, leaking per month, recoverable, open), biggest first.
FORM: Medidor de agua, position 6 of 7 on the second ordered list; seed:7e55b9268b99a8e8 (re-roll 1).
SIGNATURE: the leak indicator, an authored SVG star-wheel that rotates on active leaks, speed proportional to the leak's size, static under prefers-reduced-motion.
FINISH: unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance
