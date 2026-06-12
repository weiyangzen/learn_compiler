# Research: sources/nasm/travis/test/pushseg.json

## Purpose
This JSON file defines 1 Travis test case(s) for NASM: Test push segment

## Important APIs/Data Structures
- Top-level structure: JSON array with 1 object(s).
- Observed fields: `description`, `id`, `format`, `source`, `target`.
- Test ids/refs: ids `pushseg`, refs none visible.
- Formats/options: formats `bin`; options none visible.
- Target artifacts: `output: pushseg.bin`, `stderr: pushseg.stderr`.

## Control Flow
- The Travis test harness treats each object as an assembly invocation contract: select `format`, read `source`, add `option`, then compare the declared `target` artifacts.
- Objects with `ref` are variant cases that inherit the referenced base case while overriding selected fields such as `option`, `target`, `update`, or `error`.

## Dependencies
- Declared assembly sources: `pushseg.asm`.
- Source files inside this worker scope: `sources/nasm/travis/test/pushseg.asm`.
- No declared source outside this worker scope is referenced by the visible descriptor.
- Expected comparison artifacts include `output: pushseg.bin`, `stderr: pushseg.stderr`.

## Integration Points
- Integrated by the NASM Travis regression runner as configuration data rather than executable code.
- `format` selects the assembler backend; `option` toggles optimization, warning, macro, symbol, or error-mode coverage; `target` maps the run to golden files.

## Risks
- Descriptor drift is the main risk: source names, options, or target artifact names must stay aligned with fixtures and golden outputs.
- `ref`-based variants require correct inheritance in the test harness; a merge bug can make a compact descriptor test the wrong command line.

## Test/Build Signals
- Build/test signal: assemble `pushseg.asm` as `bin` with options none visible.
- Pass criteria are the declared target artifacts: `output: pushseg.bin`, `stderr: pushseg.stderr`.
