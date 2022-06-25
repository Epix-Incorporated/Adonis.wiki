# Section 1: Command Usage Guide
## Execution
These are the following ways by which a command can be executed in Adonis by a user:
- by chat (as long as ``settings.ChatCommands`` is enabled)
- by command console (default keybind for opening the console is ``'``; the console may be restricted or disabled according to settings)
- by other interfaces such as ``:cmdbox``

In all cases, the prefix (which is ``:`` by default for admin commands and ``!`` by default for player commands) _must_ be included at the start of each command for it to work.

ℹ️ **Tip:** To run a command silently in the chat, either prepend it with "/e " (eg. "/e :kill scel") or enable chat command hiding in your [client settings](https://github.com/Sceleratis/Adonis/wiki/User-Manual-&-Feature-Showcase#settings).

## Player Selectors
Commands that take players as their argument (eg. ``:kill``) will normally support either a singular player or a comma-separated list of player names.

**Example:** ``:god scel`` or ``:kill noob1,noob2``

Note that player names are not case-sensitive and may be partial, eg. "scel" for "Sceleratis".

In addition to simply using player names, the following special identifiers for targeting certain groups of players exist:
- ``me`` - yourself (the executor of the command)
- ``all`` - everyone in the server
- ``others`` - everyone in the server except yourself
- ``admins`` - all admins in the server
- ``nonadmins`` - everyone except admins in the server
- ``random`` - a random person in the server
- ``#NUM`` - <NUM> random players in the server
- ``@USERNAME`` - targets a specific player whose username is exactly <USERNAME>
- ``%TEAM`` - members of the team <TEAM>
- ``$GROUPID`` - members of the group with ID <GROUPID> (number found in the Roblox group webpage URL)
- ``radius-NUM`` - anyone within a <NUM>-stud radius of you

Placing ``-`` before any selector or player name will _invert_ the selection and select everyone except those within the selection defined after ``-``.
To illustrate, using the ``others`` selector is essentially the same as doing ``all,-me``.

**Example:** ``:explode -radius-10`` - explodes all players further than 10 studs from you.

## Batch Commands
Multiple commands can be ran sequentially at a time by separating them using ``settings.BatchKey``, which defaults to ``|``.

Additionally, you can insert timed delays using ``!wait <duration in seconds>``.

**Example:** ``:ff me | :m Exploding everyone in 10 seconds! | !wait 10 | :explode all`` - gives you a forcefield and makes a message announcement, waits 10 seconds, then explodes everyone.

## Repetition
Admins/moderators by default have access to the ``:repeat <times> <delay>`` command, which easily allows a command to be ran in a loop.

**Example:** ``:repeat 10 1 :sword me | :heal me`` - will give you a sword and heal yourself once every 1 second, for 10 times.

## Reference Commands
- ``:cmds`` for a list of available commands
- ``:cmdinfo <command>`` for detailed info about a specific command
- ``!brickcolors`` for a list of valid BrickColors (can be used in some commands which take a brickcolor argument)
- ``!materials`` for a list of material types
- ``capes`` for a list of preset capes available to admins
- ``musiclist`` for a list of preset audios
- ``insertlist`` for a list of assets that can be inserted using ``:insert <name>`` (based on ``settings.InsertList``)


# Section 2: The "UserPanel" GUI
The UserPanel GUI can be used to quickly access certain things in Adonis, such as commands, as well as configure Adonis client or server settings.
This wiki page will go over the different tabs within Adonis's UserPanel GUI and what they do.

## Info
![The info tab](https://deveros.net/img/infotab1.png)

The info tab shows you information about Adonis, and gives the user convenient buttons to perform actions such as opening the command list, viewing the changelog, viewing credits, getting the loader, or getting the system's source in the form of its MainModule. 

## Donate
![The donation tab](https://deveros.net/img/donatetab1.png)

This is where users can donate to Adonis's development and control settings related to their donator perks. These perks can be disabled by the place owner in the settings module of the Loader. Donation perks are intended to be purely visual and should not impact gameplay. When users donate in your game, Roblox will give the place owner 10% of the sale.

## Keybinds
![The keybinds tab](https://deveros.net/img/keybindtab1.png)

The keybinds tab allows users to bind command strings to a specific key, so when they press that key it will execute the specified command.

## Aliases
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

## Client
![The client tab](https://deveros.net/img/clienttab1.png)

You've likely noticed that the UserPanel GUI in the screenshots here does not look like the default UserPanel. This is because Adonis supports multiple themes, my personal favorite being the Rounded theme (the one seen in these screenshots.) The default theme is named "Default" and is used for all UI development, and determines the default GUIs and UI modules used in the event the selected theme does not have the GUI being generated.

Users can choose what theme they would like to use by clicking the text next to the arrow pointing down next to the "Theme" listing.

There are also a few other client-specific settings. It should be noted that these settings are user-specific and only affect the user's client. They are not game breaking and only seek to offer finer control over certain things if the user wishes to do so.

### Settings:
- **Keybinds** - Enables/Disables keybinds (if disabled, keybinds will no longer work until re-enabled)
- **UI keep alive** - Determines whether or not Adonis should attempt to prevent the deletion of it's GUIs when the player respawns. 
- **Particle effects** - Adonis contains a number of commands that involve particle effects, which for some users may be irritating or even performance impacting. All particle effects are local to each client and as such can be toggled using this setting
- **Capes** - Like particle effects, capes (such as donor capes) are handled locally and can be disabled.
- **Hide chat commands** - Whether Adonis commands that you run via the chat will automatically be hidden from other players.
- **Console key** - This is the key that will open/close the command console (the bar that appears when you press the Quote key by default)
- **Theme** - Allows you to select the UI theme you want to use. Changing this to "Game Theme" will use whatever theme is set in the Adonis settings module (in the Loader). This is used by default for all new users. 

## Game
![The game tab](https://deveros.net/img/settingstab1.png)

This is where creators can control Adonis related server settings for their game while in-game instead of in studio. "Clear all saved settings" will clear any settings previously written to the datastore. This is especially useful if you encounter issues after changing a setting in-game or quickly want to revert to only what is set within the settings module. Anything with "Cannot change" next to it can only be changed in studio currently.

If you ever change the prefix in-game and suddenly find yourself unable to open settings to fix it, running :adonissettings will open the UserPanel GUI and focus the "Game" tab so you can fix any issues. The :adonissettings command will always use : as a prefix so you can't accidentally change it to something unusable. 


# Section 3: Adonis Feature Showcase

Here's a miscellaneous collection of some interesting features that many users of the Adonis admin system may not be aware of:

## 🚩 ``:teams``
This is an interface that allows you to view, create, delete and join teams easily.

![Screenshot](https://user-images.githubusercontent.com/81153405/175766290-50dee520-0017-4aa3-8177-6719fa5c159c.jpg)

## 🛠️ ``:tools`` - Inventory Monitor GUI
This utility allows you to view and manage players' backpacks via a user-friendly realtime inventory monitoring interface. An alternative to manually running the ``:viewtools <player>``, ``:removetool <player> <tool name>`` and ``:removetools <player>`` commands.

![Screenshot](https://user-images.githubusercontent.com/81153405/175766295-f281dc9c-be9a-4090-84b6-1bcee43ec47d.jpg)

## 📂 ``:explorer``
This is a built-in alternative to ``:dex`` which allows you to view and navigate the game's file structure as well as delete objects.

![Screenshot](https://user-images.githubusercontent.com/81153405/175766293-f58e9569-73cd-4aab-8f09-42465ccd7f86.jpg)

## 📃 ``:players``
Displays full a list of in-game players along with some live-updated info about the state of their characters; may be useful for moderators if your game has the regular player list GUI hidden.

![Screenshot](https://user-images.githubusercontent.com/81153405/175766296-2bbc9344-06a9-41be-b25e-ed50957b8400.jpg)

## 🔍 ``!profile <player>``
Displays quite comprehensive information about a specific player.

🛡️ Some details such as safechat status and the "Game" tab are hidden from non-admins for security reasons.

![Screenshot](https://user-images.githubusercontent.com/81153405/175767046-72251caa-3b24-4547-9044-5cbb77d41aef.jpg)

## ℹ️ ``!serverinfo``
Displays information about the current server.

🛡️ Some details are hidden from non-admins for security reasons.

![Screenshot](https://user-images.githubusercontent.com/81153405/175767132-0ad4fbc5-087b-4280-b73e-ade9d9bdf9a0.jpg)

## 🕵️ ``:incognito <player>``
A powerful command that allows admins to hide themselves from other players in the server by vanishing from their player lists.

<hr>

That's all, folks!

<sub>Notice anything wrong? Submit an issue [here](https://github.com/Sceleratis/Adonis/issues/new/choose) or discuss it in our official [Discord server](https://discord.com/invite/H5RvTP3).</sub>