In this guide I'll replace the first text from Chapter 0.

First, enter the ```wrd_script``` folder, which lays in unpacked .CPK files, and then the folder with the highest number (these numbers are probably the "versions" of translation).

Select the ```chap0.SPC``` file (which contains the scripts of the game) and ```chap0_text_US.SPC``` (which contains only the text), then right-click, hover over the "Harmony Tools" option, and then click on the "Unpack SPC archive" option.

**Important note**: Chapters with numbers from 1 to 5 have two game script files: one with the "\_US" suffix and the other without it. In this case, use a file with suffix, eg. in the case of Chapter 1, unpack the file "chap1_US.SPC" instead of the file "chap1.SPC".

Two system consoles may appear, but after a while they should disappear and two new folders should appear; ```chap0.SPC.decompressed``` and ```chap0_text_US.SPC.decompressed```.

Enter the first one, then copy all files except ```__spc_info.json``` to the ```chap0_text_US.SPC.decompressed``` folder, then enter it and right-click on the free space in the folder (that is: not any file or folder). Hover over the "Harmony Tools" option and select "Unpack all Dialog files".

A new system console window will be displayed, prompting you to press the Enter key after the operation is completed.

New files with the .JSON extension will appear in the directory - these are the files that you are going to edit.

Open ```c00_001_018.json``` using your favorite text editor. That file includes the first texts spoken by the protagonist. You should change only the "Text" property and not anything else. Your sentence should be preceded by ```"Text" :``` and then there should be your sentence, starting and ending with double quotes. You should not put a comma after your sentence.

![Screenshot of replaced sentences](https://redssu.pl/harmony-tools-wiki/Replacing-The-Dialogues.png)

^ Sentences translated to Polish language

After the translation of the file is finished, delete all the .STX and .WRD files. (This can be done quickly by typing "*.STX" into the searchbox and deleting any results found).

When there are only .JSON files left in the folder, right-click again on the empty space of the folder, and then select the option "Pack JSON files as STX". If you get an error that the file ```__spc_info.json``` cannot be packed - just ignore it.

Now, in the same way as above, delete all files (except ```__spc_info.json```) with the .JSON extension. This can be done by typing "*.STX.json" into the searchbox and deleting any results found.

After that, exit the folder, then right-click on ```chap0_text_US.SPC.decompressed``` (that is, the folder where you made the changes), and then select the option "Pack this directory as SPC archive".

Congratulations! You just translated your first dialogues. You can now delete folders that are ended with ```.decompressed``` suffix and run the game to check if it loads your translation correctly.

![Image of translated sentence in-game](https://redssu.pl/harmony-tools-wiki/Translated-Dialogue.png)

As you can see, everything loads just fine.

If your language, like mine (Polish) has some special characters - they probably aren't supported by default in Danganronpa fonts, but we'll add them in the "[How to add new characters to fonts?](https://github.com/redssu/Harmony-Tools/wiki/How-to-add-new-characters-to-fonts%3F)" guide.