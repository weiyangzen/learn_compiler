# Research: sources/pahole/lib/Makefile

## Purpose
This Makefile builds a Linux kernel module named `ctracer.ko` from generated and static collector/relay sources. It also defines clean-up and callgraph generation targets for ctracer/OSTRA runtime analysis.

## Important APIs/Data Structures
- `obj-m := ctracer.o` declares the kernel module target.
- `ctracer-y := ctracer_collector.o ctracer_relay.o` lists linked objects.
- `CLASS=sock` configures the traced class name for generated artifacts.
- `KDIR` defaults to `/lib/modules/$(shell uname -r)/build`.
- `cu_blacklist_file`, `LOG`, and generated files drive ctracer and OSTRA post-processing.

## Control Flow
The default target invokes the kernel build system with `$(MAKE) -C $(KDIR) SUBDIRS=$(PWD) modules`. `clean` deletes module build outputs plus generated ctracer and OSTRA artifacts. The generated `ctracer_collector.c` target runs `ctracer` against the current kernel `vmlinux`. The `callgraph` target builds/uses `ctracer2ostra`, converts `/tmp/ctracer.log` to OSTRA format, and invokes `ostra-cg`.

## Dependencies
It depends on a configured kernel build tree, kernel debug `vmlinux`, `ctracer`, a CU blacklist file, a C compiler, `ctracer2ostra.c`, Python OSTRA tooling, and the local `ctracer_relay.c`.

## Integration Points
This file ties the kernel relay module, generated collector code, and OSTRA callgraph tooling together. It emits class-specific files such as `$(CLASS).fields`, `$(CLASS).functions`, and `$(CLASS).callgraph`.

## Risks
The Makefile assumes legacy kernel build variables such as `SUBDIRS`, which may need `M=` on newer kernels. Paths to `vmlinux` and the CU blacklist are distribution-specific. The clean target is broad but scoped to generated names; changing `CLASS` changes some but not all artifact assumptions.

## Test/Build Signals
Successful `make` indicates the kernel headers/build tree and generated collector are compatible. `make callgraph` validates the end-to-end tracing post-processing path from log conversion to HTML callgraph generation.
