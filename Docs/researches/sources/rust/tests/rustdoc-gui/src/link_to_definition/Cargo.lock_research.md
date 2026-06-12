# Research: sources/rust/tests/rustdoc-gui/src/link_to_definition/Cargo.lock

## Purpose
- Pins dependency resolution for the `link_to_definition` rustdoc GUI fixture so generated documentation is reproducible.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-gui/src/link_to_definition/Cargo.lock`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 7 source lines.

## Important APIs/Data Structures
- locks 1 package entry
- packages: `link_to_definition`
- version set includes `0.1.0`

## Control Flow
- Cargo consumes this lockfile during fixture builds to select exact package versions before rustdoc is invoked.

## Dependencies
- locks 1 package entry
- packages: `link_to_definition`
- version set includes `0.1.0`

## Integration Points
- Integrated as part of the rustdoc GUI fixture rooted at `sources/rust/tests/rustdoc-gui/src/link_to_definition` or its Cargo package.
- Consumed by Cargo before rustdoc emits pages used by browser-driven GUI assertions.
- path category `rustdoc-gui`
- path category `src`

## Risks
- GUI fixtures depend on generated rustdoc structure and can be affected by theme, search, sidebar, or browser-rendering changes.

## Test/Build Signals
- build signal is deterministic dependency resolution without lockfile churn
