# InfinityBuilds Converter

I got tired of finding a D4 build I wanted to try and then having to sit there and remake the whole damn thing in Maxroll. So I made a browser extension lol.

It reads builds from **InfinityBuilds, D2Core, D4Builds, Mobalytics and OP.GG**. You get to see what carries over, what ends up in the notes and what's missing before you save anything to Maxroll.

I also wanted to mess with my loot filter without having to open the game. You can do that too. You don't even need a build open.

## Grab the beta

[Chrome](https://github.com/SauzzeFeX/infinitybuilds-downloads/releases/download/v0.1.1-beta.2/infinitybuilds-converter-chrome-0.1.1.zip) · [Zen / Firefox](https://github.com/SauzzeFeX/infinitybuilds-downloads/releases/download/v0.1.1-beta.2/infinitybuilds-converter-firefox-0.1.1.zip) · [Edge](https://github.com/SauzzeFeX/infinitybuilds-downloads/releases/download/v0.1.1-beta.2/infinitybuilds-converter-edge-0.1.1.zip) · [Release notes](https://github.com/SauzzeFeX/infinitybuilds-downloads/releases/tag/v0.1.1-beta.2)

These are desktop extensions.

**Already on the first beta?** Save your filter, then unzip the update into the same folder. Click **Reload** in `chrome://extensions`, `edge://extensions` or `about:debugging#/runtime/this-firefox` for Zen and Firefox. If the temporary add-on's gone, load it again using the steps below. Reopen the filter tab to see the changes.

**Chrome or Edge**

1. Unzip the download somewhere you're going to leave it. I wouldn't put it in a folder you regularly clear out.
2. Open `chrome://extensions` or `edge://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and pick the folder with `manifest.json` in it. Pin the extension so you can find it again.

**Zen or Firefox**

1. Unzip the download and open `about:debugging#/runtime/this-firefox`.
2. Click **Load Temporary Add-on** and select `manifest.json` in the folder you just unzipped.

Yeah, temporary means you'll have to load it again when you restart the browser. Save a copy of any filter you care about.

## Converting a build

Sign in to Maxroll in the same browser, open the build you want and click the extension. Hit **Convert to Maxroll** and read the report. If it looks good, approve the save. You'll get a link to an unlisted planner. Anyone with that link can view it.

Double-check the variants, skill points and gear. Sites change things, sometimes stuff doesn't map, and a build with seven variants is exactly where I'd want to know if something got missed.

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

The extension uses tab and site access to find builds, read them and save to Maxroll when you approve. It may ask for access to another site if you want it to look for build links on a guide page. The standalone filter editor works offline.

You can leave the API key blank. If you add your own Anthropic key, conversions can send build data and guide text to Anthropic **before** you approve a Maxroll save. Those requests can cost money. The key is kept in your browser profile without extra encryption.

## Found something weird?

[Open an issue](https://github.com/SauzzeFeX/infinitybuilds-downloads/issues/new) with your browser, a public build link if you have one, the variant and what went wrong. “My boots disappeared on the second variant” gives me a lot more to go on than “it's broken” lol.

Issues are public. Please keep private planner links, API keys and account info out of them.

This repo is for downloads and bug reports. The Source code links GitHub adds to releases just contain this page and the screenshots.
