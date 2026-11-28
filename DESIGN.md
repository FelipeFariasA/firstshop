---
name: Fugas de Plata
description: A water meter for a checking account; it counts what escapes each month and shows how much can be shut off.
colors:
  meter-blue: "#0b4a8c"
  meter-blue-raised: "#135aa6"
  meter-blue-rule: "#2f73bd"
  on-shell: "#ffffff"
  on-shell-muted: "#c7dbf2"
  cool-ground: "#f2f5f7"
  surface: "#ffffff"
  surface-sunk: "#eaf0f4"
  hairline: "#d9e1e8"
  ink: "#0d1b2a"
  ink-muted: "#45566a"
  ink-faint: "#6b7a8c"
  wheel-black: "#111417"
  leak-red: "#d4202c"
  leak-red-soft: "#e58a92"
  leak-red-wash: "#fde7e8"
  keep-green: "#0a7a5a"
  keep-green-wash: "#e2f4ec"
  caution-amber: "#9a5b00"
  caution-amber-wash: "#fdf0d8"
  idle-grey: "#b8c4cf"
  series-income: "#12917a"
  series-spend: "#0b4a8c"
  focus-amber: "#f0a400"
  link: "#135aa6"
typography:
  display:
    fontFamily: "Saira Condensed, Hanken Grotesk, sans-serif"
    fontSize: "46px"
    fontWeight: 600
    lineHeight: 1
    fontFeature: "tnum"
  headline:
    fontFamily: "Saira Condensed, Hanken Grotesk, sans-serif"
    fontSize: "40px"
    fontWeight: 700
    lineHeight: 1.1
    fontFeature: "tnum"
  figure-kpi:
    fontFamily: "Saira Condensed, Hanken Grotesk, sans-serif"
    fontSize: "34px"
    fontWeight: 600
    lineHeight: 1.15
    fontFeature: "tnum"
  figure-row:
    fontFamily: "Saira Condensed, Hanken Grotesk, sans-serif"
    fontSize: "21px"
    fontWeight: 600
    lineHeight: 1.5
    fontFeature: "tnum"
  page-title:
    fontFamily: "Hanken Grotesk, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "26px"
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: "-0.02em"
  title:
    fontFamily: "Hanken Grotesk, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "16px"
    fontWeight: 700
    lineHeight: 1.4
  body:
    fontFamily: "Hanken Grotesk, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "15px"
    fontWeight: 400
    lineHeight: 1.5
  label:
    fontFamily: "Hanken Grotesk, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "13px"
    fontWeight: 600
    lineHeight: 1.4
  column-head:
    fontFamily: "Hanken Grotesk, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "12px"
    fontWeight: 600
    lineHeight: 1.4
rounded:
  wheel: "5px"
  control: "8px"
  meter-frame: "9px"
  inset: "10px"
  panel: "12px"
  pill: "99px"
spacing:
  xxs: "4px"
  xs: "8px"
  sm: "12px"
  md: "16px"
  lg: "20px"
  xl: "24px"
  gutter: "28px"
components:
  button-primary:
    backgroundColor: "{colors.meter-blue}"
    textColor: "{colors.on-shell}"
    typography: "{typography.title}"
    rounded: "{rounded.control}"
    padding: "9px 14px"
  button-primary-hover:
    backgroundColor: "{colors.meter-blue-raised}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.control}"
    padding: "9px 14px"
  button-danger:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.leak-red}"
    rounded: "{rounded.control}"
    padding: "9px 14px"
  shell-tab:
    textColor: "{colors.on-shell-muted}"
    rounded: "{rounded.control}"
    padding: "8px 12px"
  shell-tab-active:
    backgroundColor: "{colors.meter-blue-raised}"
    textColor: "{colors.on-shell}"
  shell-control:
    backgroundColor: "{colors.meter-blue-raised}"
    textColor: "{colors.on-shell}"
    rounded: "{rounded.control}"
    height: "34px"
  input-field:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.control}"
    padding: "7px 10px"
  panel:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.panel}"
    padding: "18px 20px"
  odometer-wheel:
    backgroundColor: "{colors.wheel-black}"
    textColor: "{colors.on-shell}"
    typography: "{typography.display}"
    rounded: "{rounded.wheel}"
    width: "44px"
    height: "64px"
  odometer-wheel-leak:
    backgroundColor: "{colors.leak-red}"
    textColor: "{colors.on-shell}"
    typography: "{typography.display}"
    rounded: "{rounded.wheel}"
    width: "44px"
    height: "64px"
  recover-panel:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.keep-green}"
    typography: "{typography.headline}"
    rounded: "{rounded.panel}"
    padding: "16px 20px"
  action-note:
    backgroundColor: "{colors.keep-green-wash}"
    textColor: "{colors.ink}"
    rounded: "{rounded.inset}"
    padding: "12px 14px"
  demo-tag:
    backgroundColor: "{colors.focus-amber}"
    textColor: "#1b1300"
    typography: "{typography.column-head}"
    rounded: "{rounded.pill}"
    padding: "3px 9px"
