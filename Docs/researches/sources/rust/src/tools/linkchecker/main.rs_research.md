# Research: sources/rust/src/tools/linkchecker/main.rs

## Purpose

Checks generated HTML documentation for broken relative links, bad fragments, duplicate ids, unsupported redirects, and unresolved intra-doc link remnants.

## Important APIs/Data Structures

`Checker` owns root path, extra link target dirs, and a `Cache`. `Report` counts activity and errors. `FileEntry` classifies files as HTML, redirect, other, directory, or missing. `AttrCollector` tokenizes HTML to collect `href`, `id`, and `base` attributes while skipping script contents.

## Control Flow

The CLI parses a docs root and optional `--link-targets-dir`. `Checker::walk` recursively checks files. Each HTML file is loaded, ids are parsed, hrefs are resolved relative to base/current file, targets are loaded through cache, redirects are followed once, fragments are validated, duplicate ids are reported, and suspicious rendered intra-doc links are regex-detected.

## Dependencies

Depends on `html5ever`, `regex`, `urlencoding`, filesystem APIs, path normalization, and hard-coded exception tables.

## Integration Points

Used by Rust documentation CI and `linkcheck.sh`. Extra target dirs let one docs tree link against another. Exceptions encode known rustdoc limitations.

## Risks

The checker only handles local files and ignores external URLs. Redirect chains/cycles are unsupported. Cache keys are pretty paths, which makes extra target resolution order important. Regex intra-doc detection is line-based and intentionally approximate.

## Test/Build Signals

Integration tests cover valid docs, broken links/fragments, redirects, directories, redirect loops, and broken intra-doc links. Runtime reports counts and exits nonzero when errors are found.
