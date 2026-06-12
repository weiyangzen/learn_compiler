# Research: sources/nasm/travis/test/macro-defaults.json

## Purpose
This JSON file defines 2 Travis test case(s) for NASM: Test warnings on macro default parameters (warn) Additional visible variant(s): Test warnings on macro default parameters (nowarn).

## Important APIs/Data Structures
- Top-level structure: JSON array with 2 object(s).
- Observed fields: `description`, `id`, `format`, `source`, `option`, `target`, `ref`.
- Test ids/refs: ids `macro-defaults`, refs `macro-defaults`.
- Formats/options: formats `bin`; options `-w+macro-defaults`, `-w-macro-defaults`.
- Target artifacts: `stderr: macro-defaults-warn.stderr`, `stderr: macro-defaults-nowarn.stderr`.

## Control Flow
- The Travis test harness treats each object as an assembly invocation contract: select `format`, read `source`, add `option`, then compare the declared `target` artifacts.
- Objects with `ref` are variant cases that inherit the referenced base case while overriding selected fields such as `option`, `target`, `update`, or `error`.

## Dependencies
- Declared assembly sources: `macro-defaults.asm`.
- Source files inside this worker scope: `sources/nasm/travis/test/macro-defaults.asm`.
- No declared source outside this worker scope is referenced by the visible descriptor.
- Expected comparison artifacts include `stderr: macro-defaults-warn.stderr`, `stderr: macro-defaults-nowarn.stderr`.

## Integration Points
- Integrated by the NASM Travis regression runner as configuration data rather than executable code.
- `format` selects the assembler backend; `option` toggles optimization, warning, macro, symbol, or error-mode coverage; `target` maps the run to golden files.

## Risks
- Descriptor drift is the main risk: source names, options, or target artifact names must stay aligned with fixtures and golden outputs.
- `ref`-based variants require correct inheritance in the test harness; a merge bug can make a compact descriptor test the wrong command line.

## Test/Build Signals
- Build/test signal: assemble `macro-defaults.asm` as `bin` with options `-w+macro-defaults`, `-w-macro-defaults`.
- Pass criteria are the declared target artifacts: `stderr: macro-defaults-warn.stderr`, `stderr: macro-defaults-nowarn.stderr`.
