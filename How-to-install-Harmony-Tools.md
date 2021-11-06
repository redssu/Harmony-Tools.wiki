The latest release of Harmony-Tools can always be found in this repository, in the [Releases](https://github.com/redssu/Harmony-Tools/Releases) tab. If you want to download the pre-built binaries, click on the file named "Release-[VERSION NUMBER].zip". It should weigh approximately 260 MB. You can also download the Source code and build binaries yourself.

![Releases Tab](https://redssu.pl/harmony-tools-wiki/Releases-Tab.png)

In the ZIP folder of the pre-built binaries you can find things like a license, a copy of the documentation, the file "installer.exe" and the "bin" folder which during installation will be copied to your "Program files" folder, under the newly created "HarmonyTools".

The "bin" folder contains all the tools and icons.

**Important notice**: You should run installer.exe with administrator privileges. It needs them to copy files to "Program files" which in most cases requires administrator privileges, and to add these tools to the "PATH" system variable.

After that, if you want to register a context menu with quick access to Harmony Tools, open the start menu, search for "cmd.exe" and run it with administrator privileges.

The program needs administrator privileges as it adds other programs to the context menu via the system registry.

Then, copy or rewrite the command below to the newly-opened system console:

```bash
HTExplorerExtension.exe --register --lang=EN
```

If you would like to remove the context menu from your system, just follow the steps above, but instead of typing the "--register" parameter, type "--unregister".

If the system console didn't show any errors - everything is good and you can close it. You should see Harmony-Tools in the context menu as on screenshot below.

![Harmony-Tools' Context Menu](https://redssu.pl/harmony-tools-wiki/Harmony-Tools-Context-Menu2.png)



### Note about uninstalling Harmony-Tools

It's currently impossible to uninstall tools automatically. You can just delete the "Program files/HarmonyTools" folder after unregistering the context menu.