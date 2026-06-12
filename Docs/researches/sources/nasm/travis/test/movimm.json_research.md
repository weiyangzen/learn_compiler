# Research: sources/nasm/travis/test/movimm.json

## Purpose
This JSON file defines 2 Travis test case(s) for NASM: Test mov imm instruction (-Ox) Additional visible variant(s): Test mov imm instruction (-O0).

## Important APIs/Data Structures
- Top-level structure: JSON array with 2 object(s).
- Observed fields: `description`, `id`, `format`, `source`, `option`, `target`, `ref`.
- Test ids/refs: ids `movimm`, refs `movimm`.
- Formats/options: formats `bin`; options `-Ox`, `-O0`.
- Target artifacts: `output: movimm-ox.bin`, `stderr: movimm-ox.stderr`, `output: movimm-o0.bin`, `stderr: movimm-o0.stderr`.

## Control Flow
- The Travis test harness treats each object as an assembly invocation contract: select `format`, read `source`, add `option`, then compare the declared `target` artifacts.
- Objects with `ref` are variant cases that inherit the referenced base case while overriding selected fields such as `option`, `target`, `update`, or `error`.

## Dependencies
- Declared assembly sources: `movimm.asm`.
- Source files inside this worker scope: `sources/nasm/travis/test/movimm.asm`.
- No declared source outside this worker scope is referenced by the visible descriptor.
- Expected comparison artifacts include `output: movimm-ox.bin`, `stderr: movimm-ox.stderr`, `output: movimm-o0.bin`, `stderr: movimm-o0.stderr`.

## Integration Points
- Integrated by the NASM Travis regression runner as configuration data rather than executable code.
- `format` selects the assembler backend; `option` toggles optimization, warning, macro, symbol, or error-mode coverage; `target` maps the run to golden files.

## Risks
- Descriptor drift is the main risk: source names, options, or target artifact names must stay aligned with fixtures and golden outputs.
- `ref`-based variants require correct inheritance in the test harness; a merge bug can make a compact descriptor test the wrong command line.

## Test/Build Signals
- Build/test signal: assemble `movimm.asm` as `bin` with options `-Ox`, `-O0`.
- Pass criteria are the declared target artifacts: `output: movimm-ox.bin`, `stderr: movimm-ox.stderr`, `output: movimm-o0.bin`, `stderr: movimm-o0.stderr`.
