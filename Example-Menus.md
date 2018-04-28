# Examples

Here are some example menus that can be used on your server. 
1. [Punishment GUI](https://github.com/JohZant/GUICommands/wiki/Example-Menus#punishment-gui)

## Punishment GUI
Similar to the Performium Network's Punish Menu.

**Usage:** /punish [player]

![Punishment GUI](https://i.imgur.com/vjigkI1.png)

```
menus:
  #test menu to show how it works
  punish: #Menu Name
    prefix: '&A[&BPunish&A] ' #Each menu can have it's own prefix so that you can camouflage the GUICommand as a different plugin
    permission: 'guicommands.menus.punish' #permission to be able to access menu. These are custom permissions.
    usage: 'punish $arg1' #used to determine the order of the arguments
    rows: 3 #number of rows in GUI. Maximum is 6
    arguments:
      arg1:
        name: '[player]' #this field is used for users memory. The plugin doesn't really care what value is put in here
    Items: #items in menu
      xray:
        material: DIAMOND #material of item
        data: 0 #data for material
        amount: 1 #number of material to show
        slot: 0 #numbered slot to add item to. 0 being the first slot on the first row
        display_name: '&eXray Hacks' #What the display name of the item is in the GUI
        lore:
          - '&aTemporary Ban'
          - '&73 days'
        commands: #commands run by players. Use {player} as a placeholder for the player that is in the GUI. If you are using a command to BAN a player.... you probably should not use {player} in the command
          - '[player] $arg1 3d Xray Hacking'
          - '[close]'
      fly: #these can really be named anything.
        material: FEATHER #material of item
        data: 0 #data for material
        amount: 1
        slot: 1 #
        display_name: '&eFly Hacks'
        lore:
          - '&aTemporary Ban'
          - '&77 days'
        commands: #commands run by players
          - '[player] tempban $arg1 3d Fly Hacking'
          - '[close]'
      ka: #these can really be named anything.
        material: IRON_SWORD #material of item
        data: 0 #data for material
        amount: 1
        slot: 2 #
        display_name: '&cKill Aura/PVP Related Offenses'
        lore:
          - '&aTemporary Ban'
          - '&77 days'
        commands: #commands run by players
          - '[player] tempban $arg1 3d PVP Related Offenses'
          - '[close]'
      exploit: #these can really be named anything.
        material: ENDER_CHEST #material of item
        data: 0 #data for material
        amount: 1
        slot: 3 #
        display_name: '&cExploiting'
        lore:
          - '&aTemporary Ban'
          - '&714 days'
        commands: #commands run by players
          - '[player] tempban $arg1 14d Exploiting'
          - '[close]'
      grief: #these can really be named anything.
        material: TNT #material of item
        data: 0 #data for material
        amount: 1
        slot: 4 #
        display_name: '&cGriefing'
        lore:
          - '&aTemporary Ban'
          - '&71 day'
        commands:
          - '[player] tempban $arg1 1d Griefing'
          - '[close]'
      harass: #these can really be named anything.
        material: BOOK_AND_QUILL #material of item
        data: 0
        amount: 1
        slot: 5
        display_name: '&5Harassment/Threats/Sexism'
        lore:
          - '&aTemporary Ban'
          - '&72 days'
        commands:
          - '[player] tempban $arg1 1d Harassment/Threats/Sexism'
          - '[close]'
      staffids:
        material: SKULL_ITEM
        data: 0
        amount: 1
        slot: 6
        display_name: '&cStaff Disrespect/Impersonation'
        lore:
          - '&aTemporary Ban'
          - '&71 day'
        commands:
          - '[player] tempban $arg1 1d Staff Disrespect/Impersonation'
          - '[close]'
      advertising:
        material: COMPASS #material of item
        data: 0 #data for material
        amount: 1
        slot: 7 #
        display_name: '&cAdvertising'
        lore:
          - '&aTemporary Ban'
          - '&77 days'
        commands:
          - '[player] tempban $arg1 7d Advertising'
          - '[close]'
      minor:
        material: BED #material of item
        data: 0 #data for material
        amount: 1
        slot: 8 #
        display_name: '&cMinor Offense'
        lore:
          - '&aTemporary Ban'
          - '&71 day'
        commands:
          - '[player] tempban $arg1 1d Minor Offense'
          - '[close]'
      autoclick: #these can really be named anything.
        material: WOOD_SWORD #material of item
        data: 0 #data for material
        amount: 1
        slot: 9
        display_name: '&cNon-PVP Auto Clicker'
        lore:
          - '&aTemporary Ban'
          - '&71 day'
        commands:
          - '[player] tempban $arg1 1d Auto Clicker'
          - '[close]'
      spam: #these can really be named anything.
        material: BOOK #material of item
        data: 0 #data for material
        amount: 1
        slot: 10 #
        display_name: '&cChat/Command Spam'
        lore:
          - '&aTemporary Ban'
          - '&71 Hour'
        commands:
          - '[player] tempban $arg1 1h Spam'
          - '[close]'
      rasism: #these can really be named anything.
        material: COAL_BLOCK #material of item
        data: 0 #data for material
        amount: 1
        slot: 11 #
        display_name: '&cRacism'
        lore:
          - '&aTemporary Ban'
          - '&71 day'
        commands:
          - '[player] tempban $arg1 1d Minor Offense'
          - '[close]'
      name: #these can really be named anything.
        material: LEATHER #material of item
        data: 0 #data for material
        amount: 1
        slot: 12 #
        display_name: '&cInappropriate Name/Skin'
        lore:
          - '&aTemporary Ban'
          - '&73 days'
        commands:
          - '[player] tempban $arg1 3d Inappropriate Name/Skin'
          - '[close]'
      raiding: #these can really be named anything.
        material: COMMAND #material of item
        data: 0 #data for material
        amount: 1
        slot: 13 #
        display_name: '&cRaiding'
        lore:
          - '&aTemporary Ban'
          - '&77 days'
        commands:
          - '[player] tempban $arg1 7d Raiding'
          - '[close]'
      1hour:
        material: COAL_ORE #material of item
        data: 0 #data for material
        amount: 1
        slot: 18 #
        display_name: '&c1 Hour'
        lore:
          - '&aTemporary Ban'
          - '&71 Hour'
        commands:
          - '[player] tempban $arg1 1h Other'
          - '[close]'
      6hour:
        material: REDSTONE_ORE #material of item
        data: 0 #data for material
        amount: 1
        slot: 19 #
        display_name: '&c6 Hours'
        lore:
          - '&aTemporary Ban'
          - '&76 Hours'
        commands:
          - '[player] tempban $arg1 6h Other'
          - '[close]'
      oneday:
        material: LAPIS_ORE #material of item
        data: 0 #data for material
        amount: 1
        slot: 20 #
        display_name: '&c1 Day'
        lore:
          - '&aTemporary Ban'
          - '&71 day'
        commands:
          - '[player] tempban $arg1 1d Other'
          - '[close]'
      oneweek:
        material: IRON_ORE #material of item
        data: 0 #data for material
        amount: 1
        slot: 21 #
        display_name: '&c1 Week'
        lore:
          - '&aTemporary Ban'
          - '&71 Week'
        commands:
          - '[player] tempban $arg1 7d Other'
          - '[close]'
      twoweek:
        material: GOLD_ORE #material of item
        data: 0 #data for material
        amount: 1
        slot: 22 #
        display_name: '&c2 Week'
        lore:
          - '&aTemporary Ban'
          - '&72 Week'
        commands:
          - '[player] tempban $arg1 14d Other'
          - '[close]'
      onemonth:
        material: EMERALD_ORE #material of item
        data: 0 #data for material
        amount: 1
        slot: 23 #
        display_name: '&c1 Month'
        lore:
          - '&aTemporary Ban'
          - '&71 Month'
        commands:
          - '[player] tempban $arg1 28d Other'
          - '[close]'
      2month:
        material: DIAMOND_ORE #material of item
        data: 0 #data for material
        amount: 1
        slot: 24 #
        display_name: '&c2 Month'
        lore:
          - '&aTemporary Ban'
          - '&72 Month'
        commands:
          - '[player] tempban $arg1 56d Other'
          - '[close]'
      sixmonth:
        material: DIAMOND_ORE #material of item
        data: 0 #data for material
        amount: 3
        slot: 25 #
        display_name: '&c6 Month'
        lore:
          - '&aTemporary Ban'
          - '&76 Month'
        commands:
          - '[player] tempban $arg1 180 Other'
          - '[close]'
      perma:
        material: BEDROCK #material of item
        data: 0 #data for material
        amount: 1
        slot: 26 #
        display_name: '&cPerma'
        lore:
          - '&Perma Ban'
          - '&7Forever!'
        commands:
          - '[player] ban $arg1'
          - '[close]'
```