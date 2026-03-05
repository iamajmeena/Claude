# Creator Collab Finder — Project Plan

## Overview

A personal automation tool that finds companies already doing creator marketing in relevant niches, then automatically sends personalized outreach emails for collaboration opportunities.

---

## Creator Profile

| Field | Details |
|---|---|
| Name | Ajay K Meena |
| Email | hiiamajaymeena@gmail.com |
| YouTube | @ajaykmeenaa |
| Instagram | @iamajmeena |
| Phone / WhatsApp | 9587575788 |
| YouTube Content | Video editing & filmmaking |
| Instagram Content | Video editing, filmmaking, camera, AI, tech |

---

## Target Niches

- Video editing tools & software
- Filmmaking gear & software
- Camera & accessories
- AI tools & apps
- Tech & computers

---

## How It Works

### Step 1 — Find Companies
- Scan YouTube & Instagram for sponsored content and paid partnerships in target niches
- Extract brand/company names being promoted
- Refresh monthly to discover new companies

### Step 2 — Find Contact Emails
- **Primary:** Scrape the company's website directly for contact emails
- **Backup:** Apollo.io free API if no email found on website

### Step 3 — Research the Product
- Scrape company website for product details, key features, and positioning
- Store all info in local database

### Step 4 — Write Personalized Email (Claude AI)
- Every email is unique and mentions the company's specific product
- Introduces Ajay as a YouTube + Instagram creator in relevant niches
- Mentions both paid and barter collaboration
- Includes full contact details and social handles in signature

### Step 5 — Send Emails (Gmail API)
- Send 10 new outreach emails per day automatically
- Runs daily on Ajay's computer via a scheduler

### Step 6 — Follow-ups
- If no reply after 7 days → send follow-up #1
- If still no reply after 7 more days → send follow-up #2 or #3
- After max follow-ups → mark company as closed, never email again

---

## Email Rules

| Rule | Value |
|---|---|
| New emails per day | 10 |
| Follow-up gap | 7 days |
| Max follow-ups per company | 2–3 |
| Tone | Personal, not templated |
| Collaboration type | Paid + Barter both mentioned |

## Email Signature (on every email)

```
Ajay K Meena
YouTube: @ajaykmeenaa | Instagram: @iamajmeena
WhatsApp / Phone: 9587575788
```

---

## Database Tracking (SQLite)

Each company record stores:
- Company name & website
- Contact email
- Product details
- Date first contacted
- Number of follow-ups sent
- Current status: `pending` / `replied` / `closed`

---

## Tech Stack

| Component | Tool |
|---|---|
| Language | Python |
| Email writing | Claude AI (Anthropic API) |
| Email sending | Gmail API |
| Email finding (primary) | Website scraping |
| Email finding (backup) | Apollo.io free tier |
| Database | SQLite |
| Scheduler | Python schedule library (runs daily) |

---

## One-Time Setup Required

1. **Anthropic API key** — for Claude AI to write emails
2. **Apollo.io free account** — backup email finder
3. **Google Cloud project** — to allow Gmail API access

---

## Cost

**Free** — no paid services required.

---

## Running the Tool

Runs automatically every day in the background on your computer. No manual action needed after initial setup.

---

## Status

> Planning phase complete. Awaiting "build now" to start development.
