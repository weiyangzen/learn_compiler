# Research: sources/rust/src/tools/rustfmt/tests/source/imports/imports_block_indent.rs

## Purpose
Import-formatting fixture for rustfmt, focused on use-tree ordering, grouping, granularity, and raw identifiers.

## Important APIs/Data Structures
No stable public API is declared; the file is mainly free-form fixture syntax. Fixture metrics: 2 lines, 1 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
There is no meaningful runtime control flow; the source is primarily a syntax fixture for rustfmt parsing and rewrite behavior.

## Dependencies
use imports: `apns2::request::notification::{Notificatio, NotificationBuilder, Priority, SilentNotificationBuilder}`.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `imports/imports_block_indent.rs`.

## Risks
comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output.
