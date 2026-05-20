---
name: hubspot-cms
description: Use when writing HubSpot CMS theme code (HubL templates, module fields, theme CSS) or debugging non-obvious `hs cms upload` / render failures. Covers reserved field names, hs_cos_wrapper selector breakage, HubL-in-CSS, module CSS load scope, blog template assignment, page-vs-template propagation, and other platform traps that aren't well-documented in HubSpot's own docs.
---

# HubSpot CMS development — rules and gotchas

Reference for HubSpot CMS theme work. Each section codifies a trap learned the hard way during real builds; trust them before debugging.

## 1. fields.json — reserved field names

These names CANNOT be used as `name:` in a fields.json field. HubSpot's validator rejects them silently or with confusing errors:

| Reserved | Reason | Standard rename |
|---|---|---|
| `body` | HubSpot module built-in data shape | `content` |
| `label` | Schema metadata key | `text` |
| `name`, `type`, `default`, `required`, `children`, `occurrence` | Schema metadata keys | use any descriptive alternative |
| `schedule` | Conflicts with module behavior | `time` |

**Confusing cascade**: a reserved name like `body` ALSO emits a misleading second error elsewhere: `occurrence default value (null) must be greater than or equal to min (1)` on the containing group. The "occurrence" error vanishes once the field is renamed. **Never chase the occurrence error first — always check field names against this list.**

**Likely-also-reserved** (untested but smell risky): `meta`, `content` (works as field name but may collide with the page-level `content` variable in templates), `style`. If an upload fails on one of these, apply the same short-rename pattern.

## 2. HubL module invocation — the silent-discard trap

**Simple fields only** (text, choice, boolean, image, simple URL) → self-closing tag, inline args:

```
{% module "alias" path="../modules/page-hero.module"
  variant="red",
  title="AMBULATORIO POPOLARE."
%}
```

**Richtext or group/repeater fields** → block form REQUIRED:

```
{% module_block module "alias" path="../modules/prose-sidebar.module" %}
  {% module_attribute "prose" %}
    <p>...multi-line HTML...</p>
  {% end_module_attribute %}
  {% module_attribute "boxes" is_json=True %}
    [
      {"heading": "...", "content": "...", "variant": "ink"}
    ]
  {% end_module_attribute %}
{% end_module_block %}
```

**The trap that produces no error:** using `{% module %}` (self-closing) followed by a body + `{% end_module %}` is invalid. HubSpot parses ONLY the opening tag's inline args and silently discards the body. Page renders with fields.json defaults instead of template overrides. No error logged anywhere. Always use `{% module_block %}` when you want to pass richtext or grouped content.

## 3. hs_cos_wrapper — every module is wrapped in a div

**Every `{% module %}` invocation is wrapped at render time in:**

```html
<div class="hs_cos_wrapper hs_cos_wrapper_widget hs_cos_wrapper_type_module">...</div>
```

This applies even when modules are called directly from template bodies, not just from drag-and-drop regions.

**Consequence:** any CSS sibling/adjacent selector across two modules is broken. `.foo + .section` does NOT match `<div class="hs_cos_wrapper">…foo…</div><div class="hs_cos_wrapper">…section…</div>`.

**Cross the wrapper with `:has()`** (universally supported since 2023):

```css
.hs_cos_wrapper:has(> .foo) + .hs_cos_wrapper > .section { border-top: none; }
```

When writing CSS that targets relationships *between* modules, write the selector as if the `hs_cos_wrapper` divs exist — they do.

## 4. Module CSS load scope

**HubSpot only loads a module's `module.css` when that module actually renders on the page.**

This means: any CSS rule that targets a layout primitive class shared by hardcoded HTML AND module-rendered HTML must live in **theme CSS** (`components.css` or equivalent), NOT in the module's own CSS.

Symptom of getting this wrong: a class works fine on pages that render the module, then "mysteriously" stops working on pages that hardcode the same class without rendering the module. There's no error — the CSS simply doesn't load.

