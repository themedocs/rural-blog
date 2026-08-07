---
title: Site title font
description: The masthead's own type — size per device, weight, letter spacing and case.
---

**Appearance → Customize → Site Identity → Text logo typography.**

The site name in the header gets its own treatment, because a masthead is the one
heading that usually *should* differ from the headings under it.

**It only applies while no image logo is uploaded.** With an image, use
[Image logo height](/rural-blog/site-identity/logo-and-title/).

| Field | Default |
|---|---|
| **Size** (desktop / tablet / mobile) | `1.2em` / empty / empty |
| **Weight** | *Same as heading* |
| **Letter spacing** | *Default* — `1px` |
| **Case** | *Default — UPPERCASE* |

## No face

The site name always uses your
[heading font](/rural-blog/typography/headings/). A masthead in a third
family is a different site, not a different setting — so the dropdown is not
offered.

## The two fallbacks read differently

- **Weight — *Same as heading*** genuinely tracks your heading weight. Change the
  headings and the masthead follows.
- **Case — *Default — UPPERCASE*** is the theme's own masthead treatment, not an
  inherit. Your headings may be lowercase and the site name will still be
  uppercase until you pick **None — as typed**.

That difference is spelled out in the labels precisely so the two do not read
alike.

## Letter spacing on phones

The theme drops the masthead's tracking to zero on small screens, where a tracked
uppercase name eats the whole bar.

**Filling in the letter spacing box holds your value at every width.** Leave it
empty for tracking on desktop and none on mobile, which is the sensible default.

## Sizing it

`1.2em` sits comfortably in the default 60px bar. If you raise it much past
`1.6em`, raise the
[header height](/rural-blog/header/height-and-border/) too, or the masthead
will crowd the bar.

Fill the mobile box when the desktop size is large: a `2em` uppercase site name is
most of a phone screen's width.

## Colour

**Site Identity → Text logo color**, just below. Empty follows the header text
colour, so a [dark header](/rural-blog/design/header-skin/) gets a light
masthead automatically. The
[tagline](/rural-blog/site-identity/tagline/) has its own picker so you can
mute one against the other.

Full worked examples are on
[Text logo size and colours](/rural-blog/site-identity/logo-size-and-colors/).
