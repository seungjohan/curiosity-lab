---
stage: projects
category: music
tag: projects
created: 2026-11-30
industry: Music / Creative Tools
status: active
type: spec
lifecycle: building
last_touched: 2026-11-30
repo: ~/Cursor/ensemble
concepts: [interpretation-over-artifact, multi-signal-fusion]
aliases: [Motif, Composer's Memory]
---

> [!IMPORTANT] Key Takeaway
> **Why this matters:** The owner wants to compose, but references and sketches live in a dozen places and none of them hold *why* something works. A native Mac app that keeps references, teardowns, instrument notes and sketches linked turns listening into making.
> **How to use it:** Build v0 in one weekend (references + teardowns + sketch board), then use it for one 8-bar sketch a week. The owner's friction while using it is the next spec.
> **Informs:** The idea note [[../ideation/Ensemble - A Composer's Memory for Mac|Ensemble]], the weekly composing habit, Swift learning.

# Project: Ensemble

**Save what moves you, take it apart, and write from it.**

## 💡 Core Validation (Forcing Questions)
1. **Target Human:** the owner — an amateur composer learning orchestration and songwriting in Logic, with Spitfire libraries and many saved references.
2. **Status Quo:** ✍️ *Owner: where do references and sketches live today, and what got lost last time?*
3. **1-Day Wedge:** paste a YouTube/Spotify link → add timestamped notes ("0:42 — horns double the melody an octave down") → link it to a Logic project or audio bounce. If you'd use that for your next sketch, the app has a reason to exist.

## 🧱 Data Model (v0)
| Object | Fields |
| :--- | :--- |
| **Reference** | URL or local file, title, artist, tags (genre, mood, technique), timestamped notes |
| **Teardown** | sections, who plays what, chord progression, "why it works" (one line) |
| **Instrument card** | library, patch, range, how it sounds to me, best use, audio snippet |
| **Sketch** | audio bounce / MIDI / Logic project path, text, image, "what it's for", status (idea → draft → done) |
| **Link** | sketch ↔ reference (inspired by) · sketch ↔ instrument (used) |

## 🛠 Features & Scope
**v0 — weekend build**
- [ ] Add reference from URL (YouTube/Spotify metadata) or drag-drop audio file
- [ ] Timestamped notes with click-to-play (local audio via AVFoundation; YouTube via embedded WKWebView)
- [ ] Sketch board: drop audio/MIDI/.logicx/images; one-line purpose
- [ ] Link sketch ↔ reference; tag filter + search
- [ ] Storage: local folder of Markdown + JSON (Obsidian-readable, exportable to Constellate)

**v1**
- [ ] Instrument/library cards with recorded snippets
- [ ] Teardown template (sections, orchestration, progression)
- [ ] Global quick-capture hotkey (menu bar): "save what's playing + a note"
- [ ] Weekly view: sketches made this week vs. references saved (make-don't-watch counter)

**Later / maybe**
- [ ] Chord/key detection on audio, waveform with loop regions
- [ ] MIDI preview, open-in-Logic
- [ ] Constellate sync; iOS capture companion

**Out of scope:** sample/plugin folder scanning, DAW plugin, notation editor.

## ⚙️ Tech (proposal)
- **SwiftUI + SwiftData** (macOS 15+), AVFoundation for playback, WKWebView for YouTube embeds.
- Files stay where they are; app stores bookmarks (security-scoped) + Markdown/JSON sidecars in `~/Music/Ensemble/`.
- Repo: `~/Cursor/ensemble` via `/new-project`, then fill `repo:` above.

## ✅ Success Metric
One sketch per week made *with* the app for 4 weeks. Features don't count; finished 8-bar sketches do.

## 🏷 Naming candidates
**Ensemble (chosen 2026-11-30)** · Motif · Leitmotif · Ostinato · Coda · Sketchbook · Score Room · Overtone · Etude · Timbre · Cue Sheet · Muse Box · Liner Notes

## 🔗 Connections

### ⬆ Pipeline
- **Source ←** [[../ideation/Ensemble - A Composer's Memory for Mac|Ensemble (idea note)]] — problem, landscape and thesis.
- **Source ←** [[../research/music/composing/references|Composing References]] — first content to load into v0.

<!-- AUTO-CONCEPTS:START -->
### 🔀 Concepts (auto-generated — do not edit)
- **interpretation-over-artifact** → [[../ideation/Brouillon - From Scattered Ideas to Published Posts]] (system), [[../ideation/Careerbook - One Space per Application, One Thread per Outreach]] (career), [[../ideation/Chronicle - Personal Topic Timeline]] (product), [[../ideation/Company Fit Finder - Where to Work]] (system), [[../ideation/Connecting the Dots - Non-Obvious Links Between Notes and People]] (system), [[../ideation/Ensemble - A Composer's Memory for Mac]] (music), [[../ideation/Finding What You Like - Rekindling Passion & Curiosity]] (system), [[../ideation/Ieum - One Line per Person, Before and After Every Meeting]] (product), [[../ideation/Insight Capture - Your Interpretation Over the Source File]] (product), [[../ideation/Keep in Touch - Relationship Chronicle]] (system), [[../ideation/Private Space - The Bedroom Moved Online]] (music), [[../ideation/Show Your Way - Instagram for Personal Methods]] (consumer), [[Brouillon]] (system), [[prd/Chronicle_prd]] (product), [[prd/Constellate_prd]] (product), [[../research/career/Creative-Tech-Trends]] (career), [[../research/vibecoding/karpathy-llm-wiki]] (vibecoding)
- **multi-signal-fusion** → [[../ideation/Atlas - One Map Over Every App]] (product), [[../ideation/Been There - Peer Help from Someone Who Lived It]] (system), [[../ideation/Careerbook - One Space per Application, One Thread per Outreach]] (career), [[../ideation/Chronicle - Personal Topic Timeline]] (product), [[../ideation/Company Fit Finder - Where to Work]] (system), [[../ideation/Connecting the Dots - Non-Obvious Links Between Notes and People]] (system), [[../ideation/Dongne - Find Where to Live Around Your Routine]] (system), [[../ideation/Ensemble - A Composer's Memory for Mac]] (music), [[../ideation/Ieum - One Line per Person, Before and After Every Meeting]] (product), [[../ideation/Sniff - Taste-Based Travel Picks, Alerted in Advance]] (system), [[../ideation/Taste Detector - Taste Profile from Digital Footprints]] (system), [[../ideation/Triathlon Photo Finder - Find Race Photos by Bib, Face and Gear]] (system), [[../ideation/Wine Value Advisor - Fair Price Check for Restaurant Wine Lists]] (system), [[Dongne]] (system), [[Michelin Filter]] (system), [[Trip Guide - Shareable Restaurant Map]] (travel), [[prd/Chronicle_prd]] (product), [[../research/cooking/selected-restaurants]] (cooking), [[../research/system/connecting_the_dot]] (system), [[../research/system/graph-theory-foundations]] (system), [[../research/system/graphrag-connection-engine]] (system), [[../research/system/linking-algorithms-survey]] (system)
<!-- AUTO-CONCEPTS:END -->
