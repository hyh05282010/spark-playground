# SPARK / Neural Field

A responsive, cinematic 3D Gaussian Splatting playground powered by [Spark](https://github.com/sparkjsdev/spark) and Three.js.

## Preview with GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then Save.
4. After the deployment finishes, open: https://hyh05282010.github.io/spark-playground/

## Features

- Spark 2.5 Gaussian Splatting renderer
- Interactive orbit, zoom and touch gestures
- Auto-rotation toggle and re-center control
- Responsive sci-fi HUD
- Official sample butterfly SPZ asset

## Run locally

Serve this folder over HTTP (ES modules do not work reliably from a file:// URL):

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Stack

- Three.js 0.180.0
- @sparkjsdev/spark 2.5.0 via official CDN import map
- OrbitControls

An internet connection is required to load the Spark module and sample SPZ asset.
