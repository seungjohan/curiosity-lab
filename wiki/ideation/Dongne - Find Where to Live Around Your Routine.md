---
stage: ideation
category: system
concepts: [multi-signal-fusion, high-signal-filter]
lifecycle: researching
last_touched: 2026-11-29
aliases: [Dongne, 동네, Walkshed, Criteria-pinned map]
---

> [!IMPORTANT] Key Takeaway
> **Why this matters:** Listing sites start from the *home* (price, size, room type) and leave you to check what is around it. The things that actually shape daily life — the river you run along, the gym, the market, the commute — are properties of the *surroundings*, and no filter lets you search by them.
> **How to use it:** State what you want near you (river, gym, market, bakery, office) and how often you use each. The tool scores *neighborhoods* by the time that routine would cost you there, and shows the few that fit — then hands you off to listings.
> **Informs:** Where the owner lives or stays in Seoul. Possible sibling engine to [[Company Fit Finder - Where to Work|Company Fit Finder]] (same person-profile × place-profile fit scoring, a place instead of a company).

# Dongne (동네)

*Named **Dongne** (동네, "neighborhood") by the owner on 2026-11-29: the neighborhood is the unit the tool scores. Earlier working name: Walkshed. Graduated from the **Criteria-pinned map** spark on 2026-11-29. The spec lives in the project page: [[../projects/Dongne|Project: Dongne]].*

## Overview
You pin the life you actually live, and the map narrows *where to live* for you. Every requirement is a **place type**, not a home feature: the Han River running path, a gym or pool, a traditional market, a good bakery, the office, Hongdae for indie concerts. The tool works out which neighborhoods satisfy those at once, ranks them by how much friction your routine would have there, and only then points you at listings.

This is about **choosing where to live or stay** (an apartment search, a longer stay in Seoul). It is *not* the travel-itinerary problem [[Sniff - Taste-Based Travel Picks, Alerted in Advance|Sniff]] solves.

## The Pain
- **Listing sites filter the wrong thing.** Price, size, rooms, subway line — then you open each listing and check the surroundings by hand.
- **The signals that matter to *you* aren't searchable.** "Ten minutes' walk to the river path *and* a pool *and* a market" has no filter.
- *(Unchecked: whether any existing product builds the overlap from your own list of requirements. Walk-score-style tools rate one address; I have not verified one that works the other way round. Do this before committing.)*

## Core Loop
1. **Requirements are places.** Pick place types (river path, gym, market, bakery, office…) and, for each, *how often you use it*.
2. **Hard constraints first.** Anything you would refuse to live without is a filter, not a weight (e.g. pool within 15 min walk, commute under 40 min, rent under a ceiling).
3. **Score the rest by weekly friction.** Uses per week × time to reach the nearest good option. Lowest total wins; the weights come from your routine, not from 1–10 sliders.
4. **Show trade-offs, not one winner.** Three or four neighborhoods, each labeled with what it gives up ("best commute, weak on river").
5. **Hand off to listings.** Neighborhood first, listing second — the tool stays useful even without a listings feed.

| Criterion | Uses / week | One-way time | Weekly cost |
| :--- | ---: | ---: | ---: |
| Commute | 10 | 35 min | 350 min |
| Gym | 5 | 10 min | 100 min |
| Traditional market | 1 | 25 min | 50 min |
| River run start | 3 | 8 min | 48 min |

→ commute and gym dominate and the market barely matters, as it should.

## Scoring Refinements
- **Delight term.** Minutes only measure cost; living *on* the river and living 15 min away cost the same for a weekly run but feel different. Optional distance-decay bonus (full credit within ~5 min, zero around ~20).
- **Network walking time, not straight-line distance.** 올림픽대로 and 강변북로 cut the Han River off; a flat 400 m from the river can be 1.2 km from the nearest underpass.
- **Reward choice.** Three gyms within reach beat one, with diminishing returns. Open data can't judge *quality* — a known blind spot.
- **Robustness check.** Shift weights ±20%; if the winner holds, say so; if it flips, that shows which preference is really deciding.

## Data Backbone (feasibility check, 2026-10-30)
Mostly from search snippets, not from reading the API docs — verify before building.

| Criterion | Source | Status |
| :--- | :--- | :--- |
| Traditional market | 소진공 전국전통시장표준데이터 (data.go.kr) | **Confirmed** — name, lat/long, store count, API exists. Check coordinate system. |
| Gym, pool, groceries, cafés | Kakao Local API | **Partly** — category codes FD6, CE7, HP8, PM9, AD5, PK6 confirmed; a gym isn't a category, so keyword search ("헬스장"). Quotas only in the console. |
| Same, shop-level | 소진공 상가(상권)정보 API | **Partly** — business-type codes + coordinates; gym sub-code unconfirmed. |
| Gym cross-check | 서울 열린데이터광장 licensed fitness facilities | **Exists** — includes closed businesses, filter on status. |
| Han River running / cycling | 행안부 전국 자전거길, or OpenStreetMap (Overpass) | **Unverified** — no running-course dataset found; Seoul OSM coverage unknown. |
| Commute time | TMAP, ODsay, Kakao transit | **Constrained** — free quotas reportedly tiny and unverified; filter by distance first, call transit only for the top 20–50 candidates. |
| Listings | 직방 / 다방 / 네이버부동산 | **No official API found.** 국토부 전월세 실거래가 is real but is *past* transactions — good for price per area, not for finding a place. |

