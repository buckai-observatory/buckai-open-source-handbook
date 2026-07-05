# Handbook templates

Files in this directory are meant to be **copied into your own project repo**, not left in the handbook.

## `AGENTS.md`

A drop-in instructions file for AI coding assistants (Claude Code, OpenAI Codex CLI, Google Gemini CLI, Cursor, Windsurf, etc.) that walks the assistant through helping a researcher take working code to a citable, installable, peer-reviewed open-source package.

**How to use it:**

```bash
# From your own project repo's root directory
curl -O https://raw.githubusercontent.com/buckai-observatory/buckai-open-source-handbook/main/templates/AGENTS.md

# Then, depending on which assistant you use, either rename or symlink so it auto-loads:
cp AGENTS.md CLAUDE.md            # for Claude Code
# or
ln -s AGENTS.md CLAUDE.md         # symlink so both stay in sync

# For Cursor:
mkdir -p .cursor/rules && cp AGENTS.md .cursor/rules/00-open-source-handbook.md

# For Windsurf:
cp AGENTS.md .windsurfrules
```

Now start a coding session with your assistant in that repo. It will pick up the instructions automatically and walk you through the process, referencing the [handbook](https://buckai-observatory.org/buckai-open-source-handbook/) as it goes.

## Why this exists

Reading a 15,000-word handbook end-to-end before starting to publish your code is a lot to ask. This template compresses the essential rules into an ~800-line file that an AI can absorb in a single load and then apply consistently through the project.

The AI still points back at the handbook for the substantive content — it's a routing layer, not a replacement for the handbook itself.
