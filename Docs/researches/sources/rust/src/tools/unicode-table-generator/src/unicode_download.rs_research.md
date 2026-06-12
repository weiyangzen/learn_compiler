# Research: sources/rust/src/tools/unicode-table-generator/src/unicode_download.rs

Purpose

This module downloads the Unicode Character Database files needed by the table generator. It creates the local `unicode-downloads` directory and fetches the README plus selected UCD resources from unicode.org.

Important APIs/Data Structures

- `URL_PREFIX` points at `https://www.unicode.org/Public/UCD/latest/ucd/`.
- `RESOURCES` lists `DerivedCoreProperties.txt`, `PropList.txt`, `UnicodeData.txt`, and `SpecialCasing.txt`.
- `fetch(url: &str) -> Output` runs `curl` and panics on failure.
- `fetch_latest()` is the public entry point called by `load_data`.

Control Flow

`fetch_latest` checks whether `UNICODE_DIRECTORY` already exists and returns early if so. Otherwise it creates the directory, downloads `ReadMe.txt`, writes it if changed, then downloads and writes every resource in `RESOURCES`.

Dependencies

It depends on the system `curl` command, filesystem APIs, process spawning, and the `UNICODE_DIRECTORY` constant from `main.rs`. Network access to unicode.org is required on first generation.

Integration Points

`main.rs::load_data` calls `unicode_download::fetch_latest()` before invoking `ucd_parse` over the local directory. The README content later feeds Unicode version extraction.

Risks

Using `latest` makes first-run output dependent on the current upstream Unicode release. Existing directories are never refreshed automatically, so stale local data can persist until manually deleted. Failures panic, and partial downloads can leave an incomplete directory that prevents refetch on the next run.

Test/Build Signals

A successful first run creates all listed files under `unicode-downloads`. Subsequent runs print a message that data already exists and skip network fetching.
