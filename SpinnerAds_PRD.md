# SpinnerAds — Lean MVP PRD

**Version:** 1.0  
**Date:** June 18, 2026  
**Status:** Draft

---

## 1. Overview

SpinnerAds is a VS Code extension that displays targeted ads inside Claude Code's loading spinners and shares ad revenue with the developers who install it. It targets Indian developers who use Claude Code daily and want to earn passive income while they wait for AI responses.

---

## 2. Problem Statement

- Developers stare at Claude Code's loading spinner dozens of times per day — idle screen real estate that generates zero value
- Indian developers lack passive income opportunities tied to their existing workflow
- Advertisers (SaaS tools, dev bootcamps, API products) have no low-cost channel to reach working Indian developers

---

## 3. Goals

| Goal | Success Metric |
|------|---------------|
| Validate advertiser demand | 2+ paying advertisers before public launch |
| Acquire early users | 50 verified developer installs within 60 days |
| Deliver working ad rotation | Ads display in spinner with zero VS Code crashes |
| Enable developer payouts | First payout processed within 90 days |

---

## 4. Out of Scope (MVP)

- Mobile or browser versions
- Non-Claude Code IDE integrations (JetBrains, Neovim, etc.)
- CPC (cost-per-click) model — MVP uses CPM only
- Self-serve advertiser dashboard
- Team/org-level installs

---

## 5. Users

### 5.1 Developers (Supply Side)
- Indian developers using Claude Code daily
- Students or early-career engineers looking for side income
- Authenticated via GitHub login

### 5.2 Advertisers (Demand Side)
- Indian SaaS products, dev bootcamps, API-first startups
- Paying a flat CPM rate (per 1,000 verified impressions)
- Onboarded manually by founder in MVP phase

---

## 6. Core Features (MVP)

### F1 — Ad Injection in Spinner
- Replace or augment Claude Code's `spinnerVerbs` / `statusLine` with short ad text
- Use only officially supported VS Code Extension APIs (no patching of other extensions)
- Ad copy: max 60 characters to fit spinner width
- Rotate ads every 3 seconds during active loading

### F2 — Impression Tracking
- Log each impression: timestamp, hashed user ID, ad ID
- Rate limit: max 100 impressions per user per hour
- Send batched impression logs to backend every 5 minutes
- No PII collected — hashed device/GitHub ID only

### F3 — Developer Auth & Registration
- GitHub OAuth login required before earning begins
- One account per GitHub identity
- Display current earnings balance inside VS Code sidebar panel

### F4 — Advertiser Management (Manual MVP)
- Founder manually uploads ad creatives via admin panel
- Ad fields: headline (60 chars), destination URL, daily budget cap
- Basic fraud filter: flag accounts with >500 impressions/hour

### F5 — Payout System
- Razorpay integration for INR payouts
- Minimum payout threshold: ₹100
- Payout schedule: monthly
- Manual review required before first payout per account
- Cap: ₹100/day per developer account

---

## 7. Technical Requirements

| Layer | Choice |
|-------|--------|
| VS Code Extension | TypeScript, VS Code Extension API |
| Backend | Node.js + Express (or Next.js API routes) |
| Database | PostgreSQL (impressions, users, ads) |
| Auth | GitHub OAuth |
| Payments | Razorpay Payouts API |
| Hosting | Railway or Render (cheap for MVP) |

### Key Constraints
- Extension must not modify or patch other extensions' source files
- Must pass VS Code Marketplace policy review before publishing
- All ad rendering uses only `spinnerVerbs` and `statusLine` — official Claude Code settings
- Extension description must clearly disclose that ads are shown

---

## 8. Risk Register

| Risk | Severity | Mitigation |
|------|----------|------------|
| VS Code / Anthropic policy violation | 🔴 High | Read policies before writing any code; use only official APIs |
| No advertisers at launch | 🔴 High | Get 2 advertisers committed before public launch |
| Impression fraud | 🟡 Medium | Rate limiting + hashed ID tracking from day one |
| Razorpay KYC rejection | 🟡 Medium | Register as sole proprietor; be transparent in application |
| IP / legal claim | 🟢 Low | Build from scratch; no copying of competitor code or UI |

---

## 9. MVP Roadmap

### Week 1–2 — Validate Before Building
- [ ] Read VS Code Marketplace policies in full
- [ ] Read Claude Code's publicly documented extension settings
- [ ] Cold outreach to 5–10 potential advertisers
- [ ] Confirm at least 2 advertisers will pay before launch

### Week 3–4 — Core Extension
- [ ] Scaffold VS Code extension with TypeScript
- [ ] Implement ad text injection in spinner using official APIs
- [ ] Impression logging to backend (batched, rate-limited)
- [ ] GitHub OAuth flow

### Week 5–6 — Backend & Payouts
- [ ] Impression storage and aggregation
- [ ] Developer earnings dashboard (sidebar panel)
- [ ] Razorpay payout integration
- [ ] Admin panel for uploading ads manually

### Week 7–8 — Launch
- [ ] Submit extension to VS Code Marketplace with full disclosure
- [ ] Onboard first 2 advertisers
- [ ] Recruit 20–50 beta developers (Twitter, college groups, Discord)
- [ ] Monitor for fraud and policy flags

---

## 10. Decision Checkpoint (Day 60)

If by Day 60 the following are **not** met, pause and reassess:

- [ ] 2+ paying advertisers confirmed
- [ ] 50+ verified developer installs
- [ ] Zero policy violations from VS Code / Anthropic

---

*Owner: [Your Name] · Target launch: 8 weeks from start date*
