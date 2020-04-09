# Configure or directly install Lua extension modules

We use some C/C++ Lua extension modules for the RSR mission scripts, in particular lsqlite3, which allows us to read/write a SQLite format database file directly from DCS.

## The "hard" way

If you're planning on doing lots of infrastructure and core development on the project, it may be worthwhile setting up your system to compile and install Lua extension modules from source code.  If this is the case, follow the steps on the [LuaExtensions page](LuaExtensions).

## The "easy" way

If you just want to get going quickly, then you can just install Lua and copy the precompiled DLLs into the right place:

 1. Download [64-bit Lua 5.1.5](https://sourceforge.net/projects/luabinaries/files/5.1.5/Tools%20Executables/lua-5.1.5_Win64_bin.zip/download)  from [Sourceforge](https://sourceforge.net/projects/luabinaries/files/5.1.5/) as linked from the [LUA homepage](https://www.lua.org/download.html) and unzip it into a new directory `C:\dev\lua`.
 1. Add `C:\dev\lua` to system path
 1. Create a directory `C:\dev\luarocks\lib\lua\5.1`
 1. Copy `lfs.dll` and `lsqlite3.dll` from the server into that directory.
  * TODO: create a distribution ZIP of these and host it somewhere

# Initialise the database

We also need to create an empty SQLite database for the scripts to use.  To do this:

 1. Open a command prompt and from the RSR directory containing the lua scripts, run `lua5.1 tools\database\manage.lua upgrade`.

To browse the database you can use any SQLite-compatible tool, but I like [DB Browser for SQLite](https://sqlitebrowser.org/).