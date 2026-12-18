# TagLib-Wasm / TagLib: source and replacement instructions

Nocturne M3U Manager 2.4.0 includes the unmodified browser WebAssembly
backend from **TagLib-Wasm 2.5.0**. The WebAssembly file is distributed as a
separate file and is loaded at runtime by `taglib/taglib-wrapper.js`.

## Components and licenses

- TagLib-Wasm JavaScript/TypeScript wrapper: MIT; see `../taglib/LICENSE` and
  `../taglib/NOTICE`.
- TagLib code compiled into `../taglib/taglib-web.wasm`: LGPL-2.1-or-later,
  according to the upstream TagLib-Wasm 2.5.0 notice. The LGPL 2.1 text is
  included at `COPYING.LGPL`.
- Nocturne's own original code: MIT; see `../LICENSE`.

Nocturne does not claim ownership of TagLib-Wasm or TagLib.

## Corresponding source code

The corresponding source and build scripts for the distributed WebAssembly
backend are available from the exact upstream TagLib-Wasm 2.5.0 source revision:

- TagLib-Wasm release tag: https://github.com/CharlesWiltgen/TagLib-Wasm/tree/v2.5.0
- Resolved TagLib-Wasm source commit: `7de38afaf53cd2a826a4b1b3a96f6ac8b613746f`
- TagLib source submodule commit: `deadc2990767dfbda0701e0ab35fdeea653db08f`
- TagLib-Wasm build scripts: https://github.com/CharlesWiltgen/TagLib-Wasm/tree/7de38afaf53cd2a826a4b1b3a96f6ac8b613746f/build
- Upstream build prerequisites and instructions:
  https://github.com/CharlesWiltgen/TagLib-Wasm/blob/7de38afaf53cd2a826a4b1b3a96f6ac8b613746f/.github/CONTRIBUTING.md

Clone the exact source with its pinned submodules:

```sh
git clone --recurse-submodules --branch v2.5.0 \
  https://github.com/CharlesWiltgen/TagLib-Wasm.git
cd TagLib-Wasm
git checkout 7de38afaf53cd2a826a4b1b3a96f6ac8b613746f
git submodule update --init --recursive
```

The upstream project specifies Node.js 24+, pnpm 12+, Git with submodule
support, and the Emscripten SDK for the browser backend. WASI SDK 34 is only
needed for the separate WASI backend, which Nocturne does not bundle.

Build the browser backend using the upstream build instructions:

```sh
pnpm install
pnpm run build:wasm:emscripten
```

The resulting file is `build/taglib-web.wasm`.

## Replacing the library in Nocturne

Nocturne's wrapper loads `taglib-web.wasm` as a separate runtime resource using
a URL relative to `taglib/taglib-wrapper.js`. This keeps the WebAssembly module
replaceable without rebuilding or modifying Nocturne's application code.

To test a rebuilt or modified backend locally:

1. Keep a backup of the original `taglib/taglib-web.wasm`.
2. Copy your rebuilt `build/taglib-web.wasm` over
   `taglib/taglib-web.wasm` in the Nocturne distribution.
3. Keep the filename and relative location unchanged.
4. Run Nocturne from a local web server and test metadata reading and writing
   before distributing the modified build.

A replacement backend must remain compatible with the JavaScript wrapper's
expected WebAssembly interface. If you change the exported interface or the
wrapper-facing API, the wrapper may also need corresponding changes. Mark any
modified TagLib source files with the change and date, and distribute those
library modifications under the applicable LGPL terms. Do not describe a
modified binary as the original upstream build.

The bundled file in this Nocturne package is the upstream build artifact, not a
modified TagLib binary. Its Git blob SHA-1 at the upstream v2.5.0 source commit
is `61a50dfcb52a358b821077ba19f308f8d690fbad` (size: 691,052 bytes), matching
the artifact in that source revision.

## Important

These notes document the source location, pinned source revision, build route,
and practical replacement path for the bundled browser backend. They are
provided to support LGPL compliance; they are not a legal opinion or a
certification that every distribution scenario satisfies every applicable
license requirement. Review the full `COPYING.LGPL` text and upstream notices
before redistributing modified versions.
