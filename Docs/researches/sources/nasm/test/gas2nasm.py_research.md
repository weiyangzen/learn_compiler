# Research: sources/nasm/test/gas2nasm.py

## Purpose
Converts selected GNU assembler test-listing records into NASM syntax and optional raw byte text for derived NASM instruction tests.

## Important APIs/Data Structures
The main functions are `setup`, `read`, `commas`, `write`, `write_rawbytes`. Command-line options parsed with `optparse` include `-i`, `-o`, `-b`, `-r`. The script represents extracted assembler records as two-field lists containing the raw-byte column and instruction text column.

## Control Flow
`setup()` parses options, `read()` scans the input file for bracket-prefixed listing rows, `commas()` normalizes selected Intel/GAS syntax fragments, and the writer path emits a NASM `bits` directive plus converted instructions. If raw output is requested, the raw byte column is written separately for downstream comparison.

## Dependencies
This file depends on Python modules `sys`, `os`, `optparse`, `re`, a GAS testsuite/listing input whose interesting rows begin with `[`, and NASM syntax assumptions encoded in the replacement table.

## Integration Points
It is an offline test-generation helper: converted output becomes NASM assembly fixtures, while optional raw-byte output can seed expected encodings for comparison.

## Risks
The parser uses fixed column slicing and small text substitutions, so different GAS listing formats, tabs, or operand spellings can produce invalid NASM output. It also assumes Python string/byte indexing behavior compatible with the interpreter used to run it.

## Test/Build Signals
A successful signal is generation of an assembly file beginning with the requested `bits` mode and containing converted instruction lines that NASM can assemble. Raw-output mode should produce byte text aligned with the generated instruction sequence.
