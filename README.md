# Wattoo PVC Door & Windows

Digital business card and one-page website, in English and Urdu.

Live address, once GitHub Pages is on: https://fahizabbasi01.github.io/door/

## Turn on GitHub Pages

Settings > Pages > Source: "Deploy from a branch" > Branch: `main`, folder `/ (root)` > Save.

## Files

- `index.html`: the whole page (text, styles and script)
- `img/`: logo, door photos, contact QR code and the link preview picture
- `w/`: 21 window, frame and door photos, `01.jpg` to `21.jpg` (doors also have a small copy such as `14t.jpg`); captions are the `photos` list in `index.html`
- `d/`: the 79 catalogue doors, `01.jpg` to `79.jpg`, in catalogue page order

## Common changes

All of these are in `index.html`.

- Phone number: search for `6549434`. It appears in links and in text. `img/qr.svg` also holds the number, so make a new QR code if it changes.
- Article numbers and styles: the `doors` list, one entry per picture in `d/`.
- Showroom doors: the `best` list of article numbers.
- Urdu text: the `data-ur` attribute beside each English text.

The door designs in `d/` come from the AB Mughal Doors catalogue and carry its watermark.
