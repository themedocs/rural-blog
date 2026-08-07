---
title: Recommended plugins
description: Rural Blog needs no plugins at all. These are the ones worth adding when you want a job the theme deliberately leaves alone.
---

**Rural Blog requires no plugins.** Everything documented here works on a plain
WordPress install with nothing else activated. That is deliberate: a theme that
needs a companion plugin to function is two things to keep updated and one more
thing that can break.

What follows is what to reach for when you want a job the theme does not do —
because it is not a theme's job.

## Worth having on most blogs

| Job | Plugin | Why not the theme |
|---|---|---|
| SEO titles, meta descriptions, schema | Yoast SEO, Rank Math or SEOPress | Your metadata should survive a theme change |
| Caching / page speed | Your host's own cache first, then WP Super Cache or LiteSpeed Cache | Server-level, nothing to do with markup |
| Backups | UpdraftPlus, or your host's snapshots | — |
| Contact form | Contact Form 7, Fluent Forms, WPForms | — |
| Anti-spam on comments | Akismet | — |
| Analytics | The provider's own snippet, or a header/footer scripts plugin | The theme adds no tracking of any kind |

## Fonts

You do not need a fonts plugin. WordPress 7.0 and later ships the **Font
Library** at **Appearance → Fonts**; anything you install there appears in every
font dropdown the theme offers and is served from your own domain. See
[Add a custom font](/rural-blog/typography/custom-font/).

On WordPress 6.x the nine built-in web-safe stacks are what you have, and they
need no download at all — see
[System fonts vs. Google Fonts](/rural-blog/typography/system-vs-google/).

## Translation

**Loco Translate** if you want to translate the theme's own strings from inside
the dashboard, or **Poedit** on your desktop. Either works; see
[Loco Translate](/rural-blog/translate/loco-translate/).

For a multilingual *site* — one where posts exist in several languages —
Polylang or WPML. That is content, not theme strings.

## Blocks

The block editor already covers most layout. Where you want post grids, sliders
or query-driven sections beyond the core Query Loop, a block plugin will do it,
and the theme styles core post blocks to match its own listing: the
[Design → Blog](/rural-blog/blog/thumbnails/) controls reach a Query Loop as
well as the theme's own archive, so the two stay in step.

## Things to be wary of

**Anything that "optimises" by removing the theme's inline CSS.** The Customizer
writes your colours, widths and fonts as a small inline stylesheet attached to
the main stylesheet handle. An aggressive optimiser that strips or defers inline
styles will strip your settings with them.

**Page builders that replace the editor.** They will work, but you are then
laying out inside their canvas and most of the theme's content styling becomes
decoration around it. If that is what you want, a builder-first theme is the
better tool.

**Plugins that enqueue their own webfonts.** They undo the "no external requests"
property that makes the theme fast in the first place.