---

# Design System: Fugas de Plata

## Overview

**Creative North Star: "The Water Meter"**

The app reads a checking account the way a utility meter reads a house. A water-utility blue shell carries the brand, the tabs and the headline reading; under it, a cool white-grey ground holds flat white panels ruled with hairlines. The headline number is not a KPI tile but a framed mechanical odometer: black wheels with white condensed digits, the last three wheels red, rolling into place when the reading changes. Every active leak carries a small star-wheel indicator that turns, faster for bigger leaks, the way a meter's flow indicator turns while a tap drips.

Density is moderate: a phone glance gets the loss, the recoverable amount and the biggest leak in one viewport; a desktop session gets full tables and charts. Color is semantic before it is decorative. Red means money escaping, deep green means money you can get back, blue is the instrument housing and the neutral data series. Depth is flat; the only modeled surface is the cylinder shading on the odometer wheels.

The world explicitly refuses the category-default fintech dashboard: white KPI cards with green/red deltas, donut charts, and decorative shadows.

**Key Characteristics:**
- Utility-blue shell band over a cool grey ground; content in flat, hairline-bordered white panels.
- Every figure set in Saira Condensed with tabular numerals; every word of UI in Hanken Grotesk.
- The odometer is the headline instrument for loss; recoverable money is a plain large green figure on white.
- The leak indicator spins at a speed proportional to the leak; idle leaks are grey and still.
- 12px panel corners, 8px control corners, no decorative shadows.
- Full light and dark themes from one token set.

## Colors

A restrained utility palette: one structural blue, cool neutrals, and three semantic hues (loss red, recovery green, caution amber) that each keep a single meaning. Dark-theme values for every token live in the sidecar and in the `:root` overrides under `prefers-color-scheme: dark` and `[data-theme="dark"]`.

### Primary
- **Meter Blue** (meter-blue): the shell band behind brand, tabs, hero reading and Resumen figures; the primary button; also the neutral "spend" bar series, so data sits in the instrument's own color.
- **Raised Meter Blue** (meter-blue-raised): the active tab, shell selects and icon buttons, primary-button hover, links.
- **Meter Rule Blue** (meter-blue-rule): borders of controls on the shell and the vertical rules between Resumen figures.

### Secondary
- **Leak Red** (leak-red): money escaping. The odometer's red wheels, active leak indicators, bank-fee and credit-interest bars, over-target verdicts, the danger button's text.
- **Soft Leak Red** (leak-red-soft): the indicator on small, slow leaks.
- **Leak Wash** (leak-red-wash): error message ground.

### Tertiary
- **Keep Green** (keep-green): money recoverable or coming in. The "Puedes cerrar la llave" figure, the "Recuperas" column, positive amounts, the "Qué hacer" heading.
- **Keep Wash** (keep-green-wash): ground of the per-leak action note and success messages.
- **Caution Amber** (caution-amber) on **Amber Wash** (caution-amber-wash): the alert icon on secondary findings.
- **Focus Amber** (focus-amber): the focus ring, text selection tint, and the demo-data tag. It is the one warm color allowed on the blue shell.

