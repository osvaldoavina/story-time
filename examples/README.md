Examples - Framework demos

Open these files in a modern browser (Chrome/Firefox). They are CDN-based and do not require installing packages.

Files:
- svg-gsap.html  — SVG.js + GSAP: vector graphics + professional animation
- fabric-demo.html — Fabric.js: interactive canvas objects
- rough-demo.html — Rough.js: hand-drawn style illustrations
- threejs-demo.html — Three.js: simple 3D scene
- lottie-demo.html — Lottie: After Effects exported animations

How to run:
- From your system, open the `examples/*.html` files directly in a browser OR
- Start a local web server at the `story-time` folder and navigate to `/examples/svg-gsap.html` etc.

Quick local server (Python 3):

```bash
python3 -m http.server 8080
# then open http://localhost:8080/examples/svg-gsap.html
```

Notes:
- These demos use CDNs so an internet connection is required to fetch the libraries.
- Replace sample assets (Lottie JSON, custom SVGs) with your own for production.
