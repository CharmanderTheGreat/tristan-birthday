# Tristan Birthday Web

A single-page interactive birthday webpage designed with an academic journal aesthetic and deployed via GitHub Pages. All personal content and media assets are bundled and encrypted client-side so that sensitive files remain private in the public repository.

## Features

- **Encrypted Content:** Client-side encrypted page bundle to keep personal media and messages private.
- **Journal Letter:** Styled as a lined notebook entry with a personal message.
- **Photo Album:** Displays four curated snapshots in a polaroid layout.
- **Digital Bouquet:** Features a pink lily arrangement paired with a dedication quote.
- **Interactive Cake and Candle:** Includes a virtual candle overlaid on the cake image, paired with Web Audio API music box playback and microphone blow detection via the Web Audio analyser.
- **Confetti Cannon:** Full-screen particle animation triggered upon unlocking, blowing out the candle, or clicking the confetti control.

## Tech Stack

- **Frontend:** HTML5, CSS3, Vanilla JavaScript
- **Audio & Sensors:** Web Audio API, MediaDevices `getUserMedia` API
- **Security & Build:** Python 3 (SHA-256 XOR stream cipher and Base64 asset bundling)
- **Hosting:** GitHub Pages

## Project Structure

```text
tristan-birthday/
├── index.html          # Encrypted standalone production bundle
├── README.md           # Project documentation
└── .gitignore          # Excludes raw assets, source HTML, and build script
```

## Local Build Instructions

1. Place the unencrypted `index_2.html`, `encrypt_site.py`, and the `assets/` folder in the root directory.
2. Run the encryption script to inline all images as Base64 data URIs and encrypt the HTML payload:
   ```cmd
   python encrypt_site.py
   ```
3. Push the updated `index.html` to the `main` branch to deploy on GitHub Pages.
