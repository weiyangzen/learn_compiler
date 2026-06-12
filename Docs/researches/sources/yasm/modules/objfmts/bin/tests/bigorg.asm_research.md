# Research: sources/yasm/modules/objfmts/bin/tests/bigorg.asm

## Purpose
This fixture tests a very large 64-bit `org` value in flat binary output and use of the current-position symbol `$`.

## Important APIs/Data Structures
The file uses `[bits 64]`, `[org 0x000ffff100000000]`, labels `start` and `end`, `dd end-start`, and four moves of `$` into 64-bit registers with implicit and explicit `qword` sizing.

## Control Flow
There is no meaningful runtime sequence beyond linear instructions. Assembly emits the code length, labels `start`, encodes current-address loads, and labels `end`.

## Dependencies
It depends on 64-bit mode, large integer handling, ORG expression support, current-position expression resolution, and binary output seeking/address calculations.

## Integration Points
The binary test harness compares output against `bigorg.hex` and expected diagnostics in `bigorg.errwarn`.

## Risks
The ORG value is too large for some host file-seek paths, so the object format must distinguish logical addresses from physical output offsets. Current-position expressions must use the large origin without corrupting emitted bytes.

## Test/Build Signals
Expected bytes and warnings from `bigorg.hex`/`bigorg.errwarn` are the pass signals.
