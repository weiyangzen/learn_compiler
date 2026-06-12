# Research: sources/nasm/test/weirdpaste.asm

## Purpose
Preprocessor token-pasting regression around numeric-looking tokens, floating exponents, and %assign after paste.

## Important APIs/Data Structures
%define, %macro, %assign, %+ token paste, %++ paste, __float32__, DW, DD, and macro calls dx/df.

## Control Flow
Pastes identifiers and numeric fragments, evaluates assignments, emits integer and float data, then checks a pasted exponent macro N.

## Dependencies
Depends on NASM built-in parser, preprocessor, instruction tables, and output backends named by test metadata; no runtime library dependency is present.

## Integration Points
Integrated through NASM test metadata comments or paired Travis JSON descriptors that invoke nasm and compare stdout, stderr, or produced binary/object files.

## Risks
Token paste can accidentally merge into floats or identifiers with different lexical meaning.

## Test/Build Signals
Preprocessor-only and binary Testname entries validate expanded text and produced bytes.
