1. [CPK - Main game archives](https://github.com/redssu/Harmony-Tools/wiki/Danganronpa-V3's-file-types-and-structure#cpk---main-game-archives)
2. [SPC - Files archivization](https://github.com/redssu/Harmony-Tools/wiki/Danganronpa-V3's-file-types-and-structure#spc---files-archivization)
3. [STX - Texts used by game and fonts](https://github.com/redssu/Harmony-Tools/wiki/Danganronpa-V3's-file-types-and-structure#stx---texts-used-by-game-and-fonts)
4. [DAT - Tables with data](https://github.com/redssu/Harmony-Tools/wiki/Danganronpa-V3's-file-types-and-structure#dat---tables-with-data)
5. [WRD - Script files](https://github.com/redssu/Harmony-Tools/wiki/Danganronpa-V3's-file-types-and-structure#wrd---script-files)
6. [SRD - Textures and 3D Models](https://github.com/redssu/Harmony-Tools/wiki/Danganronpa-V3's-file-types-and-structure#srd---textures-and-3d-models)



## CPK - Main game archives

The CPK files are used to compress and pack all game files into three main game files. Their name's are:

- ```partition_data_win.cpk```
- ```partition_data_win_us.cpk```
- ```partition_resident_win.cpk```

They can be found in ```/data/win``` (or ```/data/win_demo``` for demo version). What is quite handy is the fact that they don't need to be packed after making changes. The game loads the decompressed files, if they are properly structured. 

What does it mean? Folders like ```boot```, ```game_resident``` or ```wrd_script``` (and other) should be located directly in the ```win``` or ```win_demo``` directory. This significantly speeds up the translation process.

If you don't need to unpack one of the archives, and you still want to benefit from the fact that the game loads the decompressed files - you can just leave the archive packed and unpack only the ones you are modifying. The game continues to function normally even after mixing archives with unpacked files. 

Harmony-Tools doesn't support unpacking CPK files, as there is already a separate tool that does this task. If you want to know how to unpack them, here's a guide for you: [How to unpack CPK files?](https://github.com/redssu/Harmony-Tools/wiki/How-to-unpack-CPK-files%3F)

## SPC - Files archivization

.SPC files are general purpose archives - they store various files within themselves. They can be compared to well-known .ZIP archives. However, the .SPC archives cannot store folders inside them.

**Guides**:

- [How to unpack and pack SPC files?](https://github.com/redssu/Harmony-Tools/wiki/How-to-unpack-and-pack-SPC-files%3F)

## STX - Texts used by game and fonts

.STX files contain the texts used by the game, including dialogue between characters. There are two tools that handle this format. The first one (Dialogue tool), as it's name says - is used to decompress only dialogues. The other one is just STX tool, which decompresses all STX files, including dialogues. 

How do they differ? - you may ask.

- STX tool just converts .STX file into .TXT file, printing in the output file only the texts that are contained in the .STX file
- Dialogue tool on the other hand, combines .STX file and .WRD file with the same name and produces the .JSON file as an output. This file contains the texts from the .STX file, but basing on the information from the .WRD file - it also prints out what character says the given line

**Note**: There are files with the .STX extension, which have the same purpose as .SRD files and can't be decompressed using Dialogue or STX tool. 

How to tell if it's a hidden SRD archive? 

Most likely, there is a .SRDV file with same name in the same folder. In fact - these are full-fledged .SRD files, but they contain additional data, because these files contain fonts. There is a separate tool for handling fonts named - as you probably guessed - "Font".

**Guides**:

- [How to replace in-game dialogues?](https://github.com/redssu/Harmony-Tools/wiki/How-to-replace-in-game-dialogues%3F)
- [How to pack and unpack other texts used by game?](https://github.com/redssu/Harmony-Tools/wiki/How-to-pack-and-unpack-other-texts-used-by-game%3F)
- [How to add new characters to fonts?](https://github.com/redssu/Harmony-Tools/wiki/How-to-add-new-characters-to-fonts%3F)

## DAT - Tables with data 

.DAT files are split in two groups:
- The mystery ones, that can be found in ```wrd_data``` folder - they aren't currently supported
- The standard ones - Data Tables, that are in other folders. They can be unpacked using "DAT" tool, and they are converted to .CSV files, that can be opened by typical text editor or LibreOffice Calc/MSOffice Excel.

They mostly contain informations that are used in minigames

**Guide**: 

- [How to edit minigames "passwords"?](https://github.com/redssu/Harmony-Tools/wiki/How-to-edit-minigames-%22passwords%22%3F)

## WRD - Script files

.WRD files are simply game "scripts" that tell the game what is going to happen and configure it respectively. They can be translated to pseudo-code using the "WRD" tool, but this tool isn't added to Harmony-Tools' context menu. It can be used only via command-line and currently they can't be converted back to game's scripts.

**Guide**:

- [How to extract the game's scripts?](https://github.com/redssu/Harmony-Tools/wiki/How-to-extract-the-game's-scripts%3F)

## SRD - Textures and 3D Models

.SRD files contain textures and 3D models. They are often paired with .SRDV and .SRDI files with same name as main .SRD file. As for writing this text, Harmony-Tools don't support exporting the models. 

**Guide**:

- [How to edit textures?](https://github.com/redssu/Harmony-Tools/wiki/How-to-edit-textures%3F)