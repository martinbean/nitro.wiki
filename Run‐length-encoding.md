# Run-length encoding
A number of files in the game (the `WGAME` and `WMENU` overlays, assets such as textures, etc) are encoded using run-length encoding.

## Decoding RLE-encoded files
There is a Python-based tool in the [**tools**](./../tree/main/tools) directory to decode encoded files to their original contents. This tool can be used via the command line:

```sh
./tools/rle.py [path_to_encoded_file] [path_to_write_decoded_file]
```