# Lil Kham Birthday Website

A responsive, multi-page romantic birthday gift website built with plain HTML5, CSS3, and vanilla JavaScript.

## Pages

- `index.html` — Passcode/QR gate and birthday welcome
- `memories.html` — 2-photo Polaroid memory gallery with lightbox
- `letter.html` — Interactive love letter envelope
- `surprise.html` — Interactive birthday cake, candles, confetti, and final message
- `css/styles.css` — Shared pink romantic theme
- `js/app.js` — Gate/unlock logic, QR modal, music persistence, and animations

## Add your files

Put your images here:

```text
assets/images/photo1.jpg
assets/images/photo2.jpg
```

Put your song here:

```text
assets/music/our-song.mp3
```

## Current customization

- Name: `Lil Kham`
- Passcode: `LilKham21.12`
- Unlock link: `index.html?unlock=birthday2026`
- Photo memory notes and captions: `js/app.js` → `CONFIG.MEMORIES`
- First-page text: `index.html`
- Love letter text: `letter.html`
- Final cake message: `surprise.html`
- Signature: `[Your Name]` in `letter.html` and `surprise.html`

## How to change the passcode

Open `js/app.js` and edit:

```js
SECRET_PASSCODE: "LilKham21.12"
```

## How to run

Recommended: open the folder in VS Code and use Live Server.

Or run:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000/index.html
```

## Notes

- Inner pages redirect to `index.html` unless unlocked.
- Unlock state is saved in `sessionStorage`.
- Music state/time is saved in `sessionStorage` and resumes after the first play click.
- The QR image preview is generated online when the QR modal opens. The unlock link itself works offline.
