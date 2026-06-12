# Research: sources/llvm-project/mlir/lib/RegisterAllExtensions.cpp

## Purpose
Registers broad MLIR dialect extensions, conversion interfaces, and transform dialect extensions into a `DialectRegistry`.

## Important APIs/data structures
Defines `mlir::registerAllExtensions(DialectRegistry &)`. It calls conversion interface registration functions, all-extension helpers for selected dialects, transform dialect extension registrars, and notes that LLVM IR translations are registered elsewhere.

## Control Flow
Registration proceeds in groups: conversion-to-LLVM/EmitC interfaces, dialect-specific all-extension hooks, transform dialect extensions, and architecture/dialect transform extensions.

## Dependencies
Depends on conversion, transform, dialect extension, and LLVMIR translation headers for the listed dialects.

## Integration Points
Intended for tools that need broad transform/conversion functionality. Complements `registerAllDialects` and translation registration helpers.

## Risks
The source comment warns compiler builders should usually register only needed extensions. Over-registering can hide missing explicit dependencies in downstream tools.

## Test/build signals
Build/link success plus tool tests that use transform or conversion interfaces through a registry created by this helper.
