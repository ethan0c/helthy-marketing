# Email Guide

How to build new Helthy emails that look right in Gmail, Apple Mail, and Outlook.

## The core problem

Gmail strips `@font-face`, most `box-shadow` rules, gradients on arbitrary
elements, and `<link>` tags to webfonts. Anything branded (Unbounded headings,
glossy lemon buttons, gradient cards) will render as flat system-font text if
sent as plain HTML.

**Solution:** author the email in CSS once, render brand-critical sections
to PNG, ship a hybrid HTML that combines PNG images with plain-text sections.

## Workflow

1. `cp -R email-templates/_template email-templates/<campaign-name>`
2. Edit `source.html` — copy, colors, imagery. Leave the `data-email-crop`
   attributes on each region you want preserved as-is in Gmail.
3. Run `python3 scripts/render_email_images.py email-templates/<campaign-name>/source.html`.
   This generates PNG crops under `email-templates/<campaign-name>/img/` and
   prints ready-to-paste `<img>` tags with the correct dimensions.
4. Paste those dimensions into `email.html`, update copy/links, and preview
   it in a browser.
5. Test by sending to yourself via Loops (or your ESP of choice).

## When to use images vs. plain HTML

| Section | Use | Why |
|---|---|---|
| Hero (logo + headline + intro) | Image | Brand typography is the point |
| Feature cards | Image | Gradients, inset shadows, custom fonts |
| Premium / pricing cards | Image | Lemon gradient + glossy CTA |
| Primary CTAs inside cards | Baked into image | Clickability comes from wrapping `<a>` |
| Secondary / store buttons | Image | System fonts lack brand feel |
| Signature | Plain HTML | Not brand-critical; keep it selectable |
| Footer (unsubscribe, address) | Plain HTML | Required by law to be real text |
| Preheader | Plain HTML | Gmail reads this as the preview |

## Design tokens

These match the site's `globals.css` and should stay in sync with it.

**Colors**
- Lemon: `#CDFF50`
- Ink (dark text on lemon): `#0B0B0B`
- Background dark: `#0F0F0F` → body gradient → `#1F282E`
- Card bg: `#151515`
- Card gradient: `#212121 → #161616`
- Card border: `#2A2A2A`

**Fonts**
- Headings / labels / CTAs: Unbounded (Medium 500)
- Body: DM Sans (Regular 400, Medium 500)
- System fallback for plain-HTML sections: `-apple-system, BlinkMacSystemFont, 'Helvetica Neue', Arial, sans-serif`

**Components** — already defined in `_template/source.html`:
`.h1`, `.eyebrow`, `.label`, `.card-title`, `.body`, `.card`, `.premium`,
`.btn-primary`, `.btn-secondary`, `.accent-line`.

## Marking crop regions

Any element you want preserved as an image gets two attributes:

```html
<div data-email-crop="card-1" data-email-bg="#151515" class="card">
  …
</div>
```

- `data-email-crop` — the output PNG filename (`img/card-1.png`)
- `data-email-bg` — hex color to fill behind any transparent pixels. Match
  the surrounding area so the crop blends in. Required because PNG alpha
  is unreliable across email clients.

The script auto-detects the bounding box, renders the whole `source.html`
in headless Chrome at 2x DPI (so text stays crisp on retina), crops each
region, and writes it to `img/`.

## Dimensions

- Desktop container: 560px wide. With 40px side padding, content area is 480px.
- Mobile container: 375px wide. With 24px side padding, content area is 327px.
- Images render at 2x DPI — the script reports *display* dimensions (halved).
- Put `width="<display_w>" height="<display_h>"` on `<img>` tags. This
  prevents Outlook from stretching them and helps mobile clients layout
  before the image loads.
- Always add `style="display:block;width:100%;max-width:<display_w>px;height:auto;"` —
  the `width:100%` makes the image fluid; `max-width` caps it at its natural size.
- The inner content table must use `width="100%"` (not a fixed pixel value)
  so it shrinks on narrow viewports. Use `style="max-width:560px;"` to cap it.

## Mobile-specific crops

On phones, a 560px image scaled down to 375px makes text look cramped.
Ship separate mobile crops and swap them via media query:

```css
.mobile-only { display: none; max-height: 0; overflow: hidden; }
@media only screen and (max-width: 600px) {
  .outer-td      { padding: 16px 0 32px !important; }   /* remove side padding */
  .desktop-only  { display: none !important; max-height: 0 !important; overflow: hidden !important; }
  .mobile-only   { display: block !important; max-height: none !important; overflow: visible !important; }
}
```

In `source.html`, add a second crop region per section with `width:375px` and
proportionally reduced padding/font sizes (roughly 80% of desktop values).
Name them `data-email-crop="full-email-mobile"` etc.

In `email.html`, output two `<tr>` per image — one `class="desktop-only"`,
one `class="mobile-only"`.

**Caveat:** Gmail ignores media queries, so Gmail mobile users always see the
desktop image scaled down. Every other major client (Apple Mail, iOS Mail,
Samsung Mail) honours the swap.

## Dark mode (Gmail — iOS & Android)

Gmail on both iOS and Android applies forced dark mode and **inverts ALL
colors** — `#151515` becomes near-white, `#111111` becomes light gray.
**No CSS selector reliably overrides this.** `[data-ogsc]`, `u + .body`,
`@media (prefers-color-scheme: dark)`, and `bgcolor` attributes are all
either stripped or applied before Gmail's inversion pass, so they don't help.

**The only bulletproof solution: eliminate all HTML backgrounds from the
email entirely.** If there are no dark background cells to invert, there
is nothing to break.

**Required pattern for every `email.html`:**

1. **All visual content goes into PNG crops.** Brand colors, gradients,
   dark cards, buttons — everything that would be inverted must be baked
   into images. PNGs are never touched by Gmail's inversion engine.

2. **No `bgcolor` or `background-color` on any `<td>` that sits directly
   behind an image.** Even `bgcolor="#151515"` on a cell containing only
   an `<img>` tag will be inverted to near-white. Leave image cells with
   zero background.

3. **The only HTML background allowed is the outermost body/table** —
   set to `#0F0F0F` so the area outside the 560px column looks dark. This
   WILL be inverted on Gmail dark mode but it only affects the gutters, not
   the content.

4. **Compliance text** (`color:#555555`) survives inversion acceptably —
   mid-tone gray inverts to mid-tone gray. Keep unsubscribe and privacy
   links as real HTML text (required by law), but don't use near-black or
   near-white for that text.

5. **Clickable buttons** — use a linked PNG (`<a><img></a>`). Rendering
   a button as HTML with `background-color` will be inverted. A PNG button
   stays visually correct and is still a real link.

PNG image regions are fully immune to dark mode inversion — the entire
visual email (hero, cards, premium, signature, footer) should live in images.

## Gotchas

- **Webfont loading timing** — the script waits for `document.fonts.ready`
  plus 500ms before measuring. If your hero looks clipped, your font is
  slow; bump the delay in `render_email_images.py`.
- **Template placeholders in source.html** — `{{first_name}}` etc. will
  literally render if left in. Use a static fallback ("Hey") when generating
  the PNG, and only add placeholders in `email.html` where they stay as text.
- **Chrome path is hardcoded** for macOS. On Linux/WSL, edit `CHROME` at
  the top of the script.
- **Store button icons** — use SVGs inline in `source.html`. The site uses
  the H-mark for the App Store button and a play triangle for Google Play;
  see `_template/source.html` for the paths.
- **File size** — each card crops to ~15-30KB. Total emails stay well under
  the Gmail 102KB clip threshold even with 6+ images.

## Directory layout

```
email-templates/
  _template/            — starter kit (do not edit, copy it)
    source.html         — CSS authoring file
    email.html          — ship-ready image-based wrapper
    img/                — populated by the render script
  EMAIL_GUIDE.md        — this file
  v2-launch/            — an example campaign
  <your-campaign>/
    source.html
    email.html
    index.mjml          — optional Loops version
    img/
scripts/
  render_email_images.py
```

## Loops upload

If shipping via Loops, create a sibling `index.mjml` that mirrors
`email.html` using MJML components. Zip `index.mjml` + `img/` at the root
level and upload to Loops. **Note:** Loops requires campaign emails to use the exact `{unsubscribe_link}` tag for the unsubscribe URL. Don't reference external URLs — Loops inlines
the images from the zip.
