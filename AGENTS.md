# AGENTS.md

Guidance for AI coding agents working in this repository.

## Project

`quad-hexer` is a zero-dependency TypeScript library (published to npm) that losslessly compresses
base-4 geocodes to roughly half their length by packing each pair of quaternary digits into one hex
digit. Supported formats: Quadkey, S2 Hilbert Quadkey, and Spatial ID Tilehash (Z-order curve).
See `README.md` (English) / `README.ja.md` (Japanese) for the user-facing spec and examples; keep
both READMEs in sync when behavior changes.

## Commands

Package manager is **pnpm** (CI uses pnpm 12, Node 22/24/26).

```sh
pnpm install              # also runs `prepare` → `pnpm build`, writing dist/
pnpm lint                 # prettier --check . && eslint .
pnpm format               # prettier --write .
pnpm test                 # vitest (watch mode locally; use `pnpm vitest run` for a single run)
pnpm vitest run tests/quadkey.test.ts          # single test file
pnpm vitest run -t "should encode a valid"     # tests matching a name
pnpm coverage             # vitest run --coverage (per-file thresholds enforced)
pnpm build                # vite library build (es/cjs/umd) into dist/ + tsc declarations into dist/types/
pnpm dev                  # demo app (MapLibre) at demo/
pnpm build:demo           # demo build, deployed to GitHub Pages under /quad-hexer/
pnpm preview              # serve the built demo
```

Package-level smoke tests (CJS, ESM, CTS, MTS, browser UMD via Playwright) live in
`package-tests/` and run against the packed tarball:

```sh
pnpm build && pnpm pack
cd package-tests && pnpm install && pnpm exec playwright install && pnpm test
```

`package-tests/package.json` references `file:../quad-hexer-<version>.tgz`; update that path (and
its `version`) whenever the root `package.json` version is bumped. `package-tests/quad-hexer.js` is a
committed symlink into the installed tarball's `dist/` (used by the browser test); keep it a symlink.
`package-tests/pnpm-workspace.yaml` allows the esbuild build script (needed by tsx), since pnpm 11+
fails the install on unapproved build scripts.

Releases run from `.github/workflows/release.yml` on a `v*.*.*` tag push (npm Trusted Publishing
via OIDC). Bump both `package.json` versions, then `git tag vX.Y.Z && git push origin vX.Y.Z`. Tags
containing `pre`, `alpha` or `beta` publish to the npm `next` dist-tag without a GitHub Release.

## Architecture

- `src/quadkey.ts` is the core codec. Every other format reduces to it:
  - Each quaternary digit → 2 bits; the bit string is emitted as hex after an `x` prefix.
  - Odd digit counts: the trailing digit is emitted as `#<0-3>`. `#` (0x23) sorts before every hex
    digit, so codes of the same level keep their order and a code always sorts after its ancestors
    and before its descendants; even-level codes are string prefixes of all their descendants.
    This is the property the READMEs describe; design rationale (Japanese):
    https://zenn.dev/georepublic/articles/quad-hexer-with-vite-library-mode
  - Packing two levels per hex digit has two limits: codes of different levels on different
    branches can reorder (`"00"` → `x0` sorts after `"1"` → `x#1`), and an odd-level code `H#d` is
    not a string prefix of its descendants, which start with `H` followed by a hex digit in
    `[4d, 4d+3]`. Don't change the `#` format without updating both READMEs.
  - `BigInt` is used for conversion, with explicit `padStart` to preserve leading zeros.
  - Encoders accept up to 32 (Quadkey) / 30 (S2) / 30 (Tilehash) digits; the decoder regexes are
    slightly looser (16 / 15 / 15 hex digits plus an optional `#d`).
- `src/s2-hilbert-quadkey.ts`: input `<face 0-5>/<quad digits ≤30>`; output is the face digit
  followed by the encoded Quadkey (`3x00c4...`).
- `src/spatial-id-tilehash.ts`: Tilehash digits 1–8 are octal digits + 1, each holding 3 bits
  (F bit, Y bit, X bit). The encoder splits these into an F (floor/altitude) bit string and a YX
  quadkey, encodes the quadkey via `encodeQuadkey`, and appends `+<hex>` / `-<hex>` for a nonzero F
  (leading `-` in the tilehash means negative F). The decoder interleaves them back.
- The S2 and Tilehash decoders catch `Invalid hex quadkey format` errors from the core, rethrow them
  with their own format-specific message, and rethrow other errors unchanged. Tests assert full
  error message strings, so keep them stable.
- `src/index.ts` exposes both named exports and a `quadHexer` object; new codecs must be added to
  both (and covered in `tests/index.test.ts`).
- `demo/` is a MapLibre app that imports `src/` directly (no library build needed) and uses
  `quadkey-tilemath`, `s2-geometry` and `@spatial-id/javascript-sdk` (devDependencies only) to
  generate source codes; the library itself must stay free of runtime dependencies.

## Conventions

- Prettier: 100 cols, single quotes, semicolons, no trailing commas, 2-space indent.
- Coverage thresholds in `vite.config.ts` are per-file: 100% functions, at most 2 uncovered lines.
- Tests live in `tests/<module>.test.ts` and compare against exact encoded/decoded strings.
