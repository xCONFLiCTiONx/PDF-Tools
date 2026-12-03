<img src="icons/icon128.png" width="64" align="left" style="margin-right: 20px; border-radius: 10px;">

# Local PDF Tools

**Local PDF Tools is a privacy-first Chrome extension that lets you merge, split, reorder, rotate, compress, and convert PDFs and images 100% locally in your browser.**

Instead of uploading tax returns, contracts, IDs, or personal scans to cloud PDF websites with file-size limits and paywalls, Local PDF Tools runs Mozilla's PDF.js and `pdf-lib` entirely inside a local Manifest V3 dashboard so sensitive documents never leave your device.

---

## Why Local PDF Tools?

- **Online PDF websites upload your private files** — sending bank statements, legal forms, or scans to third-party servers creates unnecessary privacy risk.
- **Freemium web tools throttle and watermark** — daily task caps, size limits, and login nags interrupt quick document edits.
- **Desktop PDF suites are bloated and expensive** — you shouldn't need a heavy subscription just to reorder, rotate, or merge a few pages.
- **Local PDF Tools runs right inside Chrome** — giving you a visual drag-and-drop page studio powered by client-side PDF.js and `pdf-lib`, with zero uploads and zero limits.

---

## Key Features

- **Unified PDF & Image Workspace** — Drag and drop PDF, PNG, JPG, and WebP files together into one visual workspace to combine documents and images seamlessly.
- **Visual 2D Page Grid** — Rearrange pages effortlessly with drag-and-drop thumbnails, rotate individual pages in 90-degree increments, and delete unwanted pages before exporting.
- **Merge, Split & Compress PDFs** — Combine selected pages into a single custom-named PDF with optional object stream compression to keep file sizes lean.
- **High-Quality PNG Page Export** — Convert every page in your workspace into crisp PNG images directly in the browser.
- **Live Full-Document & Page Previews** — Zoom into individual pages or preview the complete merged PDF before saving to disk.
- **Manifest V3 Offline Architecture** — Runs completely client-side with minimal extension permissions (`activeTab` only) and no remote server dependencies.

---

## How It Works

1. **Open the Dashboard & Load Files** — Click the Local PDF Tools toolbar icon and drag and drop any mix of PDF, PNG, JPG, or WebP files onto the dropzone.
2. **Organize Visually** — Drag page thumbnails into the exact order you want, rotate sideways scans in 90° steps, and remove unneeded pages.
3. **Configure & Preview** — Set your output filename, toggle PDF object stream compression, and click **Preview PDF** to inspect the final result.
4. **Export Locally** — Click **Merge & Export** to download your combined PDF or **Export All as Images** to save every page as PNG.

---

## Privacy & Security

- **Zero Server Uploads** — Every PDF parse, render, merge, rotation, and image export executes strictly inside your browser's local memory.
- **Works Completely Offline** — Bundled `pdf.mjs`, `pdf.worker.mjs`, and `pdf-lib.mjs` mean no external API calls are ever needed.
- **Minimal Permissions** — Requests only `activeTab` in Manifest V3 with a strict Content Security Policy.
- **Open & Auditable** — Licensed under GPL-3.0 with full third-party library notices in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

---

## How It Compares

| Capability | Online PDF Websites | Local PDF Tools |
|---|---|---|
| **Document Privacy** | Files uploaded to third-party cloud servers | 100% local in-browser processing; zero uploads |
| **Usage Limits & Paywalls** | Daily file caps, size limits, watermarks | Unlimited merges, splits, rotations, and exports |
| **Mixed Formats** | Separate tools for Image-to-PDF and Merge | Unified PDF + PNG/JPG/WebP drag-and-drop grid |
| **Offline Availability** | Requires active internet connection | Works offline anytime inside Chrome |

---

## Installation (Developer Mode)

1. Download or clone this repository.
2. Navigate to `chrome://extensions/` in Google Chrome.
3. Enable **Developer mode** (top-right toggle).
4. Click **Load unpacked** and select the project root folder.

## Build Package

To package the extension for distribution:

```powershell
.\.build.ps1
```

## How to Use

1. **Load Files**: Drag and drop PDF or Image files onto the dashboard.
2. **Organize**: Use the visual grid to drag and reorder thumbnails. Use hover actions to rotate or delete.
3. **Configure**: Set your filename and toggle compression in the control panel.
4. **Preview**: Click **Preview PDF** to verify your changes.
5. **Generate**: Click **Merge & Export** or **Export All as Images** to save your work.

## Credits & Libraries

- **[PDF.js](https://github.com/mozilla/pdf.js)** (Mozilla): High-performance PDF rendering.
- **[pdf-lib](https://github.com/Hopding/pdf-lib)**: Powerful PDF creation and modification.
- **[Plus Jakarta Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans)**: Modern UI typography.

## License

Licensed under the **GNU General Public License v3.0**. See [LICENSE](LICENSE) and [PRIVACY.md](PRIVACY.md) for details.
