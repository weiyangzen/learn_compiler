# Research: sources/valgrind/include/vki/vki-solaris-repcache.h

## Purpose

`vki-solaris-repcache.h` describes the Solaris repository cache door protocol structures and request identifiers needed by Valgrind's Solaris kernel-interface layer. The repository cache protocol is consolidation-private, so this header records the ABI pieces Valgrind needs to understand door calls made by Solaris service-management clients.

## Important APIs/Data Structures

- `VKI_REPOSITORY_DOOR_BASEVER` and `VKI_REPOSITORY_DOOR_VERSION` encode the repository door protocol version.
- `enum vki_rep_protocol_requestid` lists protocol requests. Its contents vary for `SOLARIS_REPCACHE_PROTOCOL_VERSION` values 21, 23, 25, 26, 27, and 31.
- `VKI_REPOSITORY_DOOR_NAME` and `VKI_REP_PROTOCOL_NAME_LEN` define the door path and fixed name buffer size.
- `vki_repcache_entity_id_t` is a `vki_uint32_t` entity identifier.
- Door-level enums and structs include `enum vki_repository_door_requestid`, `enum vki_repository_door_statusid`, `vki_repository_door_request_t`, and `vki_repository_door_response_t`.
- Protocol request structs include entity setup/name/FMRI/get/get-child/parent/root/reset/teardown, iterator read/read-value/request/start, and property request layouts.

## Control Flow

The main control flow is preprocessor selection by `SOLARIS_REPCACHE_PROTOCOL_VERSION`. Each supported version defines `VKI_REPOSITORY_DOOR_VERSION` and a compatible request-id enum. Unsupported versions stop compilation with `#error Unsupported repcache protocol version`. After version selection, the file defines common door names, status values, and request/response struct layouts.

## Dependencies

The header depends on `SOLARIS_REPCACHE_PROTOCOL_VERSION` being defined by configuration and on Valgrind `vki_uint32_t` types being available from surrounding Solaris `vki` headers. Its values mirror private Solaris `repcache_protocol.h`, so compatibility depends on the target OS protocol version rather than public stable headers.

## Integration Points

Solaris syscall and door-call wrappers can use these definitions to identify repository cache requests and describe user/kernel memory passed through the door IPC interface. It integrates with `vki-scnums-solaris.h` through the Solaris `door` syscall and with Solaris service-management behavior that talks to `/system/volatile/repository_door`.

## Risks

The protocol is private and versioned, so request enum ordering is ABI-sensitive. Using the wrong protocol version can misinterpret every request after an inserted enum member. Fixed-size name buffers and entity IDs must match the real Solaris layout for memory checking to be accurate. Unsupported future versions intentionally fail the build rather than guessing.

## Test/Build Signals

Build signals include successful Solaris builds for each configured `SOLARIS_REPCACHE_PROTOCOL_VERSION` and deliberate compile failure for unsupported versions. Runtime signals include correct Valgrind handling of SMF repository door traffic, accurate memory access checking for request structs, and no false positives when service-management tools perform entity, iterator, property-group, or notification operations.
