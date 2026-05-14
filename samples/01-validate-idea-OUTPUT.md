# Sample run: `validate-idea`

**User input:**
> I want to build a tool that auto-generates monthly investor updates for solo founders raising pre-seed. The product reads from Stripe, GitHub, and HubSpot, and writes a structured email + a metrics dashboard PDF.

---

## Phase 1 — Four core claims

**Who** — Solo founders, age 25-40, raising or recently raised pre-seed ($100k-$500k), with 5-25 investors expecting monthly updates. Lives in tech hubs or remote, working alone or with a single technical co-founder.

**Pain (current behavior)** — Today they:
- Spend 3-6 hours per month writing the update manually
- Cobble together metrics from Stripe (revenue), GitHub (shipped features), Notion/HubSpot (deals)
- Half of them skip the update altogether after month 4 because of the time cost
- The other half send late, low-quality updates that lose investor trust

**Solution claim** — "10x better" because: time goes from 4 hrs → 15 min. The auto-generated draft is editable, not auto-sent. Investors get more consistent updates → founder credibility goes up.

**Willingness to pay** — User says: "I've heard founders complain about this in 3 Slack groups. One asked literally 'is there a tool for this' last week."

✅ All four answered. Moving to Phase 2.

---

## Phase 2 — Hypothesis map

### Falsifiable hypotheses

| # | Hypothesis | Signal | Wrong if |
|---|---|---|---|
| H1 | Solo pre-seed founders spend >2 hrs/mo writing investor updates | 5 interview answers | <3/5 say "<1 hr" |
| H2 | >40% skip updates after month 4 due to time cost | Survey of 20 founders | <25% report skipping |
| H3 | Founders would pay $29/mo for a 4-hr-saving tool | Smoke-test landing pre-order | <3% of 200 visitors pre-order |
| H4 | Stripe + GitHub + HubSpot covers >70% of metrics they include in updates | Audit of 10 real past updates | <50% coverage |
| H5 | Investors will accept (and prefer) the auto-generated format | 3 investor interviews | 2/3 say "looks templated, send custom" |
| H6 | Founders trust an AI-drafted update vs writing themselves | 5 founder interviews after seeing demo | 3/5 say "I'd rewrite from scratch anyway" |
| H7 | The market is reachable via 2-3 founder communities (IH, Slack groups, Twitter) | 30 cold DMs | <10% reply rate |
| H8 | Auto-generated draft is 80%+ correct without manual fixes | Test on 5 real founders' last update | <50% accept as-is |

### Risk × cost 2×2

```
                       LOW TEST COST              HIGH TEST COST
HIGH RISK             ┌──────────────────┐      ┌──────────────────┐
IF WRONG              │ H1, H3, H6       │      │ H4, H5, H8       │
                      │ ← test these     │      │                  │
                      │   first          │      │                  │
                      └──────────────────┘      └──────────────────┘
                      ┌──────────────────┐      ┌──────────────────┐
LOW RISK              │ H2, H7           │      │ (none)           │
IF WRONG              │                  │      │                  │
                      └──────────────────┘      └──────────────────┘
```

**Top 3 to test in week 1**: H1, H3, H6.

---

## Phase 3 — 7-day validation plan

**Total time budget: 18 hours over 7 days.**

| Day | Task | Hypothesis | Test type | Sample | Time | Owner |
|---|---|---|---|---|---|---|
| 1 | Identify 10 pre-seed founders in IH + Slack | H1, H6 | Targeting | 10 | 2h | You |
| 2 | Send personalized DMs asking for 20-min call | H1, H6 | Outreach | 10 | 1h | You |
| 3 | Run interviews 1-2. Ask about last update process. Show paper prototype. | H1, H6 | Customer interview | 2 calls | 2h | You |
| 4 | Run interviews 3-4. Update notes. | H1, H6 | Customer interview | 2 calls | 2h | You |
| 5 | Build smoke-test landing with pre-order CTA ($29/mo, billed if launched) | H3 | Smoke test | — | 4h | You |
| 6 | Drive 200+ visitors via Reddit r/SaaS + IH post + Twitter | H3 | Traffic test | 200 visits | 3h | You |
| 7 | Run interview 5. Read smoke-test conversion. Decide. | H1, H3, H6 | Synthesis | — | 4h | You |

### Kill criteria (any one ends the project)
- **H1 fails**: 3+ of 5 founders say they spend <1 hr/mo on updates → not enough pain
- **H3 fails**: <2% smoke-test pre-order rate after 200 visitors → no buying intent at $29
- **H6 fails**: 3+ of 5 say "I'd rewrite from scratch anyway" → product is solving a different problem than perceived

### Continue criteria (ALL must hold)
- 3+ founders spend ≥2 hrs/mo (H1 confirmed)
- ≥3% smoke-test pre-order (H3 confirmed)
- 3+ founders willing to use auto-draft (H6 confirmed)

If all three: build a manual concierge version in week 2. **Don't write product code until H1+H3+H6 are green.**

---

## Phase 4 — Smoke-test checklist

### Landing copy (3 headline variants)

1. **"Send investor updates in 15 minutes, not 4 hours."**
2. **"Your monthly investor update — drafted from Stripe, GitHub, and HubSpot."**
3. **"Founders skip investor updates. We make them unskippable."**

### Subhead (3 variants)

1. Auto-generates a polished draft pulling from your existing tools. You review, edit, and send.
2. Stop dreading the 1st of the month. Reads your data, writes the email, formats the PDF.
3. Built for solo founders raising pre-seed who need to keep 15 investors happy without losing a Saturday.

### CTA (3 variants)

1. **Pre-order at $29/mo — Save 50% at launch** (locks in lifetime pricing)
2. **Get on the waitlist — first 50 get founding-member pricing**
3. **Try the demo with your data** (collect email + Stripe Read API key)

### Sample size + thresholds
- **Min visitors before reading**: 200
- **<2% pre-order or signup**: KILL — no buying intent at this price point
- **2-5% pre-order**: SOFT signal — narrow audience or copy, retest with revised messaging
- **>5% pre-order**: STRONG signal — proceed to manual concierge in week 2

### Traffic sources (in priority)
1. IH "Show IH" post — 800-2000 views typical
2. r/SaaS or r/Startups thread — 3000-8000 views if not removed
3. Twitter thread + 50 cold DMs to fit-ICP founders — 500-1500 views
4. ProductHunt "Coming Soon" page — 200-500 views

---

## Next action

**Do only the Day 1 task** (identify 10 pre-seed founders in communities). Do not skip ahead. Report back when it's done — we adjust the rest of the week based on what Day 1 reveals.

If you find <10 pre-seed founders matching the ICP after 2 hours of looking, that's also a signal — your market may be smaller or harder to reach than you assumed, and that bears on the business case before anyone agrees to talk.
