---
stage: general
category: system
tag: system
---

> [!IMPORTANT] Key Takeaway
> **Why this matters:** One page that shows the state of every layer of the Personal AI OS (see `AGENTS.md` → "What this is"), so you can see what is waiting on you at a glance.
> **How to use it:** Open it at the start of a session. Anything listed under "Waiting on you" is the next move. It updates itself through Dataview, so don't edit the tables by hand.
> **Informs:** Which layer to work in today.

# 🖥 OS Dashboard

> [!tip] Current focus
> _Set by `/review-cycle apply` from your latest review._

## 🔁 Reviews
Review whenever you want: run `/review-cycle`, fill in the ✍️ lines, then run `/review-cycle apply`. It covers everything since the last review, and only re-reviews products that changed. System friction goes to the [[os-backlog|OS Backlog]].

```dataview
TABLE WITHOUT ID file.link AS "Review", status AS "Status"
FROM "wiki/reviews/cycles"
SORT file.name DESC
LIMIT 4
```

```dataviewjs
const pages = dv.pages('"wiki/reviews/products"').where(p => p.type === "product-review");
const latest = {};
for (const p of pages) { const k = p.project; if (!latest[k] || String(p.date) > String(latest[k].date)) latest[k] = p; }
const rows = Object.values(latest).sort((a, b) => String(a.date).localeCompare(String(b.date)));
if (!rows.length) dv.paragraph("No product reviews yet. Run `/review-product <name>`.");
else dv.table(["Product", "Verdict", "Version", "Latest review"], rows.map(p => [p.project, p.verdict, p.version, p.file.link]));
```

## 🗺 System map
You supply the meaning (yellow: you, your confirmation, your review answers). The agents do the system work (blue). There are three loops: **build ↔ product review** (each sprint), **review cycle → ideas, OS backlog and self** (whenever you run it), and **Reflection → Memory** (always). Click a node to open its page.

```mermaid
flowchart LR
    ME(["🧑 You<br/>curiosity · taste · judgment"])

    subgraph INPUT["📥 Input"]
        STREAM["stream.md<br/>raw thoughts"]
        SPARKS["sparks.md<br/>one-liners"]
        RAW["/raw/<br/>sources"]
    end

    subgraph MEMORY["🧠 Memory"]
        RESEARCH["research/<br/>facts by category"]
        CONCEPTS["concepts/<br/>cross-domain atoms"]
    end

    subgraph THINK["🔀 Thinking"]
        CONNECT["Connect pass<br/>+ LINKING.md"]
        BUILDC["build_connections.py"]
    end

    subgraph DECIDE["💡 Decisions"]
        BOARD["Ideation Board<br/>spark → researching → validated"]
        GATE{"Stop and Think<br/>gate"}
        GRAVE["Graveyard<br/>parked · killed + reason"]
    end

    subgraph EXEC["🔨 Design → Build"]
        SPEC["projects/<br/>concrete steps · PRD"]
        CONFIRM{"✅ your final<br/>confirmation"}
        CODE["~/Cursor/&lt;name&gt;<br/>own git repo · /new-project"]
        SHIP(["🚀 shipped"])
    end

    subgraph REVIEW["🔁 Review"]
        PRODREV["/review-product<br/>root check · CEO lens"]
        WEEKLY["/review-cycle<br/>on demand · you fill ✍️"]
        OSB["os-backlog.md<br/>system friction"]
        SELF["self/signals.md<br/>what you keep returning to"]
    end

    subgraph REFLECT["🪞 Reflection"]
        LOG["log.md<br/>changes + prompts"]
        WHY["kill reasons ·<br/>💭 Reflection sections"]
    end

    AGENTS[["🤖 Agents & skills<br/>Claude · Gemini · Codex · GStack"]]

    ME --> STREAM & SPARKS & RAW
    STREAM --> CONNECT
    RAW --> RESEARCH
    RESEARCH --> CONCEPTS
    CONCEPTS --> BUILDC --> CONNECT
    CONNECT --> SPARKS
    SPARKS -->|promote| BOARD
    BOARD --> GATE
    GATE -->|pass| SPEC
    GATE -->|no| GRAVE
    SPEC --> CONFIRM -->|build| CODE --> SHIP
    CODE & SHIP --> PRODREV
    PRODREV -->|next iteration| CODE
    PRODREV --> WEEKLY
    WEEKLY -->|push · park · kill| BOARD
    WEEKLY --> OSB -->|improve the OS| AGENTS
    WEEKLY --> SELF -->|every few reviews| ME
    SHIP --> LOG
    GRAVE --> WHY
    LOG & WHY -.->|feed back| RESEARCH
    WHY -.->|learning| ME
    AGENTS -.-> THINK & EXEC & REVIEW

    click STREAM "obsidian://open?vault=curiosity-lab&file=wiki%2Fstream"
    click SPARKS "obsidian://open?vault=curiosity-lab&file=wiki%2Fideation%2Fsparks"
    click BOARD "obsidian://open?vault=curiosity-lab&file=wiki%2Fideation%2Fideation"
    click LOG "obsidian://open?vault=curiosity-lab&file=wiki%2Flog"

    classDef you fill:#fde68a,stroke:#b45309,color:#1f2937
    classDef ai fill:#c7d2fe,stroke:#4338ca,color:#1f2937
    classDef dead fill:#e5e7eb,stroke:#6b7280,color:#374151
    class ME,SHIP you
    class AGENTS ai
    class GRAVE,WHY dead
    class CONFIRM,WEEKLY you
```

