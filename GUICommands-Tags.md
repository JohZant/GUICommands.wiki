# Tags
Tags can be placed in a command line to signify what GUICommands needs to do. It is important to know that only one tag can be placed per line, and it is best practice to have the tag at the beginning of the command line.

1. [[console] and [player]](https://github.com/JohZant/GUICommands/wiki/GUICommands-Tags#console-and-player)
2. [[close]](https://github.com/JohZant/GUICommands/wiki/GUICommands-Tags#close)
3. [[message]](https://github.com/JohZant/GUICommands/wiki/GUICommands-Tags#message)
4. [[refresh]](https://github.com/JohZant/GUICommands/wiki/GUICommands-Tags#refresh)


## [console] and [player]
The `[console]` and `[player]` tags signify who the command is to be run by.
```
Items: #items in menu
      ban:
        material: OBSIDIAN #material of item
        data: 0 #data for material
        amount: 1 #number of material to show
        slot: 0 #numbered slot to add item to. 0 being the first slot on the first row
        display_name: '&CHax0ring' #What the display name of the item is in the GUI
        lore:
          - '&1Type: &7Ban'
          - '&2Duration: &7 3 Days'
        commands: #commands to run
          - '[console] sudo $arg1 c:Oh Poop! I got banned!'
          - '[player] ban $arg1 3d Hacking like a d-bag'
```

In the example above, the command `sudo $arg1 c:Oh Poop! I got banned!`, where `$arg1` is the player name, is run in console. After that command has been run, the player will run `ban $arg1 3d Offensive Language` which will remove the player from the server for 3 days, depending on which ban plugin is being used.

The order here is important because if the `[player]` command was run before the `[console]` command, the player would be removed from the server and the console would not have a target to run their command on.

## [close]
The `[close]` tag will close the inventory for the player. If you do not have the `[close]` tag on a command line, the GUI will remain open after the item has been clicked. This is great for if you want to do multiple things in the one GUI, or if you want to use the `[refresh]` tag mentioned below.
```
Items: #items in menu
      close:
        material: BARRIER #material of item
        data: 0 #data for material
        amount: 1 #number of material to show
        slot: 8 #numbered slot to add item to. 0 being the first slot on the first row
        display_name: '&CExit' #What the display name of the item is in the GUI
        lore:
          - '&CClose Menu'
        commands: #commands to run
          - '[close]'
```
The example above is a great way to add in a close button to a GUI if it is desired.

## [message]
The `[message]` will send the player that clicked the item a message with the menu's prefix.

```
menus:
  #test menu to show how it works
  Punish: #Menu Name
    prefix: '&A[&BExample&A]' 
    permission: 'guicommands.menus.crazytalk' 
    usage: 'talkexample $arg1' #used to determine the order of the arguments
    rows: 1 #number of rows in GUI. Maximum is 6
    arguments:
      arg1:
        name: '[player]'
    Items: #items in menu
      convo:
        material: STAINED_GLASS #material of item
        data: 0 #data for material
        amount: 1 #number of material to show
        slot: 0 #numbered slot to add item to. 0 being the first slot on the first row
        display_name: '&BHave a conversation with the server!' #What the display name of the item is in the GUI
        lore:
          - '&eAre you crazy?'
        commands:
          - '[player] say Hey, Console!'
          - '[console] say Hi There!'
          - '[message] Yeah. I think you might be a tad crazy.'
```
![[Message] Image](https://i.imgur.com/ixzEaug.png)

## [refresh]
The refresh tag will refresh the GUI items. This is useful for GUIs that use placeholders.

```
Items: #items in menu
      refresh:
        material: WOOL #material of item
        data: 0 #data for material
        amount: 1 #number of material to show
        slot: 0 #numbered slot to add item to. 0 being the first slot on the first row
        display_name: '&aRefresh' #What the display name of the item is in the GUI
        lore:
          - '&eRefresh GUI'
        commands:
          - '[refresh]'
```
