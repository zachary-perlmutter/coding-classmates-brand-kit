# Coding Classmates Brand Kit

The official logos, colors, fonts, social banners, and templates for Coding Classmates.

![Coding Classmates brand kit](05-brand-guide-and-tokens/coding-classmates-brand-kit.png)

## Colors

| Name | Hex | RGB | Use |
| --- | --- | --- | --- |
| Brand Blue | `#065ED4` | 6, 94, 212 | Primary brand color, logo background, buttons, pill tags |
| Owl Yellow | `#FFC211` | 255, 194, 17 | Owl body, highlight words on dark backgrounds |
| Deep Blue | `#03327A` | 3, 50, 122 | Supporting dark blue shade |
| Studio Black | `#0B0B0B` | 11, 11, 11 | Dark mode and thumbnail backgrounds |
| Crisp White | `#FFFFFF` | 255, 255, 255 | Light backgrounds, text on dark and blue |
| Light Slate | `#F1F5F9` | 241, 245, 249 | Light neutral surface |

## Typography

Font: **Inter** ([Google Fonts](https://fonts.google.com/specimen/Inter))

| Role | Weight |
| --- | --- |
| Display / Thumbnails | Black 900 or ExtraBold 800 |
| Headings | Bold 700 |
| Body & UI | Medium 500 or Regular 400 |
| Wordmark | ExtraBold 800, two lines ("Coding" / "Classmates") |

On dark backgrounds, pill tags are solid Brand Blue `#065ED4` with bold white `#FFFFFF` text.

## Folder structure

```
coding-classmates-brand-kit/
├── README.md
├── 01-logos/                      Logo files and icon marks
├── 02-favicons-and-web/           Favicons, app icons, link preview card
├── 03-social-banners-and-covers/  YouTube, X, Skool, LinkedIn
├── 04-backgrounds-and-templates/  Thumbnail, reel, carousel, slide backgrounds
└── 05-brand-guide-and-tokens/     Brand kit sheet, CSS tokens, JSON tokens, README.txt
```

### 01-logos
- `coding-classmates-owl-transparent.png`: standalone owl, transparent background
- `coding-classmates-icon-square-blue.png`: square icon mark, 1080x1080
- `coding-classmates-icon-rounded-blue.png`: rounded-square app icon, 1080x1080, transparent corners
- `coding-classmates-icon-circle-blue.png`: circular profile picture, 1080x1080, transparent corners
- `coding-classmates-logo-horizontal-light.png`: rounded blue icon + blue wordmark, transparent
- `coding-classmates-logo-horizontal-light-owl-only.png`: standalone owl + blue wordmark, transparent
- `coding-classmates-logo-horizontal-dark.png`: standalone owl + white wordmark, transparent
- `coding-classmates-logo-stacked-light.png`: owl on top + blue wordmark, transparent
- `coding-classmates-logo-stacked-dark.png`: owl on top + white wordmark, transparent

### 02-favicons-and-web
- `favicon-32x32.png`, `favicon-64x64.png`, `apple-touch-icon-180x180.png`, `icon-512x512.png`
- `favicon.ico`: 16x16, 32x32, 48x48
- `coding-classmates-og-share-card-1200x630.png`: link preview card

### 03-social-banners-and-covers
- `coding-classmates-youtube-banner-2560x1440.png`: content inside the 1546x423 center safe area
- `coding-classmates-x-header-1500x500.png`: bottom-left kept clear for the profile photo
- `coding-classmates-skool-cover-1460x752.png`
- `coding-classmates-linkedin-banner-1584x396.png`: bottom-left kept clear for the profile photo

### 04-backgrounds-and-templates
- `coding-classmates-thumbnail-bg-dark-1280x720.png`
- `coding-classmates-reel-bg-dark-1080x1920.png`
- `coding-classmates-carousel-bg-light-1080x1350.png`
- `coding-classmates-carousel-bg-dark-1080x1350.png`
- `coding-classmates-slide-bg-light-1920x1080.png`
- `coding-classmates-slide-bg-dark-1920x1080.png`

### 05-brand-guide-and-tokens
- `coding-classmates-brand-kit.png`: approved brand kit sheet, 2400x1600
- `coding-classmates-colors-and-tokens.css`
- `coding-classmates-brand-tokens.json`
- `README.txt`

## Using the kit in a project

### CSS tokens
Copy `05-brand-guide-and-tokens/coding-classmates-colors-and-tokens.css` into your project, then:

```css
@import "./coding-classmates-colors-and-tokens.css";

body {
  font-family: var(--cc-font-family);
  background: var(--cc-crisp-white);
  color: var(--cc-studio-black);
}

.button-primary {
  background: var(--cc-brand-blue);
  color: var(--cc-crisp-white);
  font-weight: var(--cc-weight-bold);
}
```

### JSON tokens
`05-brand-guide-and-tokens/coding-classmates-brand-tokens.json` works with Tailwind, Figma token plugins, or any build step.

```js
import tokens from "./coding-classmates-brand-tokens.json";

const brandBlue = tokens.color["brand-blue"].hex; // "#065ED4"
```

Tailwind example:

```js
// tailwind.config.js
export default {
  theme: {
    extend: {
      colors: {
        "cc-blue": "#065ED4",
        "cc-yellow": "#FFC211",
        "cc-deep-blue": "#03327A",
        "cc-black": "#0B0B0B",
        "cc-slate": "#F1F5F9",
      },
      fontFamily: { sans: ["Inter", "system-ui", "sans-serif"] },
    },
  },
};
```

### Inter font
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;700;800;900&display=swap" rel="stylesheet">
```

### Logos
Use the light lockups on white or light backgrounds, and the dark lockups on black or dark backgrounds. On Brand Blue, use the standalone owl with the white wordmark.

```html
<img src="/brand/coding-classmates-logo-horizontal-light.png" alt="Coding Classmates">
```

### Favicons
```html
<link rel="icon" href="/favicon.ico" sizes="any">
<link rel="icon" type="image/png" sizes="32x32" href="/favicon-32x32.png">
<link rel="apple-touch-icon" sizes="180x180" href="/apple-touch-icon-180x180.png">
<meta property="og:image" content="/coding-classmates-og-share-card-1200x630.png">
```
