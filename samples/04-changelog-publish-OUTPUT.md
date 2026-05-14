# Sample run: `changelog-publish`

**User input (continuing the InvestorPilot example):**
> We just shipped a week of work. Generate the changelog + social.

**Git log captured (last 7 days):**

```
a3f7e21 feat: add HubSpot deals integration
9c2d4b1 fix: race condition in PDF rendering for >50 investors
8e1a9f3 refactor: extract email service into module
7d4c8b2 perf: cut dashboard load from 3.2s to 1.1s
6b3e5d4 feat: CSV import for investor list
5a2f7c1 fix: typo in onboarding email
4e9d3b5 docs: update README install steps
3c8a1f2 feat: monthly recap PDF page
2b7d4e3 chore: bump deps (claude SDK 1.4.2)
1a5c8f9 fix: timezone bug in scheduled-send (UTC vs local)
```

---

## CHANGELOG.md (appended at top)

```markdown
# Changelog

## v0.4.0 — 2026-05-13

### ✨ New
- Pull deals data from HubSpot into your monthly update
- Import your investor list from a CSV (no more typing 20 emails)
- Monthly recap as a one-page PDF — share or save

### 🚀 Improved
- Dashboard now loads in ~1 second (was 3+ seconds)

### 🐛 Fixed
- PDF generation no longer hangs when you have 50+ investors
- Scheduled-send timezone bug — updates now fire in your local time, not UTC

### 🔧 Behind the scenes
- Internal cleanup and dependency updates

---
```

(Skipped from changelog: `5a2f7c1 fix: typo in onboarding email` — users wouldn't have noticed. `4e9d3b5 docs:` — internal. `8e1a9f3 refactor:` — invisible to users.)

---

## social/release-v0.4.0.md

### Twitter / X thread (4 tweets)

```
Shipped v0.4.0 of InvestorPilot today 👇

The big one: HubSpot deals now flow into your monthly investor update automatically. Pipeline numbers without copy-paste.

---

CSV import is in too — paste a Google Sheet of investor names + emails, done in 10 seconds. Was a top 3 ask from founders we talked to last month.

---

Dashboard load: 3.2s → 1.1s. If you opened it before and it felt sluggish, try again. Almost 3x faster on the same hardware.

---

Full changelog: investorpilot.com/changelog

If you ship something with it this week, reply and show me — I'm collecting examples for the v1 launch post.
```

---

### LinkedIn post (~600 chars)

```
Founders in our beta kept saying the same thing: "I'd love to use it but my pipeline metrics live in HubSpot."

Shipped today (v0.4.0):

• HubSpot deals integration — pipeline numbers in your investor update automatically
• CSV import for investor lists
• 3x faster dashboard load
• Monthly recap PDF

Spending 4 hours a month writing your investor update? You're not alone. Most pre-seed founders we interview say the same. Two Saturdays a month is a tax we're trying to remove.

Full changelog + free trial: investorpilot.com

#FounderLife #SaaS #IndieMaker
```

---

### Email blurb (for newsletter)

**Subject**: `InvestorPilot: HubSpot integration is live (+ CSV import + 3x faster)`

```
Hi {first_name},

Three things shipped this week:

→ HubSpot deals now flow into your monthly update — pipeline metrics without copy-paste.
→ Import your investor list from CSV. Paste a Google Sheet, done.
→ Dashboard loads 3x faster. Try it.

Full changelog: investorpilot.com/changelog

If you've been on the fence about a HubSpot-heavy workflow, this is your moment.

— Mateo

P.S. We're picking the next 3 integrations based on what founders ask for. What's missing for you? Hit reply.
```

---

### In-app banner (optional)

```
🎉 v0.4.0 shipped: HubSpot, CSV import, 3x faster dashboard. See what's new →
```

---

## After generation

Changelog appended to `./CHANGELOG.md` and social posts ready in `./social/release-v0.4.0.md`.

Before posting:
1. Read the Twitter thread out loud — does it sound like you, or like a press release? Edit until it sounds like you.
2. Replace screenshot placeholders with real GIFs of the HubSpot integration working + the new PDF (use Kap, ScreenToGif, or LICEcap).
3. Schedule the email for Tuesday or Wednesday morning, recipient timezone (use Buttondown or your ESP's scheduler).
