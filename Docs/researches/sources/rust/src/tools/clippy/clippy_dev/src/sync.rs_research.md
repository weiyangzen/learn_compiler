# Research: sources/rust/src/tools/clippy/clippy_dev/src/sync.rs

## Purpose
This file updates checked-in nightly toolchain references to the current UTC date.

## Important APIs/Data Structures
The public function is `update_nightly`. It builds two region-updater closures with `update_text_region_fn`: one for `rust-toolchain.toml` and one for `clippy_utils/README.md`.

## Control Flow
`update_nightly` formats `Utc::now()` as `YYYY-MM-DD`, creates closures that write `nightly-{date}` in TOML and README code-block forms, then uses `FileUpdater` to apply those closures to the two target files.

## Dependencies
It depends on `chrono::offset::Utc`, `std::fmt::Write`, and local update helpers `FileUpdater` and `update_text_region_fn`.

## Integration Points
This is a developer synchronization command used when Clippy tracks a newer nightly compiler. The region markers in the target files are the contract between this code and the checked-in docs/config.

## Risks
Missing or edited region markers cause panics in the utility layer. The date is UTC, which may differ from a developer's local date. The command updates only two hard-coded files, so new nightly references elsewhere are not covered.

## Test/Build Signals
Validation should run against fixtures with the expected begin/end markers and confirm idempotence when the date is unchanged. Build coverage comes from compiling `clippy_dev`.
