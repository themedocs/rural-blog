---
title: Footer padding and border
description: How much air the footer has, and the line that separates it from the page.
---

Both at **Appearance → Customize → Design → Footer**.

## Footer padding

The breathing room above and below the footer content.

| Choice | Space, top and bottom |
|---|---|
| None | `0` |
| Compact | `2em` |
| **Default** | `4em`, stepping down on small screens |
| Spacious | `7em` |
| Extra spacious | `10em` |

**Every option gives the same space at the top as at the bottom.** Earlier
versions ran roughly 2:1, which was inherited from an older default and read as
mis-set rather than as a style — a "Compact" footer with twice the air above it as
below looks wrong, not compact.

Only **Default** steps down on small screens; every other preset holds its value
at every width. So *None* really is zero on a phone, and *Spacious* stays
spacious.

### Choosing

- **None** — the footer content butts against the page. Use it with a
  [dark skin](/rural-blog/design/footer-skin/) and an
  [Inline layout](/rural-blog/footer/layout/) for a tight bottom bar.
- **Compact** — a modest sign-off.
- **Default** — right for most sites.
- **Spacious / Extra spacious** — the footer becomes a deliberate band of quiet at
  the end of the page. Pairs well with a dark skin.

## Footer border

A line above the footer, separating it from the page.

| Choice | |
|---|---|
| **None** (default) | Nothing — what the theme has always drawn |
| Light line | A hairline in your [border colour](/rural-blog/design/element-colors/) |
| Strong line | The same line, at full strength |
| Shadow | A soft shadow above the footer |

The twin of the
[header border](/rural-blog/header/height-and-border/), matching it line for
line, with one difference: the header defaults to *Light line* and the footer
defaults to *None*, because that is what each has always drawn.

**Use it when the footer takes the same background as the page** — that is exactly
the case where the footer has no visible start. Once you give the footer a
background of its own via the [skin](/rural-blog/design/footer-skin/), the
colour change already says where it begins and a line on top of it reads as an
extra.

On the dark footer skin the line flips to the light side automatically, so it stays
visible against a dark band.

## Related

- [Footer skin](/rural-blog/design/footer-skin/)
- [Footer layout](/rural-blog/footer/layout/)
