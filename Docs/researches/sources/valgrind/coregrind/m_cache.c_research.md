# Research: sources/valgrind/coregrind/m_cache.c

## Purpose
This file autodetects host cache topology and stores it in `VexArchInfo::hwcache_info` for VEX and Valgrind core consumers. It supports detailed x86/amd64 CPUID decoding, s390x ECAG-based cache discovery, minimal ARM64 cache-block metadata, and fallback "no cache info" behavior for other supported architectures.

## Important APIs and Data Structures
- The exported API is `VG_(machine_get_cache_info)(VexArchInfo *vai)`.
- `VexCacheInfo` holds `num_levels`, `num_caches`, `icaches_maintain_coherence`, and an allocated `VexCache` array.
- `VEX_CACHE_INIT` constructs cache descriptors with kind, level, size, line size, and associativity.
- x86/amd64 helpers include `Intel_cache_info`, `AMD_cache_info`, `decode_AMD_cache_L2_L3_assoc`, and `get_caches_from_CPUID`.
- s390x helpers use `ecag` to query topology, line size, total size, and associativity.

## Control Flow
- `VG_(machine_get_cache_info)` calls architecture-specific `get_cache_info`.
- x86/amd64 code calls `VG_(has_cpuid)`, reads vendor strings, then dispatches Intel descriptor parsing, AMD extended-leaf parsing, or VIA fallback descriptors.
- Intel handling first processes CPUID leaf 2 descriptor bytes and can switch to deterministic cache leaf 4 when descriptor `0xff` appears.
- AMD handling reads leaves `0x80000005` and `0x80000006`, applies the Duron A0 correction, and allocates D1, I1, L2, and optional L3 descriptors.
- s390x reads topology, counts cache descriptors by level and kind, allocates exact storage, then fills descriptors.
- After discovery, the common path validates topology with `cache_info_is_sensible`, writes debug logs, and frees/reset descriptors on failure.

## Dependencies
- Depends on core libc wrappers, assertions, memory allocation, machine declarations, debug logging, and `libvex.h`.
- x86/amd64 depends on `pub_core_cpuid.h` and the assembly helpers in `m_cpuid.S`.
- ARM64 uses inline assembly to read `dczid_el0`; s390x uses inline ECAG instruction encoding.

## Integration Points
- VEX receives cache metadata via `VexArchInfo`, influencing instrumentation and generated-code assumptions.
- Debug logs under the `"cache"` component expose successful and failed autodetection.
- CPUID wrappers are shared with other CPU-feature detection paths through `pub_core_cpuid.h`.

## Risks
- Intel descriptor tables are large, historical, and can miss or misinterpret new processors.
- Some platform branches intentionally return no full cache information, leaving callers to tolerate empty metadata.
- Allocated cache arrays must be freed on invalid topology; the reset path handles this but depends on consistent ownership.
- ARM64 records data-zero block behavior but does not fill full cache topology.
- Inline assembly is architecture-sensitive and must match compiler ABI constraints.

## Test and Build Signals
- Build coverage must include at least one x86/amd64 configuration and should include s390x or ARM64 where supported.
- Runtime debug logs should show "Autodetected cache info is sensible" on supported hosts.
- Tests can check that invalid or unknown CPUID paths return `False` and leave `hwcache_info` empty.
- Hardware diversity is important: Intel deterministic leaf 4, AMD extended leaves, VIA fallback, and unsupported vendors each exercise different paths.
