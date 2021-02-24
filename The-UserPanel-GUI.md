The UserPanel GUI can be used to quickly access certain things in Adonis, such as commands, as well as configure Adonis client or server settings.
This wiki page will go over the different tabs within Adonis's UserPanel GUI and what they do.

# Info
![The info tab](https://deveros.net/img/infotab1.png)

The info tab shows you information about Adonis, and gives the user convenient buttons to perform actions such as opening the command list, viewing the changelog, viewing credits, getting the loader, or getting the system's source in the form of its MainModule. 

# Donate
![The donation tab](https://deveros.net/img/donatetab1.png)

This is where users can donate to Adonis's development and control settings related to their donator perks. These perks can be disabled by the place owner in the settings module of the Loader. Donation perks are intended to be purely visual and should not impact gameplay. When users donate in your game, Roblox will give the place owner 10% of the sale.


# Keybinds
![The keybinds tab](https://deveros.net/img/keybindtab1.png)

The keybinds tab allows users to bind command strings to a specific key, so when they press that key it will execute the specified command.


# Aliases
![The alias tab](https://deveros.net/img/aliastab1.png)

Aliases allow you to create custom commands that point to existing commands, or a combination of existing commands. When creating an alias, you can add markers for command arguments. The order the argument identifiers appear in the command string is the order the arguments will be replaced in.

To better understand lets go through what's going on in the above screenshot:
The command string ":kill <arg1> | :fire <arg1> <arg2>" is bound to ":killfire"
The following happens when ":killfire scel Really red" is ran:

1. In the command string, both substrings for <arg1> is replaced with "scel" and the substring <arg2> is replaced with "Really red"
2. ":killfire scel Really red" is replaced by ":kill scel | :fire scel Really red"
3. The new command string gets processed like any other command. In this case we are running two commands at once, in other words a "batch" command as indicated by the | separating the two commands. The BatchKey setting can be used to change the | to whatever you'd like as long as it is not the same as the SplitKey or any of the Prefix settings.

It's important to note that the number of arguments is determined by the number of unique argument identifiers. Also, the actual text within the argument identifier is not important and is only used to match user-supplied arguments to where they should be. The order that these unique argument identifiers appear in the command string is what determines which which identifier will match argument 1, the next unique one found being argument 2, and so on. This is important to keep in mind. If you were to change the command string to ":kill <arg2> | :fire <arg2> <arg1>" and then chatted ":killfire scel Really red" "scel" would be assigned to "<arg2>" and "Really red" would be assigned to "<arg1>" so :killfire Really red scel would not work (as ":kill scel" would now be ":kill Really red") It should also be noted that arguments that are intended to take spaces must appear last as otherwise portions of them may be treated as part of previous arguments when using the default SplitKey (a blank space.)

This system is currently still in development and may see improvements in the near future, such as manually defining in the alias string how arguments should be interpreted and matched to the command string. For now, you should not add argument indicators to the alias string. They should only be in the command string, and the order they appear is what currently determines the argument position they will be matched to in the chatted message. 

# Client
![The client tab](https://deveros.net/img/clienttab1.png)

You've likely noticed that the UserPanel GUI in the screenshots here does not look like the default UserPanel. This is because Adonis supports multiple themes, my personal favorite being the Rounded theme (the one seen in these screenshots.) The default theme is named "Default" and is used for all UI development, and determines the default GUIs and UI modules used in the event the selected theme does not have the GUI being generated.

Users can choose what theme they would like to use by clicking the text next to the arrow pointing down next to the "Theme" listing.

There are also a few other client-specific settings. It should be noted that these settings are user-specific and only affect the user's client. They are not game breaking and only seek to offer finer control over certain things if the user wishes to do so.

Settings:
> Keybinds - Enables/Disables keybinds (if disabled, keybinds will no longer work until re-enabled)
> UI Keep Alive - Determines whether or not Adonis should attempt to prevent the deletion of it's GUIs when the player respawns. 
> Particle effects - Adonis contains a number of commands that involve particle effects, which for some users may be irritating or even performance impacting. All particle effects are local to each client and as such can be toggled using this setting
> Capes - Like particle effects, capes (such as donor capes) are handled locally and can be disabled.
> Console key - This is the key that will open/close the command console (the bar that appears when you press the Quote key by default)
> Themes - Allows you to select the UI theme you want to use. Changing this to "Game Theme" will use whatever theme is set in the Adonis settings module (in the loader.) This is used by default for all new users. 

# Game
![The game tab](https://deveros.net/img/settingstab1.png)

This is where creators can control Adonis related server settings for their game while in-game instead of in studio. "Clear all saved settings" will clear any settings previously written to the datastore. This is especially useful if you encounter issues after changing a setting in-game or quickly want to revert to only what is set within the settings module. Anything with "Cannot change" next to it can only be changed in studio currently.

If you ever change the prefix in-game and suddenly find yourself unable to open settings to fix it, running :adonissettings will open the UserPanel GUI and focus the "Game" tab so you can fix any issues. The :adonissettings command will always use : as a prefix so you can't accidentally change it to something unusable. 