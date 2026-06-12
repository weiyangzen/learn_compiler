# Research: sources/nasm/travis/test/ret.json

## Purpose
This JSON file defines 6 Travis test case(s) for NASM: Test all the flavors of RET (16 bit) Additional visible variant(s): Test all the flavors of RET (32 bit); Test all the flavors of RET (64 bit); Test all the flavors of RET (err 16 bit).

## Important APIs/Data Structures
- Top-level structure: JSON array with 6 object(s).
- Observed fields: `description`, `id`, `format`, `source`, `option`, `target`, `ref`, `error`.
- Test ids/refs: ids `ret`, refs `ret`.
- Formats/options: formats `bin`; options `-Ox -DTEST_BITS=16`, `-Ox -DTEST_BITS=32`, `-Ox -DTEST_BITS=64`, `-Ox -DERROR -DTEST_BITS=16`, `-Ox -DERROR -DTEST_BITS=32`, `-Ox -DERROR -DTEST_BITS=64`.
- Target artifacts: `output: ret-16.bin`, `output: ret-32.bin`, `output: ret-64.bin`, `stderr: ret-16.stderr`, `stderr: ret-32.stderr`, `stderr: ret-64.stderr`.

## Control Flow
- The Travis test harness treats each object as an assembly invocation contract: select `format`, read `source`, add `option`, then compare the declared `target` artifacts.
- Objects with `ref` are variant cases that inherit the referenced base case while overriding selected fields such as `option`, `target`, `update`, or `error`.

## Dependencies
- Declared assembly sources: `ret.asm`.
- Source files inside this worker scope: `sources/nasm/travis/test/ret.asm`.
- No declared source outside this worker scope is referenced by the visible descriptor.
- Expected comparison artifacts include `output: ret-16.bin`, `output: ret-32.bin`, `output: ret-64.bin`, `stderr: ret-16.stderr`, `stderr: ret-32.stderr`, `stderr: ret-64.stderr`.

## Integration Points
- Integrated by the NASM Travis regression runner as configuration data rather than executable code.
- `format` selects the assembler backend; `option` toggles optimization, warning, macro, symbol, or error-mode coverage; `target` maps the run to golden files.

## Risks
- Descriptor drift is the main risk: source names, options, or target artifact names must stay aligned with fixtures and golden outputs.
- `ref`-based variants require correct inheritance in the test harness; a merge bug can make a compact descriptor test the wrong command line.
- This descriptor expects an error outcome (`expected`), so successful assembly can indicate a regression.

## Test/Build Signals
- Build/test signal: assemble `ret.asm` as `bin` with options `-Ox -DTEST_BITS=16`, `-Ox -DTEST_BITS=32`, `-Ox -DTEST_BITS=64`, `-Ox -DERROR -DTEST_BITS=16`, `-Ox -DERROR -DTEST_BITS=32`, `-Ox -DERROR -DTEST_BITS=64`.
- Pass criteria are the declared target artifacts: `output: ret-16.bin`, `output: ret-32.bin`, `output: ret-64.bin`, `stderr: ret-16.stderr`, `stderr: ret-32.stderr`, `stderr: ret-64.stderr`.
