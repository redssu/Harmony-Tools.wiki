1. [What are Harmony-Tools?](https://github.com/redssu/Harmony-Tools/wiki#what-are-harmony-tools)
2. [What is currently supported?](https://github.com/redssu/Harmony-Tools/wiki#what-is-currently-supported)
3. [What Harmony-Tools can't do?](https://github.com/redssu/Harmony-Tools/wiki#what-harmony-tools-cant-do)
4. [Danganronpa V3's file types and structure](https://github.com/redssu/Harmony-Tools/wiki/Danganronpa-V3's-file-types-and-structure)
5. [How to install](https://github.com/redssu/Harmony-Tools/wiki/How-to-install-Harmony-Tools)
6. [How to use Harmony-Tools](https://github.com/redssu/Harmony-Tools/wiki/How-to-use-Harmony-Tools)
7. [How to report bugs](https://github.com/redssu/Harmony-Tools/wiki#how-to-report-bugs)

# What are Harmony Tools?

Harmony-Tools are collection of tools to help translate Danganronpa V3: Killing Harmony video game. They can unpack and pack different files that are used by game. They can be compared to the [Liquid-S/Danganronpa-Another-Tool](https://github.com/Liquid-S/Danganronpa-Another-Tool).

All tools are (pretty much) non-interactive and can be used via your favorite terminal, such as Konsole, CMD or PowerShell.

Most of people don't like using the terminal and that's completely understandable! It can be pretty hard to quickly navigate through typing commands, so Harmony-Tools have also the graphical interface in form of context menu added to Microsoft Windows Explorer.

**A pretty important notice**: Harmony-Tools don't have their own graphical interface. You can't directly edit game's files with them. Instead, you can use the tools to convert game's files to known formats (like, you can convert .SRD files to .PNG), but then you have to use third-party program to edit converted file and then you can convert it back to the form which game understands.

Keeping that in mind - if you want to translate the game, you should have at least: 
- a Graphic editor which supports transparency and .PNG, .BMP and .TGA formats (Example: [GIMP](https://www.gimp.org/))
- a Text editor that can open .JSON and .TXT files (Example: [Notepad++](https://notepad-plus-plus.org/))
- a Spreadsheet program that can open .CSV (Example: [LibreOffice](https://libreoffice.org/)'s Calc) (It's optional, you can open CSV files directly in most of Text editors, but it's more comfortable to do it through Calc)

# What is currently supported?

With help of Harmony-Tools you can:
- Edit dialogues between characters,
- Edit other texts that are displayed in-game, such as dialogue choices
- Replace most of textures
- Edit in-game minigames texts (such as the "password" for Brain-Drive)
- Add or remove custom characters from game's fonts
- Extract and replace video files
- Extract in-game scripts (but it's only supported via command-line) 

# What Harmony-Tools can't do?

Some things aren't that important when it comes to translation from my point of view, so it's support has been pushed to the background. 

What you can't do with Harmony-Tools:
- Extract/Replace Audio files
- Replace in-game scripts
- Extract/Replace 3D models

# How to report bugs

You can report bugs in the [Issues](https://github.com/redssu/Harmony-Tools/issues) tab.