# Pattern language

This repository is a pattern language, in the form of Alexander, Ishikawa and Silverstein's *A Pattern Language* (1977): a fixed, versioned set of patterns describing how an interface works. Each project derives its own project language from it with the `setup-pattern-language` skill, and the `pattern-language` skill applies that project language to design work.

## Writing a pattern

- One file per pattern in `language/`, listed in `language/index.md` by scale with the largest first. A new pattern takes the next free number and keeps it, so a released number always names the same pattern.
- Sections, in order:
  - the **Group**, **Sits in** and **Completed by** line, linking the patterns above and below (**Completed by** is omitted where nothing completes the pattern);
  - **Problem.** the need the pattern meets, stated as the user's need;
  - **Evidence.** published research and established practice, cited by author and year where one exists; precedent that is not research is labelled precedent;
  - **Therefore:** the core of the solution, which stays fixed while its rendering stays free;
  - **Check.** the observation that tells a review the pattern is met.
- Every pattern stands free of any particular project, product or person.
- A pattern states what to build. The language holds the solutions that work, because a pattern read by an agent is a pattern built.

## Releasing

A release is a tag `v<MAJOR.MINOR.PATCH>`, and the `version` in `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` matches it. Project languages link to a tag, so a released version never changes.
