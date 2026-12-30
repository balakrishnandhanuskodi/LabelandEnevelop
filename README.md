# Label & Envelope PDFs — Entrainment 26

Turns a guest list (Excel or CSV) into two print-ready PDFs:

| Output | Layout |
|---|---|
| `<file>_labels.pdf` | A4, **12 labels per page** (2 × 6, 105 × 49.5 mm) |
| `<file>_envelopes.pdf` | **Standard envelope** — one page per guest, DL 220 × 110 mm, content packed into the top-right corner (about 2 mm from the right edge, 1 mm from the top) |
| `<file>_envelopes_leonia.pdf` | **Leonia envelope** — DL page 220 × 110 mm (same as Standard); same layout, but the 4.5 cm green band at the top is left blank: content starts 1.5 mm below it (46.5 mm from the top), 2 mm from the right edge |

Each label and envelope: global sequence, QR code and block sequence stacked on the left (2 mm apart); name, `Resort - Building` and `X - Room # Y` (floor, then room) on the right, starting level with the sequence number. The event title is off by default (`print_event_title` in `config.json`, or the tick box in the web app).

## Web app (no install)

Open `web/index.html` in a browser (double-click works), or host it:

- **Netlify:** connect this repo — `netlify.toml` publishes the `web/` folder, no build step. Or drag the `web` folder onto Netlify Drop.
- Upload the Excel/CSV → check the column mapping → **Labels PDF** / **Envelopes PDF**.
- Sizes and positions are under *Sizes & positions*; they're remembered in that browser.
- The guest list never leaves the browser — PDFs are built on the device.

To change the web app, edit `webapp/index.template.html`, then run `python webapp/build.py` (it embeds the fonts into `web/index.html`).

## Windows desktop app

The same tool as an installable Windows program (`desktop/`, built with Electron):

- **Download:** GitHub → *Releases* → **Print Studio (Windows)** → `PrintStudio-Setup-x.y.z.exe` (installer, adds Start-menu and desktop shortcuts) or `PrintStudio-Portable-x.y.z.exe` (no install). Windows may say "Windows protected your PC" because the app isn't code-signed: *More info → Run anyway*.
- **Works offline:** the Excel, PDF and QR libraries are bundled. Only the QR image download needs internet.
- **QR images download directly:** no proxy or "Add QR image files…" step needed (the browser's cross-site block doesn't apply).
- **Save as…:** each PDF asks where to save (Documents by default), then offers *Open PDF* / *Show in folder*.
- Sizes & positions are remembered on that computer, as in the browser.

- **Tools menu:** *Entrainment Labels & Envelopes* (Ctrl+1) and **HDB/MSD Labels** (Ctrl+2): room, T-shirt and name labels on Label 30 sheets (3 × 10, 66.5 × 27.5 mm). **Courier Labels** (Ctrl+3): NovaJet 12L sheets (100 × 44 mm, 12 per A4). **Cheque Filler** (Ctrl+4): IDBI CTS-2010 cheques. All four pages share the same header (Ratria mark, tool tabs). In HDB/MSD, **Print Labels** opens the print dialog already set to A4 with no margins; pick your printer, or *Microsoft Print to PDF* to save a PDF.

