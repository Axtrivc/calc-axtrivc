# CalcSuite — Free Financial & Business Calculators

**Live:** <https://calc.axtrivc.com>

CalcSuite is a "personal finance workbench" for freelancers, startups and small businesses: **21 calculators and 18 long-form guides**, built as a fully static Next.js site. Every number is computed in your browser. Inputs, pinned tools and saved scenarios stay in `localStorage`, and nothing is sent to a server.

The calculators are arranged as one five-stage business-finance workflow (`stage` / `stageLabel` in `lib/site.ts`):

| Stage | Calculators |
|---|---|
| 1 · **Price** | Freelance Hourly Rate · 1099 vs W-2 · Break-Even · Discount Impact |
| 2 · **Bill** | Stripe Fee · Late Payment Cost |
| 3 · **Structure** | LLC vs C-Corp Tax · QBI Deduction · Cap Table & Dilution · SAFE Note · R&D Tax Credit |
| 4 · **Compensate** | S-Corp Salary · Self-Employment Tax · Solo 401(k) vs SEP-IRA · Roth vs Traditional · HSA Triple Tax Advantage |
| 5 · **Sustain** | SaaS Runway · Home Office Deduction · Quarterly Estimated Tax · LTV:CAC · Mileage Deduction |

On the homepage they can also be filtered by category: Payments (2), Freelancing (2), Startups (6), Taxes (11).

## 🎬 Live Site Record · 2026-12-27

Every image below is a real, unedited capture of the production site taken on **2026-12-27** (Chromium). The site shows no cookie banner. Each caption links the page it shows.

### ⌨️ Ctrl + K → Stripe Fee Calculator → results update as you type

<img src="docs/readme/demo-palette-stripe.gif" alt="Animated: Ctrl+K on the homepage, typing 'stripe', Enter opens the Stripe Fee Calculator, amount changed to $2,500 and transaction type switched between domestic card, international card and ACH while the net amount and fee update" width="100%">

<sub>2026-12-27 · Ctrl + K on <a href="https://calc.axtrivc.com/">calc.axtrivc.com/</a> → <a href="https://calc.axtrivc.com/stripe-fee-calculator/">/stripe-fee-calculator/</a> · $2,500 charge: domestic card $72.80 fee, international $110.30, ACH $5.00 (capped)</sub>

<table>
<tr>
<td width="50%" valign="top">

**☀️ Light theme**

<img src="docs/readme/hero-light.png" alt="CalcSuite homepage in light theme: 'Your personal finance workbench', search box, 21 active engines / 100% private / Local compute cards, workflow grid" width="100%">

<sub>2026-12-27 · <a href="https://calc.axtrivc.com/">calc.axtrivc.com/</a> · 1440 px</sub>

</td>
<td width="50%" valign="top">

**🌙 Dark theme** (toggle in the header, remembered in `localStorage`)

<img src="docs/readme/hero-dark.png" alt="CalcSuite homepage in dark theme" width="100%">

<sub>2026-12-27 · <a href="https://calc.axtrivc.com/">calc.axtrivc.com/</a> · 1440 px</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

**🔍 Command palette** — calculators and guides in one list

<img src="docs/readme/palette.png" alt="Ctrl+K command palette with the query 'tax' listing calculators" width="100%">

<sub>2026-12-27 · <a href="https://calc.axtrivc.com/">calc.axtrivc.com/</a> · Ctrl + K, query “tax”</sub>

</td>
<td width="50%" valign="top">

**🧭 One workflow, 21 instruments + My workbench** — two tools pinned

<img src="docs/readme/workflow.png" alt="Workflow grid of 21 instruments grouped Price, Bill, Structure, Compensate, Sustain, and the My workbench panel with S-Corp Salary and Stripe Fees pinned" width="100%">

<sub>2026-12-27 · <a href="https://calc.axtrivc.com/">calc.axtrivc.com/</a> · pin buttons on the calculator cards</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

**🧮 S-Corp Salary Calculator** — inputs, verdict, overhead break-even, advantage-vs-salary chart

<img src="docs/readme/scorp.png" alt="S-Corp Salary Calculator with $200,000 profit and $80,000 salary: S-Corp keeps $9,463.64 more per year; line chart of S-Corp advantage across salary levels" width="100%">

<sub>2026-12-27 · <a href="https://calc.axtrivc.com/s-corp-tax-calculator/">/s-corp-tax-calculator/</a> · default inputs</sub>

</td>
<td width="50%" valign="top">

