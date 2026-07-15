# Missed Call Text-Back System — GoHighLevel + n8n Automation

> Built by [Sohag Gain](https://bd.linkedin.com/in/sohaggain) — GoHighLevel Automation Specialist & Founder, [AI Smart Galaxy](https://aismartgalaxy.com)

## 🎯 The Problem

Every missed call is a potential lost customer. For local service businesses — dentists, salons, contractors, gyms — a missed call often means the caller simply moves on to the next business on Google. Most businesses have no system to recover that lead; the call just disappears.

## 💡 The Solution

I built an automated **Missed Call Text-Back System** in GoHighLevel, orchestrated with n8n, that:

- Detects every missed inbound call in real time
- Sends a contextual SMS within seconds — different messaging for business hours vs. after hours
- Includes a self-service booking link in every message
- Creates a callback task for the sales rep automatically
- Notifies the rep internally so no missed call goes unnoticed
- Follows up at 2 hours and 24 hours if the lead hasn't booked, then hands off to a nurture sequence

The result: missed calls stop being lost leads and start being recovered automatically.

## 🏗️ Architecture

![Missed Call Text-Back Architecture](./missed-call-textback-architecture.svg)

**Flow summary:**
```
Missed Call Detected (GHL)
        ↓
Normalize Call Data
        ↓
Check Business Hours
        ↓
   Within Hours? ──Yes──→ SMS (business hours msg) → Create Callback Task → Tag: missed-call-lead
        │
        No
        ↓
SMS (after-hours msg) → Tag: missed-call-after-hours
        │
        ↓ (both branches converge)
Send Internal Notification to Rep
        ↓
Wait 2 Hours
        ↓
Check If Booked ──Yes──→ Booked ✅ (end)
        │
        No
        ↓
Follow-up SMS (2nd touch)
        ↓
Wait 24 Hours
        ↓
Tag: move-to-nurture-sequence (handoff to nurture funnel)
```

## ⚙️ Tech Stack

- **GoHighLevel** — LC Phone System, Workflows, Business Hours settings, Calendars, Tasks
- **n8n** — orchestration layer for the business-hours branch logic and follow-up timing
- **GHL LeadConnector API** — SMS, Tasks, Tags, Contacts, Business Hours endpoints

## 🔑 Key Features

- **Context-aware messaging** — different SMS copy depending on whether the call was missed during or after business hours
- **Instant recovery** — text-back fires within seconds of the missed call, not minutes
- **Built-in callback accountability** — every missed call auto-generates a task for the rep, plus an internal notification
- **Automated follow-up cadence** — 2-hour and 24-hour touchpoints before handing off to long-term nurture
- **Reusable across niches** — same logic works for clinics, contractors, salons, gyms, or any appointment-based business

## 📊 Results / Impact

- Converts a previously **100% lost** missed-call event into an active follow-up sequence
- Projected recovery of **15-20% of missed calls** into booked appointments, based on typical response-to-booking rates for instant text-back systems
- Removes dependency on staff remembering to call back manually

## 📁 Repository Contents

| File | Description |
|---|---|
| `missed-call-textback-workflow.json` | n8n workflow export (sanitized — no live credentials or client data) |
| `missed-call-textback-architecture.svg` | Full architecture/flow diagram |
| `README.md` | This file |

## ⚠️ Note on Data

This is a portfolio demonstration built with dummy data. All credentials, phone numbers, account IDs, and client-identifying information have been removed or replaced with placeholders. The workflow logic and structure are production-representative.

## 🙋 About Me

I'm **Sohag Gain**, a GoHighLevel Automation Specialist and Founder of **AI Smart Galaxy** — an AI automation agency specializing in GoHighLevel, n8n, Make.com, Zapier, and AI agent development for businesses looking to scale their lead generation and client operations.

I build systems like this one for real businesses — fully customized to their exact workflow, tech stack, and goals.

- 🌐 Website: [aismartgalaxy.com](https://aismartgalaxy.com)
- 🛠️ Services: [aismartgalaxy.com/services-ai-automation](https://aismartgalaxy.com/services-ai-automation)
- 💼 LinkedIn: [bd.linkedin.com/in/sohaggain](https://bd.linkedin.com/in/sohaggain)

**Want a system like this built for your business?** Let's talk — I can have this customized and live for you in a matter of days.
