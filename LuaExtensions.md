How to set up a machine to build Lua C/C++ extensions:

 1. Install [Visual Studio 2019 Community Edition](https://visualstudio.microsoft.com/downloads/) and select the _Desktop Development with C++_ workload to be installed.
 1. Download lua from http://luarocks.github.io/luarocks/releases/luarocks-3.3.1-win32.zip (linked from https://github.com/luarocks/luarocks/wiki/installation-instructions-for-windows) and unzip somewhere
 1. Open developer command prompt and run `install.bat /NOADMIN /P C:\dev\lua /L`.
 1. Add `C:\dev\lua` and `C:\dev\lua\systree\bin` to system path
 1. Download sqlite3 "amalgamation" source from https://www.sqlite.org/download.html and extract to `C:\dev\sqlite3`
 1. Create sqlite3.lib via instructions at https://docs.microsoft.com/en-us/cpp/build/walkthrough-creating-and-using-a-static-library-cpp?view=vs-201 with `cl /c /EHsc sqlite3.c` and `lib sqlite3.obj`
 1. Install sqlite3 drivers for lua with `luarocks install lsqlite3 SQLITE_INCDIR=C:\dev\sqlite3 SQLITE_DIR=C:\dev\sqlite3`

# Trying again; 64bits to actually work in DCS (hopefully!)

## Lua install

Via https://sourceforge.net/projects/luabinaries/files/5.1.5/Windows%20Libraries/Dynamic/ unzip `` and `` into `C:\dev\lua`.  Add Luarocks from `luarocks-3.3.1-windows-64.zip` at http://luarocks.github.io/luarocks/releases/ and add `C:\dev\lua` to `%PATH%`.

## C/C++ toolchain

Install `Visual Studio Express 2012 for Windows Desktop` via https://my.visualstudio.com/Downloads/Featured

## Rock compilation

`luarocks --lua-dir C:\dev\lua install lsqlite3complete`

## Loading from DCS

```lua

package.cpath = package.cpath .. [[]]
require("lsqlite3complete")
```

