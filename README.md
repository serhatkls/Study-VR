# Rainy Study v2 (WebXR)

A baked-lighting study for the Meta Quest 3 browser: wood panelling, shelves of books, a fire and rain on the window.

## Put it on GitHub Pages
1. Create a repository and upload everything in this folder (keep the `assets/` folder structure and the `.nojekyll` file).
2. Settings → Pages → Deploy from branch → `main` / root.
3. Open the Pages address in the Quest Browser and press **Enter VR**.

It is a static site, so any HTTPS host works. Opening `index.html` straight from disk will not work (browsers block the file loads); use a local server instead, e.g. `python3 -m http.server`.

## Controls
- Quest: left stick to walk, right stick left/right to snap-turn, right stick up/down for brightness.
- Desktop: drag to look, WASD/arrow keys to walk, + and − for brightness.

## Files
- `app.js` — the page code (three.js r170 bundled).
- `assets/study.glb` — the room (meshopt geometry, KTX2 textures).
- `assets/lightmaps.glb` — six baked lightmaps (sky / lamp / fire for two atlases, KTX2).
- `assets/exterior.glb`, `assets/pano.jpg` — the backyard view (panorama projected onto simple shapes).
- `assets/probe.png` — reflection probe. `assets/meta.json` — lighting balance and settings (edit `balance` / `exposure` to taste).
- `assets/audio/` — rain, fire and thunder loops (.ogg for Quest/Chrome, .m4a for Safari).

## Credits
- "Rain on Windows, Interior, A.wav" by InspectorJ, https://freesound.org/s/346642/, CC BY 4.0. Looped.
- "Thunder, Very Close, Rain, A.wav" by InspectorJ, https://freesound.org/s/360328/, CC BY 4.0. Filtered to sound distant.
- "Lit Fireplace" by lurpsis, https://freesound.org/s/444127/, CC0. Looped.
- Models, textures and the Lythwood Field HDRI from Poly Haven (https://polyhaven.com), CC0.
