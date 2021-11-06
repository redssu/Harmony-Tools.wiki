That guide is a little bit more advanced, because if you want to extract the game scripts, you have to use some sort of terminal. On Windows, I think it's best to use CMD.

The game scripts lay in the ```wrd_script/[highest number]``` folder. They are packed in .SPC archives, that ones which don't have the "_text" inside their name.

Files without the "_text_US" suffix also contains the scripts, but I suppose that they are for the Japanese language.

You can unpack desired .SPC archive via the context menu option called "Unpack SPC archive" then, a new folder with ```.decompressed``` suffix should appear - open it. If you picked correct folder, there should be a lot of .WRD files inside. Click the empty space in the "path" on the top. (Look at the screenshot below)

![Where to click?](https://redssu.pl/harmony-tools-wiki/Where-to-click.png)

The path should be converted to textbox, move your text cursor to the start of the text and add ```cmd ``` (with space after the word) to the beginning of path. After that, press the Enter key, and a new Console window should appear.

Then, type in the following command in the CMD:

```bash	
HTConvertAll.exe --unpack --format=wrd
```

When the program finishes it's job, you should see a lot of newly created .TXT files containing the game scripts in the folder. 