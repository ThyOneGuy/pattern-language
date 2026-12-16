---
name: pattern-language
description: "Design, build or review an interface against this repo's project language, in a repo that has project-language/index.md. Use when designing, building or changing a screen, page or view there, when briefing a designer or subagent on one, or when reviewing a design, prototype or built page."
license: "MIT. Portions Copyright (c) 2026 Matt Pocock; see NOTICE"
---

# Pattern Language

The project language should have been provided to you at `project-language/index.md`. If not, tell the user to run `/setup-pattern-language`.

## Read first

Read `project-language/index.md`, then every pattern it lists, at its pinned version. Use the installed copy (`${CLAUDE_PLUGIN_ROOT}/language/` in Claude Code, otherwise `../../language/` from this skill's directory) when the `.claude-plugin/plugin.json` in the same root carries the pinned version; otherwise read `https://raw.githubusercontent.com/ThyOneGuy/pattern-language/v<version>/language/<file>`. Done when each listed pattern's Problem, Therefore and Check are in context.

A **mandatory** pattern defines the design: a design missing one is a different design. A **taken** pattern applies wherever its Problem arises. Everything outside the patterns is taste and function, decided by craft.

## Design or build

1. When the work is on a level, start from that level's question and decisions in the project language's **Levels** table. A level designed from its question alone is designed on a guess. Where the table has no Decisions column, tell the user to run `/setup-pattern-language` to move to a version that has one. Where a level's decisions read `Open`, ask the user for them once and write the answer into the table; with no user to ask, name the decisions you assumed in what you return.
2. Meet every mandatory pattern, and each taken pattern wherever its Problem arises.
3. Run each mandatory pattern's Check against what you built. Done when every mandatory Check passes, or is not applicable or not observable here with the reason named, and you can name the observation behind each pass.

## Brief

Hand the builder `project-language/index.md` and the task. Done when the brief points at the project language and restates none of it.

## Review

Run each mandatory pattern's Check first, then each taken pattern's. A level whose decisions are missing leaves One question per level not met. Give each pattern one verdict, with what supports it:

- **met**, with the observation that shows it;
- **not met**, with the observation that shows it;
- **not applicable**, with why its Problem does not arise here;
- **not observable in this medium**, with what would show it.

A mandatory pattern not met leads the report. Taste comes last, labelled taste. Done when every listed pattern has a verdict.

## Change

When the repo gains a level, or a level's question or decisions change, update the **Levels** table. The patterns taken, the mandatory set and each level's question and decisions are the user's call. The pattern language itself changes only in its own repository, by a new release.
