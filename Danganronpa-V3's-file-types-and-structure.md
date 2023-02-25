1. [CPK - Main game archives](https://github.com/redssu/Harmony-Tools/wiki/Danganronpa-V3's-file-types-and-structure#cpk---main-game-archives)
2. [SPC - Files archivization](https://github.com/redssu/Harmony-Tools/wiki/Danganronpa-V3's-file-types-and-structure#spc---files-archivization)
3. [STX - Texts used by game and fonts](https://github.com/redssu/Harmony-Tools/wiki/Danganronpa-V3's-file-types-and-structure#stx---texts-used-by-game-and-fonts)
4. [DAT - Tables with data](https://github.com/redssu/Harmony-Tools/wiki/Danganronpa-V3's-file-types-and-structure#dat---tables-with-data)
5. [WRD - Script files](https://github.com/redssu/Harmony-Tools/wiki/Danganronpa-V3's-file-types-and-structure#wrd---script-files)
6. [SRD - Textures and 3D Models](https://github.com/redssu/Harmony-Tools/wiki/Danganronpa-V3's-file-types-and-structure#srd---textures-and-3d-models)



## CPK - Main Game Archives

The CPK files are used to compress and pack all game files into three main game files. Their names are:

- `partition_data_win.cpk`
- `partition_data_win_us.cpk`
- `partition_resident_win.cpk`

They can be found in `/data/win` (or `/data/win_demo` for demo version). What is quite handy is the fact that they don't need to be repacked after making changes. The game loads the decompressed files if they are properly structured.

What does it mean? Folders like `boot`, `game_resident`, or `wrd_script` (and others) should be located directly in the `win` or `win_demo` directory. This significantly speeds up the translation process.

If you don't need to unpack one of the archives, and you still want to benefit from the fact that the game loads the decompressed files, you can just leave the archive packed and unpack only the ones you are modifying. The game continues to function normally even after mixing archives with unpacked files.

**Guides:**

- [How to unpack CPK files?]()

## SPC - Files Archivization

.SPC files are general-purpose archives that store various files within themselves. They can be compared to well-known .ZIP archives. However, the .SPC archives cannot store folders inside them.

**Guides:**

- [How to unpack and pack SPC files?](https://github.com/redssu/Harmony-Tools/wiki/How-to-unpack-and-pack-SPC-files%3F)

## STX - Texts Used by Game and Fonts

.STX files contain the texts used by the game, including dialogue between characters. There are two commands that handle this format. The first one (Dialogue command), as its name says, is used to decompress only dialogues. The other one is just STX command, which decompresses all STX files, including dialogues.

How do they differ? - you may ask.

- STX command just converts .STX file into .TXT file, printing in the output file only the texts that are contained in the .STX file
- Dialogue command, on the other hand, combines .STX file and .WRD file with the same name and produces the .JSON file as an output. This file contains the texts from the .STX file, but basing on the information from the .WRD file - it also prints out what character says the given line.

**Note:** There are files with the .STX extension, which have the same purpose as .SRD files and can't be decompressed using Dialogue or STX command.

How to tell if it's a hidden SRD archive?

Most likely, there is an .SRDV file with the same name in the same folder. In fact, these are full-fledged .SRD files, but they contain additional data because these files contain fonts. There is a separate command for handling fonts named - as you probably guessed - "Font".

**Guides:**

- [How to replace in-game dialogues?](https://github.com/redssu/Harmony-Tools/wiki/How-to-replace-in-game-dialogues%3F)
- [How to pack and unpack other texts used by game?](https://github.com/redssu/Harmony-Tools/wiki/How-to-pack-and-unpack-other-texts-used-by-game%3F)
- [How to add new characters to fonts?](https://github.com/redssu/Harmony-Tools/wiki/How-to-add-new-characters-to-fonts%3F)

## DAT - Data Tables

.DAT files are split into two groups:
- The mystery ones, which can be found in the `wrd_data` folder, are currently not supported.
- The standard ones are Data Tables that are in other folders. They can be unpacked using the "DAT" command and converted to .CSV files, which can be opened by a typical text editor or LibreOffice Calc/MSOffice Excel.

These files mostly contain information used in minigames.

**Guide**: 
- [How to edit minigame "passwords"?](https://github.com/redssu/Harmony-Tools/wiki/How-to-edit-minigames-%22passwords%22%3F)

## WRD - Script Files

.WRD files are game "scripts" that determine what happens in the game and configure it accordingly. They can be translated to pseudo-code using the "WRD" command, but this command isn't included in Harmony-Tools' context menu. It can only be used via the command line, and currently, the files can't be converted back to the game's original scripts.

**Guide**:
- [How to extract the game's scripts?](https://github.com/redssu/Harmony-Tools/wiki/How-to-extract-the-game's-scripts%3F)

## SRD - Textures and 3D Models

.SRD files contain textures and 3D models, and are often paired with .SRDV and .SRDI files with the same name as the main .SRD file. As of writing this text, Harmony-Tools does not support exporting the models.

**Guide**:
- [How to edit textures?](https://github.com/redssu/Harmony-Tools/wiki/How-to-edit-textures%3F)