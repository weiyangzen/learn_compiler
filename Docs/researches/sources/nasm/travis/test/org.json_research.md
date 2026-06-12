# Research: sources/nasm/travis/test/org.json

## Purpose
This JSON file defines 2 Travis test case(s) for NASM: Test org directive error (elf64) Additional visible variant(s): Test org directive error (win64).

## Important APIs/Data Structures
- Top-level structure: JSON array with 2 object(s).
- Observed fields: `description`, `id`, `format`, `source`, `option`, `target`, `error`, `ref`, `update`.
- Test ids/refs: ids `org`, refs `org`.
- Formats/options: formats `elf64`, `win64`; options `-Ox`.
- Target artifacts: `stderr: org.stderr`.

## Control Flow
- The Travis test harness treats each object as an assembly invocation contract: select `format`, read `source`, add `option`, then compare the declared `target` artifacts.
- Objects with `ref` are variant cases that inherit the referenced base case while overriding selected fields such as `option`, `target`, `update`, or `error`.

## Dependencies
- Declared assembly sources: `org.asm`.
- Source files inside this worker scope: `sources/nasm/travis/test/org.asm`.
- No declared source outside this worker scope is referenced by the visible descriptor.
- Expected comparison artifacts include `stderr: org.stderr`.

## Integration Points
- Integrated by the NASM Travis regression runner as configuration data rather than executable code.
- `format` selects the assembler backend; `option` toggles optimization, warning, macro, symbol, or error-mode coverage; `target` maps the run to golden files.

## Risks
- Descriptor drift is the main risk: source names, options, or target artifact names must stay aligned with fixtures and golden outputs.
- `ref`-based variants require correct inheritance in the test harness; a merge bug can make a compact descriptor test the wrong command line.
- This descriptor expects an error outcome (`expected`), so successful assembly can indicate a regression.
- Update controls are explicit (`False`); golden-regeneration behavior depends on the harness honoring these flags.

## Test/Build Signals
- Build/test signal: assemble `org.asm` as `elf64`, `win64` with options `-Ox`.
- Pass criteria are the declared target artifacts: `stderr: org.stderr`.
