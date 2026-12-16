---
name: setup-pattern-language
description: "Configure this repo for the pattern language: derive its project language and point its agent instructions at it. Run once before first use of the pattern-language skill, and again to move to a newer version."
disable-model-invocation: true
license: "MIT. Portions Copyright (c) 2026 Matt Pocock; see NOTICE"
---

# Setup Pattern Language

Derive the per-repo project language that the `pattern-language` skill assumes:

- **Patterns**: which patterns of the pattern language this repo takes, and which of those are mandatory
- **Levels**: the levels of the repo's interface, each with the question it answers and the decisions the user makes there
- **This project**: what is specific to the repo, which no pattern states

This is a prompt-driven skill, not a deterministic script. Explore, present what you found, confirm with the user, then write.

**Where the pattern language is.** In Claude Code, `${CLAUDE_PLUGIN_ROOT}/language/`; otherwise `../../language/` from this skill's directory; otherwise the highest `v*` tag at https://github.com/ThyOneGuy/pattern-language/tags, read raw at `https://raw.githubusercontent.com/ThyOneGuy/pattern-language/v<version>/language/<file>`. Its version is the `version` field of `.claude-plugin/plugin.json` in the same root, or the tag without its `v`.

## Process

### 1. Explore

Read the pattern language: `index.md` and every pattern in it. Done when you can state each pattern's Problem in one line and name the version.

Look at the current repo to understand its starting state. Read whatever exists; don't assume:

- `CLAUDE.md` and `AGENTS.md` at the repo root: does either exist? Is there already an `## Agent skills` section in either?
- `project-language/index.md`: does this skill's prior output already exist? When it pins an older version than the installed one, this run is an upgrade: follow **Upgrade** below.
- The README, any design documents, and the interface itself: what it is, who uses it, and what levels it has or will have. Note its surfaces, where their data comes from, the constraints the repo already binds, and the documents that govern its design; these fill **This project**.

### 2. Present findings and ask

Summarise what's present and what's missing. Then take the sections in order. One section, one answer, then the next; Section C takes one answer for each level's question and one for its decisions.

Lead each section with the recommended answer so the user can accept it in a word. Give a one-line explainer only when the choice genuinely branches.

**Section A: Patterns.** Recommend taking each pattern whose Problem this repo has, and give a one-line reason for each pattern you would leave out. A taken pattern brings the patterns it **Sits in**, unless the user names what replaces them.

**Section B: Mandatory.** Explainer: a mandatory pattern defines the design. A design missing one is a different design, and a review checks every mandatory pattern first. Recommend which taken patterns are mandatory; the user decides.

**Section C: Levels.** Skip this section, and leave **Levels** out of the file, unless a taken pattern works in levels: Semantic zoom, Overview first, One question per level, Object constancy or What now. Name the levels you found, largest first, and confirm the list. Then take one level at a time, and for each ask two things in turn, each with your recommended answer: the question the level answers, then the decisions the user makes there. A decision is a choice the user makes at that level, written as the user would ask it, with what they need in view to make it. Recommend a short list drawn from what you found in step 1; the user corrects it. Taking What now sets the top level's question to what the user should do right now, and its first decision to whether to start that action. A question or a set of decisions the user cannot state yet goes under **Open**, and its cell reads `Open`. Done when every level has both, or has what is missing listed under **Open**.

### 3. Confirm and edit

Show the user a draft of:

- The `## Agent skills` block to add, at the end when the file has no such section, to whichever of `CLAUDE.md` / `AGENTS.md` is being edited (see step 4 for selection rules)
- The contents of `project-language/index.md`

Let them edit before writing.

### 4. Write

**Pick the file to edit:**

- If `CLAUDE.md` exists, edit it.
- Else if `AGENTS.md` exists, edit it.
- If neither exists, ask the user which one to create; don't pick for them.

Never create `AGENTS.md` when `CLAUDE.md` already exists (or vice versa); always edit the one that's already there. If `CLAUDE.md` only imports `AGENTS.md`, edit `AGENTS.md`.

If an `## Agent skills` block already exists in the chosen file, add the `### Pattern language` sub-block to it, or update that sub-block in-place, rather than appending a duplicate. Don't overwrite user edits to the surrounding sections.

The block:

```markdown
## Agent skills

### Pattern language

Interface work follows this repo's project language, derived from pattern-language v<version>. See `project-language/index.md`.
```

Then write `project-language/index.md`. When the file already exists, edit it in place: change the pin, the links and the rows the user changed, add any column or section this template holds that the file lacks, and keep everything else, unless the user asked to restart from scratch.

```markdown
# Project language

Derived from [pattern-language v<version>](https://github.com/ThyOneGuy/pattern-language/tree/v<version>/language) on <YYYY-MM-DD>. `/setup-pattern-language` derives it; the user and the `pattern-language` skill keep its **Levels** current.

## Patterns

| Pattern | Standing |
| --- | --- |
| [<name>](https://github.com/ThyOneGuy/pattern-language/blob/v<version>/language/<file>) | mandatory |
| [<name>](https://github.com/ThyOneGuy/pattern-language/blob/v<version>/language/<file>) | taken |

## Levels

| Level | Question | Decisions |
| --- | --- | --- |
| <largest level> | <the question it answers> | <one decision per line, joined by `<br>`: the choice as the user would ask it, then `Needs` and what they need in view> |

## This project

<What no pattern states: the surfaces, where their data comes from, constraints the repo already binds, and the documents this file defers to.>

## Open

<Questions and decisions the user has not answered yet, or `None.`>
```

Link every pattern at the pinned version, and copy no pattern text into the project language: a copy goes stale the moment the pattern language moves, and the link already carries the text.

### 5. Done

Tell the user the setup is complete and that the `pattern-language` skill will now read from `project-language/index.md`. Mention they can edit it directly later; re-running this skill is only necessary if they want to move to a newer version of the pattern language or restart from scratch.

## Upgrade

Read what changed between the pinned and the installed version: `https://github.com/ThyOneGuy/pattern-language/compare/v<pinned>...v<installed>`. Present the changes to the taken patterns, and any new pattern whose Problem this repo has, as Section A of step 2, then run Sections B and C for each newly taken pattern. Where the installed version's template holds something the file lacks, such as a column, add it and ask only for what fills it. On the user's yes, move the pin and every link to the installed version, then run steps 3 to 5. Done when the pin has moved or the user has declined.
