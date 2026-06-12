# Research: sources/nasm/travis/test/nasmformat.json

## Purpose
This JSON file defines 10 Travis test case(s) for NASM: Test __OUTPUT_FORMAT__ directive (bin) Additional visible variant(s): Test __OUTPUT_FORMAT__ directive (elf32); Test __OUTPUT_FORMAT__ directive (elf64); Test __OUTPUT_FORMAT__ directive (macho32).

## Important APIs/Data Structures
- Top-level structure: JSON array with 10 object(s).
- Observed fields: `description`, `id`, `format`, `source`, `option`, `target`, `ref`.
- Test ids/refs: ids `nasmformat`, refs `nasmformat`.
- Formats/options: formats `bin`, `elf32`, `elf64`, `macho32`, `macho64`, `aout`, `win32`, `win64`, `obj`, `ieee`; options `-E -Ox`.
- Target artifacts: `output: nasmformat-bin.out`, `output: nasmformat-elf32.out`, `output: nasmformat-elf64.out`, `output: nasmformat-macho32.out`, `output: nasmformat-macho64.out`, `output: nasmformat-aout.out`, `output: nasmformat-win32.out`, `output: nasmformat-win64.out`, `output: nasmformat-obj.out`, `output: nasmformat-ieee.out`.

## Control Flow
- The Travis test harness treats each object as an assembly invocation contract: select `format`, read `source`, add `option`, then compare the declared `target` artifacts.
- Objects with `ref` are variant cases that inherit the referenced base case while overriding selected fields such as `option`, `target`, `update`, or `error`.

## Dependencies
- Declared assembly sources: `nasmformat.asm`.
- Source files inside this worker scope: `sources/nasm/travis/test/nasmformat.asm`.
- No declared source outside this worker scope is referenced by the visible descriptor.
- Expected comparison artifacts include `output: nasmformat-bin.out`, `output: nasmformat-elf32.out`, `output: nasmformat-elf64.out`, `output: nasmformat-macho32.out`, `output: nasmformat-macho64.out`, `output: nasmformat-aout.out`, `output: nasmformat-win32.out`, `output: nasmformat-win64.out`, `output: nasmformat-obj.out`, `output: nasmformat-ieee.out`.

## Integration Points
- Integrated by the NASM Travis regression runner as configuration data rather than executable code.
- `format` selects the assembler backend; `option` toggles optimization, warning, macro, symbol, or error-mode coverage; `target` maps the run to golden files.

## Risks
- Descriptor drift is the main risk: source names, options, or target artifact names must stay aligned with fixtures and golden outputs.
- `ref`-based variants require correct inheritance in the test harness; a merge bug can make a compact descriptor test the wrong command line.

## Test/Build Signals
- Build/test signal: assemble `nasmformat.asm` as `bin`, `elf32`, `elf64`, `macho32`, `macho64`, `aout`, `win32`, `win64`, `obj`, `ieee` with options `-E -Ox`.
- Pass criteria are the declared target artifacts: `output: nasmformat-bin.out`, `output: nasmformat-elf32.out`, `output: nasmformat-elf64.out`, `output: nasmformat-macho32.out`, `output: nasmformat-macho64.out`, `output: nasmformat-aout.out`, `output: nasmformat-win32.out`, `output: nasmformat-win64.out`, `output: nasmformat-obj.out`, `output: nasmformat-ieee.out`.