### Neutral
- **Cool Ground** (cool-ground): page background below the shell.
- **Surface** (surface) and **Sunk Surface** (surface-sunk): panels; row hover, tracks, drop zone and info messages.
- **Hairline** (hairline): every panel border, table rule and list divider.
- **Ink / Muted Ink / Faint Ink** (ink, ink-muted, ink-faint): text, secondary text, column heads and chart ticks.
- **Wheel Black** (wheel-black): odometer wheels.
- **Idle Grey** (idle-grey): the still indicator on leaks that are not active, and scrollbar thumbs.
- **Series Income** (series-income): the income bars beside Meter Blue spend bars.

### Named Rules
**The One Meaning Rule.** Red is only money lost and green is only money recovered or earned. Neither is used for decoration, branding or generic status.

**The Instrument Housing Rule.** Blue is the housing, not a highlight: it carries the shell band, primary actions and neutral data, and never marks good or bad.

## Typography

**Display Font:** Saira Condensed (with Hanken Grotesk, sans-serif)
**Body Font:** Hanken Grotesk (with system-ui, -apple-system, Segoe UI, sans-serif)

**Character:** Saira Condensed reads like meter and gauge numerals: narrow, upright, mechanical. Hanken Grotesk is a calm, friendly grotesk for plain Chilean Spanish.

### Hierarchy
- **Display** (Saira Condensed 600, 46px, 1): odometer digits; 34px at phone width, 26px in the compact Resumen meter.
- **Headline** (Saira Condensed 700, 40px, 1.1): the recoverable amount in the hero.
- **Figure KPI** (Saira Condensed 600, 34px, 1.15): Resumen shell figures; 28px at phone width.
- **Figure Row** (Saira Condensed 600, 21px): amounts in leak rows; 16-17px in tables, bar lists and the 50/30/20 result.
- **Page Title** (Hanken Grotesk 700, 26px, -0.02em): screen title in the plain shell band.
- **Title** (Hanken Grotesk 700, 16-18px): panel and section headings, leak names.
- **Body** (Hanken Grotesk 400, 15px, 1.5): running text; panel subtitles and details at 13-14px in Muted Ink.
- **Label** (Hanken Grotesk 600, 13px): figure captions on the shell, field labels. Sentence case, no tracking.
- **Column Head** (Hanken Grotesk 600, 12px): table and leak-list headers in Faint Ink.

### Named Rules
**The Every Figure Rule.** Every money amount and percentage uses Saira Condensed with tabular numerals; UI words never do. Chart tick labels are the one numeric exception and stay in Hanken Grotesk at 11px.

**The Sentence Case Rule.** Labels and headings are sentence case at normal tracking; nothing is set in tracked uppercase.

## Layout

A single centered column (max 1180px, 28px side gutters; 16px below 860px). The shell is full-bleed blue: a 60px bar (56px on phones) with brand, tabs and period/account controls, then a hero band specific to each screen. Below it, content sits on the grey ground in panels, one wide list on Fugas, an auto-fit grid of 340px-minimum panels on Resumen, a single table panel on Movimientos, a stack on Importar.

Spacing steps on 4px: 4, 8, 12, 16, 20, 24, 28. Panels pad 18px 20px (16px on phones); grids gap 16px.

Responsive changes at 860px: tabs move to a scrolling second row in the shell; the hero recover panel goes full width; the leak list drops its header row and gross column; Resumen figures go to two columns; transaction rows become two-line grid cards (description and amount, then date and category).

## Elevation & Depth

Flat. Depth comes from tonal layering (blue shell over grey ground, white panels on grey, sunk surface for hover and tracks) and 1px hairlines. The odometer is the one modeled object: wheels carry a top-and-bottom dark gradient that reads as a rolling cylinder, inside a translucent framed bezel. The chart tooltip is an inverted ink chip without shadow.

### Named Rules
**The Flat Panel Rule.** Panels, buttons and controls carry no box-shadow. Separation is hairline and tone. The odometer's cylinder shading belongs to the meter itself and is not a license for shadows elsewhere.

## Shapes

