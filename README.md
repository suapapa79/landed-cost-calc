# Landed Cost & Cash-Gap Calculator

A free, browser-only calculator for import buyers and B2B sellers — plus a written formula guide.

**Live:** https://suapapa79.github.io/landed-cost-calc/

- **Calculator (Tab 1 — Landed Cost & Margin):** turns a FOB/EXW supplier price into true landed cost per unit (freight, insurance, duty on CIF or FOB basis, brokerage, port charges), a suggested list price at your target margin, and the maximum volume loss you can absorb after a +5% price increase.
- **Calculator (Tab 2 — Payment Terms Cash-Gap):** previews deposit %, supplier lead time, customer Net days and cost of capital to show peak cash locked up, cash-gap days and a side-by-side comparison of T/T 30/70, L/C at sight and O/A 60.
- **Formula guide:** https://suapapa79.github.io/landed-cost-calc/blog/true-landed-cost-cash-gap.html — how every number is calculated, with a worked example.

## Privacy

Everything runs locally in your browser as a single static HTML page. There are no accounts, no cookies, no analytics or trackers, and no network calls — the only thing stored locally is your light/dark preference. The only outbound links are to the optional paid Excel toolkit and free sample on Gumroad.

## Run locally

Open `index.html` directly in a browser, or serve the folder:

```bash
python3 -m http.server 8080
# then open http://localhost:8080/
```

## Repository layout

```
index.html                          the calculator (inline CSS + vanilla JS, zero external dependencies)
blog/true-landed-cost-cash-gap.html the formula guide (static HTML, inline CSS)
robots.txt, sitemap.xml             search-engine discovery files
.nojekyll                           serve files as-is on GitHub Pages
```

## Disclaimer

Planning estimate only. Verify duty rates, HS/HTS classification and tax with a licensed customs broker — this tool and guide are not customs, tax, financial or legal advice.
