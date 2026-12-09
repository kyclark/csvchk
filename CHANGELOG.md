# Changelog

Release notes for each version. The release workflow copies the section
matching a pushed `vX.Y.Z` tag into the GitHub release, so add the entry
here before tagging.

## [0.4.0] - 2026-12-09

### Added

- Published to PyPI: `pip install csvchk` now installs this Rust program
  as a prebuilt binary, replacing the earlier pure-Python csvchk (0.3.2).

### Changed

- Version jumps from 0.2.5 to 0.4.0 so the PyPI package sorts after the
  Python release. For users coming from the Python version, the options
  differ: `--sep` is now `--separator`, `--fieldnames` is `--columns`,
  `--noheaders` is `--no-headers`, `--grep` takes a regular expression,
  and `--encoding` and `--field-limit` are gone.

## [0.2.5] - 2026-11-23

### Fixed

- `cargo install csvchk` failed on Rust 1.80+ because 0.2.4 depended on
  `cargo-release`, which pulled in an old `time` crate that no longer
  compiles. That dependency is gone.
- `--limit` with `--grep` now counts only matching records. Previously it
  counted every record read, so it could show fewer matches than requested.
- Piping output into a command that exits early (e.g., `head`) no longer
  panics with "Broken pipe".

### Changed

- Exit with status 1 if any input file can't be opened or read (the other
  files are still processed).
- An invalid `--separator` or `--grep` pattern is reported once at startup
  instead of once per file.
- Clearer error when `--columns` doesn't match the number of fields.
- `--help` now describes every option.
- License changed from MIT to BSD-3-Clause.

### Added

- Prebuilt binaries for Linux, macOS (Intel and Apple Silicon), and Windows
  are attached to each GitHub release.
