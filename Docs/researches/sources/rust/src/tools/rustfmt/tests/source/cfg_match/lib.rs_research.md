# Research: sources/rust/src/tools/rustfmt/tests/source/cfg_match/lib.rs

## Purpose
cfg_match rustfmt fixture that verifies formatting of conditional module/file selection and cfg_match macro arms.

## Important APIs/Data Structures
Declared Rust items: `mod format_me_please_1`, `mod format_me_please_2`, `mod format_me_please_3`, `mod format_me_please_4`. Conditional forms present: `cfg_match!`. Fixture metrics: 16 lines, 0 comment/doc lines, 1 macro-call occurrences detected.

## Control Flow
cfg_match/cfg attributes choose which module text is considered by rustfmt. Any functions or modules in the file are fixture material used to validate formatting across selected and unselected cfg branches.

## Dependencies
module declarations: `format_me_please_1`, `format_me_please_2`, `format_me_please_3`, `format_me_please_4`; macro calls: `cfg_match`; conditional compilation attributes are part of the dependency surface.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `cfg_match/lib.rs`. cfg_match/lib fixtures include or select sibling files to verify conditional formatting behavior.

## Risks
macro syntax may be deliberately unusual and should not be refactored casually.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Target/cfg coverage matters because different branches may be selected by the fixture harness or compiler configuration.
