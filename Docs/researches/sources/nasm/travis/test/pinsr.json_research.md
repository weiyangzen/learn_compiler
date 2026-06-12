# Research: sources/nasm/travis/test/pinsr.json

## Purpose
This JSON file defines 3 Travis test case(s) for NASM: Test pinsr instruction in 16 bit mode Additional visible variant(s): Test pinsr instruction in 32 bit mode; Test pinsr instruction in 64 bit mode.

## Important APIs/Data Structures
- Top-level structure: JSON array with 3 object(s).
- Observed fields: `description`, `format`, `source`, `option`, `target`.
- Test ids/refs: ids none visible, refs none visible.
- Formats/options: formats `bin`; options `-O0`.
- Target artifacts: `output: pinsr16.bin`, `output: pinsr32.bin`, `output: pinsr64.bin`.

## Control Flow
- The Travis test harness treats each object as an assembly invocation contract: select `format`, read `source`, add `option`, then compare the declared `target` artifacts.
- Objects with `ref` are variant cases that inherit the referenced base case while overriding selected fields such as `option`, `target`, `update`, or `error`.

## Dependencies
- Declared assembly sources: `pinsr16.asm`, `pinsr32.asm`, `pinsr64.asm`.
- Source files inside this worker scope: `sources/nasm/travis/test/pinsr16.asm`, `sources/nasm/travis/test/pinsr32.asm`, `sources/nasm/travis/test/pinsr64.asm`.
- No declared source outside this worker scope is referenced by the visible descriptor.
- Expected comparison artifacts include `output: pinsr16.bin`, `output: pinsr32.bin`, `output: pinsr64.bin`.

## Integration Points
- Integrated by the NASM Travis regression runner as configuration data rather than executable code.
- `format` selects the assembler backend; `option` toggles optimization, warning, macro, symbol, or error-mode coverage; `target` maps the run to golden files.

## Risks
- Descriptor drift is the main risk: source names, options, or target artifact names must stay aligned with fixtures and golden outputs.
- `ref`-based variants require correct inheritance in the test harness; a merge bug can make a compact descriptor test the wrong command line.

## Test/Build Signals
- Build/test signal: assemble `pinsr16.asm`, `pinsr32.asm`, `pinsr64.asm` as `bin` with options `-O0`.
- Pass criteria are the declared target artifacts: `output: pinsr16.bin`, `output: pinsr32.bin`, `output: pinsr64.bin`.
