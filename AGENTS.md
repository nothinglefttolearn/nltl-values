# AGENTS.md

Shared static values for nltl repos: color and font tokens, named shapes, a generated CSS file and generated favicons, with thin Go and Python loaders. This repo is the single source of truth; see `README.md` for formats, scope and how consumers pin it.

## Commands

```sh
scripts/validate          # schemas and cross-file checks (needs uv)
scripts/build-css         # regenerate css/nltl-values.css from tokens/
scripts/build-icons       # regenerate icons/ from shapes/face.json and brand.primary
go test ./...
uv venv && uv pip install . && .venv/bin/python -m unittest discover -s python/tests
```

CI runs `scripts/validate`, `scripts/build-css --check`, `scripts/build-icons --check`, gofmt, `go vet`, the Go tests and the Python tests.

## Rules

- Never edit `css/nltl-values.css` or `icons/` by hand. Change the source JSON, rerun the build scripts, and commit the source and the generated files together.
- After changing tokens or shapes, run every command above before committing.
- Keep in-scope values only: static, versioned constants and brand assets generated from them. Per-environment config and single-site layout details stay in their own projects.
- When you add a value, update the matching section of `README.md`.

## Before opening a PR: version numbers

Every PR must leave the repo ready to be tagged as soon as it merges. Releases are git tags `vX.Y.Z`; the tag is the version for every language.

1. **Find the next version.** Get the latest tag with `git fetch --tags && git tag --sort=-v:refname | head -1`, then bump it by semver, following the Versioning section of `README.md`:
   - patch: a value changes without changing its meaning
   - minor: something is added (token, shape, icon size, accessor)
   - major: something is removed or renamed, or a format or API changes

   If several unreleased PRs are open, coordinate so each version is used once. If unsure which bump applies, ask.
2. **Update every version reference to that version:**
   - `__version__` in `python/nltl_values/__init__.py` (written without the `v`, e.g. `"0.7.0"`)
   - every `nltl-values@vX.Y.Z` pin in `README.md`: the `go get`, `pip install`, CSS and favicon examples
3. **Check that nothing was missed.** Every line this prints must show the new version:

   ```sh
   grep -rnE '__version__ =|nltl-values@v[0-9]' --exclude-dir=.git --exclude=AGENTS.md .
   ```

4. **Say it in the PR description:** state the version to tag after merging (e.g. "Tag `v0.7.0` after merge") and why that bump applies.

Do not create or push the tag yourself; the maintainer tags after merging.
