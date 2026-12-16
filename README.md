# Haggle App

Haggle App keeps the auction house prices in [Haggle](https://www.curseforge.com/wow/addons/haggle), the World of Warcraft addon for WoW Forever, up to date. It sits by the clock on your Windows taskbar, downloads new prices about once an hour, and puts them in your AddOns folder. With it, Haggle knows what every item sells for without you scanning the auction house first.

**[Download Haggle App](https://github.com/Paperbagjr/Haggle-App/releases/latest/download/Haggle-App.exe)** (free, Windows 10 or 11)

Prices cover the **US Normal realms** of WoW Forever, **Horde and Alliance**. You need Haggle 1.3.0 or later.

## Setting it up

1. Install Haggle from CurseForge if you haven't yet.
2. Download Haggle App, put it anywhere you like, and double-click it.
3. Windows will probably say it "protected your PC". Click **More info**, then **Run anyway**. See [Why Windows warns you](#why-windows-warns-you).
4. Haggle App's page opens in your browser. Pick Horde or Alliance.
5. If WoW is already running, type `/reload` once. After that, new prices show up in game by themselves.

It finds WoW Forever by itself in most cases. If it can't, its page asks for the folder: the one with `_forever_` in it.

Tick **Start with Windows** on the page if you don't want to start it by hand. Closing the page doesn't stop Haggle App. To quit, right-click its icon by the clock.

## Why Windows warns you

Haggle App isn't signed. Signing costs money every year, and Haggle is free. Windows warns about any unsigned program that not many people have run yet.

Only download it from this page. To check that you have the real file, compare its SHA-256 with the one in the [release notes](https://github.com/Paperbagjr/Haggle-App/releases/latest):

```powershell
Get-FileHash Haggle-App.exe
```

If Smart App Control is on, Windows 11 may block the file completely, with no Run anyway. Haggle still works without Haggle App: scan the auction house in game instead.

## What it does, and what it never does

- It downloads price files from this GitHub page and writes them to `Haggle_AppData`, and `Haggle_AppData_01` to `_24`, in your AddOns folder.
- It never puts any code into WoW, and never reads WoW's memory.
- It never sends WoW keys, clicks or mouse moves, and never touches the game's connection.
- It sends nothing about you, your characters, your gold or your auctions. See the [privacy policy](PRIVACY.md).

## If something's wrong

- **New prices are late.** They're made on my own PC, so they pause when it's off. Haggle keeps using the last ones for up to 7 days, and Haggle App picks up new ones as soon as they're out.
- **Haggle says its App data is for the other faction.** Haggle App gets one faction's prices at a time. Change it on its page, then `/reload`.
- **Anything else.** [Open an issue](https://github.com/Paperbagjr/Haggle-App/issues). The Log at the bottom of Haggle App's page helps; take out anything you don't want to share, such as your Windows user name.

## Removing it

Untick **Start with Windows**, quit Haggle App and delete `Haggle-App.exe`. To clear everything else too, delete the `Haggle App` folder in `%LOCALAPPDATA%` and the `Haggle_AppData` folders in WoW's AddOns folder.

## Credits and license

Auction house data comes from Blizzard's World of Warcraft Game Data API. Averages and sales estimates are worked out from it. Haggle and Haggle App aren't made, endorsed or supported by Blizzard Entertainment. World of Warcraft and Blizzard Entertainment are trademarks of Blizzard Entertainment, Inc.

Copyright 2026 paperbagjr. All rights reserved. Haggle App is free to download and use; see [LICENSE](LICENSE).
