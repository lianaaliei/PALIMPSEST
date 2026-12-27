# PALIMPSEST — Historical Text Reconstruction Lab

PALIMPSEST is a browser-based lab for digitizing historical manuscripts and reading damaged text. It recovers faded and overwritten writing with spectral image processing, transcribes pages with OCR, and shows a confidence score for every word and every reconstruction.

## Features

### Image recovery
- **9 spectral views**: Natural, Gray, Red, Green, Blue, Ink separation, Pseudocolor, and the 2nd and 3rd principal components of the colour channels. These pull hidden undertext out of a single colour photograph.
- **Restoration filters**: background flattening (removes stains, foxing and uneven light), auto levels, brightness, contrast, gamma, local contrast, sharpening, median denoising and invert
- **Binarizing**: Otsu, adaptive (Sauvola-style) with adjustable sensitivity, or a manual threshold
- **Geometry**: rotation, automatic deskew, 90° turns and region selection
- **6 presets**: Clean scan, Faded ink, Stains & foxing, Hidden undertext, OCR ready, Pseudocolor
- **Viewer**: zoom, pan, pinch, a before/after comparison slider, a magnifier lens and a live histogram

### Reading
- OCR in **13 scripts and languages**: English, Middle English, Latin, Ancient Greek, Greek, German, German Fraktur, French, Italian, Arabic, Persian, Hebrew and Syriac. Mixed pages can use two at once.
- Layout modes (Auto, Column, Block, Sparse), with a choice to read from the enhanced or the original image
- Every word is drawn on the page, coloured by confidence

### Reconstruction and confidence
- Word and letter-level confidence, an adjustable flag threshold and a confidence histogram
- **Reconstruction confidence** for the whole page: confirmed words count as 100%, restored words use their fit score and lost words count as 0%
- For each damaged word, ranked possible readings come from the document's own confident vocabulary, an English dictionary (Datamuse) and a Latin lexicon. Each reading is scored by how well it matches the letters that survive.
- Confirm, edit, restore, mark as uncertain or mark as lost, with keyboard-friendly navigation between flagged words

### Export
- Plain text
- **Leiden convention** text: `[restored]`, underdotted uncertain letters and `[---]` for losses
- **TEI XML** with `supplied`, `unclear` and `gap` elements and certainty levels
- JSON with every word's text, confidence, status and position
- The enhanced image as a PNG, plus a printable report

### Archive and projects
- **Live manuscript archive** from Wikimedia Commons: palimpsests, the Archimedes Palimpsest, Codex Ephraemi, Syriac Sinaiticus, Codex Sinaiticus, the Dead Sea Scrolls, the Gutenberg Bible, the Book of Kells, the Voynich manuscript and Magna Carta, plus free search. Any image opens in the lab with its credit.
- **Manuscript of the day** on the overview page
- Two built-in samples (a water-damaged letter and a palimpsest leaf) that work offline
- Projects (image, settings and transcription) are saved in the browser's IndexedDB on this device

## Auto-update, nothing to maintain

- The OCR engine loads from jsDelivr pinned to major version 5, so bug-fix releases arrive automatically without breaking changes. Script models download once and are cached by the browser.
- Archive collections refresh every 24 hours. Searches and dictionary lookups are cached and reused offline.
- No backend, no API keys and no build step

## Privacy

Images are processed entirely in the browser and are never uploaded. Only archive images, dictionary lookups and the OCR engine files are fetched from public services.

## Run it

```bash
# open index.html directly, or serve the folder:
python -m http.server 8000
# then visit http://localhost:8000
```

Deploy anywhere static: GitHub Pages, Netlify, Vercel or Cloudflare Pages.

## Tips

- Use Ink or Pseudocolor to look for undertext, and Blue for faded brown ink.
- Select one column before reading for the best OCR results.
- Start with the OCR ready preset, then adjust Sensitivity.

## Credits

- OCR: [Tesseract.js](https://github.com/naptha/tesseract.js) (Apache-2.0)
- Archive images: [Wikimedia Commons](https://commons.wikimedia.org), with the license shown for each file
- English word lists: [Datamuse API](https://www.datamuse.com/api/)

## License

MIT
