# Research: sources/rust/.github/ISSUE_TEMPLATE/ice.yaml

## Purpose
Issue form for automated Internal Compiler Error reports.

## Important APIs/Data Structures
Defines labels `C-bug`, `I-ICE`, `T-compiler`, title prefix `[ICE]:`, and fields for reproducer, meta output, query stack, error output, backtrace, and related context.

## Control Flow
GitHub renders a structured form intended for tooling, collecting compiler version and ICE diagnostics in separate textareas.

## Dependencies
Depends on GitHub issue forms, Rust compiler ICE reporting conventions, and project labels.

## Integration Points
Feeds compiler team triage with machine-friendly ICE reports.

## Risks
GitHub field size limits are noted; large backtraces may not fit, and schema errors would block automated reports.

## Test/Build Signals
The issue template should render with the title prefix and labels applied.
