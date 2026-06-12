# Research: sources/valgrind/include/vki/vki-linux-landlock.h

## Purpose

`vki-linux-landlock.h` mirrors a small part of the Linux Landlock UAPI under Valgrind's VKI namespace. It gives syscall wrappers the ruleset attribute layout, rule type values, and ruleset creation flag needed to recognize Landlock sandboxing syscalls.

The file is derived from Linux 6.9.7 `include/uapi/linux/landlock.h`, but only includes the compact subset present here.

## Important APIs and Data Structures

`struct vki_landlock_ruleset_attr` is the central payload. It contains `handled_access_fs` for filesystem access rights and `handled_access_net` for network access rights, both as 64-bit masks.

`enum vki_landlock_rule_type` defines supported rule kinds: `VKI_LANDLOCK_RULE_PATH_BENEATH` for filesystem path hierarchy rules and `VKI_LANDLOCK_RULE_NET_PORT` for network port rules.

`VKI_LANDLOCK_CREATE_RULESET_VERSION` is the exposed create-ruleset flag used to query the supported Landlock ABI version rather than create a ruleset from attributes.

## Control Flow

This header has no runtime control flow. It is guarded by `__VKI_LANDLOCK_H` and only defines one struct, one enum, and one flag.

The implied syscall flow is Landlock's normal sequence: create or version-query a ruleset, add rules of the declared type, then restrict the current process. This header only describes the ruleset attribute and rule-type identifiers; detailed rule attribute structs and access-right bit constants are not present in this file.

## Dependencies

The header depends on the VKI fixed-width type `__vki_u64` from Valgrind's Linux include context. It does not include Linux headers directly.

## Integration Points

The primary integration point is Linux syscall wrapping for Landlock syscalls. `struct vki_landlock_ruleset_attr` lets wrappers validate the memory passed to ruleset creation, and `enum vki_landlock_rule_type` lets wrappers distinguish path-beneath and network-port rule additions.

Because Landlock constrains later process behavior rather than returning large kernel-owned data structures, this header mostly supports argument decoding and memory access validation rather than complex result parsing.

## Risks

The header is intentionally sparse. Linux Landlock defines many access-right bits and rule attribute structures that are not mirrored here, so wrappers needing deeper validation of `landlock_add_rule` payloads may require additional VKI definitions.

Landlock ABI versions evolve. The presence of `handled_access_net` and `VKI_LANDLOCK_RULE_NET_PORT` reflects newer network support; older kernels may reject those features, while newer kernels may add more rights or rule types not represented here.

## Test and Build Signals

Build signals are successful Linux compilation wherever Landlock syscall wrappers include this header.

Runtime signals include tests that query the Landlock ABI version using `VKI_LANDLOCK_CREATE_RULESET_VERSION`, create a ruleset with filesystem and network handled-access masks, add both path-beneath and network-port rules when supported by the kernel, and apply restrictions. Negative tests on kernels without Landlock or without network support help confirm graceful handling of `ENOSYS` or feature-version failures.