**Design consequences:** score neighborhoods (a grid or 법정동), not listings; precompute proximity from open data; commute time is a late-stage filter; cache data yourself (Seoul datasets churn, calls capped at 1,000 rows). Read Kakao's terms on storing results before building a cached layer.

## Open Questions
1. **Current routine or aspirational routine?** "I'll swim every day" may be an intention. Planning for the real you may pick a place near a pool you use twice a month; planning for the aspirational you may not match reality. Possible answer: set both numbers ("2/week now, 5 wanted") and show how the ranking changes.
2. **A separate "vibe" criterion?** The weekly-minutes model fits commute and gym; it fits Hongdae-for-indie-concerts poorly, where the value is atmosphere.
3. **How does it learn the routine?** Ask 6–8 questions (start here), infer from Strava / Apple Health / Google timeline (privacy cost), or learn from pairwise choices.
4. **Long stay or short stay?** An apartment hunt and a few weeks in Seoul weight criteria very differently.
5. **Product, personal tool, or a lane of Sniff?** Not decided.

## First Things to Prove
- **Han River test:** one Overpass query for running and cycling routes — is OSM coverage in Seoul good enough? (The owner's examples lean on this most.)
- **Kakao terms + TMAP/ODsay quotas** — these decide whether commute time is feasible at all.
- **Prior-art check** — does anything already search by "intersection of place types"?

## 💭 Reflection: Your Home Should Be Chosen Around Your Routine

*Owner's own words, lightly cleaned (stream 2026-10-22, session 2026-10-30):*

Finding accommodation by the conditions I'm looking for. If I love swimming, cycling, music and others, then the location should be near a swimming pool, near the Han River, and near Hongdae where a lot of indie music concerts are held. If I love cycling or running, it has to be near the gym or near a public running course, like the Han River course, or my path along the river. If I like groceries, or digging into more interesting ingredients, it's better next to the traditional market. If I want to save time from house to work, the location has to be near my company. I got another idea on top of this, but before that I need to find out how much of this I can check with open data and open APIs of public information, so I can feed that outside data into the idea.

## 🔗 Connections

### ⬆ Pipeline
- Feeds → [[../projects/Dongne|Project: Dongne]] — the owner's worked example (moving to Seoul for a job, ₩1M/month budget) turns this idea into a spec
- Back ← [[sparks|Spark List]] — graduated from the **Criteria-pinned map** spark (2026-08-09, recurred in the stream 2026-10-22)
- Related → [[Company Fit Finder - Where to Work|Company Fit Finder]] — same engine shape: a person profile scored against an entity's profile with a visible breakdown; the entity is a neighborhood here, a company there
- Related → [[Taste Detector - Taste Profile from Digital Footprints|Taste Detector]] — could infer the routine (what you really do weekly) instead of asking, which is the "current vs aspirational routine" question
- Related → [[Sniff - Taste-Based Travel Picks, Alerted in Advance|Sniff]] — for a *short stay*, this engine could pick where to base yourself before Sniff plans what to do there; not the same product
- Related → [[../projects/Michelin Filter|Michelin Filter]] — the same "hard filters before scoring, show the breakdown" instinct, applied to places to eat
- Hub → [[ideation|Ideation Board]]
- Hub → [[../index|Master Index]]

<!-- AUTO-CONCEPTS:START -->
### 🔀 Concepts (auto-generated — do not edit)
- **multi-signal-fusion** → [[Atlas - One Map Over Every App]] (product), [[Been There - Peer Help from Someone Who Lived It]] (system), [[Careerbook - One Space per Application, One Thread per Outreach]] (career), [[Chronicle - Personal Topic Timeline]] (product), [[Company Fit Finder - Where to Work]] (system), [[Connecting the Dots - Non-Obvious Links Between Notes and People]] (system), [[Ensemble - A Composer's Memory for Mac]] (music), [[Ieum - One Line per Person, Before and After Every Meeting]] (product), [[Sniff - Taste-Based Travel Picks, Alerted in Advance]] (system), [[Taste Detector - Taste Profile from Digital Footprints]] (system), [[Triathlon Photo Finder - Find Race Photos by Bib, Face and Gear]] (system), [[Wine Value Advisor - Fair Price Check for Restaurant Wine Lists]] (system), [[../projects/Dongne]] (system), [[../projects/Ensemble]] (music), [[../projects/Michelin Filter]] (system), [[../projects/Trip Guide - Shareable Restaurant Map]] (travel), [[../projects/prd/Chronicle_prd]] (product), [[../research/cooking/selected-restaurants]] (cooking), [[../research/system/connecting_the_dot]] (system), [[../research/system/graph-theory-foundations]] (system), [[../research/system/graphrag-connection-engine]] (system), [[../research/system/linking-algorithms-survey]] (system)
- **high-signal-filter** → [[Company Fit Finder - Where to Work]] (system), [[Wine Value Advisor - Fair Price Check for Restaurant Wine Lists]] (system), [[../projects/Dongne]] (system), [[../projects/Michelin Filter]] (system), [[../projects/Trip Guide - Shareable Restaurant Map]] (travel), [[../projects/prd/Constellate_prd]] (product), [[../research/cooking/selected-restaurants]] (cooking), [[../research/music/music-social-media]] (music)
<!-- AUTO-CONCEPTS:END -->
