# Research: sources/llvm-project/orc-rt/unittests/IntervalMapTest.cpp

## Purpose
Tests interval-map insertion, coalescing, erasure, splitting, and non-coalescing value behavior.

## Important APIs and Data Structures
Uses `IntervalMap`, integer intervals, mapped values, and a non-comparable struct for non-coalescing mode.

## Control Flow
Tests insert adjacent/overlapping intervals, verify coalescing with previous/following/both neighbors, erase ranges that split intervals on left/right/both sides, and ensure non-coalescing maps do not require value equality.

## Dependencies
Depends on `IntervalMap.h` and GoogleTest.

## Integration Points
Protects interval storage utilities used by memory/resource tracking code in ORC-RT or adjacent components.

## Risks
Risks include off-by-one interval endpoints, incorrect coalescing across unequal values, and erase paths leaving fragmented or overlapping intervals.

## Test and Build Signals
Signals are passing `IntervalMapTest.*` cases.