**Rule:** if a class is referenced in any template's hardcoded HTML, its styling belongs in theme CSS. The module's CSS file should contain only styles that are exclusive to the module's own HTML.

## 5. HubL parses CSS files — even inside comments

CSS files uploaded via `hs cms upload` go through the HubL parser before being served. **`{% ... %}` and `{{ ... }}` inside CSS — even inside `/* … */` comments — are interpreted as template tags.**

Writing `/* see {% module %} for context */` in a CSS file causes upload failure with the cryptic `Error validating template. - line N: no name provided`. The abbreviated tail output doesn't tell you which file failed; you may have to upload files individually to localize.

**Rule: never write `{% %}` or `{{ }}` literals in CSS files.** Refer to HubL tags by name only ("the module call wraps in a widget div") or paraphrase ("rendered modules").

## 6. CSS source-order trap with media queries

If `@media (max-width: …)` rules come BEFORE the base rule for the same selector, the base rule WINS on mobile — same specificity → later rule wins in the cascade. Symptom: editing mobile font-size has no visible effect no matter how many times you upload.

**Rule:** always read the full CSS file before editing a media query. Make sure media-query blocks come AFTER the base rules they override.

## 7. Template metadata — `isAvailableForNewContent: true`

The template header comment supports several flags:

```html
<!--
  templateType: page | blog_listing | blog_post | system | partial
  label: Human-readable name shown in pickers
  isAvailableForNewContent: true | false
-->
```

**`isAvailableForNewContent` gates ALL template-selection UIs, not just "New page":**
- The "New page" / "New landing page" picker
- The blog settings dropdown for assigning a listing or post template
- Any template-assignment surface

A template uploaded with `isAvailableForNewContent: false` will not appear in the blog settings template dropdown. Symptom: upload succeeds, but the template is invisible when you try to assign it. Default to `true` for any template you want to be assignable.

## 8. Page vs template content propagation

The relationship between template-side `{% module_attribute %}` values and portal-side field edits depends on whether the page has ever been edited in the portal:

- **Page never edited in portal** → renders from the template's `{% module_attribute %}` values on every render. Editing the template and re-uploading refreshes the page within seconds. The page is automatically re-prerendered; verifiable via the `x-hs-prerendered` response header bumping.
- **Page edited in portal** → portal-edited field values are stored on the Page object and override template values for those specific fields. From that point forward, template-side `module_attribute` edits to those fields are ignored. To resync: portal-edit again with the desired values, or recreate the page.
- **fields.json schema changes** (renames, reserved-name fixes) → existing pages ARE affected (may render with new defaults or fail). Old portal-stored values for renamed fields become orphaned. This case typically requires page recreation.

**Implication:** editing `module_attribute` values in templates is safe-iterative; editing `fields.json` field names is breaking.

## 9. CDN bundle URL — cache-bust mechanic

Uploading a module rebuilds its minified bundle at a NEW path (the trailing number bumps, e.g. `/1779263970556/` → `/1779264309556/`). **Old bundle URLs serve stale content forever**; only re-fetching the page HTML reveals the new bundle URL.

**When verifying a fix is live:**
1. `curl` the page HTML first
2. Grep the response for the current bundle URL
3. `curl` that bundle URL — not the previously-seen URL

Otherwise you may "see" the old CSS/JS indefinitely from a previously-cached bundle URL.

## 10. Italian-language pages — clean URLs

Assigning a language to a page adds a path prefix (e.g. `/it/`) and rewrites internal links with `?hsLang=it`. For clean URLs like `/ambulatorio` without `/it/`, **leave the page's language unset** in portal settings.

This applies even when the entire site is in one non-English language — set language only when you actually want a multilingual setup.

## 11. Blog architecture choices

HubSpot's native Blog content type provides: blog post editor, drafts/scheduling, author bylines, topics/tags, featured images, RSS, post pagination, SEO meta. Two template types are involved:

- `templateType: blog_listing` — the index page (e.g. `/blog`)
- `templateType: blog_post` — individual articles (e.g. `/blog/<slug>`)

**Tier constraint:** CMS Hub Starter allows only ONE blog instance. When two blog-like streams are needed (e.g. editorial articles + events), the workaround is **topic-branching**:

- ONE blog with neutral URL (not linked from nav)
- TWO topics (e.g. `parole`, `evento`) — slugs must be predictable (lowercase, no accents, no special chars)
- ONE unified blog-post template that branches on `content.topic_list` slug
- TWO static Website Page templates (`templateType: page`) for the listings, each calling `blog_recent_topic_posts('default', '<topic>', N)` to fetch filtered posts
- Editor workflow stays "New blog post" + set topic; the topic decides listing membership AND detail-page rendering

Trade-off: post detail URLs share the blog's slug (e.g. `/post/<slug>`), not the listing URL. Back-links + visual identity tell readers which stream they came from.

## 12. `blog_recent_topic_posts` and topic slug matching

The function signature is `blog_recent_topic_posts(blog_id_or_'default', topic_slug, limit)`. Use `'default'` (literal string) for the portal's default blog group; works as long as only one blog exists.

The topic slug is **case-sensitive and must match exactly** what HubSpot generated when the topic was created. HubSpot derives the slug from the topic name (lowercase, accents removed, spaces → hyphens). A topic named "Concerti & Jam" gets slug `concerti-jam`. Always verify the slug in HubSpot's topic management UI before referencing it in HubL.

## 13. hs cms upload — patterns and quirks

**Directory uploads are more reliable than single-file uploads for modules.** Single-file uploads of module assets (`module.css`, `module.html`) occasionally time out with `HTTP request timed out`. Retry as a directory upload:

- Flaky: `hs cms upload src/.../modules/foo.module/module.css caracol-main/modules/foo.module/module.css`
- Reliable: `hs cms upload src/.../modules/foo.module caracol-main/modules/foo.module`

**Delete remote files** with `hs cms delete <portal-path>` (NOT `hs remove` — the CLI hints at this but the command is `delete`).

**Module CSS-only edits**: if you ONLY changed module.css inside a module folder, single-file upload is fastest but may time out; if it does, fall back to the directory upload (uploads all 4 files in the module folder, takes ~2× as long but always works).

## 14. Verifying a fix is live

Don't trust the editor preview alone. Real verification steps:

1. `curl` the live page URL (not the preview URL)
2. Check the `x-hs-prerendered` response header — its value changes when HubSpot re-renders the page
3. For CSS/JS changes: grep the HTML for the current bundle URL, then curl that bundle to confirm the new content is in it
4. For module-attribute changes on a portal-edited page: the change WON'T appear unless you also edit in the portal (see §8)

## 15. When `hs cms upload` fails, diagnostic order

1. **Field name in fields.json** — check against §1 reserved list
2. **HubL syntax in CSS file** — search for `{%` or `{{` literals (see §5)
3. **Template metadata format** — verify the `<!-- … -->` block at the top of templates has correct keys
4. **Single-file timeout** — retry as directory upload (see §13)
5. **Permission/auth** — `hs accounts list` to confirm the right portal is selected
6. **Full error with `--debug`** — append `--debug` to the upload command for verbose output

## How to apply this skill

- When writing fields.json, mentally check field names against §1 BEFORE uploading
- When writing CSS that crosses modules, default to `:has()` (§3)
- When writing CSS for a class also used in hardcoded HTML, put the rule in theme CSS (§4)
- When writing CSS files, never type `{%` or `{{` literals — even in comments (§5)
- When uploading a template intended for assignment, set `isAvailableForNewContent: true` (§7)
- When debugging "my template change doesn't appear on the page," check if the page is portal-edited (§8)
- When verifying a CSS/JS fix, follow the bundle-URL refetch pattern (§9, §14)
- When an upload fails, walk §15 diagnostic order
