# Pattern language

A pattern language for interfaces that are zoomed rather than paged: one continuous space where every level shows only what answers its question or serves a decision made there. It follows the form of Alexander, Ishikawa and Silverstein's *A Pattern Language* (1977). Each pattern joins a problem, and the evidence behind it, to the core of its solution, so it can be used "a million times over, without ever doing it the same way twice."

## How it works

- **The pattern language** in [`language/`](language/index.md) is fixed per version. It changes only through a new release.
- **A project language** is derived from it for each project, and lives in that project at `project-language/index.md`. It names the patterns the project takes, which of them are mandatory there, the question each level of the interface answers with the decisions made there, and what is specific to the project. It links to each pattern at a pinned version and copies none of its text.
- **Two skills** operate it:
  - `/setup-pattern-language` is run by hand, once per project, and again to move to a newer version. It derives the project language and adds a pointer to the project's `CLAUDE.md` or `AGENTS.md`.
  - `pattern-language` runs on its own whenever an agent designs, builds, briefs or reviews an interface in that project.

## The patterns

| | Pattern | Group |
| --- | --- | --- |
| 1 | [Holotable](language/01-holotable.md) | interface |
| 2 | [Semantic zoom](language/02-semantic-zoom.md) | interface |
| 3 | [Overview first](language/03-overview-first.md) | interface |
| 4 | [One question per level](language/04-one-question-per-level.md) | interface |
| 5 | [Object constancy](language/05-object-constancy.md) | interface |
| 6 | [Spatial memory](language/06-spatial-memory.md) | interface |
| 7 | [Light as material](language/07-light-as-material.md) | interface |
| 8 | [What now](language/08-what-now.md) | planning |
| 9 | [Readiness by exception](language/09-readiness-by-exception.md) | planning |
| 10 | [Least slack first](language/10-least-slack-first.md) | planning |
| 11 | [Anchored words](language/11-anchored-words.md) | interface |

A project takes the patterns whose problems it has. A single-page interface might take patterns 2 to 5 and 11, with the page standing in for Holotable; a tool that plans work in time might take them all.

## Install

In Claude Code:

```
/plugin marketplace add ThyOneGuy/pattern-language
/plugin install pattern-language@pattern-language
```

Then, in a project, run `/setup-pattern-language`.

With other agents, the skills are plain `SKILL.md` files in [`skills/`](skills/), and every pattern is plain Markdown that can be read at any release tag.

## Licence

MIT. Parts of both skills are copied or adapted from [Matt Pocock's skills](https://github.com/mattpocock/skills), also under MIT; see [NOTICE](NOTICE).
