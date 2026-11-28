# Building the kit

On Linux, use Python 3.12 with Pillow 11, NumPy and PyFFI 2.2.3; the DejaVu fonts; 7-Zip and unrar; i686-w64-mingw32-g++; and Go. The stock game meshes are read from Fallout - Meshes.bsa beside the supplied FalloutNV.esm. Provide the same TTW/YUP overrides as your target game.

```sh
python bake.py "$SKILL_ARCHIVE" "$LIBRARY_ARCHIVE"
python build.py "$FALLOUT_MASTER" "$LIBRARY_ARCHIVE" "$TTW_MASTER" "$YUP_MASTER"
python kit.py "$SKILL_ARCHIVE" "$LIBRARY_ARCHIVE"
```

The first command reads the original plugin records and bakes the DDS spreads. The second builds the game files and independent packs. The third produces both activators, their source and the distributable kit. Source hashes must match the downloads used for the bake. Players only use the activator.
