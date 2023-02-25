As you could see in the "[How to replace in-game dialogues?](https://github.com/redssu/Harmony-Tools/wiki/How-to-replace-in-game-dialogues%3F)" guide, Danganronpa's fonts don't support special characters from all languages by default, but you can modify the fonts using one of the commands.

In this guide, I'll show you how to add the letter "ą" (lowercase "a" with "Ogonek") to the font used in dialogues.

So go to the ```data\win\game_resident``` folder and extract the ```game_resident_US.spc``` file using the "Extract as .SPC archive" option. In the folder created by the tool, at the very bottom you will find the ```v3_font00.stx``` and ```v3_font00.srdv``` files. These are the font files you want to edit.

Right-click on ```v3_font00.stx``` and select "Extract as .STX Font file". The tool will create a new directory with the ```.STX.DECOMPRESSED``` suffix. Open it.

**Important note**: Do not delete or modify the ```__font_info.json``` file. It contains important informations, without them the archive with fonts cannot be repacked back to it's original format.

Inside the folder you will find many, many files with the .BMP and .JSON extensions.

Each .BMP file is a texture of a given character, which has a "pair" in the form of a .JSON file with same name that contains information about that character. .JSON files can be of course opened and edited with your favorite text editor.

To add your own special character to a font, it's best to copy some replacement glyphs. For "ą" it is best to take "a". And the "a" letter most likely has the number "065" - copy files with that name. After copying, we give them a number one greater than the current largest, so in our case we give them the number "136".

Let's open the newly created file - ```136.json```

![a 136.json file opened in text editor](https://redssu.pl/harmony-tools-wiki/Font-Json-File.png)

The .JSON file has the following properties inside:
- "Glyph" - which is the character that the texture is representing. The character should be put inside double quotes and there should be a comma at the end
- "Kerning" - which is the spacing between the given character. For the letter "a" which you are editing, the following spacing values are set: 
  - 1 pixel from the left
  - 2 pixels from the right
  - 5 pixels from the top

  You should put these values **without** a double quotes, all properties excluding the last one should end with a comma.

The last dimension is especially important for lowercase letters as you need to put here the difference between height of uppercase and lowercase character.

![Green arrow showing the difference between uppercase and lowercase glyphs](https://redssu.pl/harmony-tools-wiki/Glyph-Vertical-Align.png)

To tell the game that texture ```136.bmp``` represents the character "ą", replace the glyph value to match that character (i.e. just put "ą" in double quotes as shown in screenshot below)

![Replaced 'Glyph' property](https://redssu.pl/harmony-tools-wiki/Font-Json-File-Replaced.png)

Save the .JSON file and then edit the ```136.bmp``` to represent the graphical representation of the character you entered in the .JSON file - in this case, just draw an "ą".

**Important note**: use monochrome colors, the game itself colors the characters when needed. Remember that white means no transparency and black means full transparency.

**Important note 2**: Each file should have the same long name. That is, if the last character is 136, then files from 10 to 99 should have one zero before the number, and all files from 0 to 9 should have two zeros before the number. Thus, they all have a name that is 3 characters long.

Now come out of the folder, right-click on it and choose "Pack this directory to font file", then delete the folder and exit the current folder, and then pack it as SPC archive.

Now, following the "[How to replace in-game dialogues?](https://github.com/redssu/Harmony-Tools/wiki/How-to-replace-in-game-dialogues%3F)" guide, use the newly added character in the dialogues and check whether it displays correctly.

![Screenshot showing the letter 'ą' added in the game](https://redssu.pl/harmony-tools-wiki/Testing-the-letter.png)

Congratulations! You just edited your first font!