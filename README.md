# slean-cdn

Prebuilt Lean libraries for [slean](https://github.com/vjeux/slean), a Lean 4 toolchain
written in Rust.

Each release of this repository is a *channel*, named `v<Lean version>-f<format>.<layout>`
(for example `v4.36.0-f6.2`), and holds:

- `index.json`, the channel's index. For each project (for example `mathlib@v4.36.0`) it names
  the object holding the project's modules, with its size and SHA-256 digest, the revisions of
  the Lean packages it was built from, and the store it is a delta over, if any.
- `<sha256>.slean`, an object: one slean value store holding every module of the project,
  content-addressed and immutable. A delta holds only what the toolchain's own Lean core
  (`lib/lean/slean-core.slean`) does not.
- `<sha256>.lake.tar.zst`, the project's Lake files (traces, hashes, `.ilean` files), so that
  `lake build` replays the modules instead of building them again.

A client picks the object for the revisions its workspace's `lake-manifest.json` pins, checks
its digest, writes its modules into each package's build directory, and builds only what is
left. In the slean repository, `cargo xtask cdn get` does this.

Nothing is ever replaced: a new build is a new object, and a new format is a new channel.
Nothing here is executable code.
