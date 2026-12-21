---
name: bricksextras-preloader
description: "Use when building or debugging a BricksExtras page preloader (loading screen): the 'Preloader' Bricks template type (x_preloader), its template settings (show every page / first page of a visit, hide for logged-in users, max/min time, fade, background, z-index), template conditions that decide where it shows, the --x-preloader-progress CSS variable for progress bars and counters, and building it from inline SVG/HTML and CSS rather than fetched assets. Covers why a preloader silently never appears."
---

**Requires:** BricksExtras 1.8+, with the Preloader feature enabled

# BricksExtras: Preloader (template type)

Not an element. The Preloader is a **Bricks template type**, `x_preloader` (shown as "Preloader" in the template type list). You build the loading screen with ordinary elements inside a template of that type. The plugin then outputs the matching template at the very start of `<body>` on front-end pages and fades it out once the page has loaded.

Its settings live in a **"Preloader" group in that template's template settings**, added through the `builder/settings/template/controls_data` filter. The group only appears on `x_preloader` templates.

**Before writing any of these settings, read `references/preloader.json` in this skill directory.** No live ability returns field metadata for this group: `bricks/get-template-settings` and `bricks/set-template-settings` only read and write the stored values, and `bricks/list-settings-schema` covers Bricks core global settings only. The JSON is hand-derived from `includes/BricksExtrasPreloader.php` and the preloader CSS/JS. Treat it as possibly stale if the plugin is newer than 1.8.

## Feature toggle

The whole feature is off unless the WordPress option `bricksextras_preloader` is truthy, i.e. Preloader is enabled in the BricksExtras settings page in wp-admin. While it's off:

- the "Preloader" template type is not offered;
- no preloader is output;
- existing `x_preloader` templates still stay out of Bricks' page-content template list.

If the user expects a preloader and nothing appears, check this first. It's a site-wide plugin setting; ask the user to switch it on rather than changing it yourself.

## Creating the template over MCP: `bricks/create-template` refuses this type

`bricks/create-template` validates `type` against a hard-coded list of Bricks core and WooCommerce types (checked on Bricks 2.5.1). `x_preloader` isn't in it, so the call fails with an invalid-param error. Instead:

1. Ask the user to create it in wp-admin: **Bricks › Templates › Add New**, template type **Preloader**. Or use one they already have: `bricks/list-templates` shows each template's type.
2. Once you have its ID, the usual template abilities work on it:
   - `bricks/get-template` to read it;
   - element-writing abilities to build its content;
   - `bricks/set-template-settings` for the `xPreloader*` keys (partial merge, so unknown keys are accepted as-is);
   - `bricks/set-template-conditions` for where it shows.

Don't work around this by creating a `section` or `popup` template. Its type would be wrong and the preloader code would never pick it up.

## Where it shows: template conditions, published only

The active preloader is picked with **Bricks' own template-condition scoring**, across all **published** `x_preloader` templates. That's the same matching used for headers and footers: the most specific condition wins and exclusions work.

- **A preloader template with no conditions shows nowhere.** This is the most common reason a fully built preloader never appears. Set at least `[{ "main": "any" }]` (entire website) with `bricks/set-template-conditions`.
- Draft and private preloader templates are ignored on the front end. Publish it.
- `hookName` conditions are rejected (section templates only).
- Different preloaders per area work through conditions, e.g. one with `main: frontpage` and another with `main: any`.

## Settings (under the "Preloader" group)

| Setting | Values | Unset behaves as |
|---|---|---|
| `xPreloaderShow` | `every`, `first` ("First page of a visit") | `every` |
| `xPreloaderHideFor` | `admins`, `editors` (can `edit_posts`), `logged_in` | shown to everyone |
| `xPreloaderMaxTime` | ms, number | `3000` |
| `xPreloaderMinTime` | ms, number | `0` |
| `xPreloaderFade` | ms, number | `200` |
| `xPreloaderBackground` | Bricks color object (`{"hex": "#111"}` / `{"raw": "var(--x)"}`) | page `<body>` background, else `<html>` background, else white |
| `xPreloaderZIndex` | number | `10000` |

`xPreloaderApply` is a builder "Apply" button that reloads the canvas, not a setting. Never write it.

Behavior worth knowing, with full detail in the JSON:

- **Max time is a hard ceiling, enforced in CSS.** The preloader fades out at `xPreloaderMaxTime` even if JavaScript never runs or the page is still loading. It hides sooner if the `load` event fires first. It's a CSS animation delay, so it's **counted from when the preloader is first rendered**, slightly after navigation starts, not from navigation start itself.
- **Min time is counted from the start of navigation, not from `load`.** With a min time of 1500 and a page that loads at 1200 ms, it stays about 300 ms more. If the min time is larger than the max time, the max time wins.
- **"First page of a visit" is per browser tab** (sessionStorage). A new tab or a new session shows it again.
- **`xPreloaderHideFor` is checked server-side**: the markup isn't output at all for those users. When verifying in a browser while logged in as an admin, make sure it's unset (or not `admins`/`editors`/`logged_in`), otherwise you'll see nothing and wrongly conclude it's broken.
- **Background color values that don't look like a CSS color are silently dropped** and the page-background fallback is used. Accepted: hex, keywords, and balanced color functions such as `rgb()`, `hsl()`, `oklch()`, `color-mix()`, `light-dark()` and `var()`.

## When it's never shown

Besides the hide-for setting, the preloader is skipped:

- on back/forward navigation, including bfcache restores;
- when `prefers-reduced-motion: reduce` matches (hidden by both the script and a CSS media query);
- when printing;
- in the builder and the customizer preview.

