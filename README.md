<img src="icon.png" alt="Burn" width="110">

# Burn

A Mac menu bar app that shows your Claude and ChatGPT Codex usage at a glance. Notion AI support is paused for now and does not appear in the app.

This repository holds the downloads only. Burn's source code is private.

**[Download the latest version](../../releases/latest)**

## What It Does

Burn keeps a live reading in your menu bar. Choose Inline for one row, Stacked for two rows, or Dynamic, which shows one tool at a time and takes turns while you work. Then pick the tools, usage windows and countdowns you want to see, and the colour each tool wears. Numbers can show how much you have used or how much is left. You can use different settings on the laptop screen and an external monitor.

The numbers are pace aware. They stay calm while you are comfortably inside your window and warm toward red as you start burning faster than the time left allows, so 80 percent with half an hour to go reads very differently from 80 percent with four hours to go.

Click the menu bar to open the full panel. It comes in four layouts, Runway, Minimal, Ring Plus Facts and Terminal, and the button at the bottom of the panel steps through them. In Runway every usage window is drawn as a track running from when the window opened to when it resets, with a marker for where you are now, so being ahead of or behind pace reads as a shape rather than a sentence. The tools come in the order you set in Settings, Codex first unless you change it. Each window shows how much you have used, its countdown and its pace line, and Claude's Fable allowance sits just under All Models. A bar fills in the tool's colour while you are on or under pace, and turns yellow, amber, orange or red only once you are over it. When a window is on course to run out before it resets, a line under its bar says how long you would be without it, for example "dry for 1d 7h". Any limit resets you have saved up are listed with when each one expires. Under each tool sits its Models Mix, a breakdown of which models it has been using in the current cycle, worked out from the coding sessions recorded on this Mac. Minimal is a quieter look with one slim line per window, Ring Plus Facts shows each account as a pair of rings beside its figures, and Terminal draws everything as text in a typewriter-style font.

Below the tools sits a small analytics area: This Cycle, a wide chart that follows your usage through the current window and shows where it is expected to land at reset, tiles for the last 7 days and today, and how today compares with a usual day by this time, with your sessions and active time.

The Analytics button at the bottom of the panel opens Burn's own window. Its sidebar lists the Home, Projects, Models, Activity and History pages together with every Settings page, and one search box finds any page or setting. History keeps your usage for good, including how each weekly cycle ended. Token counts there and on the panel are the new tokens your work actually used, with cache reads shown on their own line. While the window is open Burn appears in the Dock, and ⌘Tab, ⌘W and ⌘, work as usual.

Plan badges follow your current subscription: Pro, Max or Ultra for Claude, and Plus, Pro 100 or Pro 200 for Codex. The small macOS widget shows the full plan too.

Burn includes an optional small widget in the macOS widget gallery. It can also send notifications when you cross a usage level or start running hot.

## Requirements

- macOS 26 or later
- An Apple Silicon Mac. This build will not run on an Intel Mac.
- The `claude` or `codex` command line tool installed and signed in. Burn reads the sign in they have already saved, so it never asks you for a password.

## Installing

The first install has to be done by hand. Every update after that installs itself.

1. Download the zip from the [latest release](../../releases/latest) and double click it to unzip.
2. Drag **Burn** into your Applications folder.
3. Open it. macOS will refuse the first time and say it cannot verify the developer. That is expected, because Burn is a personal app rather than something from the App Store.
4. Open System Settings, go to Privacy and Security, scroll to the bottom, and press **Open Anyway**. Confirm, and Burn will start.
5. The first time it reads your sign in, macOS asks for permission. Choose **Always Allow** so it stops asking.

Burn lives in the menu bar. Click it, then the Settings button at the bottom of the panel (or press ⌘, while the panel is open), to change what it shows.

## Updating

Burn checks this repository once a day on its own. When a newer version is here it downloads it, verifies the app and its developer signature, replaces itself, and shows you what changed after relaunching. You can also check from Settings, General, Updates.

## Privacy

Burn contacts Anthropic and OpenAI to read your usage and current plan using the sign-in already saved on this Mac. While Notion AI support is paused, Burn reads nothing from Notion. Burn also contacts GitHub to check for and download app updates. Nothing about how you use Burn is sent anywhere, and there is no separate Burn account to create.

The figures it gets back are kept in a plain text file on your Mac at `~/Library/Application Support/Burn/state.json`, which you are welcome to read from your own scripts. It stays current while Burn is running.

The Analytics window's history is kept in the same folder and never leaves your Mac. It holds token counts, model names, project folder names and session times, and never anything you type or read.

## Source Code

Kept private on purpose. This repository exists so that Burn has somewhere public to fetch its updates from, without anything else being exposed.