**🃏 All calculators** — live mini-previews you can drag before opening the full tool

<img src="docs/readme/all-calcs.png" alt="All calculators grid with category filter and interactive preview cards for Stripe Fee, S-Corp Salary and Freelance Hourly Rate" width="100%">

<sub>2026-12-27 · <a href="https://calc.axtrivc.com/">calc.axtrivc.com/</a> · “All calculators”</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

**📚 Guides** — 18 playbooks that link back to the calculators

<img src="docs/readme/guides.png" alt="Guides index with guide cards such as The Self-Employed Tax Calendar and Pricing Freelance Work, each with read time and related calculators" width="100%">

<sub>2026-12-27 · <a href="https://calc.axtrivc.com/guides/">/guides/</a></sub>

</td>
<td width="50%" valign="top">

**📱 Mobile (390 px)** — homepage, a calculator, and the menu

<img src="docs/readme/mobile-390.png" alt="Three 390px mobile screenshots: homepage hero, Freelance Hourly Rate inputs, open navigation menu listing all calculators" width="100%">

<sub>2026-12-27 · <a href="https://calc.axtrivc.com/">calc.axtrivc.com/</a> · <a href="https://calc.axtrivc.com/freelance-hourly-rate-calculator/">/freelance-hourly-rate-calculator/</a></sub>

</td>
</tr>
</table>

## Features

- **21 calculators**, each with its own route (`app/<slug>/page.tsx`), a pure calculation module in `lib/` and an in-depth article (`components/content/`). Every tool page shows its stage, the core formula and its data basis in the header.
- **Command palette** (`Ctrl/⌘ + K`, `components/CommandPalette.tsx`) searching calculators and guides.
- **Workbench** (`lib/workbench.ts`): inputs are remembered per tool, tools can be pinned, scenarios can be saved and replayed. Everything lives under the `calcws:v1:` `localStorage` prefix.
- **Shareable links**: “Copy link” encodes the current inputs in the URL query, and a shared link wins over locally stored values.
- **Save scenario / Copy link** (`components/ScenarioButtons.tsx`) on all 21 calculators, plus Reset and Copy result.
- **Light / dark theme** with a pre-paint script, so there is no flash on load.
- **18 guides** under `/guides/` (`lib/guides.ts`, `components/guides/`).
- **Print-friendly**: `PrintExpander` opens every collapsed FAQ before printing.
- SEO: per-page metadata, `ItemList` JSON-LD on the homepage, `sitemap.xml`, `robots.txt`, and an IndexNow ping script.

## Stack

- Next.js 16 (App Router) with `output: 'export'` and `trailingSlash: true`, so the build is a plain static site in `out/`
- React 19, TypeScript 5
- Tailwind CSS 4 (`@tailwindcss/postcss`) + `@tailwindcss/typography`
- framer-motion for animated numbers and transitions; lucide-react icons
- JetBrains Mono self-hosted through `next/font`
- ESLint 9 (`eslint-config-next`)

## Project layout

```
app/                    routes: 21 calculators, /guides/ + 18 guides, layout, 404
components/
  calculators/          one interactive component per calculator
  content/              the in-depth article under each calculator
  guides/               guide bodies
  CommandPalette.tsx, Header.tsx, ThemeToggle.tsx, HomePageClient.tsx, ...
lib/
  site.ts               calculator registry (slug, stage, category, formula, data basis)
  guides.ts             guide registry
  <tool>.ts             pure math for each calculator
  workbench.ts          localStorage persistence, pins, scenarios, share links
scripts/
  run-math-tests.mjs    math regression runner
  tests/*.test.mjs      23 test files
  ping-indexnow.mjs     IndexNow submission
public/                 icons, og-image, robots.txt, sitemap.xml, IndexNow key
```

## Develop

```bash
npm install
npm run dev            # http://localhost:3000
npm run lint           # eslint .
npm run verify:math    # compile lib/*.ts and run scripts/tests/*.test.mjs
npm run build          # static export to out/
```

## Deploy

`npm run build` writes the whole site to `out/`. Serve that folder from any static host. The production site at `calc.axtrivc.com` is served through Cloudflare.

After publishing new URLs, `node scripts/ping-indexnow.mjs` (or `--dry-run`) submits the sitemap URLs to IndexNow. The key file is `public/bb9f85e2e6034c4896427c2ef43c6281.txt`.

## Disclaimer

The calculators give estimates for planning, using the US federal parameters each tool names on its page. They are not tax, legal or investment advice.
