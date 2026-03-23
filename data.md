# GDPR Specialist Meeting — Preparation Guide

**Date:** 2026-03-23
**App:** La Catedra / Planify — SaaS for Romanian teachers to generate annual planning documents
**Related docs:** [Audit Report](./gdpr-audit-report.md) | [High-Level Design](./gdpr-high-level-design.md)

---

## What the App Does (30-Second Pitch for the Specialist)

Romanian teachers use our web app to generate official annual planning documents ("planificari calendaristice"). 
They sign up with email, create school calendars, build curriculum templates (optionally by uploading a DOCX file that our AI parses), run a scheduling algorithm, and export the result as a Word document. 
The scheduling runs client-side in the browser — we only store the final result.

---

## What You Should Know Before the Meeting

### 1. Your Data is Simple but Your Processors are Complex

**Personal data you collect is minimal:**
- Email address
- Full name
- Hashed password (managed by Supabase)
- That's essentially it — no phone numbers, no addresses, no student data, no health data

**But you send data to 4-5 US-based companies:**
- **Supabase** — hosts your database and authentication (all data lives here)
- **OpenAI** — processes uploaded DOCX files to extract curriculum structure
- **Google Gemini** — fallback AI provider for the same purpose
- **Brave Search** (planned in v31) — search queries for AI suggestions (no PII sent)
- **Stripe** — payment processing (currently disabled, returns 501)
- **Vercel** (if used) — hosts the application

The specialist will likely focus heavily on the **international data transfers** (EU → US) rather than the data itself.

### 2. You Have Zero Compliance Infrastructure Right Now

These things don't exist yet and are legally required:

| Missing Item | Why It Matters |
|---|---|
| **Privacy Policy** | Art. 13 — you must tell users what you do with their data before collecting it. This is non-negotiable. |
| **Terms of Service** | Establishes the contractual relationship that justifies your data processing under Art. 6(1)(b). |
| **Data Processing Agreements** | Art. 28 — you need a signed DPA with every company that handles your users' data (Supabase, OpenAI, Google). |
| **Account deletion button** | Art. 17 — users must be able to delete their data. You don't have this yet, but your DB schema already supports cascading deletion. |
| **Data export feature** | Art. 15, 20 — users must be able to download their data. |

### 3. What You Already Did Right

The specialist should know these positives — they reduce the scope of work:

- **Row Level Security** on every database table — users physically cannot access other users' data
- **CASCADE DELETE** on all foreign keys — deleting a user account wipes everything automatically
- **No analytics or tracking** — zero third-party trackers, no Google Analytics, no cookies beyond auth
- **No children's data** — your users are teachers (adults), not students
- **No special category data** (Art. 9) — no health, biometric, racial, political data
- **Client-side scheduling** — the core algorithm runs in the browser, minimizing server-side data handling
- **AI is advisory only** — teachers always review and edit AI suggestions, no automated decision-making (Art. 22 not triggered)

### 4. The DOCX Import is Your Highest-Risk Feature

When a teacher uploads a DOCX file:
1. The file content (curriculum tables) is parsed server-side
2. The text is sent to OpenAI or Google Gemini for AI extraction
3. DOCX files may contain the teacher's name and school name in headers
4. The extracted data is cached indefinitely in your database

This means **personal data may be transferred to US-based AI providers** without:
- User being informed
- DPA in place with the AI provider
- Any documented transfer safeguard

The specialist will likely want to discuss this flow in detail.

### 5. The v31 Changes Have Minimal GDPR Impact

Plan v31 adds:
- Brave Search API (no PII sent — only curriculum subject + school year in queries)
- More AI suggestion features (also no PII sent)
- Data model renaming (no new PII collected)
- New UI views (no new data collection)

**Bottom line:** v31 doesn't make your GDPR situation worse. The gaps that exist today are the real issue.

---

## Questions to Ask the Specialist

### Priority 1 — Get Clear Answers

1. **Who is the controller?** I'm a solo developer — should I register as a PFA, SRL, or can an individual be the controller? What does Romanian Law 190/2018 require?

2. **Do I need a DPO?** Art. 37 lists specific triggers. I probably don't need one, but I want confirmation.

3. **Supabase EU region — does it solve the transfer problem?** If I move the database to Supabase's Frankfurt region, do I still need SCCs for Supabase? What about their Auth service logs?

4. **Is Art. 6(1)(b) (contract) the right lawful basis?** If the Terms of Service describe the full service including AI features, can I rely on contract performance for everything? Or do AI features need separate consent?

5. **What exactly do I need in the privacy policy?** Can we draft a minimal version together? Romanian language is required (Art. 12(1)).

6. **Account deletion — immediate or grace period?** Art. 17 says "without undue delay." Can I do a 30-day soft delete with an undo option, or must I delete immediately?

### Priority 2 — Clarify Gray Areas

7. **DOCX file content as personal data:** If a teacher's name appears in the DOCX header but the curriculum content itself is not personal data, what is the scope of "personal data" for this processing activity?

8. **OpenAI/Google DPAs:** Their standard DPAs classify them as processors. Are there any Romania-specific concerns? Is their EU-US DPF certification sufficient?

