<p align="center"><!-- theme:hero --><img src=".github/assets/hero.gif" width="100%" alt="Scrolling through the Sublevel Audio home page"><!-- /theme:hero --></p>

<!-- theme:title --><h1 align="center">Sublevel</h1><!-- /theme:title -->

<p align="center"><!-- theme:tagline -->A music sample site: sample packs for sale plus DJ tools; modern, sexy, sleek and simple<!-- /theme:tagline --></p>

<!-- theme:badges -->
<p align="center">
  <a href="https://dreamr-design.github.io/dreamr-web/websites/sublevel/preview"><img src="https://img.shields.io/badge/demo-live-ff5a3c" alt="demo: live"></a>
  <a href="https://github.com/dreamr-design/sublevel-hugo"><img src="https://img.shields.io/badge/format-Hugo-ff5a3c" alt="format: Hugo"></a>
  <img src="https://img.shields.io/badge/version-0.1.0-ff5a3c" alt="version: 0.1.0">
  <a href="LICENSE.md"><img src="https://img.shields.io/badge/license-free-ff5a3c" alt="license: free"></a>
  <a href="https://dreamr-design.github.io/dreamr-web"><img src="https://img.shields.io/badge/more%20themes-Dreamr-ff5a3c" alt="more themes: Dreamr"></a>
</p>
<!-- /theme:badges -->

Sublevel Audio, a fictional label and collective of 26 club producers and DJs (Rotterdam and Montréal, since a 2016 basement Thursday night), selling royalty-free sample packs on a credits subscription (Starter, Producer, Label), a Booth tier of DJ tools (BPM and key finder, Camelot wheel, stem splitter, DJ edits and transitions), and single packs outright. The site is a black club room lit by one ember light and an indigo haze, with CSS-only record sleeves as its only imagery and previews that play like a deck.

Live demo: https://dreamr-design.github.io/dreamr-web/websites/sublevel/preview

Source repo: https://github.com/dreamr-design/sublevel-hugo

<!-- theme:callout -->

> [!NOTE]
> This theme is free to use on any site, personal or commercial. The "Free theme by Dreamr" credit in the footer stays; to remove it, get a [credit-removal license](https://dreamr-design.github.io/dreamr-web/license).

<!-- /theme:callout -->

## Quick start

Clone this repo into a folder named `sublevel`, then preview the example site from inside it:

```
hugo server -s exampleSite --themesDir ../..
```

Or use it in your own site: put the folder at `themes/sublevel` and set `theme = "sublevel"` in your `hugo.toml`. The settings live in the `[params]` table of `exampleSite/hugo.toml`; copy that table into your own config. Pages pick their layout with `layout:` in their front matter, as the files in `exampleSite/content/` do. Blog posts live in `exampleSite/content/blog/`, one HTML file per post; the section list (`layouts/blog/list.html`) pages them and `layouts/blog/single.html` shows one. Copy the `[pagination]` and `[security]` tables of `exampleSite/hugo.toml` into your own config too: Hugo builds HTML posts only where `allowContent` lets it.

## Contents

- [Pages](#pages)
- [Settings](#settings)
- [Built-in services](#built-in-services)
- [Design DNA](#design-dna)
- [Fonts](#fonts)
- [License](#license)

## Pages

- `/` Sublevel Audio · Sample packs and DJ tools for after dark
- `/pricing/` Pricing · Sublevel Audio
- `/about/` About · Sublevel Audio
- `/contact/` Contact · Sublevel Audio
- `/blog/` Blog · Sublevel Audio

The pages show the email address support@dreamr.design: replace it with your own.

## Settings

- `chatsy_agent_id`: Chatsy agent id. Create a free AI chat agent at https://chatsy.ai, paste its id here, and a chat button appears on every page. Leave empty for no chat button.
- `slapform_form_id`: Slapform form id. Create a free form at https://slapform.com and paste its id here; every form on the site then delivers to your inbox with spam protection.

## Built-in services

### AI chat with Chatsy

Set `chatsy_agent_id` and a chat button in the theme's accent color appears on every page. Create an agent free at [chatsy.ai](https://chatsy.ai): it answers visitors from your own knowledge base.

### Working forms with Slapform

Set `slapform_form_id` and every form on the site (contact) delivers to your inbox. Create a form free at [slapform.com](https://slapform.com); no server needed. A form's `data-slapform-success` attribute sets its thank-you text.

## Design DNA

[DESIGN.md](DESIGN.md) describes the palette, type, spacing and signature moves so a designer or an AI assistant can extend the site in the same voice.

## Fonts

Google Fonts: Funnel Display, Funnel Sans, Fragment Mono.

## License

The `free` license: use it on any site and keep the footer credit. See `LICENSE.md`.

---

A free theme by [Dreamr](https://dreamr-design.github.io/dreamr-web). More themes: https://dreamr-design.github.io/dreamr-web
