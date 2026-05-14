# Sample run: `pricing-page`

**User input (continuing from validate-idea sample):**
> The validation went well. I want to ship a pricing page for "InvestorPilot" — the auto-generated investor update tool. Monthly subscription, value scales with number of investors on the update list.

---

## Pricing-strategy.md

### Inputs absorbed
- Product: InvestorPilot — auto-generates monthly investor updates from Stripe + GitHub + HubSpot
- Buyer: solo founder, raising or just raised pre-seed
- Value metric: # of investors on the update list
- Cost to serve top user: ~$4/mo (API calls + PDF rendering)
- Comparable: Visible.vc (starts $49/mo, B2B-styled), Carta updates (bundled)
- Currency: USD, monthly subscription with annual toggle

### The 3-tier decision

**Tier 1 — Starter** — $19/mo
- Up to 5 investors on update list
- Stripe + GitHub integrations
- 1 update sent per month
- Email-only output
- **Role**: anchor low; lets a founder test in their first 30 days post-raise

**Tier 2 — Founder** ⭐ (target tier) — $59/mo
- Up to 20 investors on update list
- All integrations: Stripe, GitHub, HubSpot, Notion, Linear
- Unlimited updates per month
- Email + PDF dashboard
- Custom branding (logo, colors)
- **Role**: the tier most pre-seed founders should and will land on. 3x Starter — far enough that buyers don't shrug and stay at Starter, close enough to feel like a fair upgrade.

**Tier 3 — Scale** — $179/mo
- Unlimited investors
- All integrations + custom data sources via Zapier
- Weekly updates supported (for hot rounds)
- White-glove monthly review (manual edit pass by a real human)
- Priority support
- **Role**: makes Founder look cheap. Few buyers pick Scale; that's intentional anchoring.

### Annual toggle
- Save 20% with annual
- Starter: $19 → $15.20/mo billed annually ($182)
- Founder: $59 → $47.20/mo billed annually ($566)
- Scale: $179 → $143.20/mo billed annually ($1,718)
- Annual prepay = months of runway. Push this hard in upgrade copy.

### Why these numbers

**Why $59 for Founder, not $29 or $39?**
- $29 is what your gut said. Your gut is calibrated to *your* budget, not your buyer's. Pre-seed founders just raised $200k-$500k. $59/mo is 0.0001-0.0003% of their raise. They don't blink.
- Founders who say "$59 is too much" are using budget anxiety as a proxy for "I'm not sure this works yet" — fix that with proof, not price.
- At $59, gross margin is 93% (cost to serve $4). At $29, it's 86% — you'd survive, but barely fund growth.

**Why not Free tier?**
- B2B SaaS at this price point: free dilutes signal more than it builds top of funnel. Pre-seed founders who can pay $19 will pay $19 if the value is there. The bar to test that ($19/mo, cancel anytime) is low enough.
- Free tier creates a class of users who never convert and absorb support time.

**Why Starter at $19 and not $9?**
- $9 reads as "trial / cheap" — buyers expect the product to feel cheap.
- $19 reads as "real product, accessible". And it preserves the 3x→Founder anchor.

---

## Feature comparison table

| Feature | Starter $19 | Founder $59 ⭐ | Scale $179 |
|---|:---:|:---:|:---:|
| Max investors on list | 5 | 20 | Unlimited |
| Updates per month | 1 | Unlimited | Unlimited + weekly |
| Stripe integration | ✓ | ✓ | ✓ |
| GitHub integration | ✓ | ✓ | ✓ |
| HubSpot integration | — | ✓ | ✓ |
| Notion integration | — | ✓ | ✓ |
| Linear integration | — | ✓ | ✓ |
| Zapier custom sources | — | — | ✓ |
| Email output | ✓ | ✓ | ✓ |
| PDF dashboard | — | ✓ | ✓ |
| Custom branding | — | ✓ | ✓ |
| Monthly human edit pass | — | — | ✓ |
| Priority support | — | — | ✓ |

---

## FAQ (in objection order)

**Q: Why is this $59/mo?**
A: Most founders spend 4 hrs/month writing investor updates. At even $50/hr opportunity cost, that's $200 of your time per month. InvestorPilot Founder is $59/mo. Net: you keep $141/mo and 4 hours, and your updates go out on time, every time.

**Q: Can I cancel anytime?**
A: Yes, anytime, from your billing page. No phone calls, no retention email gauntlet. Refunds within 14 days, no questions.

**Q: Is there a free trial?**
A: Yes — 14 days on any plan, no card required. After day 14 we ask for the card and you keep using the product. No autocharge surprises.

**Q: How long does setup take?**
A: 5-10 minutes. Connect Stripe + GitHub (or whichever you use), add your investor list (CSV import works), pick your update template. Done.

**Q: What if my investor list grows past my tier?**
A: We'll send you a heads-up email; you upgrade in one click. No surprise overage bills. If you bounce off the cap mid-month, the update still goes out — we never block your investors from getting your news.

---

## Objection-bank.md (10 additional objections)

1. *"My data is sensitive — Stripe revenue, who has access?"* → SOC2 in progress, single-tenant DB, you can self-host the on-prem version at Scale tier.
2. *"Can I write my own template?"* → Yes, on Founder and up. Markdown + variables.
3. *"Will it send updates automatically?"* → No. The draft is generated; you review and click send. We're not in the business of accidentally sending wrong numbers to your board.
4. *"What if Stripe is empty (pre-revenue)?"* → The template adapts — emphasizes shipped features and pipeline metrics instead of revenue.
5. *"What if my investors prefer a Notion page?"* → Scale supports Notion page output. Founder gets the email + PDF.
6. *"I tried Visible.vc — how is this different?"* → Visible is for VCs to track multiple portfolio companies. InvestorPilot is for the founder writing the update. Different side of the table.
7. *"My co-founder writes them — can two people edit?"* → Yes, multi-user is in Founder tier.
8. *"What about quarterly updates instead of monthly?"* → Same product. Send whenever; we don't enforce cadence.
9. *"How is this $59 if you can run Claude in the background?"* → Because the product is the *opinion* about what goes in an investor update, not the model call. The value is the format, the structure, the integrations, and the time saved.
10. *"Will you raise prices later?"* → Existing customers are grandfathered for 24 months on the price they signed at. New customers pay current rates.

---

## After generation

Your Founder tier is priced at $59. If your gut said "that feels high", you priced it right. The first 20 buyers will tell you if it's too high — listen for "I can't afford" (signal) vs silence (also signal: wrong audience or wrong message). Don't drop price in week 1; fix audience and copy first.
