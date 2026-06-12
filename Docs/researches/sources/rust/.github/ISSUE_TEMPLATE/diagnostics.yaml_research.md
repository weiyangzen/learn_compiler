# Research: sources/rust/.github/ISSUE_TEMPLATE/diagnostics.yaml

## Purpose
Issue form for rustc diagnostic output bugs or feature requests.

## Important APIs/Data Structures
Defines labels, description, markdown introduction, and required textarea fields for code, current output, desired output, rationale, other cases, Rust version, and extra context.

## Control Flow
GitHub renders the form, enforces required fields, and applies `A-diagnostics` and `T-compiler` labels on submission.

## Dependencies
Depends on GitHub issue forms YAML schema and Rust project label names.

## Integration Points
Captures structured diagnostic reports for compiler triage.

## Risks
Schema mistakes or label drift can prevent the form from rendering or applying labels; overly strict required fields may discourage valid reports.

## Test/Build Signals
Opening the template in GitHub should show the expected fields and required validations.
