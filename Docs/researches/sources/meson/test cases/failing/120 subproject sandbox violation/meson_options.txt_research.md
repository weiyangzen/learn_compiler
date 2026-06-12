# Research: sources/meson/test cases/failing/120 subproject sandbox violation/meson_options.txt

## Purpose
- This file supplies text fixture data for Meson test case `120 subproject sandbox violation` in the `failing` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 2 lines, 91 bytes, content hash `487bcaf468`. Representative lines: `option('failmode', type: 'combo', choices: ['parent-dir', 'not-installed', 'root-subdir'])`.

## Important APIs/Data Structures
- Project option declarations include `failmode`.

## Control Flow
- Meson reads this file during option initialization before evaluating project build logic; option values are later consumed with `get_option` or by default-options plumbing.

## Dependencies
- No code imports are present; dependencies are the option names/types and any default values consumed by adjacent Meson build files.

## Integration Points
- Integrates with `meson setup -D...`, default options, subproject options, and feature-option handling in the fixture.

## Risks
- Subproject option, fallback, and override behavior can change depending on wrap and default-options state.
- This is intentionally negative coverage; success often means Meson rejects or the test program exits nonzero.
- Install path assertions are platform- and prefix-sensitive.

## Test/Build Signals
- Invalid option definitions or unexpected default values produce configuration-time signals.
