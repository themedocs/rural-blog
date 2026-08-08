---
title: Changelog
description: Every Rural Blog release, what changed, and which changes reach an existing site.
---

Current version: **1.5**. Requires WordPress 6.0 and PHP 7.0.

A note on how to read this: **a change to a default never reaches a site that
already exists.** The theme writes your old value into the control on update, so a
published blog keeps the look it had. Where that applies it is called out below;
see [Update the theme](/rural-blog/get-started/update/).

## 1.5

**New**

- **[Archives page template](/rural-blog/blog/archives-template/)** — a page
  listing every published post, grouped by year and month. The whole blog on one
  screen.
- **[Archives page year](/rural-blog/blog/archives-template/)** — the year
  reads as a heading above its months, or takes a margin of its own beside them.
- **[Content link style](/rural-blog/design/link-style/)** — seven ways to
  draw a link inside post copy, from a plain underline to an accent fill or a
  highlighter marker. Every one changes on hover.
- **[Post text](/rural-blog/blog/excerpt-or-full/)** — print the whole post
  under each listing title instead of the excerpt.
- **[Meta position](/rural-blog/blog/meta-position/)** — the date, categories
  and comment count as a kicker above the title or a byline below it.
- **[Stacked alignment](/rural-blog/blog/stacked-alignment/)** — left, centre
  or right for each entry in the stacked display.
- **[Page title alignment](/rural-blog/pages/title-alignment/)**, with a
  per-page override in the Page options box.
- **[Sidebar gap](/rural-blog/sidebar/width-and-gap/)** and **sidebar
  divider** — the space between the columns, and an optional rule down it.
- **[Border colour](/rural-blog/design/element-colors/)** — one setting for
  every hairline the theme draws.
- **[Text logo typography](/rural-blog/site-identity/logo-size-and-colors/)**
  — weight, letter spacing and case for the masthead, alongside the size boxes.
- **Text logo colour** and **tagline colour**, each with its own picker.
- **[Menu hover background](/rural-blog/header/skin/)** — a block of colour
  behind a top-level item on hover and for the current page.
- **[Footer border](/rural-blog/footer/padding-and-border/)** — none, a light
  line, a strong line or a shadow.
- **[Post title, meta and excerpt colours](/rural-blog/design/element-colors/)**
  in Design → Blog.
- **[Social links can be turned off](/rural-blog/header/social-icons/)** in
  the header and the mobile menu together.

**Changed**

- The **[meta line](/rural-blog/typography/meta-font/)** is no longer small
  caps. New sites only; an existing site keeps the small-caps line.
- **[Footer padding](/rural-blog/footer/padding-and-border/)** now gives equal
  space above and below the content. Compact and Spacious are a little tighter.
- The **[grid](/rural-blog/blog/columns-and-gap/)** goes up to six columns.
- The **[menu](/rural-blog/typography/nav-font/)** sits on a tighter line, and
  changes colour the moment the pointer reaches it.
- Design → Blog leads with the post title, meta and excerpt controls; thumbnail
  options follow under their own heading.
- The seven block patterns added in 1.4 are gone from the inserter. Pages that
  already use one are unaffected — see
  [Block editor support](/rural-blog/editor/block-support/).

**Fixed**

- *Nav below* with the header border set to None left the line between the two rows.
- Turning the date, categories and comment count all off left an empty meta row.

## 1.4.1

- **New:** [header border](/rural-blog/header/height-and-border/);
  [footer layout](/rural-blog/footer/layout/) Stacked or Inline; footer social
  links switchable on their own; [sticky header](/rural-blog/header/sticky/)
  can be turned off; [single post header
  alignment](/rural-blog/single-post/header-alignment/).
- **Changed:** the [copyright line](/rural-blog/footer/copyright/) reads
  "© 2026. …" and disappears entirely when all three parts are off; the
  [scroll-to-top button](/rural-blog/footer/scroll-to-top/) is off by default
  on new sites.
- **New for themers:** the `rural_blog_footer_classes` filter.

## 1.4

- **New:** the **Design → Blog** section — featured image border, colour and radius,
  post title font and meta font, each also styling the matching post block.
- **New:** featured images declare their real rendered width, so a four-column grid
  stops downloading full-viewport files. Filterable with
  `rural_blog_thumbnail_sizes`.
- **New:** seven block patterns (removed again in 1.5).
- **Changed:** post body copy back to the base size — this one reached every site;
  default content width 1170px and sidebar 260px, down from 1400/300; the default
  heading font is the Helvetica stack.
- **Changed:** a packaged release ships minified stylesheets, cached against the
  theme version.
- **New:** the theme ships a [theme.json](/rural-blog/editor/theme-json/).

## 1.3.1

- **Changed:** headings render as typed rather than uppercase; the
  [menu](/rural-blog/typography/nav-font/) reads at body size and weight. New
  sites only — an existing site keeps exactly the look it had.
- **Changed:** blockquotes follow the heading font's case, weight and tracking;
  button labels lost their wide tracking (this one reached every site).
- **Changed:** the theme script loads in the head with `defer` on WordPress 6.3+.
- **Fixed:** the current page is highlighted in the footer menu.

## 1.3

- **New:** [grid column counts for tablet and phone](/rural-blog/blog/columns-and-gap/);
  [grid spacing](/rural-blog/blog/columns-and-gap/);
  [thumbnail ratio](/rural-blog/blog/thumbnails/);
  [excerpt length](/rural-blog/blog/excerpt-length/);
  [comment count](/rural-blog/single-post/comments/) in the meta;
  text logo font size; [heading sizes](/rural-blog/typography/headings/) for
  h2, h3 and h4.
- **Changed:** the default accent and link colour is now green; the menu font
  weight and case follow the heading font; the container width is ignored below
  800px on desktop.
- **Changed:** the content column class is now `.primary`, not `.main`.
- **Fixed:** several header layout, sidebar and pagination issues.

## 1.2

- **New:** [layout options](/rural-blog/blog/layout/) for the blog, single
  posts and pages — narrow, full width, sidebar left or sidebar right — with a
  [per-entry override](/rural-blog/single-post/layout/).
- **New:** [display modes](/rural-blog/blog/display-modes/) — stacked, list or
  grid — and the grid column count.
- **New:** the [sidebar widget area](/rural-blog/sidebar/enable/), which falls
  back to one column while empty.

## 1.1

- **New:** the Header section; [header skin](/rural-blog/design/header-skin/),
  background, text colour and height; the
  [search reveal](/rural-blog/header/search/); the
  [header button](/rural-blog/header/button/);
  [menu typography](/rural-blog/typography/nav-font/); nine built-in font
  stacks; the per-post [subtitle](/rural-blog/single-post/subtitle/).
- **Changed:** the footer copyright accepts basic HTML.

## 1.0.0

Initial release.
