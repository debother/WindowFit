# WindowFit

> Put the address where the window is.

**Live tool:** [windowfit.debother.com](https://windowfit.debother.com/)

WindowFit V0.2 is a focused, fully client-side A4 address-positioning and letter-composition utility for a supported German window-letter layout (DIN 5008 Type B window positioning). It runs entirely in your browser without accounts, backend servers, uploads, or tracking, and prints directly via the standard browser print dialog.

## Features

- **Address positioning:** A layout designed for German window envelopes (DIN 5008 Form B); actual printed alignment must be checked with the physical print gate below.
- **Sender line:** Optional return-address or reference line in the separate upper address zone.
- **Optional letter text:** Draft or paste your letter text, place/date, and subject directly into the layout.
- **Live A4 preview:** Scaled, multi-page screen preview of the layout and fold lines.
- **Bilingual interface:** Seamless switching between German (default) and English.
- **Local-first privacy:** Your address and letter data stay completely inside your browser.

## Physical geometry

The sole source of physical print dimensions is `src/geometry.ts`:

- **A4 paper:** 210 × 297 mm
- **Complete address field:** x = 20 mm, y = 45 mm, 85 × 45 mm
- **Additional / sender zone:** 85 × 17.7 mm (font size: 2.6 mm / 3.2 mm line height)
- **Recipient zone:** y = 62.7 mm, 85 × 27.3 mm, max. 6 lines
- **Text inset:** x = 25 mm (5 mm clearance from left field edge)
- **Letter body top margin (current implementation):** y = 103 mm, 2 mm above the first fold line at 105 mm
- **Fold lines:** y = 105 mm and 210 mm
- **Calibration line:** 100 mm

## Physical print gate

Automated tests cannot verify printer driver settings, browser scaling quirks, paper feed, or envelope fit. Physical print validation is still pending; the dimensions above describe the current code, not a verified print result.

1. Print the built-in **Test page** at **100% / Actual size**.
2. Measure the printed calibration reference line with a physical ruler — it must measure exactly **100 mm**.
3. Disable browser headers and footers in the print dialog.
4. Fold the sheet along the fold lines and verify that the address sits cleanly inside your physical envelope window.

## Development

```bash
npm install
npm run test
npm run lint
npm run build
```

For local inspection: `npm run preview -- --host 127.0.0.1`.

## Deployment

The live tool is deployed to GitHub Pages by GitHub Actions on pushes to `main`. The deployment depends on a successful test and build job.

## License

MIT License. Copyright (c) 2026 Florian Hoffarth.

---

Made by [debother.](https://debother.com/)
