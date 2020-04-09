# Overview

In the [`tools` directory](https://github.com/ModernColdWar/RedStormRising/tree/master/tools) there is a [`validateMissionFile.lua` script](https://github.com/ModernColdWar/RedStormRising/blob/master/tools/validateMissionFile.lua).  This script checks that a given MIZ is compatible with the current RSR scripts, and also changes aircraft settings in the mission to what they should be (fuel, radios, laser codes, INS alignment etc).

## Setup

Before you start, make sure you have Lua installed to be run outside DCS.  See the [Lua installation instructions](LuaInstallation) if you don't have an existing Lua installation.

## Running the script

DCS missions (MIZ files) are really ZIP files containing Lua scripts.  The validation tool works on an "unpacked" mission directory.

1. Unpack a mission, for example `foo.miz` into a directory `foo`, either using a tool like 7-Zip, or the [`unpack.sh` Cygwin shell script]().
1. At a command prompt in the `Scripts\RSR` directory, run `lua5.1 tools\validateMissionFile.lua <miz_dir>`.
1. Fix any errors that are mentioned.

## Updating the mission

One errors have been fixed, the the mission file can be *updated* by the script to apply changes:

1. Set the environment variable `DCS_PATH` to point to your `DCS World` installation, for example `C:\Program Files\Eagle Dynamics\DCS World`.  This is needed so that the script can load DCS's serialization script which is used to read/write the Lua scripts inside MIZ files.
1. Run the validation script, with the `--write` option, for example `DCS_PATH="<path_to_dcs"> lua5.1 tools\validateMissionFile.lua foo --write`.
