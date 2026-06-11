# Research: sources/systemtap/java/Makefile.am

Source group: `group-007651-8e8ce225964e`
Grouped report: `Docs/researches/groups/group-007651-8e8ce225964e_research.md`

## `sources/systemtap/java/Makefile.am`
**Purpose:** Automake source for building/installing the Java Byteman helper pieces. **Important symbols/config:** `HAVE_JAVA` gates everything; `AM_CFLAGS` adds JNI and SystemTap include paths plus `-fPIC -shared`; outputs are `libHelperSDT.so`, `HelperSDT.jar`, and installed script `stapbm`. **Dependencies/integration:** Builds the JNI shared object from `HelperSDT.c/.h`, compiles `org/systemtap/byteman/helper/HelperSDT.java`, jars the class, and installs both artifacts into `$(pkglibexecdir)`. **Risks/study notes:** `.so` is built as a `noinst_PROGRAMS` target rather than a library target, and the class rule expects a generated `.java` source to exist at build time; the JNI include path is Linux-specific here.
