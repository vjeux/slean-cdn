# slean-cdn

Prebuilt Lean libraries for [slean](https://github.com/vjeux/slean), a Lean 4 toolchain
written in Rust. slean's `lake build` uses them by default: it fetches the prebuilt Mathlib (and
its dependencies) that a workspace pins and builds only what is left. `SLEAN_CDN=0` or
`lake build --no-cdn` turns it off.

Each release of this repository is a *channel*, named `v<Lean version>-f<format>.<revision>`
(for example `v4.36.0-f6.4`). Its objects are deltas over the Lean core of the slean releases
that read it, so a slean release whose core changes reads a new channel:

| Channel | Read by | Value store layout |
|---|---|---|
| `v4.36.0-f6.4` | v4.36.0-slean.1.3.0, v4.36.0-slean.1.3.1 | 3 |
| `v4.36.0-f6.3` | v4.36.0-slean.1.2.0 | 3 |
| `v4.36.0-f6.2` | v4.36.0-slean.1.1.0 | 2 |

The next channel holds value store layout 4 (references as zstd token streams, zstd the only
codec); it is not published yet.

A channel holds:

- `index.json`, the channel's index. For each project (for example `mathlib@v4.36.0`) it names
  the object holding the project's modules, with its size and BLAKE3-256 digest, the revisions
  of the Lean packages it was built from, and the store it is a delta over.
- `<digest>.slean`, an object: one slean value store holding every module of the project,
  content-addressed and immutable. It is a delta: it holds only what the toolchain's own Lean
  core, `lib/lean/.store.slean`, does not.
- `<digest>.lake.tar.zst`, the project's Lake files (traces, hashes, `.ilean` files), so that
  `lake build` replays the modules instead of building them again.

A client picks the object for the revisions its workspace's `lake-manifest.json` pins and
checks its digest. It installs the object, unchanged, as the `lib/lean/.store.slean` of each
package it holds (a hard link to its cached copy), writes the Lake files, and fills slean's
region cache from it, so that `lean` maps the modules instead of decoding them. Nothing is
unpacked into `.olean` files, unless the build asks for `.olean` files (`lake build --olean` or
`SLEAN_OLEAN=1`).

Nothing is ever replaced: a new build is a new object, and a new Lean core or format is a new
channel. Nothing here is executable code.
