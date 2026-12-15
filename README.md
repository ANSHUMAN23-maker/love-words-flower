# The Language of Love (`love-words-flower`)

A 3D peony-rose made entirely of sentences that mean **"I love you"** in **117 languages**, each rendered in its own script with React Three Fiber and custom GLSL shaders.

> Based on the guide **Love Words Flower** by **Arpita Tech AI**.

## Controls

- Plays a 30-second scripted growth animation from a closed bud to full bloom above a glossy black mirror floor.
- Once complete, **drag** to orbit and **scroll** to zoom into the petals and read every sentence.
- Press **`R`** at any time to replay the growth animation.
- URL helpers: `?seek=18&pause` freezes the timeline at 18 seconds; `?view=radius,az,el,ty` overrides the camera view.

## Local Development

```bash
npm install
npm run dev
```

### Build

```bash
npm run build        # Standard dist/ build
npm run build:single # Self-contained single HTML file in dist-single/
```

### Rebuilding Subset Fonts (Optional)

Subset `.woff2` fonts and `src/fonts/manifest.json` are pre-built in `src/fonts/`. If you edit `src/utils/languageData.json`, follow Option B to regenerate them using `fonttools`, `brotli`, and `tools/build_fonts.py`.
