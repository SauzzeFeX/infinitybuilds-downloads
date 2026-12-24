# Diablo 4 Converter

[Setup guide](#setup-guide-start-here) · [Troubleshooting](#troubleshooting) · [Update](#5-updating) · [Loot filters](#just-want-a-loot-filter) · [LightningMod builds](#import-a-build-into-lightningmod) · [Macros](#lightningmod-macros) · [简体中文](#简体中文快速上手) · [Patch notes](#patch-notes)

Review builds from InfinityBuilds, D2Core, D4Builds, Mobalytics and OP.GG before saving to Maxroll or preparing an experimental D2Core draft. Edit loot filters with a live preview, or export builds and macros for LightningMod.

<p align="center"><img src="docs/icons/passage.svg" alt="" width="100%"></p>

## Grab the beta

**0.1.15 · Beta 16** · December 24, 2026 · Desktop browsers

| Your browser | Download this |
|---|---|
| Chrome | [`infinitybuilds-converter-chrome-0.1.15.zip`](https://github.com/SauzzeFeX/infinitybuilds-downloads/releases/download/v0.1.15-beta.16/infinitybuilds-converter-chrome-0.1.15.zip) |
| Edge | [`infinitybuilds-converter-edge-0.1.15.zip`](https://github.com/SauzzeFeX/infinitybuilds-downloads/releases/download/v0.1.15-beta.16/infinitybuilds-converter-edge-0.1.15.zip) |
| Firefox or Zen | [`infinitybuilds-converter-firefox-0.1.15.zip`](https://github.com/SauzzeFeX/infinitybuilds-downloads/releases/download/v0.1.15-beta.16/infinitybuilds-converter-firefox-0.1.15.zip) |

[Release notes](https://github.com/SauzzeFeX/infinitybuilds-downloads/releases/tag/v0.1.15-beta.16) · [SHA256SUMS.txt](https://github.com/SauzzeFeX/infinitybuilds-downloads/releases/download/v0.1.15-beta.16/SHA256SUMS.txt) · [What changed](#patch-notes)

## Setup guide (start here)

You need a desktop computer with Chrome, Edge, Firefox (128 or newer) or Zen. The unzip steps below are for Windows.

### 1. Download the right ZIP

Click your browser's file in [Grab the beta](#grab-the-beta), or open the [0.1.15 · Beta 16 release page](https://github.com/SauzzeFeX/infinitybuilds-downloads/releases/tag/v0.1.15-beta.16), scroll to **Assets** and click it.

Do **not** pick **Source code (zip)** or **Source code (tar.gz)**, and don't use the green **Code** button. Those don't contain the extension. `SHA256SUMS.txt` is an optional download check.

### 2. Unzip it

1. In your Downloads folder, right-click the ZIP and choose **Extract All**. Double-clicking to look inside is not enough.
2. In the box that opens, click **Browse** and pick a place you won't clean out, such as Documents. Make a new folder there named `Diablo4Converter`, select it and click **Extract**.
3. Open `Diablo4Converter`. You should see `manifest.json` straight away, along with other files. This is your **extension folder**.

Only see `manifest`, with type **JSON File**? That's the right file. Windows is hiding the `.json` ending. To show endings, use **View → Show → File name extensions** (Windows 11) or **View → File name extensions** (Windows 10).

### 3. Load it

**Chrome or Edge**

1. Type `chrome://extensions` (Edge: `edge://extensions`) in the address bar and press Enter.
2. Turn on **Developer mode**.
3. Click **Load unpacked**. Click the `Diablo4Converter` folder once, then click **Select Folder**. Pick the folder, not a file. The window may look empty inside the folder. That's normal.
4. Pin **Diablo 4 Converter** from the puzzle piece menu so you can find it.

**Firefox or Zen**

1. Type `about:debugging#/runtime/this-firefox` in the address bar and press Enter.
2. Click **Load Temporary Add-on**.
3. Open `Diablo4Converter` and select the **file** `manifest.json`.

This is a temporary add-on. **After you close and reopen the browser, do these three steps again.** You don't need to download or unzip again. Save a copy of any loot filter you care about.

Private and incognito windows aren't supported.

### 4. Convert your first build

1. Sign in to [Maxroll](https://maxroll.gg) and open a supported build in the same browser. Wait for the gear to appear. [Using a YouTube guide?](#found-the-build-on-youtube)
2. Open **Diablo 4 Converter** from the toolbar and accept **Allow access** if shown.
3. Choose **Maxroll**, pick a **Language** and click **Convert to Maxroll**. Check the report, including gear, skills and variants.
4. Click **Approve and write to Maxroll** when ready. Anyone with the resulting unlisted link can view the planner.

### 5. Updating

Starting with Beta 13, open the sidebar or **Settings → Updates**. If a newer version is available, click **Download Chrome ZIP**, **Download Edge ZIP** or **Download Firefox / Zen ZIP**. The extension picks the file for you. On an older version, use the download links above.

**Check for updates** works even with **Automatically check for updates** turned off. Automatic checks run at most once every 12 hours when you open the sidebar or Settings. Manual checks reuse results for one minute. **Dismiss this version** hides only that release. Check manually to show it again. If GitHub is unavailable, keep using the converter and try again later.

The check reads GitHub’s public list of beta and stable releases. GitHub receives your IP address and the browser’s `Origin` header, which includes an extension ID that can be specific to your installation. The converter sends no build links, keys, account details, cookies or installed version. It keeps the result and your preferences in local extension storage. Nothing downloads, installs or reloads automatically.

1. Save a copy of your loot filter and any macro draft.
2. Extract the new ZIP to the **same** `Diablo4Converter` folder and choose **Replace the files** when Windows asks.
3. Chrome or Edge: open the extensions page and click **Reload** on Diablo 4 Converter. Firefox or Zen: on the `about:debugging` page, click the **Reload** button under Diablo 4 Converter. If it's not listed, load `manifest.json` again.
4. Close and reopen the sidebar and any converter tabs.

Don't click **Remove** to update. Removing it, or loading it from a different folder, can leave you without your saved drafts and settings.

### Troubleshooting

| Problem | Try this |
|---|---|
| "Manifest file is missing" or you can't find `manifest.json` | Check that you downloaded from **Assets**, not **Source code**, and used **Extract All**. Pick the folder that directly holds `manifest.json`. |
| Can't find the button | Open the puzzle piece menu. Check the extension is turned on. In Firefox or Zen, load it again. |
| Extension says it was updated or reloaded | Close that page, reload the build page and start again. |
| **Allow access** keeps appearing | Click it and accept the browser prompt. |
| The build won't read | Wait until the gear shows. Finish any captcha or "verify you are human" check in the build tab. Click **Try again**. Still stuck? Reload the build page and start again. |
| "Not found or was deleted" or "is private" | Open the build link yourself and check that it still exists and you can see it. |
| Maxroll save fails | Sign in to maxroll.gg in the same browser, then try again. |

### Still stuck? Send safe details

1. Right after the failed try, click the extension, click the **gear** (Settings), go to **Report a problem** and click **Save diagnostics**.
2. Open the file and check it before sharing. For a failed conversion it includes the extension version, source site, destination, how you opened the build, the step that failed and an error code. It leaves out build links, guide text, keys and raw error details.
3. [Open an issue](https://github.com/SauzzeFeX/infinitybuilds-downloads/issues/new) or [**DM SFX on Discord**](https://discord.com/users/145289309199532032) (also beside **Save diagnostics** in Settings). Include your browser, the extension version (**0.1.15**), the message shown on screen, what you clicked, the file, and a build link if it's public.

Issues are public. Leave out private links, API keys and account details, including in screenshots.

The link opens SFX’s profile in a new tab. It sends no message or diagnostics automatically. Discord may require a shared server before you can message SFX, or block the message because of privacy settings. If so, open an issue instead. Never send API keys or passwords, even in a DM.

## Converting a build

Choose **English** or **简体中文** for build titles, variant names and notes. The planner controls menu and item names.

### Saving to Maxroll

[Follow the Maxroll quick start](#4-convert-your-first-build).

### Sending a draft to D2Core (experimental)

<details>
<summary>How to prepare and fill a D2Core draft</summary>

Pick **D2Core draft** and click **Prepare D2Core draft**. Review the report and click **Approve D2Core draft**. That gives you a local draft. You still have to save it yourself.

1. Click **Open D2Core**. Start a blank planner with the same class and season.
2. Go back to the report tab and click **Fill blank planner**.
3. Check your gear, skills and variants on D2Core before you save anything there.

Automatic fill was verified on a simulated editor because the live planner presented a CAPTCHA. If the site doesn't load or the extension can't recognize the blank form, use **Copy titles and notes by variant**. **Download draft** saves a JSON backup. Direct JSON import into D2Core remains unverified.

</details>

### Found the build on YouTube?

1. Open the video and click the extension. Click **Find builds on this page** if you see it. The converter looks for build links in the description and in loaded creator or pinned comments.
2. Pick the build you want and check the site under its name. If it’s already on Maxroll, open **On Maxroll** and click the guide or planner directly.
3. If you see a short link or a tier list, check the address before you open it. Pick an individual build on the page it takes you to.
4. Missing a link? Expand the description or scroll to the pinned comment, then click **Scan again**. If you have the URL, use **Paste a build link** → **Use link**.

Any channel can work. You’ll need a link to a supported build. The extension can’t recreate gear from video footage, narration or a screenshot. If you still have an old report with a missing game version, reload the extension and start a fresh conversion from the video.

### Missing a translation?

Open **Review untranslated passages** in the report. Enter the line number, a space and your translation on each line. Keep the numbers from the original, then click **Apply translations**. For example, if line 1 says “Endgame”, enter `1 终局`. Check the preview before saving. Common labels work locally. You can also try [on-device translation](#translate-on-this-device) where available. I haven't had someone fluent check every Chinese translation.

### 简体中文快速上手

<details>
<summary>展开中文说明</summary>

打开构筑页面，点击 **Diablo 4 Converter**。在 **Destination** 选择目标平台，在 **Language** 选择 **简体中文**。这会翻译构筑标题、变体名称和说明。装备名称和界面语言由目标平台决定。

- **Maxroll**　先登录，再点 **Convert to Maxroll**。核对报告后点 **Approve and write to Maxroll**。获得链接的任何人都能查看构筑。
- **D2Core（暗黑核）**　选择 **D2Core draft**，点 **Prepare D2Core draft**，核对后点 **Approve D2Core draft**。点 **Open D2Core**，新建同职业、同赛季的空白方案，回到报告页点 **Fill blank planner**。请在暗黑核核对并手动保存。自动填入仍在测试中，若无法使用，可按方案复制标题和说明。JSON 文件仅供本地备份。
- **导入 LightningMod 构筑**　保存到 Maxroll 后点击 **Copy LightningMod build link**。在 LightningMod 按 **F2**，打开 **PLANNER+BUILDS**，粘贴链接并导入，再选构筑变体。使用暗黑核时请先手动保存。扩展只会复制能核实的公开构筑链接。[查看官方说明](https://www.d4hud.com/help/zhcn/topics/BuildHighlight.htm)。
- **LightningMod 宏**　展开 **LightningMod macro generator**，选择构筑变体，点 **Use suggestions** 或自行选择技能。部分配装会显示 **Use one-key rotation**，按住 **V** 即可循环施放。**Toggle** 用按键开关，**Automatic** 在满足条件时自动执行。点 **Set keybind** 后按下新键，按 Esc 取消。位移技能默认手动。核对后将 **Copy T4M2 code** 的内容粘贴到宏导入界面。**Copy Discord link** 用于分享预览。请先关闭执行功能再检查导入结果，确认后重新开启 **Execute Macros**。未经授权的自动化操作可能导致封号。
- **生成过滤器**　选好构筑后，点击 **Build a filter from this gear**，选择构筑变体。在 **Build targets** 查看匹配的装备和词缀数量。导入前请展开 **Check before importing**，检查遗漏或尚未在游戏中验证的词缀。
- **YouTube**　打开视频后可扫描简介、视频作者的评论和置顶评论。未找到链接时，请先展开简介或滚动到评论区，再点 **Scan again**。也可点 **Paste a build link** 粘贴构筑链接。已在 Maxroll 的构筑可以在 **On Maxroll** 里直接打开。
- **有漏译时**　展开 **Review untranslated passages**，每行输入序号、空格和译文，保留原文中的数字，再点 **Apply translations**。
- **隐私**　默认不使用云端 AI。支持本地翻译的浏览器会显示 **Translate on this device**，首次使用可能需要下载语言包。只有勾选 **Use AI for this build** 后，才会将该构筑的数据和说明发送给 Anthropic，可能产生费用。

</details>

## Just want a loot filter?

Click **Loot filter presets** in the sidebar. Pick one and you're good to go. Same three choices for every class.

| Pick | What you’ll see |
| --- | --- |
| **Leveling** | Everything. Handy if you still need salvage. |
| **Farming** | Keeps every Legendary. Hides labels on ordinary Common, Magic and Rare gear. |
| **Endgame** | Hides those plus ordinary Legendaries. |

Mythics, Uniques, sets, Codex upgrades, Ancestrals and anything with a Greater Affix stay visible on all three. Same goes for Charms and Seals.

![Leveling preset with clickable sample drops and label colors](loot-filter-presets.png)

Click a sample drop to see the rule that matched it or change its color across presets. **Before** shows the original colors. Use **Reveal hidden** to check exclusions.

Hit **Copy import code** and paste it into Diablo IV's loot filter menu. **Save Loot Filter** downloads a `.txt` with the code and every rule in order. In-game import remains unverified. Use the rule list to recreate the filter by hand if needed.

### Make a filter from a build

Pick a supported build in the sidebar, then click **Build a filter from this gear**. Choose the variant and how strict you want the filter. **Rare & up** keeps everything visible by default.

Check **Build targets** and the preview. A named item uses the **Build Uniques** color even if it’s Mythic. **Check before importing** lists anything the filter couldn’t match or that still needs checking in game. If you see **General highlights only**, the code has no build-specific targets.

Hit **Copy import code** for Diablo IV or **Save Loot Filter** for a text file with the same code and rules. If you got the old five-rule filter, reload the extension and make a fresh one from the build.

## Want to make your own?

![Loot filter editor showing rule order and simulated drops](loot-filter-editor.png)

Click **Create a loot filter**. Start blank or play around with the starter rules. Use **Gear targets** if you just want specific slots or affixes. If you already have a build open, you can also make a filter from its gear.

For a Legendary ring with Critical Strike Chance, set those three conditions, choose a color and click **Test match**.

**Order matters.** The first match wins. If that ring keeps showing up in the wrong color, check what's above it.

Use **Reveal hidden** before you export. The editor adds protections for Mythics, Uniques, sets, Greater Affixes, Ancestral gear and Codex upgrades when you hide things. The preview uses sample drops, so it can't show you every possible roll.

## Import a build into LightningMod

1. After you save to Maxroll, click **Copy LightningMod build link** next to the saved build. Anyone with that link can open the unlisted planner, so treat it like a share link.
2. In LightningMod, press **F2** and open **PLANNER+BUILDS**. Paste the link and click **Import**.
3. Pick your variant in LightningMod and check the skill tree and Paragon board. One planner link covers all the variants saved together. [LightningMod lists this feature as license only](https://www.d4hud.com/help/enus/topics/BuildHighlight.htm).

**Using D2Core?** Fill the blank planner, review it and save it yourself. Keep that tab open and come back to the report. The button checks for a matching public save. It never changes visibility. If it can’t verify the save, copy the saved planner address from D2Core yourself. [The Chinese instructions show the D2Core URL format](https://www.d4hud.com/help/zhcn/topics/BuildHighlight.htm).

## LightningMod macros

If you just want the build, you’re done. For macros, open **LightningMod macro generator** on the report or **Open macros** from Gear targets. You can do this without saving to a planner.

1. Pick your variant and hit **Use suggestions**, or click the skills you want. Click again to remove one. Some builds show **Use one-key rotation** instead. That one plays while you hold **V**.
2. Leave **Toggle** on to start and stop combat with **F3** and burst with **V**. To change a key, click **Set keybind** and press it. **Automatic** lets eligible suggestions run when their conditions match. Turn off **Execute Macros** in LightningMod to stop automatic rules.
3. Expand a group to see its spells and conditions. **Edit** changes a single skill. **Test these conditions** lets you move enemies away or lower your health without changing your code.
4. Review your settings. **Copy T4M2 code** goes in the LightningMod macro importer. **Copy Discord link** gives friends a preview where they can copy the same code without the extension.
5. Put every skill in the set on your skill bar. Import with execution off, check the rules, then turn **Execute Macros** back on to play.

**Names in LightningMod** shows the set’s rule names before you import. For example, you might see **Potion <55% (toggle F3)** or **Inferno feed Overpower (hold R)**. A Discord link includes class, stage when recognized, variant number and rules. It leaves out your build title, guide text, planner address and account details. Old links keep their original code. Make a fresh one for the new names. Guide loops from Beta 15 could stop with every skill on cooldown, so their links no longer open. Delete that loop in LightningMod and import a new one.

<details>
<summary>Keys, timing and the optional Teleport combo</summary>

- **Set keybind** accepts one letter, top-row number or F1–F12 using US keyboard positions. Escape cancels. Some keys are reserved by the browser or system. Check for conflicts in LightningMod. **E** also opens Diablo IV’s Action Wheel by default.
- Switching variants keeps separate edits until you close or reload the report. A skill with its own key or activation keeps that choice when you change modes. **Reset this skill** restores its defaults. **Clear** deselects everything.
- **Read the guide rotation** shows the author’s advice. **How these suggestions work** explains the picks. The generator uses equipped skills. It leaves movement and emergency escapes under your control by default.
- Delays are editable estimates in milliseconds. [LightningMod handles each rule separately](https://www.d4hud.com/help/enus/topics/Macros.htm). Sharing a key doesn’t guarantee cast order or simultaneous casts. Enemy weight adds up across a group. Resource checks use a percentage of your maximum.
- **Potion** starts off. A potion and low-health defense can both trigger on the same hit. Stun breaks stay manual. Channelled skills only get a click.
- **Inferno + Teleport** appears only when a matching guide and equipped skills support it. It replaces those two individual rules. Choose Hold, Toggle or Automatic deliberately. Automatic checks for enemies near your hero and can move you repeatedly, including into danger. **Keep separate** restores the original edits. Check how LightningMod handles exactly one Overpower stack.
- **One-key rotation** appears when a guide lists its loop as numbered plain casts, such as “Cast Wolves, immediately followed by Trample”, or when a Trample build wears Insatiable Fury. Every skill gets its own rule on one key, **Hold V** by default, so one on cooldown never holds up the rest. With Insatiable Fury, keep the key held between packs: Trample recasts for free for a few seconds after each cast, and stopping puts it on its full cooldown. Trample shows up twice in LightningMod with **Must be ready** unticked on the first. That’s on purpose.

</details>

Keep execution off while you check the import. I’ve tested the codes and sharing, but haven’t run them in LightningMod. The converter and viewer never run macros. [Blizzard warns that unauthorized automation can get your account banned](https://us.forums.blizzard.com/en/d4/t/a-notice-regarding-unauthorized-game-modifying-software-in-diablo-iv/102121).

## Privacy and optional AI

The extension uses tab and site access to find builds, read them and save to Maxroll when you approve. Clicking **Fill blank planner** shares your draft with the D2Core page. It may ask for access to another site if you want it to look for build links on a guide page. The standalone filter editor works offline.

**You can leave Claude off.** You can convert builds, make filters and use the built-in game dictionaries without a key. Reading guides and game catalogs still needs the internet. Saving to Maxroll or filling a D2Core draft requires your approval. Private windows are disabled for this extension.

### Translate on this device

Open **Review untranslated passages** in a report. If your browser supports the English and Simplified Chinese pair, click **Translate on this device**. The browser may need a language pack first. You can cancel, review the draft, fix a line or type it yourself. Click **Apply translations** when you're happy with it. The extension leaves uncertain lines for review and never switches to Claude on its own.

This helps with guide text. Equipment and skills still use the converter's game data. Browser support varies. I’d check the manual fields first if you’re on Zen or Edge. You don't need to install Ollama or create an account.

### If you want to use Claude

1. Use a dedicated Anthropic key. Set a spending limit with the provider and keep the key out of screenshots and bug reports.
2. In Settings, enter your key and click **Use for this session**. **Test key** contacts Anthropic to check access without sending a build. If you used an older beta, choose **Move to this session** to remove the saved copy and use it once you opt in, or **Remove all keys** to delete it.
3. On the build you want, open the AI section. Check the model and limits, then tick **Use AI for this build**. Only do this for guides you’re comfortable sharing with Anthropic. Matching, translation and review may send build names, gear, skills and guide text before you approve a save. Private details in ordinary prose can still get through.
4. The next conversion starts with AI off. The default limits of $0.50 per conversion and $10 per month are estimates. Provider charges can differ. An interrupted request can count toward your local estimate. Set either limit to zero to disable paid calls.

The key lives in browser session storage. Other trusted parts of the extension can access that storage. It's safer to keep Claude off on a shared or untrusted computer. **Remove all keys** stops future requests and asks the browser to cancel any in progress. A request that reached Anthropic may still be charged. Revoke a lost or exposed key with Anthropic too.

### History and bug reports

Reports last for the browser session. Saved translation memory and AI answers expire after 30 days. In Settings, **Clear local history** removes those reports and cached results. It keeps your filter drafts, overrides, session key and spending totals. Downloaded files and builds you already saved online stay where you put them.

In Settings, **Save diagnostics** includes the extension version and source site. Completed conversions include variant and issue counts and recognized issue codes. Failed conversions include the destination, whether you opened the build directly or followed a link, the failure stage and a recognized error code. The download omits URLs, guide text, keys and raw errors. Review it before sharing. [Report a security problem privately](https://github.com/SauzzeFeX/infinitybuilds-downloads/security/advisories/new).

Each release includes `SHA256SUMS.txt`. On Windows, run `Get-FileHash .\your-download.zip -Algorithm SHA256` in PowerShell with your ZIP's filename and compare it with the matching line before unzipping.

## Patch notes

### [0.1.15 · Beta 16](https://github.com/SauzzeFeX/infinitybuilds-downloads/releases/tag/v0.1.15-beta.16) · December 24, 2026

- Mobalytics builds now copy into Maxroll the way the author made them. Paragon boards sit in the right place, their paths connect and every glyph counts. d4builds paths connect too. **Convert older builds again to fix them.**
- Gear, charms, seals and set bonuses carry every stat the author picked. The skill bar is in the right order, and notes sit under their own sections instead of one wall of text.
- Macros for looping builds such as the leap druid no longer stop with everything on cooldown. **Use one-key rotation** gives every skill its own rule on one key, so none of them waits for another. **Delete the Beta 15 loop in LightningMod and import a new one.**
- With Insatiable Fury, Trample keeps chaining its free recasts for as long as you hold the key, even between packs.
- The new rotation uses **V** by default. The old **E** also opens Diablo IV’s Action Wheel.
- The macro preview now reminds you to put every skill on your bar and to turn execution back on after import.

<details>
<summary>Older release notes (Beta 3 to Beta 15)</summary>

### [0.1.14 · Beta 15](https://github.com/SauzzeFeX/infinitybuilds-downloads/releases/tag/v0.1.14-beta.15) · December 23, 2026

- Item stats now copy to Maxroll with their real top values. Many used to show as 0. **Convert older builds again to fix them.**
- Masterwork capstones carry over, along with the right values for two-handed weapons, amulets and mythics.
- Tempered stats that name a skill or skill group, such as Mobility Cooldown Reduction, are no longer missed or mixed up.
- Macro generator: when a guide lists its skill loop as numbered steps, **Use guide loop** plays the steps in order from one key you hold or toggle.
- The macro generator no longer mistakes praise in a guide for a warning.

### [0.1.13 · Beta 14](https://github.com/SauzzeFeX/infinitybuilds-downloads/releases/tag/v0.1.13-beta.14) · December 22, 2026

- Fixed Mobalytics builds opened from a creator’s profile page (`/profile/<name>/builds/...`). They failed with "No build data found".
- Mobalytics daggers now stay daggers. Some were converted to a different weapon type.

### [0.1.12 · Beta 13](https://github.com/SauzzeFeX/infinitybuilds-downloads/releases/tag/v0.1.12-beta.13) · December 19, 2026

- The sidebar and Settings now check for newer beta and stable releases when you open them, at most once every 12 hours. The notice shows both versions, the ZIP for your browser, update instructions and release notes.
- In **Settings → Updates**, choose **Check for updates** or turn off automatic checks. **Dismiss this version** hides just that release. You can bring it back with a manual check.
- Downloads start only when you click. Save your drafts, replace the files and reload the extension yourself. **Coming from Beta 12 or earlier?** Download Beta 13 once to get the new checker.

### [0.1.11 · Beta 12](https://github.com/SauzzeFeX/infinitybuilds-downloads/releases/tag/v0.1.11-beta.12) · December 19, 2026

- In **Settings → Report a problem**, click **DM SFX on Discord** beside **Save diagnostics** to open SFX’s profile in a new tab. You choose what to send. The extension sends no message or file and requests no new permissions. Messaging may require a shared server or depend on privacy settings.
- The [setup guide](#setup-guide-start-here) walks you through choosing the right ZIP, loading the extension, converting your first build and updating without losing your drafts.

### [0.1.10 · Beta 11](https://github.com/SauzzeFeX/infinitybuilds-downloads/releases/tag/v0.1.10-beta.11) · December 19, 2026

- Direct conversions and conversions started from a guide now show the same message for recognized errors such as missing builds, private builds and verification checks. The panel also tells you whether it couldn't load the linked page, read the build, prepare the conversion or open the report.
- Fixed a case where opening a different D2Core or D4Builds build through the site's own navigation could leave the converter checking the previous page address.
- Firefox and Zen now wait for the linked page to replace the initial blank tab before reading a build. Opening the panel during page load no longer starts duplicate readers.
- Choosing another build in a guide clears the previous build’s error.
- **Save diagnostics** in Settings now works after a failed conversion. It includes the extension version, source site, destination, how you opened the build, the failure stage and a recognized code. The file omits URLs, guide text, keys and raw errors.

Tested offline in headless Chromium, Firefox 146.0.1 and Zen 1.27.1b with the extension loaded. Checks covered direct and linked builds, navigation, retries, diagnostics, draft conversion, loot filters and macro exports. Live sites, planner saves, in-game imports and the specific reported build remain unverified.

### [0.1.9 · Beta 10](https://github.com/SauzzeFeX/infinitybuilds-downloads/releases/tag/v0.1.9-beta.10) · December 15, 2026

- Added **Copy LightningMod build link** next to the saved planner. Paste it under **PLANNER+BUILDS** and pick your variant there.
- The macro editor now shows the actual icons for all 198 supported spells. Click a group to see what fires together and what each skill checks.
- Imported sets use the main skill, class and recognized stage. Individual names show useful conditions and keys.
- Choose **Toggle** or **Automatic** for suggestions. Click **Set keybind** and press a key to change it. Movement stays manual unless you choose it.
- Kept the macro editor in place when the report updates. Older Discord links still open with their original code.

### [0.1.8 · Beta 9](https://github.com/SauzzeFeX/infinitybuilds-downloads/releases/tag/v0.1.8-beta.9) · December 15, 2026

- **Use suggestions** now reads the selected rotation and checks the equipped skills. There are starting settings for 198 powers across eight classes.
- Split regular casts and burst damage across two toggles. Added an optional potion and an optional Inferno + Teleport combo for matching guides.
- Added resource, cursor distance and Overpower checks to the preview. You can try them in a shared link too.
- Kept movement, channels and stun breaks out of the quick picks. The editor explains what it left for you and why.

### [0.1.7 · Beta 8](https://github.com/SauzzeFeX/infinitybuilds-downloads/releases/tag/v0.1.7-beta.8) · December 15, 2026

- Added **Translate on this device** for English and Simplified Chinese when your browser supports it. Review the draft and edit it before applying. No key or extra app required.
- Claude starts off for every build. **Use AI for this build** shows the model and your estimated limits before you choose. Old keys stay off until you move or remove them in Settings.
- Keys now last for one browser session. Removing a key cancels outstanding requests. The converter reserves estimated costs before sending a request and skips automatic provider retries.
- Added **Clear local history** and **Save diagnostics**. The download contains counts and recognized issue codes instead of a copy of your guide.

### [0.1.6 · Beta 7](https://github.com/SauzzeFeX/infinitybuilds-downloads/releases/tag/v0.1.6-beta.7) · December 15, 2026

- Fixed a “No build data found” error on InfinityBuilds. If you went from one guide to another, the sidebar could show BallKuna while the page still had data for the previous build.
- The converter checks which build you’re on and can recover the gear directly from the open page. If it can only get the current variant’s notes, the report tells you.
- If you switch guides during a read, the converter stops. Wait for the new gear to show up and click **Try again**.

### [0.1.5 · Beta 6](https://github.com/SauzzeFeX/infinitybuilds-downloads/releases/tag/v0.1.5-beta.6) · December 15, 2026

- Fixed the report jumping back to the top every two seconds while background checks were running. You can keep the LightningMod generator open, scroll through the rotation and edit your settings without losing your place. Review results still appear under **Show details**.
- Pick **Use suggestions** for a starting setup based on your equipped skills. F3 toggles the rules and the delays are filled in. Edit any skill to change its settings.
- Added health and nearby enemy checks, AND/OR combinations and **Test these conditions**. You can try a low-health scenario without running a macro. Stun detection stays manual.
- New shares include the class and rule settings. Older Discord links keep their original code.
- Streamlined the sidebar, added elapsed time for slow reads and moved the gear check beside the export buttons. **Open macros** and **Preview drops** take you straight to the section you want.

### [0.1.4 · Beta 5](https://github.com/SauzzeFeX/infinitybuilds-downloads/releases/tag/v0.1.4-beta.5) · December 15, 2026

- Added an optional **LightningMod macro generator** to build reports and Gear targets. Switch variants to see the skills actually on that bar. If the guide describes a rotation, you’ll see relevant excerpts alongside the controls.
- Review your picks, then copy a T4M2 draft or a Discord link. Friends can open the link and copy the same code without the extension. Names, guide text and account details stay out of the link.
- Fixed InfinityBuilds links opening the first gear variant when you picked a different one.
- I checked the code against a real export. I haven’t tested importing it into LightningMod itself. Check the keys, conditions and timing before turning anything on.

### [0.1.3 · Beta 4](https://github.com/SauzzeFeX/infinitybuilds-downloads/releases/tag/v0.1.3-beta.4) · December 15, 2026

- Fixed build filters that showed generic highlights even though the build had named gear. The Umbral Chains Warlock example now picks up all six named items and the stats on the chest, pants and both rings.
- Gear filters run locally, even with a Claude key set. The sidebar shows what it’s waiting for. Mobalytics skips the second page request when the loaded build matches the link.
- The preview names your items. **Build targets** counts what made it into the import code. Check the notes for any missing or unverified stats.
- Fixed a timing issue where the converter could read all seven variants of a build and still tell you it couldn’t find the game version. It now waits for the gear data and checks that it matches the build when the version’s missing.
- YouTube now checks the description and loaded comments from the creator or pinned by the creator. Works across channels, including Shorts and live video pages.
- Mixed build lists now show the source beside each build and put direct Maxroll links under **On Maxroll**. You can also paste a build link in the sidebar.
- Added more short links and guide sites. You choose which ones to open.
- Fixed a case where a timed-out build could leave an extra tab open.

### [0.1.2 · Beta 3](https://github.com/SauzzeFeX/infinitybuilds-downloads/releases/tag/v0.1.2-beta.3) · December 15, 2026

Renamed the extension **Diablo 4 Converter**. Added English and Simplified Chinese build text, experimental D2Core drafts and support for Mobalytics tier-list links.

</details>

[All releases and downloads](https://github.com/SauzzeFeX/infinitybuilds-downloads/releases)

## Found something weird?

[Open an issue](https://github.com/SauzzeFeX/infinitybuilds-downloads/issues/new) with your browser, a public build link if you have one, the variant and what went wrong. “My boots disappeared on the second variant” gives me a lot more to go on than “it's broken” lol.

For a failed conversion, [check what to share and how to contact SFX](#still-stuck-send-safe-details). If the build tab asks you to pass a verification check, finish it there and click **Try again**.

Issues are public. Please keep private planner links, API keys and account info out of them.

This repo is for downloads and bug reports. The Source code links GitHub adds to releases just contain the README, screenshots and public macro preview.

---

<sub>Diablo IV skill artwork © Blizzard Entertainment. Spell icons sourced via <a href="https://www.wowhead.com/diablo-4">Wowhead</a> and matched using <a href="https://github.com/DiabloTools/d4data/tree/8c3caff">DiabloTools game data</a>. This is an independent fan project.</sub>
