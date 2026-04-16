# Case Study: Lions Clube de Vila Nova de Gaia — From Paper Lists to a Full Digital Event Platform for 300+ Attendees

**Pedro Gomes · Web Developer & Event Tech Lead · 2025–2026**

---

## TL;DR

The Lions Clube de Vila Nova de Gaia had no website and ran events with phone calls, paper lists, and cash payments. I built their entire digital infrastructure from scratch — website, ticketing system, 16 web apps, automated email pipelines, and real-time event management tools. The system was battle-tested at Portugal's largest Lions convention in April 2026: 3 simultaneous conventions, 322 unique ticket scans, €25,827 in online orders, and 237 registered users.

---

## The Before

The Lions Clube de Vila Nova de Gaia had **zero digital presence** beyond social media. For events like dinners or gatherings, registrations were handled by phone, email, or in person — with paper lists, cash payments, and manual coordination.

There was no way to sell tickets online, manage registrations, communicate automatically with members, or know in real time how many people were registered, who had paid, or who would show up at the door.

## The Challenge

In April 2026, Vila Nova de Gaia would host the largest Lions event of the year in Portugal — three simultaneous conventions at the Hilton Porto Gaia over 3 days:

- **57th National Convention** (Distrito Múltiplo 115)
- **37th District Convention CN** (Distrito 115 Centro Norte)
- **37th District Convention CS** (Distrito 115 Centro Sul)

The club needed to go from zero to a complete event management platform — ticketing, check-in, seating, transport, communication, and real-time operations — for an event with hundreds of participants, multiple sessions, a gala dinner, a cruise lunch, a friendship dinner, and a flag parade with 80 clubs.

This was also the year the Lions Clube de Vila Nova de Gaia celebrated **50 years of existence** and saw Companheiro António Fernando Ferreira elected as District Governor.

## What I Built

### WordPress Website (`lionsclubegaia.com`)

The club's first-ever website, built from scratch:
- **Eventin** — full event management with tickets, attendees, and QR codes
- **WooCommerce** — online ticket shop with Multibanco, card, and bank transfer payments
- **Resend API** — automated emails with personalized PDF tickets

### Supabase Database (PostgreSQL)

Central database with 10 tables: registrations, tickets, tables/seating, transfers, photos, feedback, voting, announcements, parade, and ID mapping.

### 16 Static Web Apps (Netlify)

Split into two groups:

**For Participants (10 apps):**
Program, map, seating, transfer booking, photo wall, feedback, city guide, weather, contacts, and event hub.

**For Organization (8 apps):**
QR scanner, live dashboard, attendance tracking, participant lists, parade management, announcements, SumUp payments, and ticket creation.

### Automated Ticket Pipeline

Python scripts for mass ticket delivery: 194 recipients, 1,009 tickets sent via Resend API with custom HTML templates and personalized PDF attachments.

### Automated Excel Reports

Auto-generated clean lists per event: check-in status, dietary restrictions, order summaries, and payout reconciliation.

## Tech Stack

| Component | Tool |
|---|---|
| Website | WordPress + Eventin + WooCommerce |
| Database | Supabase (PostgreSQL, 10 tables) |
| Web Apps (16) | Static HTML/JS on Netlify |
| Email Automation | Resend API + Python scripts |
| Payments | WooCommerce (Multibanco, card, transfer) + SumUp (on-site) |
| Ticket Generation | Custom PDF templates |
| Check-in | QR code scanner app |

## Results — Convention Weekend (April 17–19, 2026)

| Metric | Number |
|---|---|
| Unique Ticket Scans | 322 |
| National Convention Attendees | 242 |
| District CN Convention | 189 |
| District CS Convention | 101 |
| Gala Dinner | 133 (104 registered + 29 guests) |
| Cruise Lunch | 87 |
| Friendship Dinner | 54 |
| Clubs in Parade | 80 (56 confirmed) |
| Gala Transfer | 90 seats, 2 coaches |
| Online Orders | 145 orders · €25,827.00 |
| Payouts Received | 43 · €21,733.23 |
| Registered Users | 237 |
| Tickets Sent via Email | 1,009 to 194 recipients |

## The Impact

**For participants** — For the first time, they could buy tickets online, receive PDF tickets by email, choose their table at the Gala Dinner and Cruise, reserve transfer seats, check the full program, hotel map, and city guide — all on their phone, without calling anyone.

**For the organization** — Staff went from paper lists to a real-time QR scanner, a live dashboard with statistics, participant lists by district, parade management, and urgent announcements via push notifications. Everything accessible with a PIN on their phone.

**For the club** — The last time Gaia had hosted a District Convention was 36 years ago. The club went from zero digital presence to a complete platform — the website, apps, and infrastructure remain as permanent assets for future events.

## What This Project Demonstrates

This is end-to-end digital transformation: taking an organization with no digital tools and building a complete, production-grade event platform that handled 300+ people, €25K+ in transactions, and real-time operations across a 3-day event. It required product thinking (what do participants and organizers actually need?), engineering (16 apps, database design, automation pipelines), and operational execution (it had to work flawlessly on the day).

---

*Pedro Gomes · pgomes1706@gmail.com · lionsclubegaia.com*
