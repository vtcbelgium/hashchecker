# HashChecker

Client-side SHA-256 and SHA-512 checksum verifier using hardware-accelerated WebCrypto in the browser.

**Live:** [https://hashchecker.othrys.be](https://hashchecker.othrys.be)

## How it works

HashChecker runs 100% in your browser. Checksums are computed on your device with zero uploads, no account required, and zero tracking cookies.

## Run locally

```bash
npm install
npm run dev
```

Use the URL printed by the dev server. For a production build:

```bash
npm run build
npm run preview
```