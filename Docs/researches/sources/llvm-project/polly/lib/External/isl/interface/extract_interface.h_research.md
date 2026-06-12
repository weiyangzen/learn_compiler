# Research: sources/llvm-project/polly/lib/External/isl/interface/extract_interface.h

## Purpose

`extract_interface.h` exposes the shared annotation query used by the interface extraction and generator code.

## Important APIs and Data Structures

- Declares `bool has_annotation(clang::Decl *decl, const char *name)`.
- Uses `clang::Decl` from Clang AST as the inspected declaration type.

## Control Flow

There is no local implementation. Callers pass a Clang declaration and an annotation name; the implementation in `extract_interface.cc` scans annotation attributes and reports whether the exact annotation is present.

## Dependencies

The header includes `<clang/AST/Decl.h>`. Consumers must link with the extractor implementation and compatible Clang libraries.

## Integration Points

`generator.cc` uses `has_annotation` to classify exported declarations, constructors, overloads, ownership behavior, and subclass metadata. `extract_interface.cc` uses it to filter declarations seen by the AST consumer.

## Risks

The function is a thin but central contract: if Clang changes annotation representation or if annotation macro expansion changes, all generator classification can be affected. Exact string matching means spelling changes in annotations need coordinated updates.

## Test and Build Signals

Signals include successful extraction of known annotated declarations, rejection of unannotated declarations, and generator tests that confirm constructor/overload/subclass annotations are detected through this API.
