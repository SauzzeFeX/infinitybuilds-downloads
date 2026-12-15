# Diablo 4 Converter

I got tired of finding a D4 build I wanted to try and then having to sit there and remake the whole damn thing in Maxroll. So I made a browser extension lol.

It reads builds from **InfinityBuilds, D2Core, D4Builds, Mobalytics and OP.GG**. You get to see what carries over, what ends up in the notes and what's missing before you save anything to Maxroll. You can also prep a D2Core draft and choose English or Simplified Chinese for the build text.

I also wanted to mess with my loot filter without having to open the game. You can do that too. You don't even need a build open.

[Make a LightningMod macro link](#lightningmod-macros) · [Patch notes](#patch-notes)

## Grab the beta

[Chrome](https://github.com/SauzzeFeX/infinitybuilds-downloads/releases/download/v0.1.4-beta.5/infinitybuilds-converter-chrome-0.1.4.zip) · [Zen / Firefox](https://github.com/SauzzeFeX/infinitybuilds-downloads/releases/download/v0.1.4-beta.5/infinitybuilds-converter-firefox-0.1.4.zip) · [Edge](https://github.com/SauzzeFeX/infinitybuilds-downloads/releases/download/v0.1.4-beta.5/infinitybuilds-converter-edge-0.1.4.zip) · [Release notes](https://github.com/SauzzeFeX/infinitybuilds-downloads/releases/tag/v0.1.4-beta.5)

For desktop browsers. [See what changed in this update](#patch-notes).

**Updating from an earlier beta?** Save your filter, then unzip the update into the same folder. Click **Reload** in `chrome://extensions`, `edge://extensions` or `about:debugging#/runtime/this-firefox` for Zen and Firefox. If the temporary add-on's gone, load it again using the steps below. Reopen the sidebar and any filter tabs. If you used InfinityBuilds Converter, this is the same extension with a new name.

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
2. Pick a **Destination**. Under **Build text**, choose **English** or **简体中文** (Simplified Chinese). This covers the build title, variant names and notes. The planner handles its own menus and item names.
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

Open **Review untranslated passages** in the report. Enter the line number, a space and your translation on each line. Keep the numbers from the original, then click **Apply translations**. For example, if line 1 says “Endgame”, enter `1 终局`. Check the preview before saving. Common labels work locally. Longer notes may need your help or the optional Claude setting. I haven't had someone fluent check every Chinese translation.

### 简体中文快速上手

打开配装页面，点击 **Diablo 4 Converter**。在 **Destination** 选择目标平台，在 **Build text** 选择 **简体中文**。这会翻译配装标题、方案名称和说明。装备名称和界面语言由目标平台决定。

- **Maxroll**　先登录，再点 **Convert to Maxroll**。核对报告后点 **Approve and write to Maxroll**。获得链接的任何人都能查看配装。
- **D2Core（暗黑核）**　选择 **D2Core draft**，点 **Prepare D2Core draft**，核对后点 **Approve D2Core draft**。点 **Open D2Core**，新建同职业、同赛季的空白方案，回到报告页点 **Fill blank planner**。请在暗黑核核对并手动保存。自动填入仍在测试中，若无法使用，可按方案复制标题和说明。JSON 文件仅供本地备份。
- **LightningMod 宏**　打开报告里的 **LightningMod macro generator**，选择配装方案。所有技能默认跳过。选好按键后，检查预览并勾选确认。**Copy Discord link** 复制分享链接，**Copy T4M2 code** 复制导入码。宏不会自动运行。尚未在 LightningMod 中验证导入，请先关闭执行功能并检查条件和按键。
- **生成过滤器**　选好配装后，点击 **Build a filter from this gear**，选择配装方案。在 **Build targets** 查看匹配的装备和词缀数量。导入前请展开 **Check before importing**，检查遗漏或尚未在游戏中验证的词缀。
- **YouTube**　打开视频后可扫描简介、视频作者的评论和置顶评论。未找到链接时，请先展开简介或滚动到评论区，再点 **Scan again**。也可点 **Paste a build link** 粘贴配装链接。已在 Maxroll 的配装可以在 **On Maxroll** 里直接打开。
- **有漏译时**　展开 **Review untranslated passages**，每行输入序号、空格和译文，保留原文中的数字，再点 **Apply translations**。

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

## Permissions and the optional Claude setting

The extension uses tab and site access to find builds, read them and save to Maxroll when you approve. Clicking **Fill blank planner** shares your draft with the D2Core page. It may ask for access to another site if you want it to look for build links on a guide page. The standalone filter editor works offline.

You can leave the API key blank. If you add your own Anthropic key, conversions can send build data and guide text to Anthropic **before** you approve either destination. Those requests can cost money. The key is kept in your browser profile without extra encryption.

## LightningMod macros

I added this for anyone who wants to share their setup without typing it all out in Discord. It’s optional. You can ignore it and convert builds just like before.

1. Read a build and open **LightningMod macro generator** on the report or in **Gear targets**. You don’t need to save the build to a planner.
2. Pick a variant. The generator checks that variant’s equipped skills. When it finds rotation advice, it shows the guide’s wording for you to review. If it can’t verify a skill, it leaves it out.
3. Everything starts on **Skip**. Pick **Hold E** or **F3** for each skill you want. Those are the two key setups I could check against an export. Leave **Wait** empty unless you know the raw value LightningMod expects. Skills on the same key can fire together.
4. Check the preview and tick **I reviewed these settings**. **Copy Discord link** gives you a short link to paste into chat. **Copy T4M2 code** gives you the import string. Changing variants or settings requires a new review.

**Got a link?** Open the full link, review the skills and copy the code. You don’t need the extension. Import it in LightningMod’s Macros window with execution off. Each entry is a single cast. The generator leaves conditions empty. Add any resource, buff or enemy checks from your guide yourself. Check the keys and timing before enabling anything. [LightningMod’s macro guide](https://www.d4hud.com/help/enus/topics/Macros.htm)

The link contains the class, variant number, chosen powers, keys and any wait values. Anyone with it can see those choices. The preview generates the code locally. It doesn’t run macros or send your guide notes, build URL or account info. This is an experimental converter link. I’ve checked the data against a real export but haven’t confirmed an import in LightningMod.

## Patch notes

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

This repo is for downloads and bug reports. The Source code links GitHub adds to releases just contain this page and the screenshots.
