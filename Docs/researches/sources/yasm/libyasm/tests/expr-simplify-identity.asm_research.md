# Research: sources/yasm/libyasm/tests/expr-simplify-identity.asm

## Purpose

`expr-simplify-identity.asm` verifies that identity terms in memory-address expressions simplify without changing effective address encoding.

## Important APIs/Data Structures

It defines `d_key equ 0`, labels `cachedata` and `dtable`, and encodes `cmp al, [esi + (dtable-cachedata) + ebx*4 + d_key]`.

## Control Flow

The assembler folds `d_key` to zero, computes the label difference, simplifies the address expression, and selects the correct x86 addressing mode.

## Dependencies

It depends on EQU handling, expression simplification, effective-address parsing, scale/index/base encoding, and binary output.

## Integration Points

The fixture protects expression simplification behavior that feeds instruction encoding.

## Risks

If zero terms are not removed or label differences are mishandled, the encoder could reject the address or emit a wrong displacement.

## Test and Build Signals

The expected `.hex` output should encode a valid compare with the folded displacement and scaled index.
