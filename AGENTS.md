# AGENTS.md

Shared static values for nltl repos: color and font tokens, named shapes, a generated CSS file and generated favicons, with thin Go and Python loaders. This repo is the single source of truth; see `README.md` for formats, scope and how consumers pin it.

## Commands

```sh
scripts/validate          # schemas and cross-file checks (needs uv)
scripts/build-css         # regenerate css/nltl-values.css from tokens/
scripts/build-icons       # regenerate icons/ from shapes/face.json and brand.primary
scripts/check-version     # __version__ is not below the latest tag (git fetch --tags first)
go test ./...
uv venv && uv pip install . && .venv/bin/python -m unittest discover -s python/tests
```

CI runs `scripts/validate`, `scripts/check-version`, `scripts/build-css --check`, `scripts/build-icons --check`, gofmt, `go vet`, the Go tests and the Python tests.

## Rules

- Never edit `css/nltl-values.css` or `icons/` by hand. Change the source JSON, rerun the build scripts, and commit the source and the generated files together.
- After changing tokens or shapes, run every command above before committing.
- Keep in-scope values only: static, versioned constants and brand assets generated from them. Per-environment config and single-site layout details stay in their own projects.
- When you add a value, update the matching section of `README.md`.

## Before opening a PR: version numbers

Merging to `main` tags a release automatically: the `release` workflow tags `v<__version__>` if that tag does not exist yet. So every PR must set the version the merge should release. Releases are git tags `vX.Y.Z`; the tag is the version for every language.

1. **Find the next version.** Get the latest tag with `git fetch --tags && git tag --sort=-v:refname | head -1`, then bump it by semver, following the Versioning section of `README.md`:
   - patch: a value changes without changing its meaning
   - minor: something is added (token, shape, icon size, accessor)
   - major: something is removed or renamed, or a format or API changes

   If the change needs no release (docs, CI), leave `__version__` at the latest tag. If several unreleased PRs are open, coordinate so each version is used once. If unsure which bump applies, ask.
2. **Update every version reference to that version:**
   - `__version__` in `python/nltl_values/__init__.py` (written without the `v`, e.g. `"0.7.0"`)
   - every `nltl-values@vX.Y.Z` pin in `README.md`: the `go get`, `pip install`, CSS and favicon examples
3. **Check that nothing was missed.** `scripts/validate` fails if a README pin differs from `__version__`, and `scripts/check-version` fails if `__version__` is lower than the latest tag and says what merging will release. To list every reference by eye:

   ```sh
   grep -rnE '__version__ =|nltl-values@v[0-9]' --exclude-dir=.git --exclude=AGENTS.md .
   ```

4. **Say it in the PR description:** state the version merging will release (e.g. "Releases `v0.7.0` on merge") or that it releases nothing, and why that bump applies.

Never create or push tags yourself; the `release` workflow does it.
