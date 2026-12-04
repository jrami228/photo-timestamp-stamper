# Photo Timestamp Stamper

Browser-based tool to bulk upload photos, extract EXIF date/time metadata, and stamp it near the bottom-right of each image.

## Features
- Drag-and-drop or multi-file upload
- Automatic EXIF timestamp extraction (DateTimeOriginal preferred)
- Live previews with stamp applied
- Per-photo metadata selection or custom text
- Custom text appears **above** the timestamp (ignored if blank)
- Sequential "Photo #" labels with automatic renumbering on delete
- Per-photo delete button
- Bulk ZIP download of full-resolution stamped images (original format preserved)

## Usage
Open `index.html` in a modern browser (or use the GitHub Pages site). Everything runs client-side.

Libraries load from CDN (EXIF.js, JSZip, FileSaver).

## GitHub Pages
Once Pages is enabled (Settings → Pages → Deploy from branch → main / root), the app will be available at:
https://jrami228.github.io/photo-timestamp-stamper/
