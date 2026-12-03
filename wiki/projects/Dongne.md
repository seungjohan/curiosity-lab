---
stage: projects
category: system
tag: projects
created: 2026-11-29
industry: Proptech / Lifestyle
status: active
type: spec
lifecycle: researching
last_touched: 2026-11-29
repo:
concepts: [multi-signal-fusion, high-signal-filter]
aliases: [동네]
---

> [!IMPORTANT] Key Takeaway
> **Why this matters:** When the thing that used to decide where you live disappears (your university), a city like Seoul opens up into hundreds of options, and someone new to it has no way to compare neighborhoods they've never heard of. Listing apps filter the home; nothing filters the life around it.
> **How to use it:** Enter a budget, where you work, and what you want near you (Han River, pool, groceries, library, places where foreigners hang out), each marked as must-have or nice-to-have. Dongne returns a short list of neighborhoods, each with what it gives up, and only then sends you to listings.
> **Informs:** The owner's own move within Seoul, and anyone moving to a city for a job. The idea and its open-data feasibility check: [[../ideation/Dongne - Find Where to Live Around Your Routine|Dongne (idea note)]].

# Project: Dongne (동네)

**Find the neighborhood that fits your life, before you look at a single listing.**

## 🧭 The Need

*Organized from the owner's own description (2026-11-29). Original wording at the bottom of this page.*

- **The situation:** you come from the countryside, you get a job in Seoul, and suddenly there are "so many options" for where to live, but you "don't know where to live".
- **What used to decide it is gone.** The owner lived somewhere specific before *because the university was nearby*. As a working person, the workplace matters, but otherwise you can live wherever you choose.
- **So the choice has to come from your own conditions:** interests, requirements and budget, and you want to compare *several options* against them.
- **It isn't just one person.** The owner is "sure there are a lot of people facing the same situation". That is the fundamental need behind the service. *(Not yet checked with data or other people. See Validation.)*

## 📋 Worked Example: the Owner's Requirements

Priorities are in the owner's own words. Where the words were unclear, it is flagged.

