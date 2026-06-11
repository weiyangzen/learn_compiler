# Research: sources/llvm-project/llvm/unittests/IR/VFABIDemanglerTest.cpp

Source group: `group-007251-75935e83d3c2`
Grouped report: `Docs/researches/groups/group-007251-75935e83d3c2_research.md`

## `sources/llvm-project/llvm/unittests/IR/VFABIDemanglerTest.cpp`
- Purpose: exhaustive unit coverage for `llvm/IR/VFABIDemangler.h` and related VFABI helpers. It validates demangling, `VFInfo` population, synthesized vector `FunctionType`s, attribute string handling, and variant lookup on calls.
- Important symbols/configuration: `VFABIParserTest` centralizes `invokeParser`, `isMasked`, and `getFunctionType`; shared expected types (`FTyMaskVLen2_i32`, `FTyNoMaskVLen2_i32`, `FTyMaskedVLA_i32`) encode canonical signatures. Tests cover ISA tokens (`n/s/b/c/d/e/_LLVM_/unknown`), fixed vs scalable VFs, masking, linear/uniform params, alignment suffixes, vector-name overrides, and unsupported type rejection.
- Dependencies/integration/risk/study notes: depends on IR parsing (`parseAssemblyString`, `parseType`), `VFABI::tryDemangleForVFABI`, `VFABI::createFunctionType`, `VFDatabase::getMappings`, and LLVM attribute plumbing. This file is effectively the executable spec for mangling grammar and vector-function ABI metadata; it is brittle to grammar or type-lowering changes, especially scalable-vector inference and struct-return support.
