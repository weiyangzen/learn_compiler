# Research: sources/valgrind/drd/tests/unified_annotations.h

## Purpose
This header provides a small compatibility layer that maps unified test annotations onto DRD annotations while also exposing weak ThreadSanitizer-style hook names. It lets the same tests communicate happens-before edges to DRD, Helgrind, and ThreadSanitizer-like tooling.

## Important APIs/data structures
The public macros are `U_ANNOTATE_NEW_MEMORY`, `U_ANNOTATE_HAPPENS_BEFORE`, `U_ANNOTATE_HAPPENS_AFTER`, and `U_ANNOTATE_HAPPENS_DONE`. The inline functions `U_AnnotateHappensBefore()` and `U_AnnotateHappensAfter()` call the native DRD annotation and then the weak hook. The weak noinline functions `AnnotateCondVarSignal()` and `AnnotateCondVarWait()` are intentionally interceptable marker functions with empty inline assembly bodies.

## Control flow
Including the header pulls in `../../drd/drd.h`. A happens-before call first invokes `ANNOTATE_HAPPENS_BEFORE(addr)` and then emits `AnnotateCondVarSignal(__FILE__, __LINE__, addr)`. A happens-after call invokes `ANNOTATE_HAPPENS_AFTER(addr)` and then emits `AnnotateCondVarWait(__FILE__, __LINE__, addr, NULL)`. `U_ANNOTATE_HAPPENS_DONE` wraps `ANNOTATE_HAPPENS_DONE` in a `do while` block.

## Dependencies
The header depends on DRD's annotation definitions from `drd.h` and on compiler support for GCC attributes `weak` and `noinline`. It has C++ guards around the weak functions so it can be included from both C and C++ test code.

## Integration points
Tests include this file when they need one spelling of annotations that multiple race detectors can observe. DRD sees the direct `ANNOTATE_*` macros, while other tools can intercept the weak `AnnotateCondVar*` symbols by name.

## Risks
The weak function definitions live in a header, so repeated inclusion across multiple translation units relies on weak linkage to avoid duplicate-definition problems. Tool behavior depends on the exact symbol names and signatures. The no-op assembly prevents easy optimization away, but compiler/linker changes could still affect interception if attributes are not honored.

## Test/build signals
A successful compile confirms that `drd.h` and the annotation macros are available. Runtime validation is indirect: tests using `U_ANNOTATE_*` should stop reporting races when the intended happens-before edges are recognized by the active detector.