| Requirement | Why (owner's reason) | How strong (as stated) |
| :--- | :--- | :--- |
| **Rent up to ₩1,000,000 / month** | Budget | Hard cap ("up to") |
| **Near the workplace** | Going to work | "Important" |
| **Not far from the Han River** | Good place for cycling and running, which the owner does regularly | "Recommended **or** essential" ⚠️ *both were said, so pick one* |
| **Swimming pool nearby** | "If possible, I love to do swimming regularly" | "It will be good to have" |
| **Supermarket / big convenience store** | Loves cooking, goes grocery shopping often | Preferred |
| **Traditional market** | Also great for groceries | Preferred |
| **Public library** | Loves reading books | "Really good for me" |
| **Spots where foreigners hang out** | Hangs out with international friends | "Preferable, but not essential" |
| **A famous area** | — | "It will be good" |
| Music, shopping | Mentioned as interests | *No location rule stated yet* |

## 🔍 What This Example Shows (my read, check it)

1. **The trigger is a life transition.** The old anchor (university) goes away, the options explode, and the person has the *least* local knowledge exactly when they need it most. Dongne is for that moment.
2. **The user knows their needs, not neighborhood names.** Someone from the countryside can't type "망원동". Input has to be needs; output has to *explain* neighborhoods the user has never heard of ("why this dongne").
3. **People already talk in three strengths.** The owner naturally said *essential*, *preferable* and *not essential*. The input can ask exactly that: must-have, want, bonus. Must-haves filter; the rest rank.
4. **Some needs can be met by either of two place types.** Groceries can be met by a supermarket *or* a traditional market; having both is a bonus. So requirements need "any of these" groups, not just single place types.
5. **Budget is the first filter, and it needs Korean rental vocabulary.** ₩1,000,000 per month: is that 월세 alone, or 월세 + 관리비? What deposit (보증금) can you afford? The answer changes which neighborhoods are possible at all.
6. **Some wants have no clean dataset.** "Where foreigners hang out" and "a famous area" are about atmosphere, not distance. This makes open question #2 in the idea note (a separate "vibe" criterion) concrete.
7. **People move rarely.** You use this when you move, and you may not open it again for a year or more. That shapes what kind of product this can be (a one-time tool, a free service with a listing handoff, or something people come back to). *Not decided.*

## 👥 Who Else (hypotheses, unverified)
- First job in Seoul, moving from the countryside (the owner's case)
- Graduates leaving the area around their university
- People changing jobs and re-choosing where to live
- Foreigners moving to Seoul (the "international friends" want hints at this group)

## 💡 Core Validation (Forcing Questions)
1. **Target Human:** someone from outside Seoul who just got a job there, has a monthly budget around ₩1M, clear personal routines (sport, cooking, reading), and no idea which neighborhood fits them.
2. **Status Quo:** ✍️ *Owner to answer: what do you (and people like you) do today? Ask friends, scroll 직방/다방, pick near work or the station? What does that cost: time, a bad lease, a long commute?*
3. **1-Day Wedge:** *(proposal)* Dongne for one person: the owner's own requirements above, scored over Seoul's neighborhoods with 2–3 open datasets (Han River, public pools, traditional markets) plus a budget cut from 전월세 실거래가, shown as a static ranked list with "gives up" labels. If the owner's own top 3 surprise and convince them, the idea has legs. ✍️ *Owner to confirm or change.*

## 🛠 Features & Scope (draft, proposals)
- [ ] Requirements input: place types × strength (must / want / bonus), plus how often you go
- [ ] "Any of" groups (supermarket **or** traditional market)
- [ ] Budget filter per neighborhood from 국토부 전월세 실거래가 (past transactions, so typical rent per area)
- [ ] Workplace: commute as a late filter (transit APIs are the expensive part; see the idea note)
- [ ] Ranked short list of 3–4 neighborhoods, each with what it gives up
- [ ] "Why this dongne": a plain explanation for someone who has never heard of the place
- [ ] Map showing where the requirement zones overlap
- [ ] Handoff to listings (link out to 직방 / 다방 / 네이버부동산 filtered to that area)

**Not in scope:** a listings database or booking; travel itineraries ([[../ideation/Sniff - Taste-Based Travel Picks, Alerted in Advance|Sniff]] does that).

## 💻 Tech Stack & Execution
Not decided. Data sources and their limits are in the idea note's *Data Backbone* section: [[../ideation/Dongne - Find Where to Live Around Your Routine#Data Backbone (feasibility check, 2026-10-30)|Data Backbone]]. First proof to run: an Overpass query for Han River running and cycling routes.

## ❓ Open Questions
1. **Han River: essential or recommended?** You said both.
2. **What does the ₩1M budget include?** 월세 only, or with 관리비? What deposit?
3. **Current or aspirational routine?** "If possible, I love to do swimming regularly" sounds like an intention. (Idea note, Q1.)
4. **How to score "foreigner-friendly" and "famous area"?** (Idea note, Q2: the vibe criterion.)
5. **Workplace: is it already fixed for you?** "My workplace is important, but I can choose whenever I want." Did you mean the job location is fixed and only the home is free, or that both can change?
6. **What kind of product, given people move rarely?**

## 📝 Owner's Notes
*Add more thoughts here. Raw, any order.*

### 2026-11-29: the original description (verbatim)
> Let's say I'm from my hometown is countryside, and I got a job in Seoul, and there's so many options I can choose to live in Seoul, but don't know where to live, so I can select several options, based on my interests or the requirements or my budget. For example, my budget is like up to 1,000,000 won per month, and I love doing sports, swimming, cycling, running, I love cooking, so the things for going to groceries is important. I also love swimming, I love music, shopping, whatever, so the locations nearby the traditional market is preferable, the place not far from Han River also recommended or essential, it will be good to stay near the famous area, something like those kind of requirements or conditions are based or can be helpful to choose a spot where to live. Among many options, in my case, I regularly go running, cycling, and if possible, I love to do swimming regularly. So swimming it will be good to have the swimming pool nearby my accommodations, and I prefer the locations not far from Han River, because Han River has a good place for cycling and running. I love cooking, so I often go to groceries a lot. I prefer I love to buy something big convenience stores or supermarket, but also buy something in the traditional market is also great for me. I love hanging out with friends, but international friends, so some spots where foreigners are used to spend times or hang out, is preferable for me. But not essential. I love reading books, so the location nearby the public library is also really good for me. Those kind of conditional requirements are needed for me to choose the location where to live in Seoul. I used to live in a specific place, but that was the reason was my university was nearby, but as a person who going to work, my workplace is important, but I can choose whenever I want. There's so many options right now for me to live, not nearby the university, That's the example of my situation. And I'm sure there are a lot of people are facing the same situations like me, so that's the needs of and the fundamental of this idea, and that's why I'm trying to dig or build more about this service.

## 🔗 Connections

### ⬆ Pipeline
- Back ← [[../ideation/Dongne - Find Where to Live Around Your Routine|Dongne (idea note)]] — the idea, the weekly-friction scoring design and the open-data feasibility check this spec builds on
- Back ← [[../ideation/ideation|Ideation Dashboard]]
- Related → [[../ideation/Company Fit Finder - Where to Work|Company Fit Finder]] — the same fit scoring with a visible breakdown, pointed at companies instead of neighborhoods; a job move often triggers both decisions at once
- Hub → [[../index|Master Index]]

<!-- AUTO-CONCEPTS:START -->
### 🔀 Concepts (auto-generated — do not edit)
- **multi-signal-fusion** → [[../ideation/Atlas - One Map Over Every App]] (product), [[../ideation/Been There - Peer Help from Someone Who Lived It]] (system), [[../ideation/Careerbook - One Space per Application, One Thread per Outreach]] (career), [[../ideation/Chronicle - Personal Topic Timeline]] (product), [[../ideation/Company Fit Finder - Where to Work]] (system), [[../ideation/Connecting the Dots - Non-Obvious Links Between Notes and People]] (system), [[../ideation/Dongne - Find Where to Live Around Your Routine]] (system), [[../ideation/Ensemble - A Composer's Memory for Mac]] (music), [[../ideation/Ieum - One Line per Person, Before and After Every Meeting]] (product), [[../ideation/Sniff - Taste-Based Travel Picks, Alerted in Advance]] (system), [[../ideation/Taste Detector - Taste Profile from Digital Footprints]] (system), [[../ideation/Triathlon Photo Finder - Find Race Photos by Bib, Face and Gear]] (system), [[../ideation/Wine Value Advisor - Fair Price Check for Restaurant Wine Lists]] (system), [[Ensemble]] (music), [[Michelin Filter]] (system), [[Trip Guide - Shareable Restaurant Map]] (travel), [[prd/Chronicle_prd]] (product), [[../research/cooking/selected-restaurants]] (cooking), [[../research/system/connecting_the_dot]] (system), [[../research/system/graph-theory-foundations]] (system), [[../research/system/graphrag-connection-engine]] (system), [[../research/system/linking-algorithms-survey]] (system)
- **high-signal-filter** → [[../ideation/Company Fit Finder - Where to Work]] (system), [[../ideation/Dongne - Find Where to Live Around Your Routine]] (system), [[../ideation/Wine Value Advisor - Fair Price Check for Restaurant Wine Lists]] (system), [[Michelin Filter]] (system), [[Trip Guide - Shareable Restaurant Map]] (travel), [[prd/Constellate_prd]] (product), [[../research/cooking/selected-restaurants]] (cooking), [[../research/music/music-social-media]] (music)
<!-- AUTO-CONCEPTS:END -->
