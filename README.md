# .lok — the LokFlip animation format

*.Lok is a universal file type for animation.*

`.lok` is a small, open, self-describing file format for short frame-by-frame
animations ("flips"). It was created for [LokBook](https://lok-book.vercel.app),
a hand-drawn animation social app, and is open-sourced here so anyone can read,
write, or build tools around it.

**The core idea:** a `.lok` file is a real ZIP archive with a plain PNG preview
inside it. That means it opens *everywhere* — any OS, any zip tool, any image
viewer shows something useful — even in an application that has never heard of
LokFlip. Apps that *do* implement the codec get the full animation at roughly
a tenth the size of a naive PNG-per-frame stack.

- 📄 **[SPEC.md](SPEC.md)** — the full format specification (start here if you're implementing a reader/writer)
- 🎓 **[TUTORIAL.md](TUTORIAL.md)** — encode and decode your first `.lok` file in ~5 minutes
- 💻 **[src/lokFormat.js](src/lokFormat.js)** — reference implementation (JavaScript, runs in any modern browser or Node 18+)
- 🧪 **[examples/](examples/)** — a runnable round-trip example

## Quick look

```js
import { encodeLok, decodeLok } from "./src/lokFormat.js";

// frames: an array of same-size HTMLCanvasElement (or ImageData)
const blob = await encodeLok(frames, { title: "my flip", paceMs: frames.map(() => 140) });

// later, anywhere:
const { meta, frames: dataUrls } = await decodeLok(blob);
```

No dependencies. Uses only standard Web Platform APIs (`CompressionStream`,
`Canvas`, `Blob`) — no build step required to use the reference implementation
as-is.

## Why not just PNG/GIF/WebP frame stacks?

Those are all great *pixel* formats — LokFlip isn't replacing them, it's a
*container* built specifically for short, small-palette, hand-drawn animation
sequences, where:
- most of the canvas doesn't change frame-to-frame (delta+RLE captures that for free),
- the color palette is small and consistent across the whole flip (shared-palette indexing beats per-frame full-color storage),
- you still want a plain-image fallback so the file is never a black box.

See [SPEC.md](SPEC.md) for the full rationale and the exact binary layout.

## Ownership & license

The `.lok` file extension, the "LokFlip" format name, and this specification
are maintained and owned by **LokServices** (the team behind LokBook). The
**specification and this reference implementation are open source under the
MIT License** (see [LICENSE](LICENSE)) — anyone may implement readers/writers,
ship `.lok` support in their own tools, or fork this repo. Attribution
("LokFlip format by LokServices") is appreciated but not required by the
license. If you build something on `.lok`, we'd genuinely love to hear about
it — open an issue or a PR.

## Status

**v1**, used in production by LokBook. The format is versioned
(`manifest.version`) specifically so it can evolve without breaking existing
files or readers — see the versioning section in [SPEC.md](SPEC.md).
