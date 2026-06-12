# Research: sources/nasm/travis/test/movd64.json

## Purpose
This JSON file defines 2 Travis test case(s) for NASM: Test movd/movq Additional visible variant(s): Test movd/movq (error).

## Important APIs/Data Structures
- Top-level structure: JSON array with 2 object(s).
- Observed fields: `description`, `id`, `format`, `source`, `option`, `target`, `ref`, `error`.
- Test ids/refs: ids `movd64`, refs `movd64`.
- Formats/options: formats `bin`; options `-Ox`, `-Ox -DERROR`.
- Target artifacts: `output: movd64.bin`, `stderr: movd64.stderr`.

## Control Flow
- The Travis test harness treats each object as an assembly invocation contract: select `format`, read `source`, add `option`, then compare the declared `target` artifacts.
- Objects with `ref` are variant cases that inherit the referenced base case while overriding selected fields such as `option`, `target`, `update`, or `error`.

## Dependencies
- Declared assembly sources: `movd64.asm`.
- Source files inside this worker scope: `sources/nasm/travis/test/movd64.asm`.
- No declared source outside this worker scope is referenced by the visible descriptor.
- Expected comparison artifacts include `output: movd64.bin`, `stderr: movd64.stderr`.

## Integration Points
- Integrated by the NASM Travis regression runner as configuration data rather than executable code.
- `format` selects the assembler backend; `option` toggles optimization, warning, macro, symbol, or error-mode coverage; `target` maps the run to golden files.

## Risks
- Descriptor drift is the main risk: source names, options, or target artifact names must stay aligned with fixtures and golden outputs.
- `ref`-based variants require correct inheritance in the test harness; a merge bug can make a compact descriptor test the wrong command line.
- This descriptor expects an error outcome (`expected`), so successful assembly can indicate a regression.

## Test/Build Signals
- Build/test signal: assemble `movd64.asm` as `bin` with options `-Ox`, `-Ox -DERROR`.
- Pass criteria are the declared target artifacts: `output: movd64.bin`, `stderr: movd64.stderr`.
