# Patch notes

[Back to the download page](README.md)

### [0.1.16 · Beta 17](https://github.com/SauzzeFeX/infinitybuilds-downloads/releases/tag/v0.1.16-beta.17) · December 25, 2026

**After you replace the files, click Reload on the page where you loaded the extension.** Restarting the browser alone can leave the old version running.

- **Convert from the build page.** Build pages on InfinityBuilds, Mobalytics, D4Builds, OP.GG and D2Core now show a **Convert to Maxroll** button in the bottom right corner. It opens the report, and **Save to Maxroll** there saves the planner. The × hides the button on that site. **Settings → Show the Convert button on build pages** brings it back.
- **A simpler sidebar.** One **Convert to Maxroll** button with **Loot filter** and **Game plan** under it. It remembers where you send builds and in which language. Progress and errors now show on the report tab.
- **New: Game plan.** One page to follow in game: the paragon boards point by point ("I have N points"), the gear with every stat to look for, the loot filter as rules to set up, and the skills in the guide's order. Your plans are kept under **Your game plans**, and **Check the guide for changes** lists what the author changed since you last looked.
- **The report now counts the build.** Every item, stat, skill point, paragon node, charm and note on the page is looked up in what goes to Maxroll. Anything that didn't come across gets its own line, also when a site adds something new.
- **Stats land on the right version with the right roll**, for jewelry, weapon types and the bigger two-handed sizes. Runewords keep their power and fixed stats. Shields, boots and bows keep their built-in line. Uniques that are always mythic arrive as mythics from Mobalytics.
- **Paragon:** sockets and gates the page leaves out are lit, and the leveling path keeps the page's order. **InfinityBuilds boards connect again.** In Beta 16 most of them arrived cut off from the start. **Convert older InfinityBuilds builds again to fix them.**
- **Skills** are saved click by click, each skill before its upgrades. Class choices (expertise, oath, soul shard, golem, spirit boons, enchantments), talisman, mercenary and war plans go to their own place on all five sites.
- **Loot filters now come both ways.** The game plan has an import code for its own rules next to a step by step guide for making the filter by hand. Importing on PC has failed since Season 16 began, so the guide is what works today.
- **Mobalytics builds linked by their id now convert.** A build without a name of its own (the address ends in a long code, as on most profile pages) only gave "We can't read this site right now", in every beta so far. Mobalytics sends that page without the build in it, so the converter now asks Mobalytics for that one build, the way the page itself does. The [privacy policy](https://sauzzefex.github.io/infinitybuilds-downloads/privacy.html) says what is sent.
- D4Builds guides made before the skill rework: the game plan shows the skill bar and says the tree is from an older season, instead of points that no longer exist.
- **Notes** keep their headings, tables, lists, links and videos, on the right tab.
- Maxroll shows four stats of a unique and three of a Hellfire Torch. When a build has more, the report names the ones Maxroll hides. It doesn't do that yet for set charms (Maxroll shows two stats) and seals (one plain stat). Those are saved too, and Maxroll lists them under Stat Priority.
- A Hellfire Torch from D2Core counts for its set again.
- **Faster.** Maxroll's game data is kept on your computer and only downloaded again when Maxroll changes it, so a conversion no longer starts with a 9 MB download.
- **Firefox and Zen:** saving no longer fails when no Maxroll tab is open.
- **A build is never saved twice by accident.** When Maxroll doesn't answer, the report says the save may or may not have arrived and asks you to look before sending another copy. It remembers that after a restart.
- **Save straight away (optional, off by default).** Turn on **Settings → Save straight away when everything carries over** and **Convert to Maxroll** in the sidebar saves the planner without the second click, but only when nothing in the build is missing or changed. The button on the build page always shows the report first.
- **Use one-key rotation** now works for every class, not just looping builds. It reads your upgrades, uniques and sets, tells you what the key does and leaves movement to you. The leap druid one was played in game. The others were only simulated, so try yours on easy content first. Skills that cost Life get a red warning, and at most one of them goes on the key.
- **Settings → Delete all data** removes everything the extension keeps on your computer.
- The macro viewer reads the new codes. Older share links still open.
- InfinityBuilds and D2Core were checked on few real builds (two Sorcerer builds and one Druid page). If one of yours copies wrong, send us the link.

### [0.1.15 · Beta 16](https://github.com/SauzzeFeX/infinitybuilds-downloads/releases/tag/v0.1.15-beta.16) · December 24, 2026

- Mobalytics builds now copy into Maxroll the way the author made them. Paragon boards sit in the right place, their paths connect and every glyph counts. d4builds paths connect too. **Convert older builds again to fix them.**
- Gear, charms, seals and set bonuses carry every stat the author picked. The skill bar is in the right order, and notes sit under their own sections instead of one wall of text.
- Macros for looping builds such as the leap druid no longer stop with everything on cooldown. **Use one-key rotation** gives every skill its own rule on one key, so none of them waits for another. **Delete the Beta 15 loop in LightningMod and import a new one.**
- With Insatiable Fury, Trample keeps chaining its free recasts for as long as you hold the key, even between packs.
- The new rotation uses **V** by default. The old **E** also opens Diablo IV’s Action Wheel.
- The macro preview now reminds you to put every skill on your bar and to turn execution back on after import.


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
- The [setup guide](README.md#setup-guide-start-here) walks you through choosing the right ZIP, loading the extension, converting your first build and updating without losing your drafts.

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


[All releases and downloads](https://github.com/SauzzeFeX/infinitybuilds-downloads/releases)
