I'll show the process of replacing the textures on the example of translating one of the options from the menu.

At the beginning - enter the folder ```data\win\flash\title``` - here you can find each graphic from the menu.

Then right-click on the ```title_new_load_US.SPC``` file, select "Harmony Tools", and then click on the "Unpack SPC Archive" option.

After that, enter the newly created folder called ```title_new_load_US.SPC.decompressed```. There you will find the following files: ```texture.srd``` and ```texture.srdv```. Right-click on the one with the .SRD extension, then select "Harmony Tools" and click on "Unpack SRD Archive (only textures)". You may get several warnings in the console that textures are "swizzled", but you can simply ignore them.

The new folder will appear with the name ```texture.srd.decompressed```. There are some textures inside, but I'm only interested in the one called ```kanban_title_new_US.png``` - it contains the "NEW GAME" menu-entry which we would like to translate.

So you can open the file with your favorite graphic editor, modify it how you like it, and then save the file.

**Important note**: Do not delete the ```_.srd```, ```_.srdv``` or ```_.srdi``` files if they exist in the folder. Without them, repacking the archive is impossible.

**Very important note**: Delete any texture files that have not been modified in any way. This way you can save a lot of megabytes in the output files.

The next step is to exit the textures folder and then right-click on it. From the "Harmony Tools" context menu, click the option "Pack this directory to SRD archive".

Then, delete the folder and exit the one where you are currently. Right-click on it and select the option "Pack this directory to SPC archive", and then delete the folder with ```.decompressed``` suffix.

Congratulations! You just changed your first texture! You can now enter the game and check whether texture has actually been replaced.

![Translated Menu](https://redssu.pl/harmony-tools-wiki/Translated-Menu.png)

As you can see, our "sign" in menu is translated.