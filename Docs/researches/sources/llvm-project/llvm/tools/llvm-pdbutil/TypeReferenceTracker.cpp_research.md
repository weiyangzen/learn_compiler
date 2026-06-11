# Research: sources/llvm-project/llvm/tools/llvm-pdbutil/TypeReferenceTracker.cpp

Source group: `group-007210-88fd7c996784`
Grouped report: `Docs/researches/groups/group-007210-88fd7c996784_research.md`

## `sources/llvm-project/llvm/tools/llvm-pdbutil/TypeReferenceTracker.cpp`
Computes the transitive set of type/index records referenced by symbol records in object or PDB inputs. `mark()` seeds the graph from module symbol subsections and global symbols, `addReferencedTypes()` decodes raw `TypeIndex` slices from discovered reference metadata, and `markReferencedTypes()` walks a worklist through `LazyRandomTypeCollection`, optionally resolving forward declarations to full TPI records via `TpiStream::findFullDeclForForwardRef`. Dependencies are CodeView symbol/type discovery helpers and native input abstractions; risks are several explicit `FIXME`s around unchecked discovery failure, truncated/OOB slices, unreported missing records, and no ID-root walk.
