# Research: sources/llvm-project/orc-rt/unittests/SPSWrapperFunctionBufferTest.cpp

## Purpose
Tests SPS serialization for `WrapperFunctionBuffer` contents.

## Important APIs and Data Structures
Uses `SPSWrapperFunctionBuffer`, `WrapperFunctionBuffer`, equality helper `WFBEQ`, and SPS test utilities.

## Control Flow
Tests empty, small, and large buffers by serializing and deserializing wrapper-function buffers and comparing size/data contents.

## Dependencies
Depends on wrapper-function-buffer SPS traits, SPS test utilities, and GoogleTest.

## Integration Points
Protects wrapper-function result/argument buffer transport through SPS layers.

## Risks
Risks include losing empty-buffer distinction, truncating large buffers, and mishandling ownership while serializing buffers.

## Test and Build Signals
Signals are passing `SPSWrapperFunctionBufferTest.EmptyBuffer`, `SmallBuffer`, and `BigBuffer`.
