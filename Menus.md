# Menu Files
Separating menus out into their own files is the preferred way of managing menus. This helps keep the `config.yml` file clean and also confines any errors in a menu to one file rather than breaking the whole plugin.

When putting a menu into its own file, the `config.yml` file needs to be told that we are loading the menu from a different file. 

### Config
```
menus:
  #test menu to show how it works
  Punish: #Menu Name
    file: true #indicates whether GUICommands is loading the menu from the config.yml or the menu file
```

If `file` is set to false, the setting may as well be removed as GUICommands will load the menu from the `config.yml` file. If `file` is set to true, GUICommands will not read anything else that may be under the menu item and will look for a file.

The file needs to be in the **GUICommands** directory, right next to the `config.yml` file. Each menu has to be in its own file. If you have a menu that is not in its menu file, it will not be loaded.

The menu file must follow the naming convention `menu_[menu-name].yml` where `[menu-name]` is the name of the menu under `menus:`. In the example above, the name of the file would be `menu_Punish.yml`.

### Menu File
The menu file follows the same configuration it would as if it was in the `config.yml` file. This includes `menus:` being the top node.