# Research: sources/rustc_codegen_gcc/tools/cspell_dicts/rustc_codegen_gcc.txt

## Purpose

This cspell dictionary file whitelists technical vocabulary that appears in the backend source tree.

## Important APIs and Data Structures

The data structure is a newline-separated word list. It contains backend-specific tokens such as GCC/GIMPLE terms, intrinsic names, target names, and rustc_codegen_gcc local abbreviations.

## Control Flow

Spell-check tooling loads the words and treats them as accepted terms while scanning comments, documentation, and identifiers.

## Dependencies

It depends on cspell-compatible dictionary loading and stable spelling of backend terminology.

## Integration Points

It integrates with documentation/lint workflows that check spelling in rustc_codegen_gcc files.

## Risks

Risks include masking real typos if words are added too broadly, or causing noisy CI failures if legitimate backend terms are missing.

## Test and Build Signals

The signal is spell-check completion without false positives for listed terms.
