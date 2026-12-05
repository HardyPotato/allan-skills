# Codex installation

Use this install block for the Allan Skills fork.

```bash
codex plugin marketplace add HardyPotato/allan-skills
codex plugin add allan-skills@allan-skills
```

The marketplace and its skill list live under `.claude-plugin/`, the compatibility format also read by Codex. The plugin version follows `package.json` through `npm run version`.
