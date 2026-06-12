# Research: sources/pkgconf/cli/renderer-msvc.h

## Purpose
`renderer-msvc.h` declares the MSVC fragment renderer entry point used by the CLI core.

## Important APIs and Data Structures
The header includes libpkgconf and declares `pkgconf_fragment_render_ops_t *msvc_renderer_get(void)`. The returned object provides render operations compatible with `pkgconf_fragment_render_buf()`.

## Control Flow
There is no runtime flow in the header. Consumers call `msvc_renderer_get()` when MSVC syntax is requested, then store the returned operations pointer in CLI state for later fragment rendering.

## Dependencies
The header depends on libpkgconf's definition of `pkgconf_fragment_render_ops_t`. It is guarded by `RENDERER_MSVC_H`.

## Integration Points
`core.c` includes this header outside `PKGCONF_LITE` and uses it to switch output syntax. Any additional renderer operation fields added by libpkgconf would need the implementation to stay compatible.

## Risks
The API returns a pointer to static storage, so callers must not free or mutate it. The header is only useful when the implementation file is linked into the CLI target.

## Test and Build Signals
Compile the non-lite CLI and run an MSVC syntax query. Link failures would indicate the implementation is missing from the build target.
