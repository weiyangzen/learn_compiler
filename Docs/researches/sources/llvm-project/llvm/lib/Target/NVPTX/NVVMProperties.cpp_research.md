# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVVMProperties.cpp

Source group: `group-006544-180bf127c878`
Grouped report: `Docs/researches/groups/group-006544-180bf127c878_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVVMProperties.cpp`
- Purpose: central utility layer for reading NVVM function attributes and legacy `nvvm.annotations` metadata, including kernel launch dimensions, opaque texture/surface/sampler markers, managed globals, argument lowering flags, and call alignment metadata.
- Important symbols: `AnnotationCache`, `findOneNVVMAnnotation`, `findAllNVVMAnnotation`, `getFnAttrParsedInt`, `getFnAttrParsedVector`, `getOverall*` helpers, `isParamGridConstant`, and `getAlign(const CallInst&, unsigned)`.
- Dependencies: LLVM IR metadata/attribute APIs, `NVVMAttributes.h` string constants, and `ModRef` capture analysis helpers used to justify `grid_constant` lowering for `byval` args.
- Integration: this file is the query surface consumed by NVPTX passes such as `NVVMIntrRange`, plus lowering code that needs NVVM-specific semantic flags without directly parsing metadata.
- Risks: locking is subtle. Cache lookup helpers acquire `AC.Lock` and then call cache-fill helpers that also lock the same mutex, so correctness depends on `sys::Mutex` reentrancy/behavior. Attribute parsing emits hard context errors on malformed integer lists.
- Study notes: `getOverallMaxNTID`/`getOverallReqNTID` intentionally model PTX’s “product-only” semantics, not per-dimension guarantees. `getAlign(CallInst)` preserves compatibility with legacy `"callalign"` metadata after first checking proper stack-alignment attributes.
