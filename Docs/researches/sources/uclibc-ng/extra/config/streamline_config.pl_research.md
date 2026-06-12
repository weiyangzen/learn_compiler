# Research: sources/uclibc-ng/extra/config/streamline_config.pl

## Purpose
`streamline_config.pl` trims a kernel-style configuration to keep only modules currently loaded, while preserving required dependencies and selected symbols. It supports local module and local yes configuration workflows.

## Important APIs/Data Structures
Important hashes are `%depends`, `%selects`, `%prompts`, `%objects`, `%modules`, `%configs`, `%orig_configs`, `%setconfigs`, `and %process_selects. Key functions include read_config`, `read_kconfig`, `convert_vars`, `parse_config_depends`, `parse_config_selects`, `loop_depend`, `and loop_select`.

## Control Flow
The script finds an input config from `.config`, `/proc/config.gz`, `/boot`, `or embedded kernel config sources`, `parses options`, `scans Makefiles for obj-$(CONFIG_*) to object mappings`, `reads loaded modules from lsmod or $LSMOD`, maps modules to configs, parses Kconfig dependencies/selects, repeatedly adds needed dependency configs, then rewrites the original config by disabling unneeded module entries.

## Dependencies
It depends on Perl, `Getopt::Long`, `find`, `uname`, `optional zcat`, `optional scripts/extract-ikconfig`, `Makefile/Kconfig conventions`, `and either lsmod or an LSMOD` environment override.

## Integration Points
It is a standalone helper script for Kconfig-based builds. It can read a passed source tree and top-level Kconfig file to improve dependency/select handling.

## Risks
Dependency parsing is regex-based and intentionally approximate. It ignores boolean operators when collecting dependency symbols. The code contains a likely typo using `$orig_configs{conf}` without `$` in one condition. Custom or binary modules may not map to Makefile objects.

## Test/Build Signals
Signals include diagnostic `using config`, warnings for modules without configs, generated config output on stdout, debug traces with `LOCALMODCONFIG_DEBUG`, and successful follow-up `make oldconfig`.
