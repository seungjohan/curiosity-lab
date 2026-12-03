---
stage: ideation
category: music
concepts: [interpretation-over-artifact, multi-signal-fusion]
lifecycle: building
last_touched: 2026-11-30
repo: ~/Cursor/ensemble
aliases: [Ensemble, Motif, Composer's Memory, Music composing and reference archive]
---

> [!IMPORTANT] Key Takeaway
> **Why this matters:** File tools (sample managers, plugin managers, Ableton Note, Voice Memos) already store *files*. What none of them keep is the composer's *knowledge*: how an instrument sounds to you, why a reference track works, which sketch came from which inspiration. Encrypted orchestral libraries (Spitfire BBC SO, LABS) can't even be indexed by scanners.
> **How to use it:** A native macOS app with four things: library/instrument cards, reference teardowns, a sketch board (audio, MIDI, text, image side by side), and links between them. Build the smallest version, and compose with it every week.
> **Informs:** The owner's composing habit (weekly 8-bar sketch, ear training), Swift/native-app learning, and possibly a music vertical of Constellate.

# Ensemble — A Composer's Memory for Mac

*Named **Ensemble** by the owner on 2026-11-30 (a group of musicians playing together, as the app brings references, sketches and instruments together). Earlier working name: Motif. Spec: [[../projects/Ensemble|Project: Ensemble]]. Build lives in `~/Cursor/ensemble`.*

## Overview
A Mac app for composing and archiving music references. You save what inspires you (a track, a passage, a voicing, a YouTube breakdown), take it apart in your own words, and connect it to the sketches you write and the instruments you used. Over time it becomes your personal orchestration and songwriting memory.

## The Pain
- **References scatter.** YouTube, Spotify, Constellate saves, screenshots, Logic projects. On 2026-11-06 the owner saved 22 items, mostly orchestration and cinematic music, and nothing connects them to what gets written.
- **Watching ≠ making.** The music log is three entries, all videos. Input piles up; sketches don't.
- **Libraries are opaque.** You forget which patch sounded good for what, and scanners can't read encrypted orchestral libraries.

## Landscape (checked 2026-11-30, from an earlier session)
| Tool | Covers | Gap |
| :--- | :--- | :--- |
| ADSR Sample Manager, LANDR Sampler | tag/search samples | files only; no encrypted libraries |
| PlugPane, Pluginize! | plugin organizing | no personal notes on sound or use |
| Ableton Note, Voice Memos (Music Memos retired) | idea capture | no references, no links |
| Obsidian / Notion | notes | no audio/MIDI playback, no timestamps |

A Wooster thesis on composer idea management found composers want **all ideas visible at once** and **switching between formats** (notation, audio, drawings, text). → The gap is knowledge, not files.

## Thesis
Build a **composer's memory, not a file browser.** Skip folder scanning and plugin management.

## Risks (owner chose to build now, 2026-11-30)
1. **Building systems faster than filling them.** Mitigation: the app's v0 must be used for a real 8-bar sketch in week 1; usage is the metric, not features.
2. **Overlap with Constellate.** Keep the data model exportable (Markdown/JSON) so it can become a Constellate vertical later.

## 💭 Reflection: Making, Not Just Collecting

*Owner, 2026-11-30:* "I'm thinking of building a macbook app for music composing and archiving music references... I am going to build it now."

✍️ *Owner: why this, why now? What would the first sketch you make with it be?*

## 🔗 Connections

### ⬆ Pipeline
- **Feeds →** [[../projects/Ensemble|Project: Ensemble]] — the spec and build plan.
- **Source ←** [[../research/music/references|Music References]] — Song Exploder / Genius Deconstructed are the teardown format the app formalizes.
- **Source ←** [[../research/music/composing/references|Composing References]] — the orchestration resources it should hold first.
- **Back ←** [[Chronicle - Personal Topic Timeline|Chronicle]] — same "archive through your own frame" mechanism, applied to music.

<!-- AUTO-CONCEPTS:START -->
### 🔀 Concepts (auto-generated — do not edit)
- **interpretation-over-artifact** → [[Brouillon - From Scattered Ideas to Published Posts]] (system), [[Careerbook - One Space per Application, One Thread per Outreach]] (career), [[Chronicle - Personal Topic Timeline]] (product), [[Company Fit Finder - Where to Work]] (system), [[Connecting the Dots - Non-Obvious Links Between Notes and People]] (system), [[Finding What You Like - Rekindling Passion & Curiosity]] (system), [[Ieum - One Line per Person, Before and After Every Meeting]] (product), [[Insight Capture - Your Interpretation Over the Source File]] (product), [[Keep in Touch - Relationship Chronicle]] (system), [[Private Space - The Bedroom Moved Online]] (music), [[Show Your Way - Instagram for Personal Methods]] (consumer), [[../projects/Brouillon]] (system), [[../projects/Ensemble]] (music), [[../projects/prd/Chronicle_prd]] (product), [[../projects/prd/Constellate_prd]] (product), [[../research/career/Creative-Tech-Trends]] (career), [[../research/vibecoding/karpathy-llm-wiki]] (vibecoding)
- **multi-signal-fusion** → [[Atlas - One Map Over Every App]] (product), [[Been There - Peer Help from Someone Who Lived It]] (system), [[Careerbook - One Space per Application, One Thread per Outreach]] (career), [[Chronicle - Personal Topic Timeline]] (product), [[Company Fit Finder - Where to Work]] (system), [[Connecting the Dots - Non-Obvious Links Between Notes and People]] (system), [[Dongne - Find Where to Live Around Your Routine]] (system), [[Ieum - One Line per Person, Before and After Every Meeting]] (product), [[Sniff - Taste-Based Travel Picks, Alerted in Advance]] (system), [[Taste Detector - Taste Profile from Digital Footprints]] (system), [[Triathlon Photo Finder - Find Race Photos by Bib, Face and Gear]] (system), [[Wine Value Advisor - Fair Price Check for Restaurant Wine Lists]] (system), [[../projects/Dongne]] (system), [[../projects/Ensemble]] (music), [[../projects/Michelin Filter]] (system), [[../projects/Trip Guide - Shareable Restaurant Map]] (travel), [[../projects/prd/Chronicle_prd]] (product), [[../research/cooking/selected-restaurants]] (cooking), [[../research/system/connecting_the_dot]] (system), [[../research/system/graph-theory-foundations]] (system), [[../research/system/graphrag-connection-engine]] (system), [[../research/system/linking-algorithms-survey]] (system)
<!-- AUTO-CONCEPTS:END -->
