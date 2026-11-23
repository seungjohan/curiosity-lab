# Personal AI OS

My personal AI operating system: one place where I and my AI agents brainstorm, research, manage ideas, design and build products, and review them, in a loop that keeps improving the system, the ideas and me.

It's built for one person, me. It is not a product or a template. Obsidian holds the knowledge, and AI agents (Claude Code, Gemini, Codex, with the GStack skills) do the system work.

## 🧭 The principle

As AI gets able to design systems on its own, the part that stays mine is deciding what matters. So the work is split:

- **I supply the meaning:** curiosity, taste, complaints, judgments, the final call to build, and why an idea dies.
- **The agents supply the system work:** structuring, linking, research, specs, code, logs and reviews.
- **My thinking flow and building flow are kept.** Agents may improve them, but never remove or reorder them without asking.

(Framing from a [BZCF post](raw/bzcf-meaning-over-systems.md), 2026-11.)

## 🗺 System map

Yellow is me (my input, my final confirmation, my review answers). Blue is the agents. There are three loops: **build ↔ product review** for each iteration, **review cycle → ideas, OS backlog and self** whenever I run it, and **Reflection → Memory** all the time.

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


    classDef you fill:#fde68a,stroke:#b45309,color:#1f2937
    classDef ai fill:#c7d2fe,stroke:#4338ca,color:#1f2937
    classDef dead fill:#e5e7eb,stroke:#6b7280,color:#374151
    class ME,SHIP you
    class AGENTS ai
    class GRAVE,WHY dead
    class CONFIRM,WEEKLY you
```

## 🔄 The loop

**Capture → Research → Synthesize → Ideate → Design → Build → Review → Reflect ↺**

1. **Capture** (`wiki/stream.md`, `wiki/ideation/sparks.md`, `raw/`): raw thoughts and one-liners with no structure required, plus immutable sources.
2. **Research** (`wiki/research/`): facts across every category (AI and career, cooking, music, language, planting, endurance sport, …).
3. **Synthesize** (`wiki/concepts/`): notes from different categories that share an underlying pattern meet here. This is where cross-domain ideas get made on purpose.
4. **Ideate** (`wiki/ideation/`): a spark becomes an idea on the board, with a lifecycle (`spark → researching → validated → building → shipped`, or `parked` / `killed` with a reason).
5. **Design** (`wiki/projects/`): the idea becomes concrete, detailed steps and a PRD, here in the vault. Nothing is built until I give the final confirmation past the "Stop and Think" gate.
6. **Build** (`~/Cursor/<name>`): each product gets its own folder and git repo, started with `/new-project`. The idea note records it in `repo:`.
7. **Review** (`wiki/reviews/products/`): `/review-product` checks the build against its **root stem** (problem, thesis, why I care) from a third-person, CEO-level view. It flags drift and proposes the next iteration, writing only into the vault.
8. **Reflect** (`wiki/reviews/cycles/`, `wiki/log.md`): outcomes and lessons flow back into research and ideation.

## 🔁 Review cycles

Reviews happen on demand, when I want one, not on a schedule. Each cycle covers everything since the previous review.

1. `/review-cycle` fills in the facts: what moved, new input, product verdicts (it only re-reviews products that changed) and stale ideas.
2. I fill in the ✍️ lines in Obsidian: push, park or kill each stale idea; steer each product; note friction with the system; note what I kept coming back to; set one focus.
3. `/review-cycle apply` carries out my answers:
   - updates lifecycles and the Graveyard
   - adds the product items I accepted to that repo's backlog (the only thing the OS writes into a repo)
   - adds system friction to the [OS Backlog](wiki/os-backlog.md)
   - saves my self signals to `wiki/reviews/self/signals.md`
   - sets the current focus

Every 4th review is also a **system turn** (build the top OS backlog items). Once enough signals exist, a **self turn** drafts a "Who I am now" page that I edit.

## 📁 Structure

| Path | Layer | What's there |
|---|---|---|
| `wiki/os.md` | Dashboard | Start here: current focus, reviews, and the live state of every layer |
| `wiki/stream.md`, `wiki/ideation/sparks.md`, `raw/` | Input | Raw thoughts, one-liners, sources |
| `wiki/research/`, `wiki/concepts/`, `wiki/index.md` | Memory | Structured knowledge and cross-domain concept atoms |
| `LINKING.md`, `scripts/build_connections.py` | Thinking | The linking standard and the concept-link generator |
| `wiki/ideation/ideation.md` | Decisions | Ideation Board and Graveyard |
| `wiki/projects/` | Design | Specs and PRDs (`template.md`) |
| `~/Cursor/<name>` | Build | One repo per product (outside this vault) |
| `wiki/reviews/` | Review | `products/`, `cycles/`, `self/`, and the page templates |
| `wiki/log.md`, `wiki/os-backlog.md` | Reflection | Change and prompt log; the OS's own improvement list |
| `~/.claude/skills/` | Agents & skills | `new-project`, `review-cycle`, `review-product` |

## 🛠 Operating manual

How agents work here (page schemas, lifecycle rules, the connect pass, review rules) is in **[AGENTS.md](AGENTS.md)**. The linking standard is in **[LINKING.md](LINKING.md)**. Agents read `AGENTS.md` before doing any vault work.

## 📚 Core References

- [Andrej Karpathy: LLM-Wiki Blueprint](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
- [Jay Choi: AI Clone Workflow (Claude Code × Obsidian × LLM Wiki)](https://www.youtube.com/@jayychoii)
- [How Claude Code organizes knowledge like a Wiki](https://www.youtube.com/watch?v=wXc7-vFSd5U)
