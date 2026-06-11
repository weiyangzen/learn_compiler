# Research: sources/pkg-config/glib/glib/gversionmacros.h

Source group: `group-007629-30a8dd72752d`
Grouped report: `Docs/researches/groups/group-007629-30a8dd72752d_research.md`

## `sources/pkg-config/glib/glib/gversionmacros.h`
Purpose: defines preprocessor-level GLib version encoding, stable-version derivation, minimum/maximum supported API window, and availability/deprecation annotation macros.

- Important symbols: `G_ENCODE_VERSION(major,minor)`, `GLIB_VERSION_2_26` through `GLIB_VERSION_2_38`, `GLIB_VERSION_CUR_STABLE`, `GLIB_VERSION_PREV_STABLE`, `GLIB_VERSION_MIN_REQUIRED`, `GLIB_VERSION_MAX_ALLOWED`.
- Sanity checks: emits preprocessor errors if min required is newer than current stable, if max allowed is below min required, or if min required predates 2.26.
- Annotation layer: defines `GLIB_AVAILABLE_IN_ALL`, `GLIB_DEPRECATED_IN_X_Y`, `GLIB_DEPRECATED_IN_X_Y_FOR(f)`, and `GLIB_AVAILABLE_IN_X_Y` macros based on the selected min/max window.
- Dependencies: expects prior definition of `GLIB_MAJOR_VERSION`, `GLIB_MINOR_VERSION`, `GLIB_DEPRECATED`, `_GLIB_EXTERN`, `GLIB_UNAVAILABLE`, etc.
- Integration role: drives installed-header warnings and API visibility for downstream builds without changing runtime behavior.
- Risks: this header must be updated for each new stable minor release; stale macro sets would misclassify availability/deprecation windows.
- Study notes: odd minor versions are treated as development cycles, so `GLIB_VERSION_CUR_STABLE` points at the next even minor.
