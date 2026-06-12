# Research: sources/rust/src/librustdoc/passes/mod.rs

## Purpose
This module declares rustdoc's clean-IR pass framework and the default pass schedules used during documentation generation and doc-coverage mode.

## Important APIs/Data Structures
`Pass` names a pass, its optional `run` function, and a human-readable description. `ConditionalPass` wraps a `Pass` with a `Condition`. `Condition` covers unconditional execution plus document-private and document-hidden option gates. `PASSES`, `DEFAULT_PASSES`, and `COVERAGE_PASSES` define available and scheduled passes.

## Control Flow
The module itself does not transform crates. Consumers call `defaults(show_coverage)`, which selects `COVERAGE_PASSES` when doc coverage is requested and otherwise returns `DEFAULT_PASSES`. Individual pass modules expose constants such as `STRIP_PRIVATE`, `PROPAGATE_DOC_CFG`, and `RUN_LINTS`, and this module re-exports them.

## Dependencies
It depends on `crate::clean` for the `Crate` type and `DocContext` for pass signatures. It imports pass modules under `librustdoc/passes`, including linting and collection passes.

## Integration Points
This is the central registry used by rustdoc orchestration code to know which passes exist and in which order the default pipeline runs.

## Risks
Pass ordering is semantically important. For example, doc-cfg propagation must happen before stripping placeholder impls, and lints run after link collection in the default list. A new pass inserted in the wrong place can change visibility, links, or diagnostics.

## Test/Build Signals
No unit tests are present. Build failures catch missing pass constants or signature mismatches; behavior is covered by rustdoc integration and UI tests.
