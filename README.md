# PDF Booklet Converter

A lightweight, client-side web tool that converts standard PDFs into 2-up, double-sided US Letter booklet layouts—ready to print, fold in half, and staple.

All PDF processing happens locally in the browser using [`pdf-lib`](https://pdf-lib.js.org/), so uploaded files never leave your device.

## Features

- **100% Client-Side:** No backend server, no uploads, and no file storage required.
- **Automatic Imposition:** Pads page counts to the nearest multiple of 4 and arranges front/back pairs in booklet order using a two-pointer layout.
- **US Letter Landscape Output:** Scales and centers two source pages side-by-side onto each 792 × 612 pt landscape sheet.
- **Instant Download:** Generates a downloadable `-booklet.pdf` file directly in the browser.
- **Zero Build Step:** Single standalone HTML file powered by a CDN script.

## Usage

1. Download or clone the HTML file.
2. Open `booklet.html` directly in any modern web browser (no local server required).
3. Click **Choose File** and select a PDF document.
4. Click **Create Booklet PDF** to generate and download `<filename>-booklet.pdf`.

## Printing Instructions

To keep front and back pages right-side up when folded in half, use these printer settings:

- **Paper Size:** US Letter (8.5 × 11 in)
- **Orientation:** Landscape
- **Two-Sided / Duplex:** On — **Flip on Short Edge**

## Tech Stack

- **HTML5 & CSS3**
- **Vanilla JavaScript**
- **[pdf-lib](https://github.com/Hopding/pdf-lib) (`v1.17.1`)** via CDN

## Limitations

- Password-protected or encrypted PDFs must be unlocked before uploading.
- Output sheet size is currently fixed to US Letter (Landscape).
