# Haggle App privacy policy

Last changed December 16, 2026.

Haggle App doesn't collect anything about you. You don't make an account, and there are no ads or tracking in it.

## What gets sent

The app asks GitHub for new price files about once an hour. Once a day it also checks if there's a newer version of the app.

These are normal downloads. They include the app's name and version, and you can tell from which price file it asks for which region, ruleset and faction you picked. GitHub can see your IP address, like any website you visit, and [GitHub's privacy statement](https://docs.github.com/site-policy/privacy-policies/github-privacy-statement) says what they do with it. I can see how many times a file has been downloaded, but not who downloaded it.

## What's saved on your PC

The region, ruleset and faction you picked, your WoW folder and a log are saved in `%LOCALAPPDATA%\Haggle App`. The prices go in WoW's AddOns folder. If you tick "Start with Windows", the app adds itself to the list of programs Windows starts.

To find WoW, it looks at the install folders in Windows' list of installed programs. In your WoW folder it checks that Haggle is there and which version of the game it's for, and it reads your region (US or EU) from WoW's settings file, `Config.wtf`, so the right one is already picked for you. It doesn't read your characters or your other addons. None of this leaves your PC.

## The price files

The price files have auction house prices from Blizzard's World of Warcraft Game Data API, and numbers worked out from those prices. There are no player names in them. By the time Haggle stops using a file, nothing in it is built from data more than 30 days old. Old files get deleted.

## Questions

If you have a question, [open an issue](https://github.com/Paperbagjr/Haggle-App/issues). If I change this policy I'll update this page, and you can see the older versions in its history.
