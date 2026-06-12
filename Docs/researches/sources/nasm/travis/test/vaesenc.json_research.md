# Research: sources/nasm/travis/test/vaesenc.json

## Purpose
This JSON declares the AES/VAES encoding regression test.

## Important APIs/Data Structures
The object includes `description`, `id` `vaesenc`, `format` `bin`, `source` `vaesenc.asm`, `option` `-Ox`, and target `vaesenc.bin`.

## Control Flow
The harness assembles the source once with optimization and compares the flat binary result.

## Dependencies
It depends on the JSON test runner and the adjacent source file.

## Integration Points
It maps the bug-reference assembly fixture into the automated NASM binary-output test suite.

## Risks
Changing options or format would make the output no longer comparable to the intended optimized flat binary.

## Test/Build Signals
The test passes when `vaesenc.bin` matches the expected artifact without unexpected stderr.
