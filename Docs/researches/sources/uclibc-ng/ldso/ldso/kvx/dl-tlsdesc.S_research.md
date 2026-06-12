# Research: sources/uclibc-ng/ldso/ldso/kvx/dl-tlsdesc.S

## Purpose
Documents the KVX TLS descriptor assembly placeholder.

## Important APIs/Data Structures
When `__UCLIBC_HAS_TLS__ is defined`, `the file emits #error NOT IMPLEMENTED: THIS IS A SKELETON. Skeleton symbols include _dl_tlsdesc_return and`, `under SHARED`, `_dl_tlsdesc_dynamic`, `both containing errop`.

## Control Flow
No usable runtime control flow exists. TLS-enabled builds stop at preprocessing because of the explicit error.

## Dependencies
Depends on KVX assembler syntax only if the skeleton were allowed past preprocessing.

## Integration Points
Would integrate with TLS descriptor relocation/runtime support for KVX, but currently prevents such builds.

## Risks
KVX TLS descriptor support is not implemented. Enabling TLS for this path should fail loudly at build time.

## Test/Build Signals
Expected build signal with `__UCLIBC_HAS_TLS__` is the explicit preprocessor error. Non-TLS builds ignore the skeleton.
