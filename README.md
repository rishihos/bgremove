# ClearBG

A responsive, browser-only background remover using Vite, vanilla JavaScript, Canvas and IMG.LY's ISNet model. No paid API key, account, Python server, or database is required.

## Run locally

Install Node.js 22 LTS or newer. Extract this folder, open a terminal inside it, then:

```sh
npm install
npm run dev
```

Open the localhost URL printed by Vite (usually http://localhost:5173). On first use, the browser downloads the model and runtime files from IMG.LY's CDN; this can take time and requires internet access. Images are processed locally, not sent to a removal API. A recent Chrome/Edge browser is recommended. Mobile devices with limited memory may struggle with large images.

## Use

Upload, drag and drop, or paste a JPG/PNG/WebP image. Removal starts automatically. Switch between original and result, pick transparent or a preset color, use the custom color picker or six-digit HEX field, then download a PNG at original pixel dimensions. Limits: 25 MB and 40 megapixels. Accuracy depends on the image; complex edges may be imperfect.

## Deploy

```sh
npm run build
npm run preview
```

Publish the `dist` directory to a static HTTPS host. Use the default root path or configure Vite's base for a subdirectory. Ensure the IMG.LY asset CDN is reachable. Production users may prefer self-hosting the model files (see upstream instructions) and configuring COOP/COEP headers where appropriate for WASM performance.

## Flow

Upload -> local decode -> AI foreground segmentation -> transparent PNG -> canvas composites selected color -> PNG download.

## Dependencies and licensing

- https://github.com/imgly/background-removal-js — AGPL-licensed background removal engine; comply with its terms when distributing/deploying or obtain an alternative license from IMG.LY. See upstream documentation for model/runtime assets and licensing.
- https://www.npmjs.com/package/@imgly/background-removal — API documentation.

## Verification

JavaScript syntax checked. Dependency installation, model execution and real-browser visual testing require a network-enabled environment and are not verified in this delivery.
