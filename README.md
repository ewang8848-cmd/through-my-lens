# Through My Lens — Eric Wang

A personal travel photography portfolio showcasing Japan, France and the United States. Created for a web design final project using HTML, CSS Grid, Flexbox and vanilla JavaScript.

## Getting Started

1. Unzip the project and keep all files in the same directory.
2. Add your original JPEG photographs to `images/` using the names below. Optionally add a portrait.
3. Open `index.html` in a browser. Use the navigation to visit the other two pages.
4. Replace generic photograph descriptions in `script.js` and homepage image descriptions in `index.html` with accurate captions and alt text. Adjust each country's `count` in `script.js` to add or remove photo slots.

| Collection | Filenames |
| --- | --- |
| Japan | japan-1.jpg through japan-6.jpg |
| France | france-1.jpg through france-6.jpg |
| United States | usa-1.jpg through usa-6.jpg |
| About portrait | portrait.jpg |

### Large photographs
Export web copies at approximately 2400 pixels on the long edge, JPEG quality 80–85%, ideally under 1 MB each. Keep your 70 MB originals separately. CSS restricts display size but cannot compress source files; lazy loading postpones downloads until images approach the viewport. The lightbox fits each photograph within the screen and preserves its original aspect ratio. Gallery thumbnails are cropped to consistent proportions. Missing photographs show labeled placeholders.

## Full feature list
- `index.html`: editorial homepage, featured photograph and links to destination galleries.
- `about.html`: biography, portrait and details about the photographer.
- `gallery.html`: all three country collections, quick country navigation, interactive photograph viewer.
- Shared responsive layout and navigation, active page states, accessible focus indicators and reduced-motion support.
- Google Fonts Abril Fatface for display typography, Arial for body text, with fallback fonts.
- Palette: `#d1b1c8`, `#b1b7d1`, `#9b9fb5`, `#8c7284`, `#7a6174`, with dark ink and a light neutral for readability.
- CSS sizing, lazy loading, graceful missing-photo placeholders and keyboard-operated lightbox.
- `PROMPT_LOG.md` and `FEATURES.md` record the development process.

## Publishing
Upload all three HTML pages, `style.css`, `script.js` and the `images` folder to your i6 public web directory using your course's SFTP instructions. Visit the public URL and verify every page and photograph. Submit the URL and a ZIP containing the whole project, including the Markdown files and your photographs. For bonus credit, commit the project to a GitHub repository.

## Status
The original photographs and portrait have not been provided. They must be added before submission. The website has not been published or committed to GitHub.
