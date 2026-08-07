---
title: Header height and border
description: Set how deep the header bar is and how it separates itself from the page — a line, a strong line, a shadow, or nothing.
---

Both options are at **Appearance → Customize → Design → Header**.

## Header height

A short list rather than a free number, because the bar is fixed to the top of the
screen and the page below it is pushed down by exactly this amount — a half-typed
value would collapse the layout.

| Choice | |
|---|---|
| **60px** | the default |
| 50px | tight; suits a small text logo and no image |
| 70px, 80px | comfortable with a logo image around 44–56px |
| 100px, 120px | editorial; gives a large masthead room to breathe |

The page is pushed down to match automatically, so the bar never covers your
content whatever you pick.

### Height and logo together

The [image logo height](/rural-blog/site-identity/logo-and-title/) is a
separate setting and does **not** grow the bar. Leave roughly 16px of clearance
above and below the logo: a 44px logo is right in a 60px bar, a 60px logo wants
80px or more.

On the **Nav below** [header layout](/rural-blog/header/layout/) this
setting sizes the logo row; the menu row underneath is sized by its own contents.

## Header border

How the bar is separated from the page under it.

| Choice | |
|---|---|
| **Light line** | a hairline in your [border colour](/rural-blog/design/element-colors/) — the default, and what the theme has always drawn |
| None | nothing at all; the bar meets the page directly |
| Strong line | the same line, at full strength |
| Shadow | a soft drop shadow instead of a line |

**None** is the right pick when the header takes a background colour of its own —
the colour change already says where the bar ends, and a line on top of it reads
as an extra.

**Shadow** suits a sticky bar over a busy page: it lifts the bar off the content
scrolling under it in a way a flat line does not.

On the [dark header skin](/rural-blog/design/header-skin/) the line flips to
the light side automatically, so it stays visible against a dark bar. You do not
need to change anything when switching skins.

On the **Nav below** layout, this setting governs both the line under the bar and
the one between the logo row and the menu row — picking *None* clears both.

## The footer twin

The footer has the same four choices under
[Footer padding and border](/rural-blog/footer/padding-and-border/), with one
difference: the footer's default is **None**, because the theme has never drawn a
line there.
