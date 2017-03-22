<table><thead><tr><th>Linux</th><th>Windows</th><th>Development</th></tr></thead>
<tr><td>
<pre>/usr/[local/]
|- bin/
|  `- kiosk
|- lib/kiosk/
|  |- libcef.so
|  |- libEGL.so, libGLESv2.so, ...
|  |- icudtl.dat
|  `- natives_blob.bin, snapshot_blob.bin
|- lib/kiosk/plugins
|  |- libpphue.so
|  `- ...
`- share/kiosk/
   |- runtime
   |- resources/
   |  |- locales/
   |  `- cef.pak, devtools_resources.pak ...
   `- apps/default/
      |- index.html
      `- ...</pre>
</td><td>
<pre>C:\Program Files\Kiosk $VERSION
|- kiosk.exe
|- runtime\
|  |- runtime.exe
|  |- libcef.dll
|  |- libEGL.dll, libGLESv2.dll, ...
|  |- icudtl.dat
|  |- natives_blob.bin, snapshot_blob.bin
|  `- resources/
|     |- locales/
|     `- cef.pak, devtools_resources.pak ...
|- apps/default/
|  |- index.html
|  `- ...
`- plugins/
   |- pphue.dll
   `- ...</pre>
</td><td>
<pre>$PROJECT_BINARY_DIR/kiosk/
|- kiosk[.exe]
|- runtime/
|  |- runtime[.exe]
|  |- libcef.dll
|  |- libEGL.dll, libGLESv2.dll, ...
|  |- icudtl.dat
|  `- natives_blob.bin, snapshot_blob.bin
`- plugins/pphue/
   `- [lib]pphue[.so|.dll]
$PROJECT_SOURCE_DIR/
`- kiosk-apps/default/
   |- index.html
   `- ...
$CEF_ROOT/Resources/
|- locales/
`- cef.pak, devtools_resources.pak ...</pre>
</td></tr></table>

#### Notes:

Linux will use `/usr/local` for `make install`, or `/usr` for DEB packages. The `/usr/lib/kiosk` will be used, if the libcef will be built from patched sources and not vanilla cef setup.

CMake will use config name as output directory. To supress [see](http://stackoverflow.com/questions/543203/cmake-runtime-output-directory-on-windows).

### Components

| Name          | Contents/Switch                                                     | Linux/Windows/Devel directories                                           |
|---------------|---------------------------------------------------------------------|---------------------------------------------------------------------------|
| Launcher      | `kiosk` binary                                                      | `bin`<br/>`.`<br/>`$BIN/kiosk`                                            |
| Runtime       | `runtime` binary,<br/>`--use-rt`                                    | `share/kiosk`<br/>`runtime`<br/>`$BIN/runtime`                            |
| PPAPIs        | Plugin modules,<br/>`--plugins`                                     | `lib/kiosk/plugins`<br/>`plugins`<br/>`$BIN/plugins/hue` etc.             |
| HTML5 apps    | Directories used by `kiosk://` scheme,<br/>`--kiosk` / `--app`      | `share/kiosk/apps`<br/>`apps`<br/>`$SRC/kiosk-apps`                       |
| CEF/resources | CEF's data files,<br/>`--resources-dir-path` + `--locales-dir-path` | `share/kiosk/resources`<br/>`runtime\resources`<br/>`$CEF_ROOT/Resource/` |
| CEF/modules   | CEF library and dependencies,<br/>`--use-cef`                       | `lib/kiosk`<br/>`runtime`<br/>`$BIN/runtime`                              |
| CEF/ICU data  | Location of ICU data file. With libcef on Linux, with runtime on Win| `lib/kiosk`<br/>`runtime`<br/>`$BIN/runtime`                              |
| CEF/V8 blobs  | Location of JS blobs. With libcef on Linux, with runtime on Win     | `lib/kiosk`<br/>`runtime`<br/>`$BIN/runtime`                              |

### Selecting component locations

**`--use-cef`** - path of cef library (ending with `libcef.so` or `cef.dll`); will be used by launcher to locate the library and it's dependencies, to allow runtime to load. If missing, `$CEF_ROOT` environment variable will be checked and if present, it's `Debug` or `Release` directory will be used, depending on build type (depends no `NDEBUG` macro presence). If `$CEF_ROOT` is missing, launcher will fall back to compile-time setting, either `/usr/local/lib/kiosk`, or whatever comes from CMake.

**`--use-rt`** - location of `runtime` binary; will be used by launcher to find the actual CEF-enabled application and run it. If missing, under Debug build (`NODEBUG` missing), it will probe a `${kiosk-path}\..\runtime\runtime` to facilitate CMake build directory structure. Finally, the compile-time setting, e.g.
`/usr/local/share/kiosk/runtime` will be used.

**`--kiosk`** - root directory for `kiosk://` apps. If missing, the compile-time setting, e.g. '/usr/local/share/kiosk/apps' will be used.

**`--app`** - app to use. If missing, `default` app will be started (i.e. `kiosk://default`)

**`--plugins`** - directory for PPAPI plugins; will enumerate the directory and - to support CMake layout - it's direct subdirectories. For each module, CMake-defined prefix and suffix will be stripped (plus a "pp" prefix, if still present) and each plugin will be registered with remaining $name as `application/x.plugin-$name` mime type, i.e. both `libpphue.so` and `pphue.dll` will be registered as `application/x.plugin-hue`.

**`--resources-dir-path`** / **`--locales-dir-path`** - CEF's [own switches](https://bitbucket.org/chromiumembedded/cef/wiki/GeneralUsage#markdown-header-cefsettings).

### What when

Launcher needs to:

1. locate cef library (from switch, or CMake),
2. add it's directory to `PATH` (on Windows), or `LD_LIBRARY_PATH` (otherwise)
3. locate runtime binary (from switch, or CMake),
4. call runtime with the same set or arguments, as launcher was originally called.

Runtime needs to:

1. Start a CEF browser.
2. During OnBeforeCommandLineProcessing
   * create **resources-dir-path** from compiled defaults, if the switch is missing
   * create or amend **register-pepper-plugins** based on **plugins** switch, adding **ppapi-out-of-process** as needed.