The live state of each layer is in the sections below.

## 📥 Input: waiting to be connected
Raw stream entries (`🌱 raw`) are waiting for a connect pass. Spark one-liners live in [[ideation/sparks|Sparks]].

```dataviewjs
const f = app.vault.getAbstractFileByPath("wiki/stream.md");
const txt = f ? await app.vault.read(f) : "";
const raw = txt.split("\n## ").slice(1).filter(e => e.includes("🌱 raw")).map(e => e.split("\n")[0]);
dv.paragraph(`**${raw.length}** raw stream entries`);
if (raw.length) dv.list(raw);
```

## 💡 Decisions: ideas by lifecycle

```dataview
TABLE WITHOUT ID file.link AS "Idea", lifecycle AS "Lifecycle", last_touched AS "Last touched"
FROM "wiki/ideation" OR "wiki/projects"
WHERE lifecycle AND file.name != "template" AND lifecycle != "killed" AND lifecycle != "parked"
SORT choice(lifecycle = "building", 1, choice(lifecycle = "validated", 2, choice(lifecycle = "researching", 3, 4))) ASC, last_touched DESC
```

## 🔨 Execution: building now

```dataview
LIST
FROM "wiki/ideation" OR "wiki/projects"
WHERE lifecycle = "building"
SORT file.mtime DESC
```

## 🪦 Reflection: recent kills and parks
The reason is the learning.

```dataview
TABLE WITHOUT ID file.link AS "Idea", lifecycle AS "State", lifecycle_reason AS "Why"
FROM "wiki/ideation" OR "wiki/projects"
WHERE lifecycle = "killed" OR lifecycle = "parked"
SORT file.mtime DESC
LIMIT 10
```

## ⏳ Going stale
Ideas still in progress whose `last_touched` is 30+ days old. Decide whether to push, park or kill each one.

```dataview
TABLE WITHOUT ID file.link AS "Idea", lifecycle AS "Lifecycle", last_touched AS "Last touched"
FROM "wiki/ideation" OR "wiki/projects"
WHERE file.name != "template" AND (lifecycle = "researching" OR lifecycle = "spark" OR lifecycle = "validated") AND (!last_touched OR date(last_touched) < date(today) - dur(30 days))
SORT last_touched ASC
```

## 🧠 Memory: recently changed knowledge

```dataview
LIST
FROM "wiki/research" OR "wiki/concepts"
SORT file.mtime DESC
LIMIT 8
```

## 📜 Recent activity
Latest rows in [[log|the change log]].
