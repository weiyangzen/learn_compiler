# Research: sources/nasm/travis/test/prefix66.json

## Purpose
This JSON file defines 1 Travis test case(s) for NASM: Test for 0x66 prefixes

## Important APIs/Data Structures
- Top-level structure: JSON array with 1 object(s).
- Observed fields: `description`, `id`, `format`, `source`, `target`.
- Test ids/refs: ids `prefix66`, refs none visible.
- Formats/options: formats `bin`; options none visible.
- Target artifacts: `output: prefix66.bin`, `stderr: prefix66.stderr`.

## Control Flow
- The Travis test harness treats each object as an assembly invocation contract: select `format`, read `source`, add `option`, then compare the declared `target` artifacts.
- Objects with `ref` are variant cases that inherit the referenced base case while overriding selected fields such as `option`, `target`, `update`, or `error`.

## Dependencies
- Declared assembly sources: `prefix66.asm`.
- Source files inside this worker scope: `sources/nasm/travis/test/prefix66.asm`.
- No declared source outside this worker scope is referenced by the visible descriptor.
- Expected comparison artifacts include `output: prefix66.bin`, `stderr: prefix66.stderr`.

## Integration Points
- Integrated by the NASM Travis regression runner as configuration data rather than executable code.
- `format` selects the assembler backend; `option` toggles optimization, warning, macro, symbol, or error-mode coverage; `target` maps the run to golden files.

## Risks
- Descriptor drift is the main risk: source names, options, or target artifact names must stay aligned with fixtures and golden outputs.
- `ref`-based variants require correct inheritance in the test harness; a merge bug can make a compact descriptor test the wrong command line.

## Test/Build Signals
- Build/test signal: assemble `prefix66.asm` as `bin` with options none visible.
- Pass criteria are the declared target artifacts: `output: prefix66.bin`, `stderr: prefix66.stderr`.
