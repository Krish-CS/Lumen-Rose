# Lumen Rose

> **“Softly spoken, yet unmistakably seen across every room.”**

Romantic decorative rose-style curved cursive handwriting typeface with swirling floral capitals, looped script lowercase, and 12 velvety brush styles.

[![Live Preview](https://img.shields.io/badge/Live%20Preview-Try%20Lumen%20Rose-9A6E22?style=for-the-badge)](https://krish-cs.github.io/Krish-Type-Foundry/#lumen-rose)

> **Live Preview:** Try **Lumen Rose** live in your browser (custom typing, weights 300–900, italics, bullets, punctuation, glyph map & embed codes) → **[https://krish-cs.github.io/Krish-Type-Foundry/#lumen-rose](https://krish-cs.github.io/Krish-Type-Foundry/#lumen-rose)**

![Lumen Rose — Model & Specimen Card](preview.png)

## Quick Stats

| Property | Value |
| :--- | :--- |
| **Family Name** | `Lumen Rose` |
| **Collection** | Signature Collection · Vol. 01 |
| **Classification** | Decorative Rose-Style Curved Cursive Handwriting |
| **Styles** | **12** (6 weights: `300`–`900` × Upright & Italic) |
| **Glyphs** | **229** (`228` mapped Unicode codepoints) |
| **Units Per Em (UPM)** | `1000` |
| **Ascender / Descender** | `830` / `-250` |
| **Formats Included** | `OTF` · `TTF` · `WOFF2` |
| **Encoding** | Unicode (UTF-8) — see [`encoding.json`](encoding.json) |
| **License** | SIL Open Font License 1.1 |

## Design Highlights

- Expressive rose-petal curled capitals and flowing cursive handwriting rhythm
- Smooth SDF brush-rounded weight ladder (Light 300 to Heavy 900)
- Graceful 10.5° floral italic companion for invitations, quotes, and logos
- 199 mapped Unicode glyphs including Euro (`€`), smart quotes, and synthesized `Ş`/`ş`

---

## Character Set & Unicode Encoding

| Category | Characters |
| :--- | :--- |
| **Uppercase** | `ABCDEFGHIJKLMNOPQRSTUVWXYZ` |
| **Lowercase** | `abcdefghijklmnopqrstuvwxyz` |
| **Digits** | `0123456789` |
| **Currency** | <code>$¢£¤¥€₹</code> |
| **Punctuation & Symbols** | <code>!"#%&amp;'()*+,-./:;&lt;=&gt;?@[\]^_`{&#124;}~¡§«¶·»¿‐‑–—‘’‚“”„†‡•…‰′″‹›</code> |
| **Extended Latin** | <code>ÀÁÂÃÄÅÆÇÈÉÊËÌÍÎÏÐÑÒÓÔÕÖØÙÚÛÜÝÞßàáâãäåæçèéêëìíîïðñòóôõöøùúûüýþÿŒœŞşŠšŸŽžƒ</code> |

### CSS `unicode-range` Encoding

```css
unicode-range: U+0020-007E, U+00A0-00FF, U+0152-0153, U+015E-0161, U+0178, U+017D-017E, U+0192, U+02C6, U+02DC, U+2009, U+2010-2011, U+2013-2014, U+2018-201A, U+201C-201E, U+2020-2022, U+2026, U+202F-2030, U+2032-2033, U+2039-203A, U+20AC, U+20B9, U+2122, U+2212;
```

> Full machine-readable codepoint map (`U+XXXX` → glyph name) is stored in [`encoding.json`](encoding.json).

---

## Embed / Encode Codes

### 1. Instant CDN Embed (HTML `<link>`)

Paste this into your `<head>`:

```html
<meta charset="UTF-8">
<link rel="preload" href="https://cdn.jsdelivr.net/gh/Krish-CS/Lumen-Rose@main/WOFF2/LumenRose-Regular.woff2" as="font" type="font/woff2" crossorigin>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/Krish-CS/Lumen-Rose@main/css/lumen-rose.css">
```

### 2. CSS `@font-face` (Self-Hosted or Direct CDN)

```css
/* Full 12-style family stylesheet */
@import url('https://cdn.jsdelivr.net/gh/Krish-CS/Lumen-Rose@main/css/lumen-rose.css');

/* Or declare Regular & Italic directly */
@font-face {
  font-family: 'Lumen Rose';
  src: url('https://cdn.jsdelivr.net/gh/Krish-CS/Lumen-Rose@main/WOFF2/LumenRose-Regular.woff2') format('woff2'),
       url('https://cdn.jsdelivr.net/gh/Krish-CS/Lumen-Rose@main/OTF/LumenRose-Regular.otf') format('opentype'),
       url('https://cdn.jsdelivr.net/gh/Krish-CS/Lumen-Rose@main/TTF/LumenRose-Regular.ttf') format('truetype');
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: 'Lumen Rose';
  src: url('https://cdn.jsdelivr.net/gh/Krish-CS/Lumen-Rose@main/WOFF2/LumenRose-Italic.woff2') format('woff2'),
       url('https://cdn.jsdelivr.net/gh/Krish-CS/Lumen-Rose@main/OTF/LumenRose-Italic.otf') format('opentype'),
       url('https://cdn.jsdelivr.net/gh/Krish-CS/Lumen-Rose@main/TTF/LumenRose-Italic.ttf') format('truetype');
  font-weight: 400;
  font-style: italic;
  font-display: swap;
}
```

### 3. Apply in CSS

```css
body {
  font-family: 'Lumen Rose', sans-serif;
  font-weight: 400;
}

h1 {
  font-family: 'Lumen Rose', sans-serif;
  font-weight: 700;
}

em {
  font-style: italic;
}
```

### 4. React / Next.js Usage

```jsx
// In app/layout.jsx or index.html, link the stylesheet:
// <link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/Krish-CS/Lumen-Rose@main/css/lumen-rose.css" />

export default function Hero() {
  return (
    <h1 style={{ fontFamily: "'Lumen Rose', sans-serif", fontWeight: 600 }}>
      Lumen Rose
    </h1>
  );
}
```

---

## How to Install & Use

### Desktop Installation
- **Windows:** Open the `TTF/` or `OTF/` folder → select all `.ttf` (or `.otf`) files → right-click → **Install for all users** (or double-click each file and click **Install**).
- **macOS:** Select all files in `OTF/` or `TTF/` → double-click to open **Font Book** → click **Install Font**.
- **Linux:** Copy the files to `~/.local/share/fonts/` and run `fc-cache -f -v`.

### Design Tools (Figma, Canva, Photoshop, Illustrator)
- After installing locally, restart the app and search for **`Lumen Rose`** in the font picker.
- For **Canva**, upload the `OTF/` or `TTF/` files under **Brand → Fonts → Upload a font**.

### Local Web Testing
Open [`specimen.html`](specimen.html) in a browser (via any local server such as `python -m http.server`) to live-type and preview all 12 weights and italics.

---

## Available Styles & Files

| Style | Weight | Posture | Downloads |
| :--- | :---: | :---: | :--- |
| **Light** | `300` | `normal` | [OTF](OTF/LumenRose-Light.otf) · [TTF](TTF/LumenRose-Light.ttf) · [WOFF2](WOFF2/LumenRose-Light.woff2) |
| **Light Italic** | `300` | `italic` | [OTF](OTF/LumenRose-LightItalic.otf) · [TTF](TTF/LumenRose-LightItalic.ttf) · [WOFF2](WOFF2/LumenRose-LightItalic.woff2) |
| **Regular** | `400` | `normal` | [OTF](OTF/LumenRose-Regular.otf) · [TTF](TTF/LumenRose-Regular.ttf) · [WOFF2](WOFF2/LumenRose-Regular.woff2) |
| **Italic** | `400` | `italic` | [OTF](OTF/LumenRose-Italic.otf) · [TTF](TTF/LumenRose-Italic.ttf) · [WOFF2](WOFF2/LumenRose-Italic.woff2) |
| **Medium** | `500` | `normal` | [OTF](OTF/LumenRose-Medium.otf) · [TTF](TTF/LumenRose-Medium.ttf) · [WOFF2](WOFF2/LumenRose-Medium.woff2) |
| **Medium Italic** | `500` | `italic` | [OTF](OTF/LumenRose-MediumItalic.otf) · [TTF](TTF/LumenRose-MediumItalic.ttf) · [WOFF2](WOFF2/LumenRose-MediumItalic.woff2) |
| **SemiBold** | `600` | `normal` | [OTF](OTF/LumenRose-SemiBold.otf) · [TTF](TTF/LumenRose-SemiBold.ttf) · [WOFF2](WOFF2/LumenRose-SemiBold.woff2) |
| **SemiBold Italic** | `600` | `italic` | [OTF](OTF/LumenRose-SemiBoldItalic.otf) · [TTF](TTF/LumenRose-SemiBoldItalic.ttf) · [WOFF2](WOFF2/LumenRose-SemiBoldItalic.woff2) |
| **Bold** | `700` | `normal` | [OTF](OTF/LumenRose-Bold.otf) · [TTF](TTF/LumenRose-Bold.ttf) · [WOFF2](WOFF2/LumenRose-Bold.woff2) |
| **Bold Italic** | `700` | `italic` | [OTF](OTF/LumenRose-BoldItalic.otf) · [TTF](TTF/LumenRose-BoldItalic.ttf) · [WOFF2](WOFF2/LumenRose-BoldItalic.woff2) |
| **Heavy** | `900` | `normal` | [OTF](OTF/LumenRose-Heavy.otf) · [TTF](TTF/LumenRose-Heavy.ttf) · [WOFF2](WOFF2/LumenRose-Heavy.woff2) |
| **Heavy Italic** | `900` | `italic` | [OTF](OTF/LumenRose-HeavyItalic.otf) · [TTF](TTF/LumenRose-HeavyItalic.ttf) · [WOFF2](WOFF2/LumenRose-HeavyItalic.woff2) |

## Repository Structure

```text
Lumen-Rose/
├── OTF/                 # 12 OpenType CFF font files (best for print & design apps)
├── TTF/                 # 12 TrueType font files (best for Windows & Office)
├── WOFF2/               # 12 compressed webfont files (best for websites)
├── css/
│   └── lumen-rose.css
├── encoding.json        # Full Unicode codepoint & glyph map
├── preview.png          # Specimen / model card image
├── specimen.html        # Interactive live-type preview page
├── LICENSE              # SIL Open Font License 1.1
└── README.md
```

## License

Released under the **SIL Open Font License 1.1** — see [`LICENSE`](LICENSE).  
Designed & crafted by **Krishkanth** (`@Krish-CS`) · 2026.
