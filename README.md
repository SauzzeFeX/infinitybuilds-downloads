# Diablo 4 Converter

I got tired of finding a D4 build I wanted to try and then having to sit there and remake the whole damn thing in Maxroll. So I made a browser extension lol.

It reads builds from **InfinityBuilds, D2Core, D4Builds, Mobalytics and OP.GG**. You get to see what carries over, what ends up in the notes and what's missing before you save anything to Maxroll. You can also prep a D2Core draft and choose English or Simplified Chinese for the build text.

I also wanted to mess with my loot filter without having to open the game. You can do that too. You don't even need a build open.

[Make a LightningMod macro link](#lightningmod-macros) · [Patch notes](#patch-notes)

## Grab the beta

[Chrome](https://github.com/SauzzeFeX/infinitybuilds-downloads/releases/download/v0.1.8-beta.9/infinitybuilds-converter-chrome-0.1.8.zip) · [Zen / Firefox](https://github.com/SauzzeFeX/infinitybuilds-downloads/releases/download/v0.1.8-beta.9/infinitybuilds-converter-firefox-0.1.8.zip) · [Edge](https://github.com/SauzzeFeX/infinitybuilds-downloads/releases/download/v0.1.8-beta.9/infinitybuilds-converter-edge-0.1.8.zip) · [Release notes](https://github.com/SauzzeFeX/infinitybuilds-downloads/releases/tag/v0.1.8-beta.9)

For desktop browsers. [See what changed in this update](#patch-notes).

**Updating from an earlier beta?** Save your filter and copy any macro draft, then unzip the update into the same folder. Click **Reload** in `chrome://extensions`, `edge://extensions` or `about:debugging#/runtime/this-firefox` for Zen and Firefox. If the temporary add-on's gone, load it again using the steps below. Reopen the sidebar, reports and filter tabs. If you used InfinityBuilds Converter, this is the same extension with a new name.

**Chrome or Edge**

1. Unzip the download somewhere you're going to leave it. I wouldn't put it in a folder you regularly clear out.
2. Open `chrome://extensions` or `edge://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and pick the folder with `manifest.json` in it. Pin the extension so you can find it again.

**Zen or Firefox**

1. Unzip the download and open `about:debugging#/runtime/this-firefox`.
2. Click **Load Temporary Add-on** and select `manifest.json` in the folder you just unzipped.

Yeah, temporary means you'll have to load it again when you restart the browser. Save a copy of any filter you care about.

## Converting a build

1. Open a build on **InfinityBuilds, D2Core, D4Builds, Mobalytics or OP.GG** and click **Diablo 4 Converter**. If you see **Allow access**, click it to let the extension read that site.
2. Pick a **Destination**. Under **Language**, choose **English** or **简体中文** (Simplified Chinese). This covers the build title, variant names and notes. The planner handles its own menus and item names.
3. Check the report before approving. Pay particular attention to gear and skill points on builds with a bunch of variants.

### Saving to Maxroll

Sign in to Maxroll in the same browser. Click **Convert to Maxroll**, check the report, then **Approve and write to Maxroll**. You'll get a link to an unlisted planner. Anyone with that link can view it.

### Sending a draft to D2Core (experimental)

Pick **D2Core draft** and click **Prepare D2Core draft**. Review the report and click **Approve D2Core draft**. That gives you a local draft. You still have to save it yourself.

1. Click **Open D2Core**. Start a blank planner with the same class and season.
2. Go back to the report tab and click **Fill blank planner**.
3. Check your gear, skills and variants on D2Core before you save anything there.

I hit a CAPTCHA testing the live planner, so I could only verify the fill on a simulated editor. If the site doesn't load or the extension can't recognize the blank form, use **Copy titles and notes by variant**. **Download draft** saves a JSON backup. I haven't confirmed D2Core can import that file.

### Found the build on YouTube?

1. Open the video and click the extension. Click **Find builds on this page** if you see it. The converter looks for build links in the description and in loaded creator or pinned comments.
2. Pick the build you want and check the site under its name. If it’s already on Maxroll, open **On Maxroll** and click the guide or planner directly.
3. If you see a short link or a tier list, check the address before you open it. Pick an individual build on the page it takes you to.
4. Missing a link? Expand the description or scroll to the pinned comment, then click **Scan again**. If you have the URL, use **Paste a build link** → **Use link**.

Any channel can work. You’ll need a link to a supported build. The extension can’t recreate gear from video footage, narration or a screenshot. If you still have an old report with a missing game version, reload the extension and start a fresh conversion from the video.

### Make a filter from a build

Pick a supported build in the sidebar, then click **Build a filter from this gear**. Choose the variant and how strict you want the filter. **Rare & up** keeps everything visible by default.

Check **Build targets** and the preview. A named item uses the **Build Uniques** color even if it’s Mythic. **Check before importing** lists anything the filter couldn’t match or that still needs checking in game. If you see **General highlights only**, the code has no build-specific targets.

Hit **Copy import code** for Diablo IV or **Save Loot Filter** for a text file with the same code and rules. If you got the old five-rule filter, reload the extension and make a fresh one from the build.

### Missing a translation?

Open **Review untranslated passages** in the report. Enter the line number, a space and your translation on each line. Keep the numbers from the original, then click **Apply translations**. For example, if line 1 says “Endgame”, enter `1 终局`. Check the preview before saving. Common labels work locally. You can also try [on-device translation](#translate-on-this-device) where available. I haven't had someone fluent check every Chinese translation.

### 简体中文快速上手

打开配装页面，点击 **Diablo 4 Converter**。在 **Destination** 选择目标平台，在 **Language** 选择 **简体中文**。这会翻译配装标题、方案名称和说明。装备名称和界面语言由目标平台决定。

- **Maxroll**　先登录，再点 **Convert to Maxroll**。核对报告后点 **Approve and write to Maxroll**。获得链接的任何人都能查看配装。
- **D2Core（暗黑核）**　选择 **D2Core draft**，点 **Prepare D2Core draft**，核对后点 **Approve D2Core draft**。点 **Open D2Core**，新建同职业、同赛季的空白方案，回到报告页点 **Fill blank planner**。请在暗黑核核对并手动保存。自动填入仍在测试中，若无法使用，可按方案复制标题和说明。JSON 文件仅供本地备份。
- **LightningMod 宏**　打开 **LightningMod macro generator**，选择配装方案，点 **Use suggestions** 或手动选择技能。常规技能用 F3 切换，爆发技能可单独用 V 切换。间隔已填好。点 **Edit** 修改血量、资源、敌人或按键条件。药水和压制传送组合默认关闭。**Test these conditions** 只模拟条件，不执行宏。眩晕解控需要手动操作。核对预览并勾选确认后，可复制 Discord 链接或 T4M2 导入码。请关闭执行功能再检查导入结果。使用未经授权的自动化工具可能导致封号。
- **生成过滤器**　选好配装后，点击 **Build a filter from this gear**，选择配装方案。在 **Build targets** 查看匹配的装备和词缀数量。导入前请展开 **Check before importing**，检查遗漏或尚未在游戏中验证的词缀。
- **YouTube**　打开视频后可扫描简介、视频作者的评论和置顶评论。未找到链接时，请先展开简介或滚动到评论区，再点 **Scan again**。也可点 **Paste a build link** 粘贴配装链接。已在 Maxroll 的配装可以在 **On Maxroll** 里直接打开。
- **有漏译时**　展开 **Review untranslated passages**，每行输入序号、空格和译文，保留原文中的数字，再点 **Apply translations**。
- **隐私**　默认不使用云端 AI。支持本地翻译的浏览器会显示 **Translate on this device**，首次使用可能需要下载语言包。只有勾选 **Use AI for this build** 后，才会将该构筑的数据和说明发送给 Anthropic，可能产生费用。

## Just want a loot filter?

Click **Loot filter presets** in the sidebar. Pick one and you're good to go. Same three choices for every class.

| Pick | What you’ll see |
| --- | --- |
| **Leveling** | Everything. Handy if you still need salvage. |
| **Farming** | Keeps every Legendary. Hides labels on ordinary Common, Magic and Rare gear. |
| **Endgame** | Hides those plus ordinary Legendaries. |

Mythics, Uniques, sets, Codex upgrades, Ancestrals and anything with a Greater Affix stay visible on all three. Same goes for Charms and Seals.

![Leveling preset with clickable sample drops and label colors](loot-filter-presets.png)

Want your Mythics bright pink? Click Harlequin Crest in the preview and pick a color. Switch to Farming and it'll still be pink. **Before** shows the original colors. **Reveal hidden** lets you check what you're about to hide. Click a drop to see what caught it.

Hit **Copy import code** and paste it into Diablo IV's loot filter menu. **Save Loot Filter** downloads a `.txt` with the code and every rule in order. I haven't verified the import in game yet, so if it gives you grief you can set it up by hand.

**× Close** closes just the filter tab. Your other tabs stay put.

## Want to make your own?

![Loot filter editor showing rule order and simulated drops](loot-filter-editor.png)

Click **Create a loot filter**. Start blank or play around with the starter rules. Use **Gear targets** if you just want specific slots or affixes. If you already have a build open, you can also make a filter from its gear.

Say you want a legendary ring with crit chance. Pick Legendary, Ring and Critical Strike Chance. Give it a color and hit **Test match**. Click the drop to see which rule caught it.

**Order matters.** The first match wins. If that ring keeps showing up in the wrong color, check what's above it.

Use **Reveal hidden** before you export. The editor adds protections for Mythics, Uniques, sets, Greater Affixes, Ancestral gear and Codex upgrades when you hide things. The preview uses sample drops, so it can't show you every possible roll.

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

**Save diagnostics** gives you the version, site, variant and issue counts and recognized issue codes. Read it before sharing. Please keep keys, raw captures, personal data and private planner links out of public issues. [Report a security problem privately](https://github.com/SauzzeFeX/infinitybuilds-downloads/security/advisories/new).

Each release includes `SHA256SUMS.txt`. On Windows, run `Get-FileHash .\your-download.zip -Algorithm SHA256` in PowerShell with your ZIP's filename and compare it with the matching line before unzipping.

## LightningMod macros

Open a build report and expand **LightningMod macro generator**. In **Gear targets**, click **Open macros**. You don’t have to save the build anywhere.

1. Pick the variant you play and click **Use suggestions**. Check the keys next to the skills. **F3** toggles the main rotation. If there's a burst skill on **V**, toggle that separately. Check for key conflicts in your setup.
2. Click a skill to add or remove it. **Edit** changes its key, delay and conditions. Clear the delay to use my starting value. **Reset this skill** restores its settings. **Clear** deselects everything.
3. Open **Test these conditions**. Try moving the pack away, draining your resource or lowering your health. Watch which rules still match. The sliders won't change your code.
4. Tick **I reviewed these settings** and choose **Copy Discord link** or **Copy T4M2 code**. Switching variants keeps your edits for each one and clears the review. Copy your draft before closing or reloading the report.

**Why did it pick that skill?**

Open **How these suggestions work** for the reasons and **Read the guide rotation** to check the author's wording. I use the equipped skill bar for that variant. A guide can mention Teleport without telling you to cast it. If it says to keep Ice Armor up, the suggestion checks for enemies even at full health. If it says to save the skill for a stun, it stays manual.

- **F3** can cover one main attack, one defense and support skills the guide calls for. If I can't read the rotation, the starting point is a repeat attack and a low-health defense where available. You can still choose your own skills.
- **Repeat delay** is in milliseconds. I start Ball Lightning at 100 ms when the guide uses it as the main attack, Ice Armor at 500 ms and Hydra at 3,000 ms. These are editable estimates. [LightningMod handles each timer separately](https://www.d4hud.com/help/enus/topics/Macros.htm). Skills can compete for a cast and still have their own cooldowns.
- **Enemies nearby** checks a radius around your hero or around either your hero or cursor. A crowd can add up to the same weight as an elite. **Resource above** adds a separate percentage check, even if you choose **Health OR enemies**. Clear the resource field to turn it off.
- **Potion on F3** is optional. It can fire on the same hit as a low-health defense. **Automatic** skill rules need a condition and use no key once execution is enabled.
- **Inferno + Teleport** only appears when both are equipped and the variant guide explicitly links them through Overpower. It replaces those two individual rules. Choose **Toggle V** or **Hold E**. Teleport can move you repeatedly. Toggle V off or release E to stop the pair. Choose **Keep separate** to restore your individual edits.
- **Stuns** stay manual. I couldn't verify a [stun trigger](https://www.d4hud.com/help/zhcn/topics/images/Macros_AddCondition.jpg). Channelled skills only get a click. Check any special timing in the guide before you add a skill.

**Got a link?** Open it, review the picks and copy the code. You don’t need the extension. The link contains the class, variant number, powers and rule settings. It leaves out guide text, build URLs and account details. Older links still show the original code.

This is a beta. I’ve checked real exports and tested sharing. I haven’t verified the import in LightningMod. Check the thresholds there with execution off, especially at exactly one Overpower stack. The converter and preview never run macros. [Blizzard warns that unauthorized automation can get your account banned](https://us.forums.blizzard.com/en/d4/t/a-notice-regarding-unauthorized-game-modifying-software-in-diablo-iv/102121).

## Patch notes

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

[All releases and downloads](https://github.com/SauzzeFeX/infinitybuilds-downloads/releases)

## Found something weird?

[Open an issue](https://github.com/SauzzeFeX/infinitybuilds-downloads/issues/new) with your browser, a public build link if you have one, the variant and what went wrong. “My boots disappeared on the second variant” gives me a lot more to go on than “it's broken” lol.

Issues are public. Please keep private planner links, API keys and account info out of them.

This repo is for downloads and bug reports. The Source code links GitHub adds to releases just contain the README, screenshots and public macro preview.
