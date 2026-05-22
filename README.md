# Peak Money — Dashboard UX Audit

A forensic heuristic evaluation of the Peak Money `/invest` empty-state dashboard.

**Frameworks applied:**
- Nielsen's 10 Usability Heuristics
- Don Norman's Design Principles
- Jon Yablonski's Laws of UX
- Peak Money customer-surface canon (locked lexicon, kill-list, value props)
- Mixpanel funnel data (last 90 days, project 3875894)

**Persona evaluated against:** P1 Savings Optimizer (primary ICP)

---

## Deploy to Vercel

### Option 1 — Drag & drop (fastest)
1. Go to [vercel.com/new](https://vercel.com/new)
2. Drag this entire folder onto the upload area
3. Click Deploy. Done in ~10 seconds.

### Option 2 — Vercel CLI
```bash
npm i -g vercel
cd peak-ux-audit
vercel deploy --prod
```

### Option 3 — GitHub → Vercel
1. Push this folder to a new GitHub repo
2. Import the repo on Vercel
3. Default settings work — no build step required

---

## File structure

```
peak-ux-audit/
├── index.html        # the audit page (single-file, all CSS/JS inline)
├── dashboard.png     # the evaluated screenshot
├── vercel.json       # static deployment config
└── README.md         # this file
```

No dependencies, no build step, no framework. Pure HTML/CSS/JS. Loads in under 100ms on cold cache.

---

## Findings summary

| # | Heuristic | Findings | Worst severity |
|---|---|---|---|
| 1 | Visibility of system status | 3 | S3 |
| 2 | Match with the real world | 4 | **S4** |
| 3 | User control & freedom | 1 | S2 |
| 4 | Consistency & standards | 2 | **S4** |
| 5 | Error prevention | 2 | S3 |
| 6 | Recognition over recall | 3 | **S4** |
| 7 | Flexibility & efficiency | 2 | S2 |
| 8 | Aesthetic & minimalist | 3 | S3 |
| 9 | Help with errors | 1 | S3 |
| 10 | Help & documentation | 2 | **S4** |

**Four S4 (catastrophe) findings. KPI impact: severe.**

---

## Key data points (Mixpanel, last 30–90 days)

- 20,374 users viewed `/invest`
- 67 opened the deposit modal (0.33%)
- 9 reached a strategy (0.04%)
- KPI (Initialized → Strategy): 12% (40 of 332)
- Lever B (Deposit Selector → Strategy): historically 0%, now 19–23%
