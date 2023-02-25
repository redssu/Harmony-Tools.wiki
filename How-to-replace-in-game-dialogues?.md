This guide will walk you through the process of replacing the dialogue lines from Chapter 0.

First, navigate to the `wrd_script` folder, which is located in the extracted .CPK files, and then enter the folder with the highest number (these numbers likely represent the "versions" of translation).

Select the `chap0.SPC` file (which contains the game scripts) and `chap0_text_US.SPC` (which contains only the text). Right-click, hover over the "Harmony Tools" option, and then click on the "Extract as .SPC archive" option.

**Important note:** Chapters numbered 1 to 5 have two game script files: one with the "_US" suffix and the other without it. In this case, use the file with the suffix, for example, for Chapter 1, unpack the file "chap1_US.SPC" instead of "chap1.SPC".

The system console may appear, but after a while, it should disappear, and two new folders should appear: `chap0.SPC.DECOMPRESSED` and `chap0_text_US.SPC.DECOMPRESSED`.

Enter the first one, then copy all files to the `chap0_text_US.SPC.DECOMPRESSED` folder. Then enter it and right-click on the free space in the folder (that is, not any file or folder). Hover over the "Harmony Tools" option and select "Extract all .STX Dialogue files".

New files with the `.JSON` extension will appear in the directory - these are the files that you want to edit.

Open `c00_001_018.json` using your favorite text editor. That file includes the first texts spoken by the protagonist. You should change only the "Text" property and not anything else. Your sentence should be preceded by `"Text":` and then there should be your sentence, starting and ending with double quotes. You should not put a comma after your sentence.

![Screenshot of replaced sentences](https://redssu.pl/harmony-tools-wiki/Replacing-The-Dialogues.png)

^ Sentences translated into Polish

After you finish translating the file, delete all the `.STX` and `.WRD` files. (This can be done quickly by typing "*.STX" into the search box and deleting any results found).

When there are only `.JSON` files left in the folder, right-click on the empty space of the folder, and then select the option "Pack all .STX.JSON files as .STX Dialogue files".

Now, in the same way as above, delete all files with the `.JSON` extension. This can be done by typing "*.STX.JSON" into the search box and deleting any results found.

After that, exit the folder, then right-click on `chap0_text_US.SPC.DECOMPRESSED` (that is, the folder in which you made the changes), and then select the option "Pack as .SPC archive".

Congratulations! You have just translated your first dialogues. You can now delete folders that end with the `.SPC.DECOMPRESSED` suffix and run the game to check if it loads your translation correctly.

![Image of translated sentence in-game](https://redssu.pl/harmony-tools-wiki/Translated-Dialogue.png)

As you can see, everything loads correctly.

If your language, like mine (Polish), has some special characters, they may not be supported by default in Danganronpa fonts, but you can add them by following the [How to add new characters to fonts?](https://github.com/redssu/Harmony-Tools/wiki/How-to-add-new-characters-to-fonts%3F)" guide.