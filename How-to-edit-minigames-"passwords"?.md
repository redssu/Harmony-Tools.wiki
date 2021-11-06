Data for mini-games is mainly stored in .DAT files.

**Note**: Before we start, the only thing that binds each ".DAT" file together is that they are in form of table. There is no single unified standard, that is, if we have text in column "A" in this guide, it does not mean that in all other ".DAT" files the text to be translated will also be in column "A". You have to guess which column is responsible for what.

I'll show process of modifying the minigames on the example of one of the questions during "Brain Drive" minigame.

Open the folder "data\win\minigame\brain_drive", then decompress the SPC archive named "brain_drive_US.SPC". After decompressing it, you will find the file “piece02_0.dat” somewhere in the middle of the newly created folder. Right-click on it, then point to "Harmony Tools", and then to the option "Unpack DAT file".

A new file will be created with the extension “.CSV”. Such a file can be opened with a text editor, Excel or LibreOffice Calc, the latter two will guarantee that the ".CSV" file will be well encoded after saving it.

![Contents of CSV](https://redssu.pl/harmony-tools-wiki/Contents-of-CSV.png)

As you can see - these files have quite a specific structure, but you shouldn't change it (for example you should not sort by number in column "C").

In this case, the decompressed ".DAT" file contains the question: "The body was brought from where?". (The column "C" indicates the order of the individual parts of the text).

In this particular file, column "A" should contain only two characters (including spaces). If the translated question is longer or shorter when translated to your language - you can add more lines, but it also requires modifying a separate file that contains the on screen location of individual characters from this table. In this case, it's the file "layout02_0.dat".

![Content's of layout02_0.dat](https://redssu.pl/harmony-tools-wiki/Contents-of-Layout-CSV-file.png)

This file should be modified so that the number of text pieces corresponds with the data from the file "piece02_0.dat". The "C" column shows the horizontal position and the "D" column shows the vertical position.

After replacing the pieces and saving the file - right-click on the ".CSV" file and select the "Pack this file to DAT file" option. Next, delete the original “.CSV” file and exit the folder, then compress it back to the SPC archive.

Congratulations! You just edited your first ".DAT" file!