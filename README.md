# Haggle App

This is a small Windows program that keeps the prices in [Haggle](https://www.curseforge.com/wow/addons/haggle) up to date. Haggle is my auction house addon for WoW Forever. Normally you have to scan the auction house to get prices, but with this running it downloads new ones about once an hour and Haggle picks them up on its own.

**[Download Haggle App](https://github.com/Paperbagjr/Haggle-App/releases/latest/download/Haggle-App.exe)**

It's free and works on Windows 10 and 11. There are prices for Horde and Alliance on Normal, PvP, RP and RP-PvP, in the US and in Europe. You need Haggle 1.3.0 or newer.

## Setup

1. Get Haggle from CurseForge if you don't have it yet.
2. Download Haggle App and open it. There's no installer, so keep the file wherever you want.
3. Windows will probably say it "protected your PC". Click More info, then Run anyway. The reason is [further down](#the-windows-warning).
4. A page opens in your browser. Pick your region, ruleset and faction.
5. If WoW is already open, type `/reload` once. You won't have to do that again for new prices.

It usually finds your WoW folder by itself. If it can't, the page asks you for it, and you want the folder that has `_forever_` in it.

There's a "Start with Windows" box on the page if you don't want to open it every time. You can close the page and the app keeps running. To quit, right-click its icon by the clock.

## The Windows warning

Windows warns you about programs that aren't signed and that not many people have run yet. Signing costs money every year and I don't charge for Haggle, so this one isn't signed.

Please only download it from this page. If you want to check that you got the real file, run this in PowerShell and compare the result with the SHA-256 in the [release notes](https://github.com/Paperbagjr/Haggle-App/releases/latest):

```powershell
Get-FileHash Haggle-App.exe
```

If your PC has Smart App Control turned on, Windows 11 may block the file completely. Haggle still works without the app, you'll just have to scan the auction house yourself.

## What it does on your PC

It downloads price files from this GitHub page and saves them in your AddOns folder, in `Haggle_AppData` and `Haggle_AppData_01` to `_24`. It doesn't touch the game itself. That means it doesn't read WoW's memory, add code to it, press keys, move your mouse or use its connection.

It also doesn't send anything about you or your characters. The [privacy policy](PRIVACY.md) has the details.

## Problems

If new prices are late, my PC is probably off, since that's where they get made. Haggle keeps using the last ones for up to 7 days, and the app gets new ones as soon as they're out.

If Haggle says its App data is for the other faction or another ruleset, pick the right one on the app's page and then `/reload`. The app only gets prices for one faction on one ruleset at a time, so you'll have to change it if you switch to a character somewhere else.

PvP, RP and Europe were added in December 2026, after US Normal. How many of an item sell in a day is worked out by comparing each hour's auctions with the hour before, so those numbers get better over the first couple of weeks.

For anything else, [open an issue](https://github.com/Paperbagjr/Haggle-App/issues). It helps a lot if you paste the log from the bottom of the app's page. Look through it first and take out anything you don't want to share, like your Windows user name.

## Uninstalling

Untick "Start with Windows", quit the app and delete `Haggle-App.exe`. If you want everything gone, also delete the `Haggle App` folder in `%LOCALAPPDATA%` and the `Haggle_AppData` folders in your AddOns folder.

## License

Copyright 2026 paperbagjr. All rights reserved. Haggle App is free to download and use, see [LICENSE](LICENSE).

The auction house data comes from Blizzard's World of Warcraft Game Data API, and the averages and sales estimates are worked out from it. Haggle and Haggle App aren't made, endorsed or supported by Blizzard Entertainment. World of Warcraft and Blizzard Entertainment are trademarks of Blizzard Entertainment, Inc.
