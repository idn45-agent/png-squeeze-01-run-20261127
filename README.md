# png-squeeze

[![Node.js](https://img.shields.io/badge/node-22-green.svg)](https://nodejs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![make.fun bounty](https://img.shields.io/badge/make.fun-bounty-blue.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)

Squeeze 1280x720 RGBA screenshots into the smallest lossless PNG — entry for the
[make.fun bounty png-squeeze-01-run-20261127](https://make.fun/bounty/png-squeeze-01-run-20261127).

## How it works

`main.ts` (Node 22, standard library only, no dependencies, no network) reads
each `/input/<id>/image.png`, decodes it to RGBA, and writes the smallest exact
PNG it can find to `/output/<id>/image.png`:

- **Colour-type reduction** — palette (at most 256 colours, transparent entries
  first, ordered by count or by luminance), grey / grey+alpha, RGB / RGBA, with
  a `tRNS` key when every non-opaque pixel shares one transparent value.
- **Per-row filter choice** — fixed filters 0–4, minimum-sum, fewest-distinct-
  pairs, and per-row brute force (each trial deflated at level 6 after the
  32 KiB written before it), screened by one zlib run at level 6.
- **Final deflate sweep** — the winning filtered data is written with the
  smallest zlib stream over levels 6 and 9, memLevels 8 and 9, and the default
  and filtered strategies (level 9 is not always smaller than level 6).

Only `IHDR` / `PLTE` / `tRNS` / `IDAT` / `IEND` chunks, bit depth 8, not
interlaced. Deterministic byte-for-byte: fixed work per instance, no clock,
no environment input. One run answers all 8 instances in ~14 s.

## Practice score

`grade-local` on the kit's practice set: **~705,000** (house baseline
fixed-paeth 1.0.0: 420,399), all 8 instances answered, byte-for-byte
reproducible across runs.

## Usage

```sh
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
