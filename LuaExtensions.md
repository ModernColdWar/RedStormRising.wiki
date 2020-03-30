How to set up a machine to build Lua C/C++ extensions:

 1. Install [Visual Studio 2019 Community Edition](https://visualstudio.microsoft.com/downloads/) and select the _Desktop Development with C++_ workload to be installed.
 1. Download lua from http://luarocks.github.io/luarocks/releases/luarocks-3.3.1-win32.zip (linked from https://github.com/luarocks/luarocks/wiki/installation-instructions-for-windows) and unzip somewhere
 1. Open developer command prompt and run `install.bat /NOADMIN /P C:\dev\lua /L`.
 1. Add `C:\dev\lua` and `C:\dev\lua\systree\bin` to path
 1. Download sqlite3 source from https://www.sqlite.org/download.html and extract to `C:\dev\sqlite3`
 1. Create sqlite3.lib via instructions at https://docs.microsoft.com/en-us/cpp/build/walkthrough-creating-and-using-a-static-library-cpp?view=vs-201 with `cl /c /EHsc -DSQLITE_ENABLE_RTREE=1 sqlite3.c` and `lib sqlite3.obj`
 1. Install sqlite3 drivers for lua with `luarocks install luasql-sqlite3 SQLITE_INCDIR=C:\dev\sqlite3 SQLITE_DIR=C:\dev\sqlite3`