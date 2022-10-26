![ui](https://cdn.discordapp.com/attachments/513014307978739714/1034662787076608010/unknown.png)

The interface allows puzzle creators to configure the bot using an interactive flowchart with draggable elements.

# Level Blocks
Created using the `create level` button, level blocks are the fundamental building blocks of wizard. Each block represents a single level within a puzzle, and displays its level's name, a colored line displaying the category it's related to, and the markers ![nickname-suffix-marker](https://cdn.discordapp.com/attachments/513014307978739714/937707398381068348/unknown.png)ickname suffix, ![link-marker](https://cdn.discordapp.com/attachments/513014307978739714/957046390486360064/unknown.png)ink, ![solutions-marker](https://cdn.discordapp.com/attachments/513014307978739714/957046606228758588/unknown.png)olutions, ![unlocks-marker](https://cdn.discordapp.com/attachments/513014307978739714/957046606442688622/unknown.png)nlocks, ![channel-marker](https://cdn.discordapp.com/attachments/513014307978739714/957046606711095326/unknown.png)hannel, and ![role-marker](https://cdn.discordapp.com/attachments/513014307978739714/957046606925017189/unknown.png)ole. These markers toggle to reflect the data provided to their block. 

![level-block](https://cdn.discordapp.com/attachments/513014307978739714/957050680399515688/unknown.png)


# Lines
Managed using the `create line` and `delete line` buttons, lines dictate level dependencies. To create a line, click on two level blocks in order of parent to child.

# Categories
Categories have three functions:
1. Provide a visual aid to compartmentalizes related levels blocks using colors.
2. Move Discord level channels to specific Discord categories.
3. Allow users to toggle groups of levels at the leaderboard.

![categories-menu](https://cdn.discordapp.com/attachments/513014307978739714/1034674396545155154/unknown.png)

# Settings
## General
The general settings menu consists of options that can generally be considered to be one-time configurations.
- `Bot Token` Sets the Discord bot token.
- `Key` Sets the password used to access the site.
- `Discord Guild ID` Sets the guild the bot functions within.
- `Embed Color` Sets the embed color of the bot's messages.
- `Leaderboard Style` Sets the css file of the public leaderboard.
- `Auth In Link` When using `/continue` or `/recall`, the authentication will be included in the returned level link.
- `Enable Skipto` Allows players to skip to any level they want by providing the command with the URL and authentication of the level.
- `Enable Grid` Toggles the grid pattern.
- `Enable Tooltips` Toggles the tooltips for the markers on blocks.
- `Public Url` ?
- `enigmatics.org Token` ?

## Nicknames
This menu allows admins to configure anything nickname related. Custom nickname styling can be set by changing the `prefix`, `separator`, and `suffix` fields. All changes will be displayed in the Discord preview.
## Completionist
Custom roles and nicknames can be awarded to players who have solved 100% of levels.

![completionist-menu](https://cdn.discordapp.com/attachments/513014307978739714/940291495582375936/unknown.png)
## Admin
The role provided in this menu will be the only one allowed to use the `/setprogress` and `/deleteuser` commands.

# Saving
The `save` button saves the current configuration. If there are changes to save, the edited marker ![edited-marker](https://cdn.discordapp.com/attachments/513014307978739714/937702781387673620/edited.png) appears on it. The marker appears on any edited object, including level blocks and buttons. When saving, wizard will abandon the process if any errors are detected, including loops in level dependencies.

The `sync` button synchronises the discord server. If there are unsaved changes, those will be saved first, but the button can also be used to fix inconsistencies otherwise. 
- Level channels and roles are updated on Discord.
- The channels of changed levels are moved to their categories (if set).
- For each linked channel, everyone is denied read permission with an exception for the roles of the level and its child levels.
- If a level has a parent level every user that has reached that level is immediately given its role.

# Impoting and Exporting
These buttons allow you to import and export json files containing all data such as the UI data and player data.

![import-popup](https://cdn.discordapp.com/attachments/513014307978739714/1034680601808211988/unknown.png)