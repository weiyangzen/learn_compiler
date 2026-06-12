# Research: sources/llvm-project/mlir/lib/IR/DialectResourceBlobManager.cpp

## Purpose

`DialectResourceBlobManager.cpp` implements thread-safe storage for named assembly resource blobs owned by a dialect. It is used by dialect resource interfaces to declare, update, look up, and enumerate binary blobs referenced from IR, such as dense resource element payloads in the builtin dialect.

## Important APIs/data structures

- `DialectResourceBlobManager::lookup(StringRef)` returns a `BlobEntry *` for an existing name or `nullptr`.
- `DialectResourceBlobManager::update(StringRef, AsmResourceBlob &&)` replaces the blob for an existing entry.
- `DialectResourceBlobManager::insert(StringRef, std::optional<AsmResourceBlob>)` inserts a uniquely named `BlobEntry`, suffixing duplicate names with `_1`, `_2`, and so on.
- `DialectResourceBlobManager::getBlobMap(function_ref<void(const StringMap<BlobEntry> &)>)` provides read-locked access to the complete blob map.
- Internal state is guarded by `blobMapLock` using LLVM smart scoped reader/writer locks.

## Control Flow

Lookups take a reader lock, search the `StringMap`, and return the stored entry address when found. Updates first look up the entry and assert that it exists, then set the new blob on that entry. Insertions take a writer lock and try the requested name first. If that name already exists, the code appends an underscore and an increasing counter to a `SmallString`, retrying until a unique key is inserted. Once inserted, the entry is initialized with the actual map key and optional blob. Full-map access takes a reader lock and invokes the provided accessor while the map is protected.

## Dependencies

The file depends on `mlir/IR/DialectResourceBlobManager.h`, `AsmResourceBlob`, LLVM `StringMap`, `SmallString`, `Twine`, and smart reader/writer lock utilities.

## Integration Points

The builtin dialect resource interface in `BuiltinDialect.cpp` uses this manager to declare and parse resources. `DenseResourceElementsAttr` in `BuiltinAttributes.cpp` obtains a `DenseResourceElementsHandle` through the manager and later reads blob data from the handle. Assembly parsing updates declared entries with parsed blob data, while assembly printing enumerates referenced blobs for resource emission.

## Risks

Returned `BlobEntry *` values point into the map and assume entries remain stable after insertion. Callers must not update nonexistent names because `update()` asserts. The duplicate-name suffixing policy changes user-provided names when collisions occur, so consumers must use the returned entry key rather than assume the requested key survived. `getBlobMap()` executes an arbitrary callback under a reader lock; callers should avoid re-entering mutating manager APIs from that callback.

## Test/build signals

Build signals come from compiling resource-aware IR sources into `MLIRIR`. Runtime tests should insert unique and duplicate names, verify suffix generation, look up existing and missing entries, update parsed blobs, enumerate the map, and round-trip dense resource elements through assembly. Threaded tests should exercise concurrent lookups and insertions if the resource manager is changed.
