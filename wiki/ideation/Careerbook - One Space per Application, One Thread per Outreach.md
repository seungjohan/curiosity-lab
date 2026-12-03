---
stage: ideation
category: career
concepts: [interpretation-over-artifact, multi-signal-fusion]
lifecycle: building
last_touched: 2026-11-23
repo: ~/Cursor/careerbook
---

> [!IMPORTANT] Key Takeaway
> **Why this matters:** Work has project-management tools; a career has none. The results of a job search land in email, but the *history* (what I sent, to whom, which version, what happened, what I'd change) is scattered across Gmail, resume files, LinkedIn, Notion and memory. So when I reapply to the same company, or write my tenth cold mail, I start from zero and repeat the same mistakes.
> **How to use it:** Give every company I follow, every application, and every outreach its own **space with a history**, then roll all of them up into one career timeline I can look back on and get feedback from. The product can *hold* the data itself or *hop* to a third-party service and pull the result back; both are fine.
> **Informs:** A personal career log that runs from the first cold mail through offer, negotiation and salary changes to the work after getting hired. It would draw on [[Keep in Touch - Relationship Chronicle]] and [[Ieum - One Line per Person, Before and After Every Meeting]] for the people side.

# Careerbook

*Working name; not decided. Graduated from the `Career management service` spark (2026-11-16).*

*The build directory is `~/Cursor/careerbook` (created 2026-11-19). This note stays the source of truth for the idea; the copy there is a snapshot.*

## Problem Statement: The Results Arrive, the History Doesn't
Applying for jobs produces a lot of material, and almost none of it stays organized:

1. **Results are in email, but gathering them is a chore.** Confirmations, rejections, interview invites and recruiter replies each sit in a different thread. Reconstructing "where do I stand with each company" means searching Gmail.
2. **Reapplying means starting blind.** If I apply to the same company a year later, I need to improve my application. To do that I have to see exactly what I sent last time: the resume version, the cover letter, the other submissions, how far I got. Those files are scattered or overwritten.
3. **Cold mail and coffee chats leave no learning.** I send a message, follow up, customize it, and try again with someone else, but I can't see what I changed between versions or what got a reply.
4. **Open positions are easy to miss.** A company I want to join isn't hiring today. I'd have to remember to check its careers page.
5. **No big picture.** The pieces (applications, outreach, interviews, offers, salary) never sit in one place, so I can't see the shape of my career or plan the next step from it.

## Core Product Thesis: A Space for Everything, One Timeline over All of It
- **Follow companies, get told when they open the right position.** Add a company I'm interested in, say what kind of role I want, and get notified when a matching position opens.
- **One space per application.** Everything about one application lives together and stays reachable later: the JD, the stages, the exact resume and cover letter I submitted, every email, every interview, and the result.
- **One thread per outreach.** Each cold mail or coffee-chat request keeps its versions, follow-ups, customization notes and outcome.
- **A timeline over all of it.** Applications, outreach, interviews, offers, negotiation, salary changes and post-hire activity roll up into one career line. This is where the feedback comes from.
- **Hold or hop.** It is fine to write things directly in the product. It is equally fine to jump out to a third-party service (Gmail, LinkedIn, a job board, a notes app) and bring the result back. The product is the place where it all comes together, not necessarily where each piece is made.

## 💭 Reflection: Email Has the Results but Not the History
The results of an application do arrive by email, so in a sense the information exists. But it's hard to gather and organize all the data, info and results in one place. The moment this really bites is reapplying: if I apply to the same company again later, I need to improve my application, and for that I need to look back at what I submitted before, meaning the application, the resume, the cover letter and the other documents. The same goes for cold mail and coffee chats. What I tried, how I followed up, how I customized and improved the message: that experience is the thing worth keeping, and right now it disappears. I want a space for each application where the history stays, so I can open it whenever I want in the future.

## Spec: What Lives Where (v1 sketch)

### 1. Company watchlist
- Add a company, optionally with a careers-page link and the kind of role I want (title keywords, location, level).
- **Open-position watch:** check the company's job feed or careers page, and notify me when a position matching my criteria appears.
- A company card shows everything attached to it: positions seen, applications, outreach, and people.

### 2. Application space (one per application)
| Part | What it holds |
|:--|:--|
| Header | Company, role, source (referral / cold mail / job board), date |
| **JD snapshot** | A saved copy of the job description, because postings get taken down |
| **Stage timeline** | Saved → reached out → applied → screen → interview rounds → offer → negotiation → accepted / rejected / withdrawn / ghosted, each with a date |
| **Submitted pack** | The resume, cover letter and other submissions *as they were on the day I sent them* (frozen, not the latest file), plus a note on what I tailored |
| **Emails** | Replies and confirmations pulled in or pasted, in order |
| **Interviews** | Each round: who, questions asked, how it went |
| **Result and lesson** | When it closes, a short prompt: why do I think this happened, what would I change, what is worth reusing |

**Reapply view:** when I add a company I've applied to before, the new space opens with the old one beside it: what I sent, how far I got, and my own lesson from last time.

### 3. Outreach thread (one per cold mail or coffee-chat request)
- Who, which company, which channel (email, LinkedIn, introduction), and the goal (referral, information, coffee chat).
- **Versions:** the message as sent, with a note on what I customized and what I changed from the previous attempt.
- **Follow-ups:** dates, a reminder when one is due, and the reply status.
- **Outcome:** reply, coffee chat held (notes), referral given, application started. A thread can link forward to an application space.

### 4. Career timeline and feedback
- All of the above, plus **offers, negotiation rounds, accepted compensation and later salary changes**, on one line, and logging continues after getting hired (new role, promotion, raise).
- **Feedback on a schedule:** a periodic review that answers questions such as: which sources led to interviews, how many outreach messages got replies, how long each stage took, how my pay changed with each move.
- The review is meant to inform the next move, not just report numbers.

### 5. Capture and import
- **Scrape or save a JD** from a link (see the snapshot above).
- **Find a referral:** surface people I already know at a target company (from my own contacts and threads), and let me start an outreach thread.
- **Bring in data from elsewhere:** email, calendar, job-board saves, existing spreadsheets or notes. See hold-or-hop under Open Questions.

## 📡 Landscape (scanned 2026-11-16)
*(Quick web scan of search results and vendor pages, not product trials.)*

| Layer | Who's there | What they cover | What I haven't confirmed or they seem to miss |
|:--|:--|:--|:--|
| Job-search trackers | Huntr, Teal, Simplify, Log (iOS), JobSync (self-hosted, open source) | Applications, stages, contacts, interviews, notes, some analytics | They end at the offer; whether any keeps a *frozen submitted pack* per application and a reapply view is not verified |
| Accomplishment logs | BragBook, LeveliU Achievement Vault | Wins on the job, for reviews and promotions | They start after hiring |
| Personal CRM for job seekers | Mogul Networking's guide: applications in a tracker, people and conversations in a CRM | The outreach side as a separate system | A method, not a connected product |
| Career coaching platforms | Career.io; "Promotion Case" (iOS) for raise proposals | Planning, negotiation help, pay data | They advise; they don't keep my own history |
| DIY | Notion job-tracker templates, spreadsheets | Flexible and cheap | Manual; no import, no watch, no review |
| One unverified lead | A Reddit post in r/Career describes a "career management platform" with a "Career Timeline View" | Could be the closest match | I couldn't open the page, so the product name and depth are unknown |

**Where the gap looks real (to verify):**
1. **One record across the whole career.** Search-stage tools stop at the offer and brag tools start after it; nothing found joins them.
2. **Outreach as a tracked, improvable thing.** Cold mail variants and what got replies look under-served next to application tracking.
3. **Reapplication memory.** Looking back at exactly what I submitted last time, beside my own lesson, was not found in any product description.
4. **Feedback over the whole timeline.** Tools show a funnel for a search; a lifelong review is not offered.

## Core User Flow (v1 sketch)
1. Add a company to the watchlist with the role I want.
2. A matching position opens, I get a notification, and I save the JD (snapshot).
3. Optionally start an outreach thread to someone there; log the message version and follow-up dates.
4. Apply. The product freezes what I submitted into the application space. Replies and interview invites come in by email and move the stage (I confirm each change).
5. After each interview, a quick note into the space.
6. The application closes (offer, rejection or ghosted). A short prompt captures the lesson. If it's an offer, negotiation and compensation go on the timeline.
7. Later: I reapply, or run the periodic review, and the history is there.

## Challenges
- **Logging friction.** If it feels like homework, it dies like every personal CRM. The email import and the confirm-don't-type approach is the answer to test first.
- **Email parsing is error-prone.** Reading stage changes from messages ([[../concepts/multi-signal-fusion|multi-signal fusion]]) will misfire; each change needs a quick human confirm. Reading my email also raises a privacy line to decide.
- **Open-position watching varies by company.** Many companies publish jobs through a hiring platform with a public feed, others only on a page. Whether one method covers my target list is unchecked.
- **Closed channels.** KakaoTalk and LinkedIn messages are not easy to read automatically, the same wall as in [[Keep in Touch - Relationship Chronicle]]. Pasting may have to do.
- **Sensitive data.** Salary, offers and negotiation notes need local-first storage or strong privacy; this is personal, not team data.
- **Overlap.** This touches Keep in Touch, Ieum and Company Compass (below). Without a clear boundary it becomes three half-products.

## Open Questions
- **Hold or hop?** Which data does the product own (frozen submissions, lessons, timeline), and which does it only link to or import (email, LinkedIn, JDs, calendar)? Not decided; the spec above assumes the owned core is small.
- **Is this one product with Keep in Touch and Ieum?** Outreach and coffee chats are person threads. One shared "person" record with this as the career-level view over it is likely, but it is not settled.
- **Where does Company Compass end and this begin?** Company Compass decides *which* companies fit me; this tracks what I *do* about them. Probably a handoff: a company I pick becomes a watchlist entry.
- **Does Flexible Lit (parked) matter?** It was referral-focused networking. Here, referral-finding is a feature, not the product, so it probably stays parked.
- **Who is it for first?** Me, now, with a real search under way; others later. Building for one user first keeps it honest.
- **Notification channel:** email, push or chat message?
- **Still to check:** how Huntr, Teal and Simplify handle company watches and per-application document history, so the gap claims above are verified rather than assumed.

## 🔗 Connections

### ⬆ Pipeline
- Back ← [[sparks|✨ Spark List]]: grew from the `Career management service` spark (2026-11-16), itself sparked by a search for existing tools.
- Source ← [[../research/career/Job-Search-Next-Step]]: my hand-kept pipeline of companies by status is this product done manually; it has no history or reapply memory.
- Source ← [[../research/career/Application-Strategy-2026]]: the per-company pitch angles I write by hand are the "what I customized" notes this would version and keep.
- Source ← [[../research/resume/narrative_strategy]]: the resume drafts are what the submitted pack would snapshot at each application.
- Source ← [[Company Fit Finder - Where to Work|Company Compass]]: it picks which companies fit me; each pick becomes a watchlist entry here.
- Sibling → [[Keep in Touch - Relationship Chronicle]]: the person-level thread; outreach and coffee chats here are events on that thread.
- Sibling → [[Ieum - One Line per Person, Before and After Every Meeting]]: coffee chats and interviews are meetings with a before, during and after.
- Related → [[Chronicle - Personal Topic Timeline]]: the same ordered timeline, pointed at a career instead of a topic.
- Hub → [[../index|Master Index]]

---
- **Subject**: [[Startup & Side Projects]]
- **Source**: User idea (2026-11-16), from the `Career management service` spark

<!-- AUTO-CONCEPTS:START -->
### 🔀 Concepts (auto-generated — do not edit)
- **interpretation-over-artifact** → [[Brouillon - From Scattered Ideas to Published Posts]] (system), [[Chronicle - Personal Topic Timeline]] (product), [[Company Fit Finder - Where to Work]] (system), [[Connecting the Dots - Non-Obvious Links Between Notes and People]] (system), [[Ensemble - A Composer's Memory for Mac]] (music), [[Finding What You Like - Rekindling Passion & Curiosity]] (system), [[Ieum - One Line per Person, Before and After Every Meeting]] (product), [[Insight Capture - Your Interpretation Over the Source File]] (product), [[Keep in Touch - Relationship Chronicle]] (system), [[Private Space - The Bedroom Moved Online]] (music), [[Show Your Way - Instagram for Personal Methods]] (consumer), [[../projects/Brouillon]] (system), [[../projects/Ensemble]] (music), [[../projects/prd/Chronicle_prd]] (product), [[../projects/prd/Constellate_prd]] (product), [[../research/career/Creative-Tech-Trends]] (career), [[../research/vibecoding/karpathy-llm-wiki]] (vibecoding)
- **multi-signal-fusion** → [[Atlas - One Map Over Every App]] (product), [[Been There - Peer Help from Someone Who Lived It]] (system), [[Chronicle - Personal Topic Timeline]] (product), [[Company Fit Finder - Where to Work]] (system), [[Connecting the Dots - Non-Obvious Links Between Notes and People]] (system), [[Dongne - Find Where to Live Around Your Routine]] (system), [[Ensemble - A Composer's Memory for Mac]] (music), [[Ieum - One Line per Person, Before and After Every Meeting]] (product), [[Sniff - Taste-Based Travel Picks, Alerted in Advance]] (system), [[Taste Detector - Taste Profile from Digital Footprints]] (system), [[Triathlon Photo Finder - Find Race Photos by Bib, Face and Gear]] (system), [[Wine Value Advisor - Fair Price Check for Restaurant Wine Lists]] (system), [[../projects/Dongne]] (system), [[../projects/Ensemble]] (music), [[../projects/Michelin Filter]] (system), [[../projects/Trip Guide - Shareable Restaurant Map]] (travel), [[../projects/prd/Chronicle_prd]] (product), [[../research/cooking/selected-restaurants]] (cooking), [[../research/system/connecting_the_dot]] (system), [[../research/system/graph-theory-foundations]] (system), [[../research/system/graphrag-connection-engine]] (system), [[../research/system/linking-algorithms-survey]] (system)
<!-- AUTO-CONCEPTS:END -->
