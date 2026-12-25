# Full guide

[Back to the download page](README.md) · [Converting a build](#converting-a-build) · [Game plan](#game-plan) · [Loot filters](#just-want-a-loot-filter) · [LightningMod builds](#import-a-build-into-lightningmod) · [Macros](#lightningmod-macros) · [Claude](#privacy-and-optional-ai) · [简体中文](#简体中文快速上手)

## Converting a build

Choose **English** or **简体中文** for build titles, variant names and notes. The planner controls menu and item names.

### Saving to Maxroll

[Follow the Maxroll quick start](README.md#4-convert-your-first-build).

- **Two ways to start.** Click **Convert to Maxroll** on the build's page, or open the sidebar and click it there. The × hides the button on that site. Settings brings it back, or turns it off everywhere.
- **Want D2Core or Chinese?** Open **Maxroll · English** in the sidebar and pick there. It remembers your choice, and the button on the page follows it.
- **Not signed in?** The report asks you to sign in to Maxroll and finishes the save when you're back. Same if Maxroll wants to check you're human.
- **Converted that build before?** It won't make a second copy by itself. The sidebar and the report link to the one you have, and **Save a new copy** makes another if the author changed the build.
- **Maxroll didn't confirm the save?** Look at your builds there before you click **Save another copy**.
- After saving, the converter reads the planner back and tells you if anything came out different.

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

Open **Translate … passages (optional)** in the report. You can save without it, and the text stays as the author wrote it. Enter the line number, a space and your translation on each line. Keep the numbers from the original, then click **Apply translations**. For example, if line 1 says “Endgame”, enter `1 终局`. Check the preview before saving. Common labels work locally. You can also try [on-device translation](#translate-on-this-device) where available. I haven't had someone fluent check every Chinese translation.

### 简体中文快速上手

<details>
<summary>展开中文说明</summary>

打开构筑页面，点击 **Diablo 4 Converter**。展开 **Maxroll · English**，在 **Destination** 选择目标平台，在 **Language** 选择 **简体中文**。这会翻译构筑标题、变体名称和说明。装备名称和界面语言由目标平台决定。

- **Maxroll**　先登录，再点构筑页面右下角或侧边栏里的 **Convert to Maxroll**。核对报告后点 **Save to Maxroll**，方案会自动打开。获得链接的任何人都能查看构筑。
- **D2Core（暗黑核）**　选择 **D2Core draft**，点 **Prepare D2Core draft**，核对后点 **Approve D2Core draft**。点 **Open D2Core**，新建同职业、同赛季的空白方案，回到报告页点 **Fill blank planner**。请在暗黑核核对并手动保存。自动填入仍在测试中，若无法使用，可按方案复制标题和说明。JSON 文件仅供本地备份。
- **导入 LightningMod 构筑**　保存到 Maxroll 后点击 **Copy LightningMod build link**。在 LightningMod 按 **F2**，打开 **PLANNER+BUILDS**，粘贴链接并导入，再选构筑变体。使用暗黑核时请先手动保存。扩展只会复制能核实的公开构筑链接。[查看官方说明](https://www.d4hud.com/help/zhcn/topics/BuildHighlight.htm)。
- **LightningMod 宏**　展开 **LightningMod macro generator**，选择构筑变体，点 **Use one-key rotation**，按住 **V** 即可循环施放。想分开按键，可点 **Use separate keys** 或自行选择技能。展开 **What the key does and what stays with you**，可查看哪些技能需要你自己按。旋风斩等引导技能需在游戏选项中把 **Skill Toggle Behavior** 设为 **Toggle Channeled Skills**。目前只有狼群加践踏的德鲁伊循环经玩家在游戏中试过，其余职业只做过战斗模拟，请先小心试用。**Toggle** 用按键开关，**Automatic** 在满足条件时自动执行。点 **Set keybind** 后按下新键，按 Esc 取消。位移技能默认手动。核对后将 **Copy T4M2 code** 的内容粘贴到宏导入界面。**Copy Discord link** 用于分享预览。请先关闭执行功能再检查导入结果，确认后重新开启 **Execute Macros**。未经授权的自动化操作可能导致封号。
- **生成过滤器**　选好构筑后，点击 **Loot filter**，选择构筑变体。在 **Build targets** 查看匹配的装备和词缀数量。导入前请展开 **Check before importing**，检查遗漏或尚未在游戏中验证的词缀。
- **YouTube**　打开视频后可扫描简介、视频作者的评论和置顶评论。未找到链接时，请先展开简介或滚动到评论区，再点 **Scan again**。也可点 **Paste a build link** 粘贴构筑链接。已在 Maxroll 的构筑可以在 **On Maxroll** 里直接打开。
- **有漏译时**　展开 **Translate … passages (optional)**（可选，不翻译也能保存），每行输入序号、空格和译文，保留原文中的数字，再点 **Apply translations**。
- **隐私**　默认不使用云端 AI。支持本地翻译的浏览器会显示 **Translate on this device**，首次使用可能需要下载语言包。只有勾选 **Use AI for this build** 后，才会将该构筑的数据和说明发送给 Anthropic，可能产生费用。

</details>

## Game plan

It turns the build into a checklist you can keep open while you play.

1. Open a build and click **Game plan**. On a report, it's **Open the game plan**.
2. Pick your variant.
3. Tick what you already have. **Do next** shows what's left to find and what to do with it.

There's a tab each for gear, loot filter, paragon and skills. Your ticks are saved in this browser, and the last 40 plans are kept. The loot filter tab has the rules to add by hand, step by step, and an import code for them.

Guides change. **Check the guide for changes** reads it again and shows what's different. It keeps your ticks.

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

**Save Loot Filter** downloads a `.txt` with every rule in order. Set them up in the game's loot filter menu, top to bottom. **Show the rules** explains how on the Gear targets page. **Copy import code** gives you a code too, but pasting codes into the game has [been broken on PC](https://us.forums.blizzard.com/en/d4/t/loot-filter-import-is-broken/273269) since Season 16 started, and consoles can't import at all. Once Blizzard fixes it, the code saves you the typing.

### Make a filter from a build

Pick a supported build in the sidebar, then click **Loot filter**. Choose the variant and how strict you want the filter. **Rare & up** keeps everything visible by default.

Check **Build targets** and the preview. A named item uses the **Build Uniques** color even if it’s Mythic. **Check before importing** lists anything the filter couldn’t match or that still needs checking in game. If you see **General highlights only**, the code has no build-specific targets.

Then hit **Save Loot Filter** for a text file with the rules, and set them up in the game (see above). The game plan has a shorter version of the same filter. If you got the old five-rule filter, reload the extension and make a fresh one from the build.

## Want to make your own?

![Loot filter editor showing rule order and simulated drops](loot-filter-editor.png)

Click **Create a loot filter**. Start blank or play around with the starter rules. Use **Gear targets** if you just want specific slots or affixes. If you already have a build open, you can also make a filter from its gear.

For a Legendary ring with Critical Strike Chance, set those three conditions, choose a color and click **Test match**.

**Order matters.** The first match wins. If that ring keeps showing up in the wrong color, check what's above it.

Use **Reveal hidden** before you export. The editor adds protections for Mythics, Uniques, sets, Greater Affixes, Ancestral gear and Codex upgrades when you hide things. The preview uses sample drops, so it can't show you every possible roll.

## Import a build into LightningMod

1. After you save to Maxroll, click **Copy for LightningMod** next to the saved build. Anyone with that link can open the unlisted planner, so treat it like a share link.
2. In LightningMod, press **F2** and open **PLANNER+BUILDS**. Paste the link and click **Import**.
3. Pick your variant in LightningMod and check the skill tree and Paragon board. One planner link covers all the variants saved together. [LightningMod lists this feature as license only](https://www.d4hud.com/help/enus/topics/BuildHighlight.htm).

**Using D2Core?** Fill the blank planner, review it and save it yourself. Keep that tab open and come back to the report. The button checks for a matching public save. It never changes visibility. If it can’t verify the save, copy the saved planner address from D2Core yourself. [The Chinese instructions show the D2Core URL format](https://www.d4hud.com/help/zhcn/topics/BuildHighlight.htm).

## LightningMod macros

If you just want the build, you’re done. For macros, open **LightningMod macro generator** on the report or **Open macros** from Gear targets. You can do this without saving to a planner.

1. Pick your variant and hit **Use one-key rotation**, then hold **V** to play. Want your own keys? Hit **Use separate keys**, or click the skills you want. Click again to remove one. **What the key does and what stays with you** lists what you still press yourself, such as Teleport.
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
- **One-key rotation** works for every class. Every skill gets its own rule on one key, **Hold V** by default, so one on cooldown never holds up the rest. It follows the build's upgrades, uniques, sets and guide. Movement and skills that need good timing stay with you. Whirlwind, Dance of Knives and other held skills need **Skill Toggle Behavior** set to **Toggle Channeled Skills** in the game's Gameplay options. Letting go of the key doesn't stop them. A player has used the leap druid rotation in game. All the others only ran in a simulated fight, so watch your first pull. With Insatiable Fury, keep the key held between packs: Trample recasts for free for a few seconds after each cast, and stopping puts it on its full cooldown. Trample shows up twice in LightningMod with **Must be ready** unticked on the first. That's on purpose.

</details>

Keep execution off while you check the import. A player ran the leap druid rotation in game. I’ve tested the other codes and sharing, but haven’t run them in LightningMod. The converter and viewer never run macros. [Blizzard warns that unauthorized automation can get your account banned](https://us.forums.blizzard.com/en/d4/t/a-notice-regarding-unauthorized-game-modifying-software-in-diablo-iv/102121).

## Privacy and optional AI

The short version is in the [privacy policy](https://sauzzefex.github.io/infinitybuilds-downloads/privacy.html).

The extension uses tab and site access to find builds, read them and save to Maxroll when you click Save. Clicking **Fill blank planner** shares your draft with the D2Core page. It may ask for access to another site if you want it to look for build links on a guide page. The standalone filter editor works offline.

**You can leave Claude off.** You can convert builds, make filters and use the built-in game dictionaries without a key. Reading guides and game catalogs still needs the internet. Nothing goes to Maxroll or D2Core without your click. Private windows are disabled for this extension.

### Translate on this device

Open **Translate … passages (optional)** in a report. If your browser supports the English and Simplified Chinese pair, click **Translate on this device**. The browser may need a language pack first. You can cancel, review the draft, fix a line or type it yourself. Click **Apply translations** when you're happy with it. The extension leaves uncertain lines for review and never switches to Claude on its own.

This helps with guide text. Equipment and skills still use the converter's game data. Browser support varies. I’d check the manual fields first if you’re on Zen or Edge. You don't need to install Ollama or create an account.

### If you want to use Claude

1. Use a dedicated Anthropic key. Set a spending limit with the provider and keep the key out of screenshots and bug reports.
2. In Settings, enter your key and click **Use for this session**. **Test key** contacts Anthropic to check access without sending a build. If you used an older beta, choose **Move to this session** to remove the saved copy and use it once you opt in, or **Remove all keys** to delete it.
3. On the build you want, open the AI section. Check the model and limits, then tick **Use AI for this build**. Only do this for guides you’re comfortable sharing with Anthropic. Matching, translation and review may send build names, gear, skills and guide text before you approve a save. Private details in ordinary prose can still get through.
4. The next conversion starts with AI off. The default limits of $0.50 per conversion and $10 per month are estimates. Provider charges can differ. An interrupted request can count toward your local estimate. Set either limit to zero to disable paid calls.

The key lives in browser session storage. Other trusted parts of the extension can access that storage. It's safer to keep Claude off on a shared or untrusted computer. **Remove all keys** stops future requests and asks the browser to cancel any in progress. A request that reached Anthropic may still be charged. Revoke a lost or exposed key with Anthropic too.

### History and bug reports

Reports last for the browser session. Saved translation memory and AI answers expire after 30 days. In Settings, **Clear local history** removes those reports, the links to your saved builds and cached results. It keeps your game plans, filter drafts, overrides, session key and spending totals. **Delete all data** removes everything. Downloaded files and builds you already saved online stay where you put them.

In Settings, **Save diagnostics** includes the extension version and source site. Completed conversions include variant and issue counts and recognized issue codes. Failed conversions include the destination, whether you opened the build directly or followed a link, the failure stage and a recognized error code. The download omits URLs, guide text, keys and raw errors. Review it before sharing. [Report a security problem privately](https://github.com/SauzzeFeX/infinitybuilds-downloads/security/advisories/new).

Each release includes `SHA256SUMS.txt`. On Windows, run `Get-FileHash .\your-download.zip -Algorithm SHA256` in PowerShell with your ZIP's filename and compare it with the matching line before unzipping.
