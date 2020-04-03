How to set up a machine to build Lua C/C++ extensions:

 1. Install [Visual Studio 2019 Community Edition](https://visualstudio.microsoft.com/downloads/) and select the _Desktop Development with C++_ workload to be installed.
 1. Download lua from http://luarocks.github.io/luarocks/releases/luarocks-3.3.1-win32.zip (linked from https://github.com/luarocks/luarocks/wiki/installation-instructions-for-windows) and unzip somewhere
 1. Open developer command prompt and run `install.bat /NOADMIN /P C:\dev\lua /L`.
 1. Add `C:\dev\lua` and `C:\dev\lua\systree\bin` to system path
 1. Download sqlite3 "amalgamation" source from https://www.sqlite.org/download.html and extract to `C:\dev\sqlite3`
 1. Create sqlite3.lib via instructions at https://docs.microsoft.com/en-us/cpp/build/walkthrough-creating-and-using-a-static-library-cpp?view=vs-201 with `cl /c /EHsc sqlite3.c` and `lib sqlite3.obj`
 1. Install sqlite3 drivers for lua with `luarocks install lsqlite3 SQLITE_INCDIR=C:\dev\sqlite3 SQLITE_DIR=C:\dev\sqlite3`


# Notes from install

```
You may want to add the following elements to your paths;
Lua interpreter;
  PATH     :   C:\dev\lua
  PATHEXT  :   .LUA
LuaRocks;
  PATH     :   C:\dev\lua
  LUA_PATH :   C:\dev\lua\lua\?.lua;C:\dev\lua\lua\?\init.lua
Local user rocktree (Note: %APPDATA% is user dependent);
  PATH     :   %APPDATA%\LuaRocks\bin
  LUA_PATH :   %APPDATA%\LuaRocks\share\lua\5.1\?.lua;%APPDATA%\LuaRocks\share\lua\5.1\?\init.lua
  LUA_CPATH:   %APPDATA%\LuaRocks\lib\lua\5.1\?.dll
System rocktree
  PATH     :   C:\dev\lua\systree\bin
  LUA_PATH :   C:\dev\lua\systree\share\lua\5.1\?.lua;C:\dev\lua\systree\share\lua\5.1\?\init.lua
  LUA_CPATH:   C:\dev\lua\systree\lib\lua\5.1\?.dll

Note that the %APPDATA% element in the paths above is user specific and it MUST be replaced by its actual value.
For the current user that value is: C:\Users\Administrator\AppData\Roaming.
```