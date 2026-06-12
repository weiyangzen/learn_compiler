# Research: sources/rustfmt/tests/mod-resolver/test-submodule-issue-5119/tests/test1/sub2.rs

## Purpose
This Rust fixture participates in the mod-resolver test tree. Its purpose is to model a particular module layout, path attribute, missing-module case, or skipped-file scenario that rustfmt must resolve consistently.

## Important APIs/Data Structures
- Symbols declared: test_bar.
- Module relationships: use items: rustfmt_test_submodule_issue::bar; qualified references: rustfmt_test_submodule_issue.
- File size: 6 line(s).

## Control Flow
Runtime control flow is incidental; the important flow is module discovery. rustfmt starts from an entry file, parses `mod` declarations and path attributes, then decides whether this file should be formatted, skipped, or reported as a resolution error.

## Dependencies
The fixture depends on sibling files and directories in the same listed mod-resolver case. It also depends on rustfmt's parser accepting enough syntax to reach module declarations.

## Integration Points
It is consumed by `src/test/mod_resolver.rs` or related module-not-found tests through `Session::format(Input::File(...))`, with expected files observed through the formatting report.

## Risks
Changing indentation or making the file already formatted can remove expected diff/report entries. Moving it breaks relative module resolution. Path attributes and duplicate `a.rs`/`a/mod.rs` style layouts are particularly sensitive.

## Test/Build Signals
The expected signal is that mod-resolver tests find or reject this file according to the case. Failures show up as missing report entries, unexpected module-resolution errors, or parser errors.
