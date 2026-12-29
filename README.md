# Chojiro

A Windows app for modding **Nobunaga's Ambition: Awakening** without writing code.

This page holds the installer. Its versions are under [Releases](https://github.com/ManxomeFoe/chojiro-downloads/releases).

## What it does

- Shows every scenario on a map. Redraw borders and give castles to other clans.
- Edit officers: abilities, tactics, traits, portraits and years. Create officers and clans of your own.
- Edit the story's events, scene by scene: lines, portraits, backgrounds, music and conditions. Add new events.
- Adds a **Mods** button to the game's main menu, where you switch mods on and off.

This is an early version. New and copied events in particular have had little testing in the game itself. Keep a copy of saved games you care about.

## What you need

- 64-bit Windows 10 or 11
- Nobunaga's Ambition: Awakening on Steam, version 1.1.7 in English, with the Power Up Kit

## Installing

1. Download `Chojiro-Setup.exe` from the newest release.
2. Open it. It installs for you only, so it does not need an administrator.
3. Windows may say **Windows protected your PC**. The app is not signed by a publisher Windows knows, so it shows this for a new download. Press **More info**, then **Run anyway**.

Download it only from this page. To check that your file is the real one, open PowerShell in the folder it is in and run this. The result should match the SHA-256 written in the release:

```powershell
Get-FileHash .\Chojiro-Setup.exe
```

The app finds the game through Steam. If your game is somewhere else, choose its folder with **File > Find the Game**.

## Updates

The app looks here for a newer version when it starts, and tells you if there is one. Nothing is downloaded or installed until you say so. You can also look yourself with **Help > Check for Updates**.

## Your game and your mods

The game's own files are never changed. Mods go into a folder of their own beside the game, and the Mods button is one added file, `dinput8.dll`, which **File > Remove the Mods Menu from the Game** takes away again. Close the game before you save a mod.

Your work is in `Documents\Chojiro`. Removing the app keeps it, and keeps the mods in the game.

## Something wrong?

Open an [issue](https://github.com/ManxomeFoe/chojiro-downloads/issues) and say what you did and what happened.

---

This is a fan-made tool. It is not made or endorsed by Koei Tecmo.
