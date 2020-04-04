How to set up a machine to build Lua C/C++ extensions:

 1. Install [Visual Studio 2019 Community Edition](https://visualstudio.microsoft.com/downloads/) and select the _Desktop Development with C++_ workload to be installed.
 1. Download 64-bit [Lua 5.1.5]() and the [static libraries for VS2015+]() from [Sourceforge]() as linked from the [LUA homepage]().
 1. Download [LuaRocks]() from [here]().
 1. Create a new directory `C:\dev\lua` and unzip all 3 downloaded files into it.
 1. Add `C:\dev\lua` to system path
 1. Download sqlite3 "amalgamation" source from https://www.sqlite.org/download.html and extract to `C:\dev\sqlite3`
 1. Open a _Developer Command Prompt for VS 2019_ and run `VC\Auxiliary\Build\vcvarsall.bat x64` to set 64-bit compilation
 1. Create sqlite3.lib instructions at  with `cl /c /EHsc sqlite3.c` and `lib sqlite3.obj` ([instructions from here](https://docs.microsoft.com/en-us/cpp/build/walkthrough-creating-and-using-a-static-library-cpp?view=vs-201))
 1. Install sqlite3 drivers for lua with `luarocks --lua-dir C:\dev\lua install lsqlite3 SQLITE_INCDIR=C:\dev\sqlite3 SQLITE_DIR=C:\dev\sqlite3`