Gently rounded and consistent: 12px on panels, the hero recover panel and the drop zone; 10px on inset notes; 9px on the odometer bezel; 8px on buttons, inputs, selects, tabs and messages; 5px on odometer wheels; full pill only on the demo-data tag. Bars use a flat start and a 4px rounded end so they read as growing from the axis. The leak indicator is a circle with a three-blade star-wheel.

## Components

### Buttons
- **Shape:** gently rounded (8px).
- **Primary:** Meter Blue fill, white 700 text at 14px, 9px 14px padding; hover to Raised Meter Blue.
- **Secondary:** white surface, ink text, hairline border; hover darkens the border to Faint Ink.
- **Danger:** secondary shape with Leak Red text.
- **Focus:** 3px Focus Amber outline at 2px offset, shared by every focusable element.
- **Disabled:** 50% opacity.

### Inputs / Fields
- **Style:** white surface, hairline border, 8px radius, 7px 10px padding, 14px text.
- **Hover / Focus:** border darkens to Faint Ink; focus uses the amber ring.

### Navigation
- **Style:** tabs on the blue shell, 600 weight 14px in muted on-shell blue; hover lifts to white on a faint white wash; selected is white on Raised Meter Blue, 8px radius. Fugas is always first.
- **Mobile:** the tab row moves under the bar and scrolls horizontally without a visible scrollbar; the demo tag shortens to "Ejemplo".

### Cards / Containers
- **Corner Style:** 12px.
- **Background:** Surface on the Cool Ground.
- **Shadow Strategy:** none (see Elevation & Depth).
- **Border:** 1px Hairline.
- **Internal Padding:** 18px 20px; 16px on phones.

### Odometer (signature)
A framed row of wheels: translucent bezel (1px white at 25% alpha, 9px radius, dark 15% wash), wheels in Wheel Black with white Saira digits, the last three wheels in Leak Red as on a real water meter, "$" and the thousands dot as unboxed separators. Each wheel is a 0-9 strip that rolls to its digit with a long ease-out (1.1s, cubic-bezier(.16, 1, .3, 1)); without motion it simply shows the digit. Used for monthly leakage in the Fugas hero and for bank loss in Resumen, nowhere else.

### Leak Indicator (signature)
An authored SVG star-wheel inside a ring. Active leaks spin in Leak Red with duration tied to size (fast for big, about 1.2s; slow for small, about 5s, in Soft Leak Red); inactive leaks sit still in Idle Grey. The rotation is applied to the outer svg element. Under prefers-reduced-motion it does not spin. A legend explains the speed.

### Leak Row
A disclosure row: indicator, name and one-line reason, "se escapa al mes" amount, "recuperas" amount in Keep Green, chevron that turns 180 degrees on open. Opened, it shows contributing merchants on dashed hairlines beside a Keep Wash "Qué hacer" note with one action. Rows are sorted biggest leak first.

### Recover Panel
White 12px panel on the blue hero with a 13px label, the recoverable monthly amount at 40px Keep Green, and the yearly figure beneath. It is the hero's only white block.

### Demo Tag
Amber pill with near-black 12px 700 text, shown in the shell whenever example data is loaded.

## Do's and Don'ts

### Do:
- **Do** put the screen's headline reading in the blue shell band and the working content on the grey ground in hairline panels.
- **Do** set every amount in Saira Condensed with tabular numerals.
- **Do** keep red for money lost and green for money recoverable or earned, and nothing else.
- **Do** use the odometer only for a loss reading, with the last three wheels red.
- **Do** mark active leaks with the spinning indicator, speed tied to size, and stop it under reduced motion.
- **Do** end every leak with one green "Qué hacer" action.
- **Do** define every new color as a token with a dark-theme value in both dark override blocks.

### Don't:
- **Don't** build white KPI cards with green/red deltas, donut charts or gauge rings.
- **Don't** add box-shadows to panels, buttons or controls; the odometer's cylinder shading is the only modeled depth.
- **Don't** use blue to signal good or bad; it is the housing and the neutral series.
- **Don't** set labels or headings in tracked uppercase.
- **Don't** introduce icon fonts or emoji; icons are authored inline SVG symbols drawn as round-cap line work.
