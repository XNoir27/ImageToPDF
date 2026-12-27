# ImageToPDF

A lightweight, 100% client-side Photo to PDF converter hosted on GitHub Pages. Images are processed locally in the browser—nothing is uploaded to a server.

**Live Demo:** https://xnoir27.github.io/ImageToPDF/

## Features

- **Formats:** Supports `.jpg`, `.jpeg`, `.png`, and `.webp` (flattened onto a white canvas so transparent images do not render black).
- **Page Modes:** A4 (Auto Rotate), A4 (Portrait), or Match Image Size.
- **Margins & Quality:** Adjustable page margins (None, Small, Medium) and JPEG quality slider (40%–100%).
- **Page Management:** Preview thumbnails, reorder left/right, rotate 90° per image, remove individual files, clear all, or batch sort (A–Z, Z–A, Reverse).
- **Memory-Safe Previews:** Uses `URL.createObjectURL` with cleanup on remove/clear.
- **PWA Ready:** Includes `manifest.json` and `favicon.svg` for home-screen installs on mobile.
- **Privacy & Security:** Self-hosted `jsPDF` (`./vendor/jspdf.umd.min.js`) with no analytics or tracking and a strict Content Security Policy (`connect-src 'none'`).

## Project Structure

```text
ImageToPDF/
├── index.html
├── manifest.json
├── favicon.svg
├── LICENSE
├── README.md
└── vendor/
    └── jspdf.umd.min.js
