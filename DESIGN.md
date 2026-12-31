# Design rules

Follow these every time this site changes. If a change needs to break a rule, change the rule here first.

## What this repo is

A static site: one `index.html` with inline CSS, JavaScript and data, served by GitHub Pages. There is no `package.json`, Tailwind config, `globals.css`, React or shadcn/ui, so don't add imports for them.

## Look

Stark and typographic: huge capitals, thin outlines, lots of empty space. Data is the only decoration.

## Fonts

| Role | Font | Use |
|---|---|---|
| Display | Bebas Neue | Headings and big numbers, uppercase |
| Body | Syne 400/500 | Everything people read |
| Labels | Courier New | Dates, roles, captions, chart values |

Never use Inter, Roboto, Open Sans, Arial or system-ui.

## Color

All colors are CSS variables on `:root`. Background `--bg` #17181b (charcoal), cards `--cd` #222428, text `--fg` #f1f0ec, labels `--lb` #cbcac5, borders `--bd` and `--b2`.

The accent `--ac` #e8ff5a marks links, key results and interactive controls. Never in charts.

## Charts

Solid means yes or first, outline means no or second, gray means background. Shape carries the meaning, so nothing depends on color.

## Components

| Component | Selector |
|---|---|
| Project card | `.cd` |
| Dot chart | `Dots` class in the script, with layouts in `LAY` |
| Case study | `.case` with `dl.pao` |
| Outcome number | `.num` |
| Bar pair | `.bars` |
| Scouting tool | `#tool` |
| Fourth-down tool | `#fourthtool` |
| Sticky menu | `.nv` |
| Data write-up | `data.html` and its PDF |

## Case studies

Every project opens with its tools, a one-line result and its data size and dates. Then: Problem, Approach, Outcome, Limits, What I would improve next. Date anything that will change, such as "through Week 16". Use real numbers only. If a result hasn't been measured, say so.

## Forbidden

- Rounded corners, shadows and gradients
- Three equal cards in a row, or centered heroes
- Icon libraries and stock photos
- Blinking or pulsing indicators

## Motion

Dots move from one chart into the next. Everything must still work with reduced motion turned on.

## Consulting version

Add `?for=consulting` to the address to show the stadium project first.

## Confidential work

The stadium project is under an NDA. Never add client data, wait times, sales figures, client names or the final recommendations.
