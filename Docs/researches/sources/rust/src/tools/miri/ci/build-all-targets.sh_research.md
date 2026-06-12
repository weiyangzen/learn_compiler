# Research: sources/rust/src/tools/miri/ci/build-all-targets.sh

## Purpose
This CI helper attempts to build Miri sysroots for many supported Rust targets and reports any failures as artifacts.

## Important APIs/Data Structures
Important shell variables are `FAILS_DIR` and `PLATFORM_SUPPORT_FILE`. Key commands are `python3 ci/scrape-targets.py`, `cargo +miri miri clean`, `cargo +miri miri setup --target`, `tee`, and `tar czf`.

## Control Flow
The script clears and recreates `failures`, scrapes tier-2 targets from rustdoc platform-support HTML, cleans the Miri cache before each target to reduce disk usage, runs setup for each target while logging output to a per-target file, removes logs for successful targets, tars the failure directory, and exits nonzero if any failure logs remain.

## Dependencies
It depends on bash, Python 3, the `+miri` toolchain, cargo-miri, rustdoc HTML platform docs, and `ci/scrape-targets.py`.

## Integration Points
`.github/workflows/sysroots.yml` relies on the `failures` directory name according to the comment. The script integrates with cargo-miri's setup path.

## Risks
The scraper depends on HTML table order. Cleaning before every target reduces disk usage but increases total runtime. Target setup failures are persisted by filename, so unusual target strings must remain filesystem-safe.

## Test/Build Signals
An empty `failures` directory and successful script exit indicate all scraped sysroots built. The tarball captures diagnostics on failure.
