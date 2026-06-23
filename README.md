# Lead-Capture + Follow-Up Automation

**A reusable system for local-service businesses: capture a lead, notify the owner instantly, auto-reply to the lead, and run a timed follow-up sequence — with an admin dashboard to manage it all.**

`Next.js` · `TypeScript` · `Supabase` · `Email / SMS (Twilio)`

---

## The problem

For a local business — plumber, cleaner, contractor — speed-to-lead is everything. A lead that fills out a form and hears nothing for two hours has usually already called the next company. Most small businesses lose money here not because they're bad at the work, but because nobody's watching the inbox.

This automates the entire first-touch so no lead goes cold.

## What it does

```
Lead submits form  →  owner notified instantly (email + SMS)
                          │
                          ├─→  lead gets an automatic confirmation reply
                          │
                          └─→  timed follow-up sequence kicks off
                                          │
                              admin dashboard tracks every lead's status
```

1. **Lead-capture form** — customer submits their info, service needed, urgency, and contact preference.
2. **Instant owner notification** — the business owner gets an email (and SMS via Twilio) the moment a lead arrives.
3. **Automatic reply to the lead** — they get an immediate confirmation, so they know they're being handled.
4. **Follow-up logic** — helper logic decides the next follow-up message and when to stop following up.
5. **Admin dashboard** — owner views, searches, filters, and manages leads with status updates and internal notes.

## Built as a reusable template

The whole thing is **config-driven** — point it at a new client by editing one config block (business name, services, branding color, follow-up tone, owner contact). One codebase, many local-service niches: cleaning, home services, trades, salons.

| Concern | How it's handled |
|---|---|
| Speed-to-lead | Instant owner + lead notifications |
| Leads going cold | Automated timed follow-up sequence |
| Owner visibility | Searchable admin dashboard with status + notes |
| Reusability | Single config block re-skins it per client |

## Tech stack

- **Next.js + TypeScript** — app, lead form, admin dashboard
- **Supabase** — lead storage
- **Email + Twilio SMS** — owner notifications + lead auto-reply
- **Config layer** — per-client customization without touching core code

## Honest scope

A production-shaped **MVP template** designed to be deployed per client and customized in minutes. It's the reusable starting point I build local-business follow-up automations from.

## Source code

The source is private. Happy to demo the live form + dashboard and walk through it on a call.

---

*Built by Nico Vernieri — lead-gen and follow-up automation for local service businesses.*
