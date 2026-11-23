---
stage: general
category: review
type: cycle-review
date: YYYY-MM-DD
since: YYYY-MM-DD   # date of the previous review
status: prefilled   # prefilled → answered → applied
---

> [!IMPORTANT] Key Takeaway
> **Why this matters:** One turn of the OS loop, run whenever you want. The agent writes the facts; you write the judgments.
> **How to use it:** Fill in every `✍️` line, then run `/review-cycle apply`. Short answers are fine. Skip a question by writing `skip`.
> **Informs:** Idea lifecycles, the [[../os-backlog|OS Backlog]], and the [[self/signals|Self signals]].

# Review YYYY-MM-DD (since YYYY-MM-DD)

## 🤖 Facts (agent-filled, don't edit)

### What moved since the last review
<!-- ideas whose last_touched falls in this week, with what changed -->

### New input
<!-- new stream entries, new sparks, new raw sources -->

### Products
<!-- per building project: verdict + open drift flags, or "no change since <date>" -->

### Going stale
<!-- ideas with last_touched 30+ days old -->

---

## ✍️ Your review

### 1. Ideas: push, park or kill?
One line each for the stale ideas above. Format: `Idea: push | park | kill, why`.
- ✍️

### 2. Products: does each build still serve its root?
Read the product verdicts above. Anything to steer for the next iteration?
- ✍️

### 3. System: what got in my way?
Friction with the OS itself since the last review: a step that felt slow, a rule that didn't fit, something done by hand twice.
- ✍️

### 4. Self: what did I keep coming back to?
A topic, a feeling, a complaint, a question. No need to explain it.
- ✍️

### 5. One focus until the next review
- ✍️

---

## 🔁 Applied (agent-filled after `/review-cycle apply`)
<!-- what the agent changed because of your answers -->
