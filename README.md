# claude-commands

Development home for my custom [Claude Code slash commands](https://code.claude.com/docs/en/slash-commands).
The markdown files in this repo are the tracked source of truth; Claude Code itself reads them
from `~/.claude/commands/`, so a command goes live by copying (or symlinking) it there:

```bash
ln -s "$(pwd)/init-claude.md" ~/.claude/commands/init-claude.md
```

Each `<name>.md` file becomes the user-level command `/<name>`, available in every repo. The
frontmatter `description` is what the `/` picker shows.

## Commands

| Command | Purpose |
| --- | --- |
| `/init-claude` | Replacement for `/init`: sets up minimal Claude Code memory + git/gh guardrails in a fresh repo (Angular, TS/JS, or any stack via a project-type picker) |
| `/init-llm-wiki <topic>` | Sets up a new LLM-maintained knowledge wiki (Karpathy's LLM-wiki pattern in Open Knowledge Format): researches, proposes structure/source pipelines/skills for approval, then builds the bundle, tooling, CLAUDE.md, README and the `commit`, `capture`, `ingest` and `lint` skills (incl. a mechanical lint script) |
| `/enhance-prompt` | Sharpens a raw prompt into a precise, repo-grounded work order (goal, scope, out-of-scope, verification, explicit assumptions) to paste into a fresh session — without implementing anything |
