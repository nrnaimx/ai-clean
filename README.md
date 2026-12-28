# CleanMeta Pro (AI Clean) — Image Metadata Remover

> **CleanMeta Pro** is a free, client-side **PWA** that strips **EXIF/GPS, XMP, IPTC, PNG text chunks, and C2PA AI signatures** from JPG/PNG/WebP images **entirely in your browser — zero uploads**, with a lossless (no-recompression) claim.

[![Live App](https://img.shields.io/badge/Live%20App-nrnaim.com%2Faiclean-2ea44f?style=for-the-badge)](https://nrnaim.com/aiclean/) [![Project Page](https://img.shields.io/badge/Project%20Page-nrnaim.com-blue?style=for-the-badge)](https://www.nrnaim.com/projects/cleanmeta-pro)

![CleanMeta Pro](https://www.nrnaim.com/images/projects/cleanmeta-pro.webp)

| | |
|---|---|
| **Price** | Free |
| **Formats** | JPG · PNG · WebP (up to 15 MB) |
| **Processing** | 100% client-side — zero uploads |
| **Live** | https://nrnaim.com/aiclean/ |
| **Project page** | https://www.nrnaim.com/projects/cleanmeta-pro |

## About

Every photo carries hidden data — GPS coordinates, device details, timestamps, editing history, and increasingly C2PA provenance signatures on AI-generated images. **CleanMeta Pro** removes that metadata before you share, without sending your images to any server: files are parsed and cleaned locally in the browser.

## Features

- 🧹 **Byte-level metadata stripping** — EXIF/GPS, XMP, IPTC, PNG text chunks, and C2PA AI signatures removed at the file-structure level
- 🖼️ **No recompression** — image data is left untouched (lossless claim), so quality does not degrade
- 📦 **Single & batch processing** — files up to 15 MB, batch results downloadable as **ZIP**
- 🔍 **Metadata inspector** — see what is inside a file before/after cleaning
- 🔒 **Privacy by design** — zero uploads; everything happens on your device
- 📱 **Installable PWA** with offline use (as claimed)

## How to Use

1. Open **https://nrnaim.com/aiclean/** (or install the PWA).
2. Drop in a JPG, PNG, or WebP image (up to 15 MB), or add several for batch mode.
3. Inspect the detected metadata.
4. Clean the file(s) and download the result — or a ZIP for batches.
5. Share the cleaned image knowing location/device/AI-signature metadata has been stripped.

## Who It's For

Photographers protecting location privacy, AI creators managing C2PA provenance metadata in their workflow, and designers sharing client work without leaking device or editing details.

## Known Issue

The built-in demo/sample image may fail to load in some cases; cleaning your own uploaded images is unaffected.

## Tech Stack

JavaScript · PWA · Binary Parsing · EXIF/C2PA Handling · Tailwind CSS

Cover-stated stack: React 18 · Vite 6 · exifr · JSZip

## Links

- 🚀 **Live app:** https://nrnaim.com/aiclean/
- 📄 **Project page:** https://www.nrnaim.com/projects/cleanmeta-pro

---

Made by [Naim Rahman](https://www.nrnaim.com) · [GitHub @nrnaimx](https://github.com/nrnaimx)
