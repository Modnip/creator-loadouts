# Creator Loadouts

Mod lists from creators' videos, for [Modnip](https://github.com/Modnip/modnip). Modnip reads `loadouts.json` from this repository, so new loadouts show up in the app's **Creators** tab without an app update.

Each loadout credits its creator and links to their video. Only the list of mod links is kept here: no video descriptions, and no mod files.

## Suggesting a loadout

The easiest way is from Modnip itself: open a game, go to **Creators → From a video…**, paste the video link, and choose **Suggest for Creator Loadouts**. That opens an issue here with the loadout filled in.

You can also [open an issue](../../issues/new/choose) by hand with the video link and the game.

Suggestions are reviewed before they're added.

## Format

`loadouts.json` holds a `loadouts` list. Each entry:

| Field | Meaning |
|---|---|
| `id` | Unique, lower-case with dashes |
| `name` | The loadout's name |
| `game` | Modnip's game key, like `wow-forever`, `wow-retail`, `stardew`, `valheim`, `silksong` |
| `creator`, `creatorUrl` | Who made it, and their channel |
| `videoUrl`, `thumbnail` | The video, and its thumbnail image |
| `summary` | One or two sentences, in our own words |
| `added` | Date added, `YYYY-MM-DD` |
| `mods` | The mods: each has a `url` (its page on Nexus Mods, CurseForge or Thunderstore), a `name`, and optionally a `group` (a heading) and a `note` |

Mod links must be pages on Nexus Mods, CurseForge or Thunderstore, for the loadout's game.

## For creators

If you're a creator and want your loadout changed or removed, open an issue and it'll be done.
