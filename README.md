# Dude, Where's My Stuff?

[![](https://img.shields.io/endpoint?url=https://api.runelite.net/pluginhub/shields/rank/plugin/dude-wheres-my-stuff)](https://runelite.net/plugin-hub/show/dude-wheres-my-stuff)
[![](https://img.shields.io/endpoint?url=https://api.runelite.net/pluginhub/shields/installs/plugin/dude-wheres-my-stuff)](https://runelite.net/plugin-hub/show/dude-wheres-my-stuff)

[![Linktree](https://img.shields.io/badge/linktree-1de9b6?style=for-the-badge&logo=linktree&logoColor=white)](https://linktr.ee/thource)[![Discord](https://img.shields.io/badge/Discord-%235865F2.svg?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/tz3abR5nxA)

Helps you keep track of your stuff (items, gp, minigame points) in Old School RuneScape by recording
and showing you where they are in an easy to view way.


## Current features

* View storage for alt characters
* Overview of your storages, including total account wealth
* Export to CSV or Google Sheets

![Overview](readme/overview.png)

* Death storage
    * Deathbanks
    * Deathpiles

![Death Storage](readme/death.gif)

* Coin tracking
    * Blast Furnace coffer
    * Inventory
    * Last Man Standing coffer
    * Looting bag
    * Nightmare Zone coffer
    * Grand Exchange (cancelled offers only)
    * Servant's Moneybag
    * Shilo Village Furnace

![Coins Storage](readme/coins.gif)

* Carry-able storage
    * Equipment
    * Inventory
    * Looting bag
    * Rune pouch
    * Seed box

![Carryable Storage](readme/carryables.gif)

* World storage
    * Tool Leprechaun

![World Storage](readme/world.png)

* Minigame points
    * Barbarian Assault
    * Last Man Standing
    * Mage Training Arena
    * Nightmare Zone
    * Tithe Farm

![Minigame Storage](readme/minigames.png)

* Storage-wide search for items

![Item Search](readme/search.png)

* Export

You are able to select whether or not you are exporting to CSV or Google Sheets. Exporting to Google
Sheets should open a browser window to login.

![Export Options](readme/export.png)

If you are in a GIM or want to ensure that you reuse a specific Google Sheet, you can populate the
Google Spreadsheet ID Config. If this is not provided, a new sheet will be made. You will need write
permissions to the Google Sheet.

The **Target Google Sheet must have been created by the plugin.**

![Export Options](readme/export_settings.png)

To keep your Google Sheet up to date, enable **Auto export to Google Sheets** and set the **Auto
export interval** (minimum 1 minute). While you're logged in, the plugin exports to the configured
sheet every interval. Successful auto exports don't send a notification. If auto exports keep
failing, you're only notified about the first failure.

## Planned features

Check out the Github issues: https://github.com/Thource/dude-wheres-my-stuff/issues