So an OS with reduced motion turned on will never show it. Check that before calling it broken.

## Rendered DOM and layout

```html
<body>
  <div class="x-preloader" aria-hidden="true"
       style="--x-preloader-max:3000ms;--x-preloader-fade:200ms;--x-preloader-min:0">
    <div class="x-preloader__content" inert>
      <!-- the template's elements -->
    </div>
  </div>
  <script>/* hides it on load */</script>
  …
```

- `.x-preloader` is `position: fixed; inset: 0`, a flex column centred on both axes (`justify-content: safe center`, so content taller than the screen starts at the top instead of being cut off).
- `.x-preloader__content` is `display: contents`, so the template's **top-level elements are laid out directly by `.x-preloader`'s flex**. A single centred logo needs no wrapper; several top-level elements stack vertically, centred.
- While fading it gets `.x-preloader--hiding`, then it's removed from the DOM entirely.
- The builder canvas of a preloader template is laid out the same way, with the template's background color, so what you build is what shows.
- **Preview:** opening the preloader template's own front-end URL shows it permanently (`.x-preloader--preview`, no hiding script) so it can be inspected or screenshotted. On normal pages, check it with a slow-network or high-max-time setup instead.

## Progress bar and percentage counter: `--x-preloader-progress`

A registered `@property` integer that animates **from 0 to 100 linearly over the max time** and jumps to 100 when hiding starts. It's inherited, so any element inside the preloader can use it. It's **time-based, not real loading progress.**

```css
/* bar: on the bar element's custom CSS */
%root% { width: calc(var(--x-preloader-progress) * 1%); }

/* counter text: e.g. on an empty div */
%root% { counter-reset: x-pct var(--x-preloader-progress); }
%root%::after { content: counter(x-pct) "%"; }
```

## CSS and assets

- Only the template's **element CSS** is generated and inlined in `<head>`: element styles, element custom CSS, and global classes used by its elements. Webfonts and icon fonts used by them load too. **Template-level page CSS is not output**, so put preloader styles on the elements or on global classes.
- Lazy loading is forced off for every preloader element, so images and background images load straight away.
- BricksExtras elements inside the preloader count as on-page, so their scripts and styles load. That doesn't make them a good fit, though: see the next section.

## Prefer inline HTML/SVG and CSS over anything that has to be fetched

The preloader is printed as the first thing in `<body>` and is only on screen until the page loads (or the max time). Anything it has to **fetch** competes with the page's own assets: an image `src`, a background image, a webfont, an icon font, a Lottie JSON file, an external script. It may arrive after the preloader has already gone, or show as a blank or half-drawn frame for most of its life. Inline markup and CSS arrive with the HTML itself and paint immediately.

So, wherever possible:

- **Logo or icon:** inline `<svg>` markup, via a Bricks **SVG** element with its source set to code, or a **Code** element. Don't use an Image element pointing at a media file.
- **Animation:** CSS `@keyframes` (spinner, pulse, fade), plus `--x-preloader-progress` for bars and counters. Avoid script-driven animation libraries.
- **Text:** a system font stack, or a font the page already preloads.

A good pattern is a **single Code element holding the HTML and inline SVG, with its CSS in the element's CSS field.** That field prints as an inline `<style>` at the element's position, so it arrives with the markup too. For example, a logo mark and wordmark plus a CSS-only spinner. Put flex layout on the Code element itself (`_display: flex`, `_flexDirection: column`, centring) so its children stack and centre.

Code-element and SVG-code paths are **executable-code paths**: they need the Execute code capability and a valid code signature. See `bricks-custom-code` for what that means and how signing works, and don't assume an unsigned Code element will render.

Two things to watch with inline markup, because the preloader shares the page's document:

- **Scope the CSS.** A Code element's CSS is global while the preloader is on screen. A generic class like `.logo` also restyles the page's own `.logo` underneath, then snaps back when the preloader is removed. Prefix preloader classes (e.g. `.pl-logo`), or scope rules under `.x-preloader`.
- **Keep SVG `id`s unique.** Gradient, clipPath and mask ids (e.g. `id="logoGradA"`) can clash with the same logo SVG elsewhere on the page, because `url(#id)` resolves to the first match in the document.

## Accessibility and interactivity

The root is `aria-hidden="true"` and the content is `inert`. Nothing inside can be clicked, focused or read by screen readers. **Don't put links, buttons, forms, close buttons or essential text in a preloader.** It's decorative by design.

## Never do

- Don't try `bricks/create-template` with `type: "x_preloader"`: it's rejected. Have the template created in wp-admin, then work on it by ID.
- Don't leave a preloader template without conditions, or in draft, and expect it to show. No conditions means nowhere; only published templates count.
- Don't look for these settings on any element or in page settings: they exist only in an `x_preloader` template's template settings.
- Don't write `xPreloaderApply`: it's a builder button, not a value.
- Don't set the min time above the max time expecting a longer display: the CSS max-time fade always wins. Raise `xPreloaderMaxTime` instead.
- Don't treat `--x-preloader-progress` as real page-load progress: it's a timer over the max time.
- Don't put template-level custom CSS on the preloader template and expect it to load: style its elements or global classes instead.
- Don't build the preloader from fetched assets (Image elements, background images, Lottie files, icon fonts) when inline SVG and CSS can do the same job: fetched assets often aren't ready before the preloader hides.
- Don't use generic, unprefixed class names in a preloader's Code-element CSS: it applies to the whole page while the preloader is showing.
- Don't verify while logged in with `xPreloaderHideFor` set to cover your user, or with reduced motion on: either way it's intentionally not shown.
