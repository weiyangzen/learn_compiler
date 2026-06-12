# Research: sources/sparse/compat.h

## Purpose
This header declares sparse's small platform compatibility layer and shared allocation chunk size.

## Important APIs/data structures
It defines `CHUNK` as 32768 and declares `blob_alloc`, `blob_free`, and `string_to_ld`.

## Control flow
There is no logic here; platform-specific source files implement the declared functions.

## Dependencies
Consumers depend on exactly one compatible `compat-$(OS).o` being linked.

## Integration points
`allocate.c` uses `blob_alloc` and `blob_free`; floating literal parsing uses `string_to_ld` through sparse conversion paths.

## Risks
The `CHUNK` contract must match platform allocation implementation expectations. Selecting the wrong `OS` in the Makefile can break linking or portability assumptions.

## Test/build signals
Successful linking confirms one provider exists. Runtime allocation and floating literal validation exercise the contract.
