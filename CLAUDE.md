# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

This is **not** a software project — it's a documentation/knowledge repository: a long-form guide to Claude Code (Anthropic's CLI), built around `README.md` as the tutorial/landing page, with deep-dive topics split into `docs/`. There is no build, lint, or test suite to run; "correctness" here means accurate, current, well-organized prose and working links.

## Commands

There is no build/lint/test tooling. The only automated check is link validation, run via GitHub Actions (`.github/workflows/links.yml`) using `lychee` against all `**/*.md` files (excluding `.claude/`). To check links locally before opening a PR:

```bash
lychee --no-progress --accept 200,201,204,301,302,403,429 --exclude-path .claude "**/*.md"
```

To verify heading/anchor structure hasn't silently broken inbound links after a restructure:

```bash
diff <(git show main:README.md | grep -oE '^#{1,4} ' | sort -u) \
     <(grep -oE '^#{1,4} ' README.md | sort -u)
```

To test a skill added under `.claude/commands/`, run `claude` in this repo and invoke it (e.g. `/pr`).

## File layout

```
README.md                        # Tutorial / landing page (long-form sections belong in docs/)
docs/
  skills.md                      # Full Skills guide
  reference/
    commands.md                  # Slash command cheatsheet
    models.md                    # Model specs and pricing
    effort-levels.md             # Reasoning effort guide
    faq.md                       # Consolidated Q&A
    changelog.md                 # Updates & deprecations
    further-reading.md           # External links
mcp-servers/                     # Per-server walkthroughs
specialized-agents/              # Role descriptions + system prompts + canvas flowcharts
.claude/                         # Working example of a project-level Claude Code setup (agents, commands, hooks)
Images/                          # Diagrams and screenshots
```

When a README topic grows past ~400 lines, lift it into its own `docs/*.md` file and replace the README section with a topic card + link — don't let README.md become unbounded.

## Doc style guide (from CONTRIBUTING.md)

**Do:**
- Mental model first — a one-line analogy or "think of it as…" before any bullets.
- Follow with a practical example: a code block, command, or config snippet the reader can act on within 60 seconds.
- Use tables over walls of bullets when content is comparable across rows.
- Add read-time markers on long pages (e.g., `*~5 min read*`).
- Use only the small set of semantic emojis already established for navigation/warnings/tips (🚀 ⚡ 🧠 for navigation, ⚠️ for warnings, 💡 for tips) — decorative emoji in headings break GitHub anchor slugs.

**Don't:**
- Filler phrases ("In this section we will explore…", "as we mentioned earlier…", "it's worth noting that…").
- Marketing language ("the ultimate guide to mastering…").
- Multi-paragraph docstrings in code samples — one short line max.

## Anchor compatibility (important — don't break inbound links)

The README has a stable URL fragment per section (e.g. `#claude-skills`, `#hooks`), and other docs/external posts link to these anchors. Whenever you rename or remove a heading, preserve the old slug with an invisible anchor immediately above the new heading:

```html
<a id="old-slug-here"></a>
### New Heading
```

Existing compatibility anchors are already present near the top of `README.md` (e.g. for `#sdlc`) — follow that pattern for any future renames, and run the heading diff command above before merging.

## Adding a skill

Skills live in `.claude/commands/`:
1. Create `.claude/commands/your-skill.md` following the skill file format documented in `docs/skills.md#skill-file-requirements`.
2. Test locally: `claude` → `/your-skill`.
3. Document it in `docs/skills.md` → "Available skills reference".
4. If it's a marquee addition, add a one-line entry in the README's Skills section (`README.md#claude-skills`).

## Adding an MCP server walkthrough

1. Create `mcp-servers/<server-name>.md` mirroring the structure of `mcp-servers/serena.md` (overview, prerequisites, install, examples, troubleshooting).
2. Add a row to the "Featured MCP servers" table in `README.md#model-context-protocol-mcp`.
3. Update the comparison matrix in `mcp-servers/README.md`.

## Dates and version claims

Date-sensitive claims (model releases, pricing, feature availability) must be anchored to a version (e.g. `v2.1.x`) or a full date, with a source link — this repo is actively kept current against a fast-moving product, and stale unanchored claims are the most common source of PR review comments.
