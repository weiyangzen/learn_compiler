# Research: sources/valgrind/include/vki/vki-linux-drm.h

## Purpose

`vki-linux-drm.h` mirrors Linux Direct Rendering Manager UAPI definitions under Valgrind's `vki_` and `VKI_` names. It gives Valgrind syscall and ioctl wrappers the struct layouts and ioctl request numbers needed to reason about DRM, KMS, GEM, PRIME, sync object, lease, and legacy i915 driver calls.

The file is derived from Linux DRM headers and does not implement graphics behavior. Its role is ABI description: request encoding, user-pointer fields, fixed-width scalar fields, and data structures passed through `ioctl`.

## Important APIs and Data Structures

The generic DRM section defines handles and basic request payloads such as `vki_drm_context_t`, `vki_drm_drawable_t`, `vki_drm_magic_t`, `struct vki_drm_version`, `struct vki_drm_unique`, `struct vki_drm_control`, `struct vki_drm_map`, `struct vki_drm_client`, `struct vki_drm_stats`, `struct vki_drm_lock`, `struct vki_drm_buf_desc`, `struct vki_drm_buf_info`, `struct vki_drm_buf_free`, `struct vki_drm_buf_map`, `struct vki_drm_dma`, `struct vki_drm_ctx`, and `struct vki_drm_ctx_res`.

Display and synchronization structures include `union vki_drm_wait_vblank`, `struct vki_drm_modeset_ctl`, `struct vki_drm_mode_modeinfo`, `struct vki_drm_mode_card_res`, `struct vki_drm_mode_crtc`, `struct vki_drm_mode_get_encoder`, `struct vki_drm_mode_get_property`, `struct vki_drm_mode_connector_set_property`, `struct vki_drm_mode_get_blob`, `struct vki_drm_mode_fb_cmd`, `struct vki_drm_mode_mode_cmd`, `struct vki_drm_mode_cursor`, `struct vki_drm_mode_crtc_lut`, `struct vki_drm_syncobj_handle`, `struct vki_drm_prime_handle`, and `struct vki_drm_mode_create_lease`.

Memory-management structures include legacy AGP and scatter/gather payloads plus GEM payloads: `struct vki_drm_agp_mode`, `struct vki_drm_agp_buffer`, `struct vki_drm_agp_binding`, `struct vki_drm_agp_info`, `struct vki_drm_scatter_gather`, `struct vki_drm_gem_close`, `struct vki_drm_gem_flink`, and `struct vki_drm_gem_open`.

The ioctl API is encoded through `VKI_DRM_IOCTL_BASE`, `VKI_DRM_IO`, `VKI_DRM_IOR`, `VKI_DRM_IOW`, and `VKI_DRM_IOWR`, followed by many `VKI_DRM_IOCTL_*` request constants for generic DRM, KMS mode setting, GEM, PRIME, sync object, and lease calls.

The i915-specific section defines command numbers, `VKI_DRM_IOCTL_I915_*` request constants, legacy command/batchbuffer structs, and GEM structs such as `struct vki_drm_i915_gem_create`, `struct vki_drm_i915_gem_pread`, `struct vki_drm_i915_gem_pwrite`, `struct vki_drm_i915_gem_mmap`, `struct vki_drm_i915_gem_execbuffer`, `struct vki_drm_i915_gem_exec_object`, `struct vki_drm_i915_gem_relocation_entry`, `struct vki_drm_i915_gem_set_tiling`, and `struct vki_drm_i915_gem_get_aperture`.

## Control Flow

This header has no runtime control flow. It is a set of type, enum, struct, and macro definitions guarded by `__VKI_LINUX_DRM_H`.

The main compile-time flow is ioctl construction. `VKI_DRM_IOCTL_*` macros expand through Valgrind's Linux ioctl encoding macros (`_VKI_IO`, `_VKI_IOR`, `_VKI_IOW`, `_VKI_IOWR`) using the DRM ioctl base `'d'`, request numbers, and payload types.

The data exchange flow implied by the structs is the standard DRM ioctl pattern: user space passes a pointer to one of these payload structs; the kernel reads, writes, or read-writes fields depending on the ioctl direction; nested `__user` pointers or `__vki_u64` pointer fields identify further user buffers for variable-length arrays and strings.

## Dependencies

The header depends on Valgrind's Linux VKI base definitions for fixed-width integer aliases such as `__vki_u32`, `__vki_u64`, `__vki_s32`, `vki_size_t`, the `__user` annotation macro, and ioctl encoding macros such as `_VKI_IOWR`.

It does not include other headers itself beyond relying on that surrounding include context. Several payload fields intentionally use `__vki_u64` rather than typed pointers to match 32/64-bit compatible Linux UAPI conventions.

## Integration Points

The primary integration point is Valgrind ioctl decoding and memory checking for DRM file descriptors. Wrappers can match `VKI_DRM_IOCTL_*` request numbers, determine direction and payload size, and inspect nested user pointers for driver APIs that copy arrays, command buffers, framebuffer IDs, connector lists, property blobs, GEM buffers, or i915 relocation lists.

The KMS structs integrate with display-server and graphics-stack workloads that query resources, CRTCs, connectors, encoders, framebuffers, gamma tables, cursor state, and mode blobs. The GEM, PRIME, and sync object structs integrate with GPU buffer-handle management and file-descriptor export/import paths.

The i915 section is an integration point for older Intel userspace drivers and tests that still issue i915-specific ioctl requests.

## Risks

DRM UAPI evolves continuously and is heavily driver-specific. This header only mirrors the definitions present here; missing newer ioctls or fields can lead Valgrind to treat valid graphics calls as unknown or fail to validate nested buffers.

Pointer handling is high risk. Some structs use typed `__user *` pointers, while newer KMS and GEM payloads encode user pointers as `__vki_u64`. Wrappers must interpret those fields according to the target ABI, not the host compiler pointer size.

The i915 ioctl constants are defined before some typedefs and structs appear later in the file. C permits type names in `sizeof` only when complete at macro expansion time, so use sites must include the whole header before expanding those macros.

Legacy DRM, AGP, and i915 definitions may be obsolete on modern kernels but still ABI-relevant. Removing or "modernizing" them would break older userspace compatibility.

## Test and Build Signals

Build signals include successful compilation of Linux Valgrind targets that include this header and expand representative generic DRM, KMS, and i915 ioctl macros.

Runtime signals include ioctl-wrapper tests or real workloads that issue `DRM_IOCTL_VERSION`, resource query ioctls, GEM open/close/create calls, PRIME handle-to-fd calls, sync object handle conversion, and i915 GEM operations. For memory-checking behavior, tests should include variable-length arrays and nested user pointers, because those are the common failure mode for DRM ioctl descriptions.

Layout-sensitive changes should be checked against the Linux UAPI DRM headers for struct size, alignment, fixed-width field types, ioctl numbers, and 32/64-bit compatibility.
