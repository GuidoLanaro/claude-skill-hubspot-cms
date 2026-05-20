# hubspot-cms skill

A Claude Code skill codifying HubSpot CMS platform knowledge: HubL syntax traps, fields.json reserved names, hs_cos_wrapper selector breakage, module CSS load scope, blog template assignment, the topic-branching workaround for single-blog tiers, and other gotchas that aren't in HubSpot's docs.

## What's in this folder

- `SKILL.md` — the skill content itself (markdown with YAML frontmatter)
- `README.md` — this file

## Install

Drop the `hubspot-cms` folder into:

```
~/.claude/skills/hubspot-cms/
```

Claude Code auto-discovers skills under `~/.claude/skills/`. Once installed, the skill is invoked automatically when relevant (see the `description:` line in `SKILL.md` for triggers), or manually via `/hubspot-cms`.

## Share

The skill is self-contained — no external dependencies, no machine-specific paths inside it. To share:

- **Zip it**: `cd ~/.claude/skills && zip -r hubspot-cms.zip hubspot-cms/` → send the zip
- **Push to a repo**: copy the folder somewhere, `git init && git add . && git commit -m "init hubspot-cms skill" && git remote add origin … && git push`. Recipients clone into `~/.claude/skills/hubspot-cms/`.

## Update

The skill is intentionally a single source file (`SKILL.md`) plus this README. To update with new gotchas, edit `SKILL.md` directly — each gotcha is its own numbered section so additions are merge-friendly.

## Scope

This skill covers **platform-level HubSpot CMS knowledge**: things true about HubSpot itself regardless of project. Project-specific conventions (theme name, page slugs, color palette, content decisions) belong in per-project memory or `CLAUDE.md`, NOT here.
