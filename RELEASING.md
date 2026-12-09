# Releasing csvchk

csvchk is published in three places, all built from the same Rust code:

| Where | What users run | Updated by |
|---|---|---|
| GitHub release | download a binary | pushing a `vX.Y.Z` tag (`.github/workflows/release.yml`) |
| PyPI | `pip install csvchk`, `uv tool install csvchk` | pushing a `vX.Y.Z` tag (`.github/workflows/pypi.yml`) |
| crates.io | `cargo install csvchk` | running `cargo publish` by hand |

## How the PyPI package works

The PyPI package contains no Python code. [maturin](https://www.maturin.rs)
(`bindings = "bin"` in `pyproject.toml`) packages the compiled `csvchk`
binary into Python wheels, one per platform. `pip install csvchk`
downloads the wheel for the user's platform and puts the binary on their
PATH; no Rust toolchain is needed. On a platform with no wheel, pip falls
back to the sdist and compiles it, which does need Rust.

Each PyPI release is a snapshot of the code at its tag. Commits pushed to
`main` do not reach PyPI (or the GitHub release, or crates.io) until the
next tagged release. Installed copies do not update themselves: users run
`pip install -U csvchk` or `uv tool upgrade csvchk`.

The version lives only in `Cargo.toml`. `pyproject.toml` declares
`dynamic = ["version"]`, so maturin copies the Cargo version into the
wheels.

Versions 0.3.2 and earlier on PyPI are the old pure-Python csvchk
(https://github.com/kyclark/csvchk-py, archived). The Rust version started
at 0.4.0 so that it sorts after them.

## Release steps

1. Make sure `cargo test` passes on `main`.
2. Bump `version` in `Cargo.toml` (e.g., `0.4.1`), then run `cargo build`
   so `Cargo.lock` picks up the new version.
3. Add a `## [0.4.1] - YYYY-MM-DD` section to the top of `CHANGELOG.md`.
   The GitHub release notes are copied from it.
4. Commit, tag, and push:
   ```
   git commit -am "Bump version to 0.4.1"
   git tag -a v0.4.1 -m "Release csvchk version 0.4.1"
   git push origin main v0.4.1
   ```
5. Watch both workflows at https://github.com/kyclark/csvchk/actions
   (or `gh run list`). When they succeed:
   - the GitHub release has four binaries attached, and
   - https://pypi.org/project/csvchk/ shows the new version.
6. Publish to crates.io: `cargo publish`.

## Safety checks

Both workflows first run `.github/check-version.sh`, which fails the
release unless the tag matches the `Cargo.toml` version and `CHANGELOG.md`
has a matching entry. Run it yourself before tagging:

```
.github/check-version.sh 0.4.1
```

The PyPI upload happens only after every wheel builds, so a failed build
publishes nothing.

## If something goes wrong

- **A version can never be re-uploaded to PyPI**, even after deleting it.
  If a release is wrong, fix it and release the next version (e.g., 0.4.2).
  A broken PyPI release can be "yanked" on pypi.org so pip skips it
  unless it is pinned exactly.
- **macOS jobs cancelled with "not acquired by Runner ... capacity
  constraints"**: GitHub had no macOS runner free. Re-run only the failed
  jobs; the upload then runs with the wheels that already built:
  ```
  gh run rerun <run-id> --failed
  ```
- **The PyPI upload fails with an authentication error**: the workflow uses
  PyPI trusted publishing (no token). On pypi.org, csvchk → Settings →
  Publishing must list owner `kyclark`, repository `csvchk`, workflow
  `pypi.yml`, environment `pypi`. Renaming the workflow file breaks this.

## Building wheels locally

To check a wheel before releasing:

```
uvx maturin build --release      # wheel in target/wheels/
uvx maturin sdist
```

Use `uvx maturin` (or `uv tool install maturin`): a maturin built for
Intel Macs fails on Apple Silicon with a `libxcrun.dylib` architecture
error.
