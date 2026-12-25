# Diablo 4 Converter

Found a build on Mobalytics, D4Builds, OP.GG, InfinityBuilds or D2Core? Open it, hit Convert, and it's in your own Maxroll planner. Gear, skills, paragon, notes, every variant.

It's a free browser extension for desktop. No account, no ads, no tracking.

**[Download](#grab-the-beta)** · [Setup](#setup-guide-start-here) · [Updating](#5-updating) · [Help](#troubleshooting) · [Full guide](GUIDE.md) · [简体中文](GUIDE.md#简体中文快速上手) · [Patch notes](CHANGELOG.md)

<p align="center"><img src="docs/icons/passage.svg" alt="" width="100%"></p>

## Grab the beta

**0.1.16 · Beta 17** · December 25, 2026

| Your browser | Download this |
|---|---|
| Chrome | [`infinitybuilds-converter-chrome-0.1.16.zip`](https://github.com/SauzzeFeX/infinitybuilds-downloads/releases/download/v0.1.16-beta.17/infinitybuilds-converter-chrome-0.1.16.zip) |
| Edge | [`infinitybuilds-converter-edge-0.1.16.zip`](https://github.com/SauzzeFeX/infinitybuilds-downloads/releases/download/v0.1.16-beta.17/infinitybuilds-converter-edge-0.1.16.zip) |
| Firefox or Zen | [`infinitybuilds-converter-firefox-0.1.16.zip`](https://github.com/SauzzeFeX/infinitybuilds-downloads/releases/download/v0.1.16-beta.17/infinitybuilds-converter-firefox-0.1.16.zip) |

[What's new](CHANGELOG.md) · [All releases](https://github.com/SauzzeFeX/infinitybuilds-downloads/releases)

## Setup guide (start here)

Takes about two minutes. The folder names below are for Windows.

### 1. Download

Click your browser's file in the table above. Not the green **Code** button and not **Source code**, those don't have the extension in them.

### 2. Unzip it

1. Right-click the ZIP and pick **Extract All**.
2. Click **Browse** and choose a spot you won't clean out, like Documents. Make a folder there called `Diablo4Converter`, select it, then click **Extract**.
3. Open the folder. You should see `manifest.json` right away. Windows may just call it `manifest`, that's fine.

### 3. Load it

**Chrome or Edge**

1. Go to `chrome://extensions` (Edge: `edge://extensions`).
2. Turn on **Developer mode**.
3. Click **Load unpacked** and select the `Diablo4Converter` folder. It can look empty in that window. That's normal.
4. Open the puzzle piece menu and pin **Diablo 4 Converter**.

**Firefox or Zen**

1. Go to `about:debugging#/runtime/this-firefox`.
2. Click **Load Temporary Add-on**.
3. Open the folder and pick `manifest.json`.

Firefox and Zen forget it when you close the browser. Just do these three steps again next time, no new download needed.

### 4. Convert your first build

1. Sign in to [Maxroll](https://maxroll.gg) in the same browser.
2. Open a build and wait for the gear to show up.
3. Click **Convert to Maxroll** in the bottom right corner of the page.
4. A report shows what carries over and what doesn't. Click **Save to Maxroll** and your planner opens. Nothing is saved before that.

Want it even faster? Turn on **Save straight away when everything carries over** in Settings. Then **Convert to Maxroll** in the sidebar also saves a build that carries over completely. The button on the build page always shows the report first.

You get an unlisted planner in your own account. Anyone with the link can open it.

The extension's own button opens the sidebar. It converts too, and has loot filters, game plans and the builds you saved.

### 5. Updating

The sidebar tells you when there's a new version.

1. Save a copy of any loot filter or macro you're working on.
2. Download the new ZIP and extract it into the **same** `Diablo4Converter` folder. Pick **Replace the files**.
3. On the page where you loaded it, click **Reload** under Diablo 4 Converter.
4. Close and reopen the sidebar.

Don't click **Remove**. That can wipe your saved filters and settings.

## What else it does

| | |
|---|---|
| **Game plan** | Click **Game plan** in the sidebar. It's the build as a checklist, with what to farm and paragon and skills step by step. [How](GUIDE.md#game-plan) |
| **Loot filters** | Make one from a build's gear, or start from a leveling, farming or endgame preset. [How](GUIDE.md#just-want-a-loot-filter) |
| **YouTube guides** | Open the video and it finds the build links in the description and pinned comment. [How](GUIDE.md#found-the-build-on-youtube) |
| **Chinese** | Build names and notes in 简体中文, and drafts for D2Core. [How](GUIDE.md#简体中文快速上手) |
| **LightningMod** | Send a saved build over, or make macros from it. [How](GUIDE.md#lightningmod-macros) |

## Troubleshooting

| Problem | Try this |
|---|---|
| "Manifest file is missing" | Pick the folder that has `manifest.json` directly inside it. Still missing? You may have the **Source code** ZIP, or opened the ZIP without extracting it. |
| Can't find the extension's button | Look in the puzzle piece menu. In Firefox or Zen, load it again. |
| No **Convert to Maxroll** on the page | It only shows on builds. If you hid it with the ×, tick **Show the Convert button on build pages** in Settings. |
| The build won't read | Wait for the gear to show and finish any "verify you are human" check. Then click **Try again**. |
| Saving to Maxroll fails | Sign in at maxroll.gg in the same browser and try again. |
| It says it was updated or reloaded | Close that page, reload the build and start over. |
| **Allow access** keeps showing | Click it and accept what the browser asks. |

### Still stuck? Send safe details

1. Right after it fails, open **Settings** (the gear) and click **Save diagnostics**. The file has the version, the site and an error code. No links, no guide text.
2. [Open an issue](https://github.com/SauzzeFeX/infinitybuilds-downloads/issues/new) or [DM SFX on Discord](https://discord.com/users/145289309199532032). Say which browser, what you clicked and what it said, and add a link to the build if it's public.

"My boots disappeared on the second variant" helps me way more than "it's broken" lol. Issues are public, so keep keys, private links and account info out of them.

## LightningMod macros

Moved to the [full guide](GUIDE.md#lightningmod-macros). The converter never runs macros itself. [Blizzard warns that unauthorized automation can get your account banned](https://us.forums.blizzard.com/en/d4/t/a-notice-regarding-unauthorized-game-modifying-software-in-diablo-iv/102121), so that part is your call.

## Is it safe?

- It reads the build you pick, from its page or by asking the site that page is on. It never sees your passwords or cookies.
- Nothing is sent to me. A build goes to Maxroll only when you click Save, or Convert in the sidebar if you turned on saving straight away. [Privacy policy](https://sauzzefex.github.io/infinitybuilds-downloads/privacy.html)
- Claude is off unless you add your own key and turn it on for a build. [How that works](GUIDE.md#if-you-want-to-use-claude)
- Every release has a `SHA256SUMS.txt`. In PowerShell, `Get-FileHash .\your-download.zip` should match its line.
- Found a security problem? [Report it privately](https://github.com/SauzzeFeX/infinitybuilds-downloads/security/advisories/new).

---

<sub>Unofficial fan-made tool. Not affiliated with, endorsed or sponsored by Blizzard Entertainment, Maxroll or any other site it works with. Diablo is a trademark or registered trademark of Blizzard Entertainment, Inc. Diablo IV skill artwork © Blizzard Entertainment. Spell icons sourced via <a href="https://www.wowhead.com/diablo-4">Wowhead</a> and matched using <a href="https://github.com/DiabloTools/d4data/tree/8c3caff">DiabloTools game data</a>.</sub>
