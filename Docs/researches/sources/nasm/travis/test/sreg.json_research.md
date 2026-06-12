# Research: sources/nasm/travis/test/sreg.json

## Purpose
This JSON file defines 1 Travis test case(s) for NASM: Test segment registers in 64 bit mode

## Important APIs/Data Structures
- Top-level structure: JSON array with 1 object(s).
- Observed fields: `description`, `id`, `format`, `source`, `option`, `target`.
- Test ids/refs: ids `sreg`, refs none visible.
- Formats/options: formats `bin`; options `-Ox`.
- Target artifacts: `output: sreg.bin`.

## Control Flow
- The Travis test harness treats each object as an assembly invocation contract: select `format`, read `source`, add `option`, then compare the declared `target` artifacts.
- Objects with `ref` are variant cases that inherit the referenced base case while overriding selected fields such as `option`, `target`, `update`, or `error`.

## Dependencies
- Declared assembly sources: `sreg.asm`.
- Source files inside this worker scope: `sources/nasm/travis/test/sreg.asm`.
- No declared source outside this worker scope is referenced by the visible descriptor.
- Expected comparison artifacts include `output: sreg.bin`.

## Integration Points
- Integrated by the NASM Travis regression runner as configuration data rather than executable code.
- `format` selects the assembler backend; `option` toggles optimization, warning, macro, symbol, or error-mode coverage; `target` maps the run to golden files.

## Risks
- Descriptor drift is the main risk: source names, options, or target artifact names must stay aligned with fixtures and golden outputs.
- `ref`-based variants require correct inheritance in the test harness; a merge bug can make a compact descriptor test the wrong command line.

## Test/Build Signals
- Build/test signal: assemble `sreg.asm` as `bin` with options `-Ox`.
- Pass criteria are the declared target artifacts: `output: sreg.bin`.
