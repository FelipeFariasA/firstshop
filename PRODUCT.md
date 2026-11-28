# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack
Static HTML/CSS/JS in a single file (`finanzas/index.html`), no build step. Deployed on Vercel from `master` (https://fugas-de-plata.vercel.app); also published as a Claude artifact.

## Users
Anyone in Chile with one or more checking accounts (cuenta corriente) who suspects money is slipping away and wants to know where. They use it on both phone (quick check: "how am I doing, what am I losing") and desktop (longer sessions: importing statements, recategorizing movements, planning cuts). Spanish (Chile) speakers; amounts in CLP.

## Product Purpose
Turn a bank statement (cartola) into a clear answer to "where am I losing money and how much could I save". Success: within seconds of opening, the user sees how much they are losing and the concrete actions that recover it.

## Positioning
Not a budgeting app or a bank dashboard: it reads the statement the user already has and names the leaks (bank fees, credit-line interest, forgotten subscriptions and price rises, delivery, small daily spending, duplicate charges) with an estimated monthly/annual saving per leak. Data never leaves the browser.

## Operating Context
- Input: CSV/Excel cartolas downloaded from Chilean banks (Banco de Chile, Santander, BCI, BancoEstado, Scotiabank, Itaú…), or rows pasted from Excel. Optional sync with the Tupana connector when opened inside Claude.
- Chilean banking vocabulary: cartola, cargos/abonos, comisión de mantención, línea de crédito, impuesto de timbre, giros, PAC, transferencias.
- Typical rhythm: monthly review around payday / month end, plus occasional checks.

## Capabilities and Constraints
- Screens: Resumen (KPIs, spend by category, income vs spend by month, top merchants, 50/30/20), Fugas y ahorro (leaks with severity and saving), Movimientos (searchable table, editable category that learns per merchant), Importar (file, paste, Tupana, backup/restore).
- All data in localStorage per browser; no backend, no accounts.
- Must work at phone width and in light/dark themes.
- Estimates are not financial advice; the app must say so.

## Evidence on Hand
- No real users, testimonials or metrics yet. Demo data (`demoData()` in `finanzas/index.html`) is synthetic and must stay labeled as example data.

## Product Principles
1. Lead with the loss: the number lost and the number recoverable come before everything else.
2. Every finding ends in an action the user can take this week.
3. Privacy is a feature: say clearly that data stays on the device.
4. Speak plain Chilean Spanish, not finance jargon.
5. Fast to glance on a phone, deep enough to work on a desktop.