9. **Brave Search — processor or not?** If I send queries like "activitati extracurriculare matematica 2025-2026" with no PII, is Brave even a data processor under GDPR?

10. **Template sharing:** When a teacher shares a curriculum template via a link, the recipient sees curriculum content (no PII). Any GDPR concern here?

11. **Cookie consent:** I only use strictly necessary auth cookies (Supabase session). Do I need a consent banner under Romanian ePrivacy implementation, or just an informational notice?

12. **Payment records retention:** Romanian fiscal law (Codul Fiscal) may require keeping payment records for 10 years. Does this override GDPR's storage limitation principle for the `payments` table?

### Priority 3 — Future Planning

13. **If I add school-level accounts** (admin manages teachers), does that create a joint controller situation?

14. **If I ever add student data** (names, grades), what changes? Is that children's data under Art. 8?

15. **ANSPDCP registration:** Is there any notification obligation for new controllers in Romania?

---

## What to Bring to the Meeting

### Documents
- [ ] This preparation guide (printed or shared)
- [ ] The [Audit Report](./gdpr-audit-report.md) (detailed technical findings)
- [ ] The [High-Level Design](./gdpr-high-level-design.md) (proposed compliance architecture)

### Business Information
- [ ] Your business entity type and details (PFA/SRL/individual, CUI, address)
- [ ] Current user count (even if zero/small)
- [ ] Revenue model plans (free? freemium? paid subscriptions?)
- [ ] Supabase project region (EU or US — check in Supabase dashboard)
- [ ] Hosting provider details (Vercel? Self-hosted? Which region?)

### Processor DPA Links (Ready to Sign)
- [ ] Supabase DPA: https://supabase.com/legal/dpa
- [ ] OpenAI DPA: https://openai.com/policies/data-processing-addendum
- [ ] Google Cloud DPA: https://cloud.google.com/terms/data-processing-addendum
- [ ] Stripe DPA: https://stripe.com/legal/dpa (for when payments go live)
- [ ] Vercel DPA: https://vercel.com/legal/dpa (if applicable)

---

## High-Level Overview — What You Need to Do

### Before Launch (Blockers)

| # | Action | Effort | Who |
|---|---|---|---|
| 1 | **Draft Privacy Policy** in Romanian | Medium | Specialist drafts, you review |
| 2 | **Draft Terms of Service** in Romanian | Medium | Specialist drafts, you review |
| 3 | **Add consent checkbox to signup** | Small (code) | You — UI checkbox + store timestamp |
| 4 | **Implement account deletion** | Small (code) | You — button on profile page, server action calls `deleteUser()`, CASCADE handles the rest |
| 5 | **Sign DPAs** with Supabase, OpenAI, Google | Small (admin) | You — click-through on each platform |
| 6 | **Confirm Supabase is in EU region** | Tiny (config) | You — check dashboard, migrate if needed |

### Within 30 Days of Launch

| # | Action | Effort | Who |
|---|---|---|---|
| 7 | **Implement data export** ("Download My Data") | Medium (code) | You — JSON export of all user data |
| 8 | **Define data retention schedule** | Small (doc) | Specialist advises, you implement cron |
| 9 | **Create Record of Processing Activities** | Medium (doc) | Specialist drafts based on your audit |
| 10 | **Conduct DPIA for AI features** | Medium (doc) | Specialist leads, you provide technical input |

### Ongoing / Nice to Have

| # | Action | Effort |
|---|---|---|
| 11 | Add cookie notice (informational, not consent) | Tiny |
| 12 | Remove PII from server logs | Small |
| 13 | Remove unused `profiles.avatar_url` column | Tiny |
| 14 | Draft breach notification procedure | Small (doc) |
| 15 | Consider stripping DOCX headers before AI processing | Medium |

### Cost Estimate Discussion Points

Ask the specialist about:
- One-time cost for Privacy Policy + Terms of Service drafting
- Whether they offer a "startup GDPR package" (policy + DPA review + RoPA)
- Ongoing retainer vs. one-time engagement
- Whether a DPIA is truly required for your scale (small user base, limited PII)

---

## Quick Reference: Your Data at a Glance

```
WHAT YOU STORE:
  email, full_name, hashed password, session cookies
  + curriculum content (not PII)
  + cached DOCX extractions (may contain names in headers)

WHERE IT LIVES:
  Supabase PostgreSQL (region: TBD — confirm EU)

WHO ELSE TOUCHES IT:
  OpenAI (DOCX content for extraction)
  Google Gemini (fallback AI provider)
  Brave Search (no PII — discipline + school year only)
  Stripe (disabled, future payments)

WHAT YOU DON'T DO:
  No analytics, no tracking, no cookies beyond auth
  No children's data, no sensitive data
  No automated decisions (AI suggests, teacher decides)

WHAT YOU ALREADY DID RIGHT:
  RLS on every table, CASCADE DELETE on all FKs
  Minimal data collection, client-side processing
```

---

> **Disclaimer**: This document is a preparation aid, not legal advice. The GDPR specialist will provide authoritative guidance tailored to your specific situation.
