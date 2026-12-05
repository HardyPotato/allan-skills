# Set Up Allan Skills

## What it does

`allan-skills:setup-allan-skills` records a repo’s issue tracker, triage labels, and domain documentation conventions in `AGENTS.md` and `docs/agents/`.

## When to reach for it

Use it to document existing conventions or update settings when a repo changes tracker, labels, or documentation layout.

## Common questions

**Is it required to use the plugin?** Run it when you want to record or update repo conventions. Individual skills can use information already supplied in the chat or project.

**Where do the settings go?** The root `AGENTS.md` points to the applicable files in `docs/agents/`. The setup reuses an existing agent-skills section and follows the project’s documented glossary and ADR locations.

## It’s working if

The `AGENTS.md` pointers resolve to the agreed settings, and skills that need a tracker or domain guidance can find that information.
