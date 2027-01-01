# Lavä

A small panel that rests at the edge of your screen: music, volume, games, timers, reminders, notes, copied text and files, there when you want them and out of the way when you don't.

Lavä is a beta. It works on 64-bit Windows 11 and Windows 10 version 1809 or later, and has been tested on Windows 11 only.

## Start
1. Open [Releases](https://github.com/willekool/lavae-releases/releases) and download `lavae.exe` from the newest version.
2. Put it in a folder of its own that you can write to, for example `Documents\Lavae`. Avoid Program Files.
3. Start it. A slim tab appears at a screen edge. Rest the pointer on it to open the panel.

There is nothing to install and no account. No administrator rights are needed. The `.lavaupdate` file is for Lavä's own updates; you don't need it.

## If it doesn't start or can't be found
- Can't see the tab? Start `lavae.exe` again: the panel opens where the tab is.
- Still nothing? Start it once more within ten seconds. Lavä then comes to your main display. Your layouts and settings stay.
- *Lavä is running but doesn't answer*: end Lavä in Task Manager (Ctrl+Shift+Esc) and start it again.
- Nothing happens at all: look in *Windows Security > Protection history* whether something was blocked.
- A full-screen game can cover the tab. It is there again when you leave it.
- If Lavä ends by itself: *Advanced > Diagnostics* shows what it noted. It is stored on your PC only, and you see all of it before you share it.

## Windows' warnings
Lavä doesn't have a publisher's certificate, so Windows doesn't know who made it.
- **SmartScreen** may say that it protected your PC. If you downloaded Lavä from this page and want to use it, choose *More info*, then *Run anyway*.
- **Smart App Control**, if it is on, may block Lavä completely, and there is no way to allow a single program. Please don't turn it off for Lavä: it protects you from more than this. Lavä can't be used on such a PC for now.

## Found a problem?
Tell us under [Issues](https://github.com/willekool/lavae-releases/issues): what you did, what happened, and the version (*Advanced*, last line). You need a GitHub account, and everybody can read what you write there. *Advanced > Diagnostics* can help; read it before you share it, and leave out anything private.

## Is it the right file?
GitHub shows a SHA-256 checksum beside each file of a release. In PowerShell, `Get-FileHash lavae.exe` shows the one of your file. They must be the same.

This tells you that the download is whole and is the file on this page. Updates that Lavä fetches itself are also checked against a signature.

## Update
Lavä can look for new versions: *Advanced > Updates*. It asks before it installs anything, and goes back to the version before if the new one doesn't start properly.

On a USB stick or another drive with exFAT or FAT32 Lavä can't update itself safely, and says so. Do it by hand there: exit Lavä and put the new `lavae.exe` in place of the old one.

**From 0.1.0 Beta 1**, which can't update itself, once by hand:
1. Save a backup: right-click the tab, *Advanced > Backup & restore*.
2. Exit Lavä: right-click the tab, *Exit Lavä*.
3. Put the new `lavae.exe` in place of the old one. Leave the `LavaeData` folder beside it.
4. Start it.

Keep the old `lavae.exe` and a copy of `LavaeData` until you are happy with the new version. To go back, use both together.

## Your data
If there is a folder `LavaeData` beside `lavae.exe`, everything you make is stored in it, and you can move the two together to another place or PC. Otherwise it is in `%LOCALAPPDATA%\Lavae`. To keep everything in one folder, make an empty folder `LavaeData` beside `lavae.exe` before the first start.

Lavä keeps a few older copies of your data there, so that damaged notes or layouts can be brought back. They are not encrypted, stay on your PC, and never hold the clipboard history. *Advanced > Backup & restore* shows how much room they take and deletes them.

## Remove
1. Turn *Start with Windows* off if you turned it on, and *Keep after Lavä closes* for the clipboard, which deletes what was kept.
2. Exit Lavä.
3. Delete `lavae.exe` and `LavaeData`. If you had no `LavaeData`, delete `%LOCALAPPDATA%\Lavae`. Your notes and settings go with it.

## Privacy
Lavä has no account, advertising or telemetry. The only thing it uses the internet for is updates, from GitHub:
- a small file that says which version is the newest, about once a day if automatic checks are on, or when you press *Check for updates*;
- the new version, when you want it.

GitHub then sees what every website sees: your IP address, the time, which file was asked for, and the program name `Lavae`. Lavä sends nothing about you, your PC or your version. With automatic checks off it doesn't connect until you ask it to. GitHub has [its own privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

## Licences
Software by others in Lavä: [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
