# Design rules

Follow these every time this site changes. If a change needs to break a rule, change the rule here first.

## What this repo is

A static site: `index.html` for the projects, one page per tool (`routes.html`, `house.html`, `inventory.html`, `scouting.html`, `fourth-down.html`, listed on `tools.html`) and `data.html` for the write-up. Each page has its CSS, JavaScript and data inline. Photos are in `img/`. GitHub Pages serves it all. There is no `package.json`, Tailwind config, `globals.css`, React or shadcn/ui, so don't add imports for them.

## Look

Stark and typographic: huge capitals, thin outlines, lots of empty space. One real photo per project keeps it from feeling empty.

## Fonts

| Role | Font | Use |
|---|---|---|
| Display | Bebas Neue | Headings and big numbers, uppercase |
| Body | Syne 400/500 | Everything people read |
| Labels | Courier New | Dates, roles, captions, chart values |

Never use Inter, Roboto, Open Sans, Arial or system-ui.

## Color

All colors are CSS variables. Navy is the default: background `--bg` #0c1a2e, cards `--cd` #14263f, text `--fg` #f6f2e9, labels `--lb` #c6cfdb, accent `--ac` #e6b95c. Visitors can switch to ivory or green in the menu, which sets `data-look` on the page. Check all three after any change.

The accent marks links, key results and interactive controls. Route colors on the delivery map are the one exception.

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
| Card photo | `.im` |
| Tool page header | `.hd` |
| Headshot | `.av` |
| Color switch | `.lk2`, inside `.nv` |
| Sticky menu | `.nv` |
| Data write-up | `data.html` and its PDF |

## Case studies

Every project opens with its tools, a one-line result and its data size and dates. Then: Problem, Approach, Outcome, Limits, What I would improve next. Date anything that will change, such as "through Week 16". Use real numbers only. If a result hasn't been measured, say so.

## Forbidden

- Rounded corners and shadows, except the round headshot and color dots
- Gradients, except the dark layer that keeps text readable over a photo
- Three equal cards in a row, or centered heroes
- Icon libraries, and photos that aren't free to use. Credit every photo in the footer
- Blinking or pulsing indicators

## Motion

Dots move from one chart into the next. Everything must still work with reduced motion turned on.

## Consulting version

Add `?for=consulting` to the address to show the stadium project first, or `?for=operations` for delivery routes.

## Confidential work

The stadium project is under an NDA. Never add client data, wait times, sales figures, client names or the final recommendations.
