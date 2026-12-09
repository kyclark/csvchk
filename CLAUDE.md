# csvchk

Rust CLI that prints delimited text records vertically. Logic is in
`src/lib.rs`; `src/main.rs` only calls `run()`.

## Development

- `cargo test` runs the unit tests and the CLI tests in `tests/cli.rs`,
  which compare output with the files in `tests/expected/`.
- If a change alters output on purpose, regenerate those files with
  `./mk-outs.sh` and review the diff before committing.

## Releases and PyPI

Read `RELEASING.md` before changing versions, tags, `pyproject.toml`, or
`.github/workflows/`. Key facts:

- The PyPI package `csvchk` is this Rust binary packaged by maturin
  (`bindings = "bin"`), not Python code. It changes only when a
  `vX.Y.Z` tag is pushed; commits to `main` publish nothing.
- The version lives only in `Cargo.toml`; `pyproject.toml` reads it.
  A release also needs a matching `CHANGELOG.md` entry, or the workflows
  stop.
- Do not push tags, run `cargo publish`, or upload to PyPI without the
  user's explicit go-ahead. A pushed tag publishes to PyPI immediately,
  and PyPI and crates.io never allow a version to be re-uploaded.
- Build wheels locally with `uvx maturin ...`, not a system maturin.
