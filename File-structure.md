### Linux
```
/usr/[local/]
|- bin/
|  |- kiosk
|- lib/[kiosk/]
|  |- libcef.so
|  `- ...
`- share/kiosk/
   |- browser
   |- resources/
   |  `- ...
   |- apps/default/
   |  |- index.html
   |  `- ...
   `- plugins/
      |- libhue.so
      `- ...
```
### Windows
```
C:\Program Files\Kiosk $VERSION
|- kiosk.exe
|- runtime\
|  |- runtime.exe
|  |- cef.dll
|  |- ...
|  `- resources/
|     `- ...
|- apps/default/
|  |- index.html
|  `- ...
`- plugins/
   |- pphue.dll
   `- ...
```
### Developement
```
$PROJECT_BINARY_DIR\
|- kiosk\
| `- kiosk[.exe]
|- runtime\
|  `- runtime[.exe]
`- pphue\
   `- [libpphuse.so|pphue.dll]
$PROJECT_SOURCE_DIR\
`- apps\default\
   |- index.html
   `- ...
$CEF_ROOT\[Debug|Release]\
|- [libcef.so|cef.dll]
`- ... (incl. resources)
```