**Updating it:** change the web app as usual (`webapp/index.template.html` → `python webapp/build.py`), then raise `version` in `desktop/package.json` and push. The *Windows app* GitHub Action builds both `.exe` files and attaches them to the release `desktop-v<version>` (pushing without changing the version replaces that release's files).

To run or build it yourself (Node 22): `cd desktop && npm install && npm start` (opens the app) or `npm run dist:win` on Windows (`.exe` files in `desktop/dist/`).

## HDB/MSD labels (Label 30 sheets)

Label types: **T-Shirt**, **T-Shirt & Jacket** (Name / Gender / T-Shirt (size) · Jacket (size); a blank or "No" size is left out; on-screen size counts after Generate), **Room Allocation** and **Name**.

`hdb-msd/hdb_msd_v10.html` is a standalone page (open it in Chrome) and is also in the desktop app under *Tools → HDB/MSD Labels*. `v9c` is kept for reference: its margins added up to more than A4, which made the printout drift row by row.

**Printing so it lines up (tested):**
1. Click **Print Labels**. In the print dialog, pick the printer, or save a PDF first (*Microsoft Print to PDF* on Windows, *PDF → Save as PDF* on Mac, *Save as PDF* in Chrome). Use A4, margins None and scale 100%.
2. Open the PDF in **Adobe Acrobat Reader** → Print → *Page Sizing & Handling*: **Size → Actual size**, tick **Choose paper source by PDF page size**, Orientation **Auto**.
3. The preview should read *8.27 x 11.69 Inches* (A4).

Don't print straight from Safari: it adds its own margins, which crops the top row and puts a blank page after every sheet. To fine-tune, use **Print Alignment Test** and change Row Gap by (drift at the last row ÷ 9).

`python webapp/build.py` also copies it to `web/hdb-msd.html` (website), and `desktop/prepare.js` bundles it into the app. To use a new version, add it under `hdb-msd/` and change `HDB_FILE` in both scripts.

## Courier labels (NovaJet 12L)

`courier/courier_labels.html` prints addresses on NovaJet Multipurpose 12L sheets (100 × 44 mm, 2 across × 6 down, A4). Import an Excel/CSV file with **Name, Address line 1, Address line 2, Address line 3, City, Pincode, Phone**; *Download sample Excel* gives a ready template. Columns are matched from their headings and can be changed. Options: "To," line, city–pincode on one line, "Ph:" prefix, text size, copies per address, **start at label #** (to use up a part-used sheet), and an optional From (sender) line. Long addresses shrink to fit. Sheet layout defaults to the NovaJet 12L as measured: 9 mm top, 4 mm left, 2 mm column gap, 3 mm row gap (rounded labels with gaps). *Print Alignment Test* prints numbered outlines only; print it on plain paper and hold it behind a label sheet. Adjust under *Fine-tune alignment* (saved on the computer). Print the same way as HDB/MSD (A4, no margins, Actual size).

## Cheque filler (IDBI CTS-2010)

`cheque/cheque_filler.html` fills date, payee, amount in words and figures on a 202.1 × 93.1 mm IDBI leaf, with feed modes, calibration and a test print. The cheque picture is for the on-screen preview only: it shows *ACCOUNT HOLDER NAME* and a *SAMPLE* mark and is never printed.

## Command line (Python)

```bash
pip install reportlab qrcode openpyxl
python generate.py guests.xlsx                # PDFs go to ./output
python generate.py guests.xlsx --guides       # adds label outlines for a test print
python generate.py guests.xlsx --qr-images ./qr_jpegs   # use QR images already on disk
python generate.py guests.xlsx --envelopes leonia       # only the Leonia envelopes (default: all types)
python generate.py guests.xlsx --copies 4               # 4 labels per guest, QR on the first only
python generate.py guests.xlsx --copies 5               # 5 labels per guest, QR on the first only
python generate.py guests.xlsx --copies 3               # 3 labels per guest, no QR on any
```

Expected columns (auto-detected, case-insensitive): `Global Sequence`, `Block Sequence`, `Name`, `QR URL` (or `QR`, `URL`, `Link`…), `Resort`, `Building`, `Floor`, `Room #`.

**QR code — original image, as is:** when the QR column holds links to images (e.g. `https://…cloudfront.net/…/15335_….jpeg`), each image is downloaded and placed on the label/envelope **unchanged** (the JPEG is embedded byte-for-byte; no new QR is generated). If an image can't be downloaded, the label shows a dashed "QR image missing" box and you're warned before the PDF is built.
- Web app on Netlify: images are fetched through the site's own `/qrimg/` proxy (`netlify.toml`), so the browser isn't blocked.
- Web app opened as a local file: if the image host blocks the download, click **Add QR image files…** and pick the downloaded images — matched to rows by file name.
- Python: images are downloaded and cached in `.qr_cache/`, or pass `--qr-images FOLDER` to use files you already have.

If the QR column holds plain text (not image links), a QR containing exactly that text is generated instead. `qr_mode` in `config.json` (`auto` / `image` / `text`) or the "QR code on the label" menu in the web app overrides the choice.

Only `Name` is required. Alternative header names are listed in `config.json → columns`.

## Adjusting to your label stock / envelope

Everything is in `config.json`:

- `labels` — `copies`: labels per guest — `1` (with QR), `4` or `5` (QR on the first copy only) or `3` (no QR on any copy). Labels without a QR keep every other detail, centred horizontally and vertically. page size, columns/rows, label width/height, top/left margins, gaps between labels, padding, `stack_gap_mm` (space between number, QR and code), QR size, font sizes.
- `envelope` — envelope width/height (e.g. C5 = 229 × 162, C6 = 162 × 114, #10 = 241 × 105); `print_area` sets the only box that is printed (`right_mm`, `top_mm` = gap from the envelope's right/top edges, `width_mm`, `height_mm`); `anchor: "top-right"` packs the content into that corner; plus QR size and font sizes.
- `envelope_types` — extra envelope types, each listing only what differs from the standard `envelope` (e.g. `leonia` → `print_area.top_mm: 46.5`). Each type gets its own PDF and its own button/tab in the web app.
- `qr_mode` — `auto` (image links → embed the images as is), `image` or `text`.
- `qr_pattern` — only used when there's no QR column: builds the QR text from `{Column Name}` placeholders.
- `event_title` / `print_event_title` — the event name, and whether to print it on labels and envelopes (off by default).

## Printing

- Print at **Actual size / 100 %** — turn off "Fit to page" / "Fit to printable area". Scaling shrinks everything toward the centre, so envelope text lands well inside the corner.
- Do a first sheet on plain paper with `--guides`, hold it against the label sheet (or an envelope) to check alignment, then adjust `margin_top_mm` / `margin_left_mm` (labels) or `print_area` (envelopes) if needed.
- Envelopes: set the printer's paper size to the envelope size and feed per the printer's envelope guide.

## Files

- `generate.py` — the generator
- `calibrate.py` — prints a millimetre ruler sheet to measure where the printer places things on an envelope
- `config.json` — sizes, fonts, columns, QR pattern
- `fonts/` — Caladea (metric-compatible with Cambria, Apache 2.0)
- `sample/` — made-up sample data, stand-in QR images (`sample/qr_images/`) and the output PDFs
- `web/index.html` — the web app (built file, deploy this)
- `webapp/` — web app source template + build script
- `netlify.toml` — Netlify settings
- `legacy/label-printing-portal-fixed.html` — the original browser-based portal
