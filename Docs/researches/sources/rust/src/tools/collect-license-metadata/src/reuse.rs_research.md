# Research: sources/rust/src/tools/collect-license-metadata/src/reuse.rs

## Purpose
Runs the external REUSE tool and converts its SPDX output into interned per-path license records. The source currently has 50 lines and 1722 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
Primary API gathers license information given a REUSE executable path and `LicensesInterner`. Helper `obtain_spdx_document` shells out and returns raw SPDX text.

## Control Flow
The module logs timing, invokes `reuse` with stdout captured and stderr inherited/null-configured as needed, parses the returned SPDX document, interns each parsed license, and returns path/id pairs.

## Dependencies
Uses `Command`, `Stdio`, `Instant`, `Path`/`PathBuf`, `anyhow::Error`, local `spdx`, and `licenses` types.

## Integration Points
Called by `main.rs` before path-tree construction. It is the only boundary to the external REUSE CLI in this crate.

## Risks
Failures depend on external binary availability, REUSE version, current working directory, and SPDX output format. Long-running scans are timed but still can be expensive for large checkouts.

## Test/Build Signals
Best checked through full tool execution against a checkout with REUSE installed, plus unit tests for the parser layer.
