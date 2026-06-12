# Research: sources/nasm/travis/test/multisection.json

## Purpose
This JSON file defines 3 Travis test case(s) for NASM: Test mutlisecions (bin) Additional visible variant(s): Test mutlisecions (elf32); Test mutlisecions (elf64).

## Important APIs/Data Structures
- Top-level structure: JSON array with 3 object(s).
- Observed fields: `description`, `id`, `format`, `source`, `option`, `target`, `ref`.
- Test ids/refs: ids `multisection`, refs `multisection`.
- Formats/options: formats `bin`, `elf32`, `elf64`; options `-Ox`.
- Target artifacts: `output: multisection.bin`, `stderr: multisection.stderr`, `output: multisection-elf32.o`, `stderr: multisection-elf32.stderr`, `output: multisection-elf64.o`, `stderr: multisection-elf64.stderr`.

## Control Flow
- The Travis test harness treats each object as an assembly invocation contract: select `format`, read `source`, add `option`, then compare the declared `target` artifacts.
- Objects with `ref` are variant cases that inherit the referenced base case while overriding selected fields such as `option`, `target`, `update`, or `error`.

## Dependencies
- Declared assembly sources: `multisection.asm`.
- Source files inside this worker scope: `sources/nasm/travis/test/multisection.asm`.
- No declared source outside this worker scope is referenced by the visible descriptor.
- Expected comparison artifacts include `output: multisection.bin`, `stderr: multisection.stderr`, `output: multisection-elf32.o`, `stderr: multisection-elf32.stderr`, `output: multisection-elf64.o`, `stderr: multisection-elf64.stderr`.

## Integration Points
- Integrated by the NASM Travis regression runner as configuration data rather than executable code.
- `format` selects the assembler backend; `option` toggles optimization, warning, macro, symbol, or error-mode coverage; `target` maps the run to golden files.

## Risks
- Descriptor drift is the main risk: source names, options, or target artifact names must stay aligned with fixtures and golden outputs.
- `ref`-based variants require correct inheritance in the test harness; a merge bug can make a compact descriptor test the wrong command line.

## Test/Build Signals
- Build/test signal: assemble `multisection.asm` as `bin`, `elf32`, `elf64` with options `-Ox`.
- Pass criteria are the declared target artifacts: `output: multisection.bin`, `stderr: multisection.stderr`, `output: multisection-elf32.o`, `stderr: multisection-elf32.stderr`, `output: multisection-elf64.o`, `stderr: multisection-elf64.stderr`.
