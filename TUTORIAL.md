# Tutorial: your first `.lok` file

This walks through encoding a tiny animation to `.lok` and decoding it back,
using only a browser (no build tools, no install). Takes about 5 minutes.

## 1. Set up a page

Create `index.html` next to `src/lokFormat.js`:

```html
<!doctype html>
<script type="module">
  import { encodeLok, decodeLok } from "./src/lokFormat.js";
  // code from the next steps goes here
</script>
```

Open it with any local static server (e.g. `npx serve .` or `python3 -m http.server`)
— `CompressionStream` and ES modules both require a real HTTP origin, not `file://`.

## 2. Make some frames

`.lok` takes an array of same-size `HTMLCanvasElement`s (or `ImageData`). Here
we draw four frames of a circle moving across the canvas:

```js
const W = 200, H = 200, N = 4;
const frames = [];
for (let f = 0; f < N; f++) {
  const c = document.createElement("canvas");
  c.width = W; c.height = H;
  const ctx = c.getContext("2d");
  ctx.fillStyle = "#F2EDE2"; ctx.fillRect(0, 0, W, H);   // paper
  ctx.fillStyle = "#FF5DA2";                               // ink
  ctx.beginPath();
  ctx.arc(30 + f * 40, 100, 20, 0, Math.PI * 2);
  ctx.fill();
  frames.push(c);
}
```

## 3. Encode

```js
const blob = await encodeLok(frames, {
  title: "my first flip",
  paceMs: frames.map(() => 140), // ms per frame
  loop: true,
});
console.log("Encoded", blob.size, "bytes");
```

`blob` is a real `.zip`-compatible `Blob`. You can download it immediately:

```js
const a = document.createElement("a");
a.href = URL.createObjectURL(blob);
a.download = "my-flip.lok";
a.click();
```

Try opening `my-flip.lok` with any archive tool (7-Zip, macOS Archive Utility,
`unzip` on Linux) — you'll see `manifest.json`, `preview.png`, and
`data.lokflip`. Open `preview.png` directly — it's a normal PNG.

## 4. Decode

```js
const { meta, frames: dataUrls } = await decodeLok(blob);
console.log(meta.width, meta.height, meta.frameCount, meta.paceMs);

// dataUrls is an array of "data:image/png;base64,..." strings, one per frame
const img = document.createElement("img");
img.src = dataUrls[0];
document.body.appendChild(img);
```

## 5. Play it back

A minimal flipbook player:

```js
let i = 0;
const img = document.querySelector("img");
setInterval(() => {
  i = (i + 1) % dataUrls.length;
  img.src = dataUrls[i];
}, meta.paceMs[i] || 140);
```

## What next?

- Read [SPEC.md](SPEC.md) to understand exactly what's inside `data.lokflip`
  and why it's small (shared palette + delta/RLE + deflate).
- See [examples/roundtrip.html](examples/roundtrip.html) for a complete,
  runnable version of everything above, plus a size comparison against a
  naive PNG-per-frame baseline.
- If you're implementing a reader/writer in another language, the ZIP
  container and CRC32 are both well-documented standard algorithms — the only
  format-specific work is the `data.lokflip` codec described in SPEC.md.
