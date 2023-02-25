1. [What are Harmony-Tools?](https://github.com/redssu/Harmony-Tools/wiki#what-are-harmony-tools)
2. [What is currently supported?](https://github.com/redssu/Harmony-Tools/wiki#what-is-currently-supported)
3. [What Harmony-Tools can't do?](https://github.com/redssu/Harmony-Tools/wiki#what-harmony-tools-cant-do)
4. [Danganronpa V3's file types and structure](https://github.com/redssu/Harmony-Tools/wiki/Danganronpa-V3's-file-types-and-structure)
5. [How to install](https://github.com/redssu/Harmony-Tools/wiki/How-to-install-Harmony-Tools)
6. [How to use Harmony-Tools](https://github.com/redssu/Harmony-Tools/wiki/How-to-use-Harmony-Tools)
7. [How to report bugs](https://github.com/redssu/Harmony-Tools/wiki#how-to-report-bugs)

# What are Harmony Tools?

Harmony-Tools is a collection of tools designed to aid in the translation of the video game Danganronpa V3: Killing Harmony. They can unpack and pack different files used by the game and can be compared to [Liquid-S/Danganronpa-Another-Tool](https://github.com/Liquid-S/Danganronpa-Another-Tool).

All tools are non-interactive and can be used through your favorite terminal, such as Konsole, CMD, or PowerShell.

Most people don't enjoy using the terminal, and that's completely understandable! It can be difficult to navigate and type commands quickly, so Harmony-Tools also have a graphical interface in the form of a context menu added to Microsoft Windows Explorer.

**A very important notice**: Harmony-Tools do not have their own graphical interface. You cannot directly edit the game's files with them. Instead, you can use the tools to convert the game's files to known formats (for example, you can convert .SRD files to .PNG), but then you have to use a third-party program to edit the converted file. Afterward, you can convert it back to the format the game understands.

Keeping that in mind, if you want to translate the game, you should have at least:
- A graphic editor that supports transparency and .PNG, .BMP, and .TGA formats (e.g., [GIMP](https://www.gimp.org/))
- A text editor that can open .JSON and .TXT files (e.g., [Notepad++](https://notepad-plus-plus.org/))
- A spreadsheet program that can open .CSV (e.g., [LibreOffice](https://libreoffice.org/)'s Calc) (It's optional; you can open CSV files directly in most text editors, but it's more comfortable to do it through Calc)

# What is currently supported?

With the help of Harmony-Tools, you can:
- Edit dialogues between characters
- Edit other texts that are displayed in-game, such as dialogue choices
- Replace most textures
- Edit in-game minigame texts (such as the solution for Brain-Drive minigame)
- Add or remove custom characters from the game's fonts
- Extract and replace video files
- Extract in-game scripts (but this is only supported via command-line) 

# What Harmony-Tools can't do

Some things aren't as important when it comes to translation, so support for them has been pushed to the background. 

With Harmony-Tools, you cannot:
- Extract or replace audio files (WIP)
- Replace in-game scripts
- Extract or replace 3D models

# How to report bugs

You can report bugs in the [Issues](https://github.com/redssu/Harmony-Tools/issues) tab.