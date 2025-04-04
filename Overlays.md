# Overlays
The game is divided into three main sub-programs:

* The “main” program, responsible for booting the menu and game overlays when required
* The `WMENU` overlay, which contains the logic for the menu screens
* The `WGAME` overlay, which contains the logic for match gameplay

The main program handles loading the `WMENU` and `WGAME` overlays into the memory. Both overlays are loaded to the address `0x80065ee4` in RAM. The overlays can be found in the root of the disc image, in the files **WGAME.BIN** and **WMENU.BIN** respectively, and are encoded using [run-length encoding][rle].

[rle]: ./Run%E2%80%90length-encoding