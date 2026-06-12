# Research: sources/newlib-cygwin/config/gcc-plugin.m4

## Purpose
`config/gcc-plugin.m4` checks whether GCC can be built with plugin support and finds linker-plugin options for archive tools.

## Important APIs/data structures
It defines `GCC_ENABLE_PLUGINS` and `GCC_PLUGIN_OPTION`. Important variables include `enable_plugin`, `default_plugin`, `pluginlibs`, `export_sym_check`, `plugin_rdynamic`, `have_pic_shared`, `plugin_names`, `plugin_so`, and caller-provided plugin option variables such as `AR_PLUGIN_OPTION`.

## Control flow
`GCC_ENABLE_PLUGINS` parses `--enable-plugin`, checks whether linked executables export symbols directly or with `-rdynamic`, searches for `dlopen` in `libdl`, and verifies `-fPIC -shared` linking. Explicit plugin requests error if requirements fail. `GCC_PLUGIN_OPTION` asks the compiler for known LTO plugin names, tests whether `ar --plugin ... rc` works, and returns the usable option.

## Dependencies
It depends on Autoconf, C compiler/linker support, `objdump` or `nm`, `grep`, `dlopen`, shared library support, and an archive tool detected as `AR`.

## Integration points
Top-level configure uses these macros to set plugin build support and archive plugin options consumed by `Makefile.tpl` variables such as `AR = @AR@ @AR_PLUGIN_OPTION@`.

## Risks
Cross or Canadian builds may be unable to inspect host executable symbols. Plugin file names are hard-coded to common GCC LTO plugin names and may miss renamed runtimes.

## Test/build signals
Configure should report exported symbol support, `-rdynamic` when needed, `-fPIC -shared`, and a `--plugin` option when available. Archive tests failing clear the plugin option.
