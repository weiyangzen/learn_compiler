# Research: sources/llvm-project/openmp/runtime/src/thirdparty/ittnotify/ittnotify_types.h

## Purpose

This small header defines ITT Notify group identifiers and a macro for constructing the string-to-group lookup table used during dispatcher initialization. It is the common vocabulary for deciding which families of ITT APIs should be active.

## Important APIs and Data Structures

- `__itt_group_id` is a bitmask enum. It includes `__itt_group_none`, legacy/control/thread/mark/sync/fsync/jit/model/counter/frame/stitch/heap/structure/suppress/arrays/module groups, and `__itt_group_all = -1`.
- `__itt_group_splitter_min` and `__itt_group_splitter_max` mark a range used by `ittnotify_static.cpp` as a workaround to force some groups on when parsing `INTEL_ITTNOTIFY_GROUPS`.
- `__itt_group_list` pairs a group id with its textual name.
- `ITT_GROUP_LIST(varname)` emits a static table mapping names such as `"all"`, `"control"`, `"thread"`, `"sync"`, `"model"`, `"counter"`, and `"module"` to the corresponding group bits.

## Control Flow

There is no runtime control flow in this file. Consumers instantiate `ITT_GROUP_LIST(group_list)`, then scan until the `{__itt_group_none, NULL}` sentinel. In `ittnotify_static.cpp`, parsed environment tokens are compared with each `name` and accumulated into a `__itt_group_id` bitmask.

## Dependencies

This header is self-contained apart from standard C enum and struct syntax. It uses `#pragma pack(push, 8)` around `__itt_group_list` to keep the table layout stable with the surrounding ITT structures.

## Integration Points

`ittnotify_static.h` attaches these group masks to every API entry, and `ittnotify_static.cpp` uses the masks to filter symbol resolution. Environment variables such as `INTEL_ITTNOTIFY_GROUPS`, `KMP_FOR_TPROFILE`, and `KMP_FOR_TCHECK` are meaningful only because their parsed values are expressed as `__itt_group_id` bits. Any tool-facing group name change here affects runtime configuration compatibility.

## Risks

The enum is used as a signed bitmask because `__itt_group_all` is `-1`; code that assumes unsigned-only values may mishandle it. The splitter constants are actual group values, not separate metadata, so inserting new groups near that range can change the workaround behavior in `__itt_get_groups`. Duplicate or renamed strings in `ITT_GROUP_LIST` would change environment parsing without compiler errors.

## Test and Build Signals

Builds should verify that all users agree on the packed struct layout. Runtime initialization tests should parse `INTEL_ITTNOTIFY_GROUPS=thread,sync,module` and confirm the expected bitmask, parse `all`, and reject unknown names without enabling unrelated groups. A static check comparing `ittnotify_static.h` group references against this enum catches stale group names.
