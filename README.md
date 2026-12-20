# Pyodide bundle 314.0.8

A static mirror of **public upstream distribution bytes only**: no platform code, assessment questions, deployment identifiers, credentials or student data. Intended for pilot and practical Python exercises. It is not an exam application.

## Versioned assets

- Pyodide 314.0.8 (Python 3.14.2, wasm32, Emscripten 5.0.3, ABI 2026_0).
- 23 unmodified files, 52,221,060 bytes, from the [official Pyodide release](https://github.com/pyodide/pyodide/releases/tag/314.0.8).
- Immutable directory: [`314.0.8/047682ca0f6713f62d40a08967a8615fb0a7cc0e99c80edae7da3a3caf6275f9/`](314.0.8/047682ca0f6713f62d40a08967a8615fb0a7cc0e99c80edae7da3a3caf6275f9/).
- Manifest SHA-256: `047682ca0f6713f62d40a08967a8615fb0a7cc0e99c80edae7da3a3caf6275f9`. Obtain the trusted pin independently; never trust a manifest solely because this server delivered it.

## Verify before use

Download the manifest and the listed files to a local directory. Hash the manifest (e.g. `sha256sum manifest.json` or PowerShell `Get-FileHash -Algorithm SHA256 manifest.json`) and compare to the pinned hash above. Parse its `files` list. For each of the 23 exact names, compare byte count and SHA-256 to the corresponding `size` and `sha256`. Require every match and the total byte count 52,221,060; reject any mismatch. No Git LFS pointers. Never execute a partially verified bundle.

## Licenses and source

Pyodide is distributed under the [Mozilla Public License 2.0](https://github.com/pyodide/pyodide/blob/314.0.8/LICENSE); corresponding source is available at the [source tag 314.0.8](https://github.com/pyodide/pyodide/tree/314.0.8). Python's corresponding [v3.14.2 source](https://github.com/python/cpython/tree/v3.14.2) and license are available upstream. The library wheels retain their original license/attribution files, reproduced in `licenses/` with package-prefixed filenames. Refer to the embedded notices for exact license terms and third-party components. All original copyrights and notices remain intact.

No changes to `main` except through pull requests reviewed and merged by the repository owner. A new bundle requires a new verified manifest and directory; do not replace files at an existing version-and-manifest path.
