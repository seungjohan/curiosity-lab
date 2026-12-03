---
stage: projects
category: system
tag: projects
created: 2026-12-03
industry: Productivity / Writing
status: active
type: spec
lifecycle: researching
last_touched: 2026-12-03
repo: ~/Cursor/Brouillon
concepts: [interpretation-over-artifact]
aliases: [Brouillon, Writing Desk]
---

> [!IMPORTANT] Key Takeaway
> **Why this matters:** The owner writes for several outlets and has far more ideas than finished posts. Ideas vanish because nothing shows where each one stands or walks it to publication.
> **How to use it:** A board of every post by stage and project, a guided step-by-step flow per post, and every word saved straight into the Obsidian file, which stays the original.
> **Informs:** The owner's publishing across konnellkelly, seungjohan.com and Brunch. Idea note: [[../ideation/Brouillon - From Scattered Ideas to Published Posts|Brouillon (idea)]].

# Project: Brouillon

**Every idea on one board, walked step by step into a published post, with the text always living in Obsidian.**

## 🧭 The Need
*Organized from the owner's description (2026-12-03).*

- **Too many outlets:** short tweets and columns (konnellkelly), career posts (seungjohan.com), Korean posts (Brunch), and several barely-used blogs.
- **Ideas die at the idea stage.** "The experience often loses its connection to writing and just vanishes as an idea." The goal is to *finish* ideas into published writing.
- **Clean records:** every post carries metadata (when the idea came, subject, category, project, topic, series, URL, related posts).

## 🧱 The Three Parts

### 1. Board (Kanban)
- Columns by stage: **Blueprint → Design → In progress → Published**, plus **Abandoned** (and others as needed).
- **Color = project** (konnellkelly tweet, konnellkelly column, seungjohan.com, Brunch, …). Filter to one project or see all.
- A card shows title, project color, how long it has sat in its column, and the next empty step.

### 2. Guided flow (one step per page)
Opening a post walks through it like a survey, one question per screen:

| # | Step | Question it asks |
| :--- | :--- | :--- |
| 1 | **Topic** | What is this about, in one line? |
| 2 | **Takeaway** | What should the reader leave with? |
| 3 | **Sparks** | Throw out every related thought, one card each. |
| 4 | **Catalyst** | What made you want to write this now? |
| 5 | **Design** | Arrange the sparks into an order / outline. |
| 6 | **Raw dump** | Write everything, unedited. |
| 7 | **Body** | The real draft. |
| 8 | **Post** | Final version, platform, URL, date. |

Steps can be skipped and revisited. A short tweet might only need Topic → Body → Post.

### 3. Obsidian is the original
- Each post is **one Markdown file** in the vault. Each step is **one section** (`## Topic`, `## Takeaway`, …) in that file.
- Typing in the app writes **directly into that file on disk**. Editing in Obsidian shows up in the app. There is no copy and no second database, so nothing can drift.
- The board is built from the files' frontmatter. Moving a card writes the new `stage:` back to the file.

## 🗂 Metadata (frontmatter per post)
```yaml
stage: blueprint            # blueprint · design · in-progress · published · abandoned
project: seungjohan.com     # drives the color
platform: brunch
language: ko
topic:
category:
series:
idea_date: 2026-12-03       # when the idea came
published_date:
url:
related: [[...]]            # earlier posts this builds on
abandon_reason:             # same rule as the idea lifecycle: no reason, no abandon
```
"Tracking back past posts" = the `related:` links plus a view of every post sharing a topic or series, in date order.

## ⚙️ Feasibility (agent notes)
- **Sync is the easy part**, because there is nothing to sync: the app reads and writes the same `.md` files Obsidian does. A file watcher refreshes the app when Obsidian saves.
- **Two ways to build it:**
  - **A. Local web/desktop app** pointed at a folder in the vault (e.g. `writing/`). Freedom over the UI; runs beside Obsidian.
  - **B. Obsidian plugin.** Lives inside Obsidian, no second window; limited to Obsidian's UI patterns.
- **Cheapest test first:** Obsidian Bases or the Kanban plugin, plus a post template with the 8 sections, can fake ~60% of this in an hour. Writing a few real posts that way shows which parts truly need custom code (likely: the one-question-per-screen flow and the project colors).
- **Later, not now:** auto-posting to the platforms, importing past posts from Brunch / seungjohan.com with their URLs.

## ❓ Open Questions for the Owner
- ✍️ App beside Obsidian (A) or inside Obsidian (B)?
- ✍️ Which folder do posts live in now? One folder per project, or one for all?
- ✍️ Are the 8 steps right? Anything to add, merge or rename?
- ✍️ Should old published posts be imported onto the board, or start fresh?
- ✍️ Final name?

## 🔗 Connections
### ⬆ Pipeline
- Source ← [[../ideation/Brouillon - From Scattered Ideas to Published Posts|Brouillon (idea)]]
- Related → [[../ideation/Atlas - One Map Over Every App|Atlas]] — Atlas maps files across apps; Brouillon is the same "view, not a silo" rule for writing.

<!-- AUTO-CONCEPTS:START -->
### 🔀 Concepts (auto-generated — do not edit)
- **interpretation-over-artifact** → [[../ideation/Brouillon - From Scattered Ideas to Published Posts]] (system), [[../ideation/Careerbook - One Space per Application, One Thread per Outreach]] (career), [[../ideation/Chronicle - Personal Topic Timeline]] (product), [[../ideation/Company Fit Finder - Where to Work]] (system), [[../ideation/Connecting the Dots - Non-Obvious Links Between Notes and People]] (system), [[../ideation/Ensemble - A Composer's Memory for Mac]] (music), [[../ideation/Finding What You Like - Rekindling Passion & Curiosity]] (system), [[../ideation/Ieum - One Line per Person, Before and After Every Meeting]] (product), [[../ideation/Insight Capture - Your Interpretation Over the Source File]] (product), [[../ideation/Keep in Touch - Relationship Chronicle]] (system), [[../ideation/Private Space - The Bedroom Moved Online]] (music), [[../ideation/Show Your Way - Instagram for Personal Methods]] (consumer), [[Ensemble]] (music), [[prd/Chronicle_prd]] (product), [[prd/Constellate_prd]] (product), [[../research/career/Creative-Tech-Trends]] (career), [[../research/vibecoding/karpathy-llm-wiki]] (vibecoding)
<!-- AUTO-CONCEPTS:END -->
