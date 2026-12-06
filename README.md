# Assura Fonts

Three brush display fonts for English, Chinese calligraphy, and Nepali
(Devanagari) text: **assuradev**, **AssuraXuan**, and **AssuraXuan Nepali**.

![Assura Fonts preview](preview.svg)

![AssuraXuan Nepali preview](preview.png)

Try the fonts and download desktop or web files from the [font preview page](index.html).

## Use on a website

Load the shared stylesheet, then use the family names in your CSS:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/Devst12/my-font/web/fonts.css">
```

```css
.title { font-family: "assuradev", sans-serif; }
.calligraphy { font-family: "AssuraXuan", sans-serif; }
.nepali-title { font-family: "AssuraXuan Nepali", sans-serif; }
```

The CDN stylesheet and font files are served directly from this repository.
The GitHub Pages site deploys from `main` through `.github/workflows/pages.yml`.

## Use from npm

The repository contains one publishable package per font:

| Font | Package |
| --- | --- |
| assuradev | `@dev1234dev/assuradev` |
| AssuraXuan | `@devst12/assuraxuan` |
| AssuraXuan Nepali | `@devst12/assuraxuan-nepali` |

After publishing the packages, install the one you need and import its stylesheet:

```sh
npm install @devst12/assuraxuan-nepali
```

```js
import "@devst12/assuraxuan-nepali";
```

Each package includes WOFF and WOFF2 files, its CSS, and its font license. To
publish a package, sign in to npm and run `npm publish --access public` from
that package's directory. Packages are not published automatically by the
GitHub Pages workflow.

## Files

- `fonts/` contains the desktop TTF files.
- `web/` contains WOFF and WOFF2 files and the shared CDN stylesheet.
- `packages/` contains the independently publishable npm packages.
- `index.html` is the font preview and setup guide.

## License and attribution

The fonts are licensed under the SIL Open Font License 1.1. AssuraXuan Nepali's
Devanagari letterforms are derived from **Kalam** by Indian Type Foundry; its
English brush styling is by Dev. Keep `OFL.txt` with copies of AssuraXuan
Nepali and preserve the attribution in `README.txt`. The page and package
metadata use the MIT License in `LICENSE-CODE.txt`.

Copyright © 2026 Dev · [devstha.com.np](https://devstha.com.np)
