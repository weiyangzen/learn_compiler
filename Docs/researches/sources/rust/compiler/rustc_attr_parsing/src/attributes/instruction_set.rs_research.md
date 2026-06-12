# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/instruction_set.rs

## Purpose
Parses `#[instruction_set(arm::a32)]` and `#[instruction_set(arm::t32)]` for functions/closures on ARM targets with interworking support.

## Important APIs/data structures
`InstructionSetParser` implements `SingleAttributeParser` and emits `AttributeKind::InstructionSet(InstructionSetAttr::{ArmA32, ArmT32})`.

## Control flow
Conversion requires a single list element, then parses the meta path as two segments: architecture and instruction-set. Only `arm::a32` and `arm::t32` are accepted. If the target lacks Thumb interworking, it emits `UnsupportedInstructionSet`.

## Dependencies
Uses `InstructionSetAttr`, target information from `AcceptContext.sess`, shared diagnostics, and expected-argument helpers.

## Integration points
The resulting attribute feeds backend/codegen behavior for target-specific instruction selection.

## Risks
The parser only recognizes ARM forms; adding architectures requires updating accepted symbols, path validation, and target capability checks together.

## Test/build signals
Test valid ARM A32/T32, unsupported target triples, malformed path segment counts, wrong architecture/set names, and target-placement warnings.
