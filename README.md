# Creator Loadouts

Mod lists from creators' videos, for [Modnip](https://github.com/Modnip/modnip). Modnip reads `loadouts.json` from this repository, so new loadouts show up in the app's **Creators** tab without an app update.

Each loadout credits its creator and links to their video. Only the list of mod links is kept here: no video descriptions, and no mod files.

## Who makes them

Creator loadouts are picked and made by Modnip, and suggestions aren't being taken at the moment.

Loadouts people share with each other are separate: they live in the link itself (`https://modnip.app/share/#…`), aren't stored anywhere, and are only added by the people who open them.

## Format

`loadouts.json` holds a `loadouts` list. Each entry:

| Field | Meaning |
|---|---|
| `id` | Unique, lower-case with dashes |
| `name` | The loadout's name |
| `game` | Modnip's game key, like `wow-forever`, `wow-retail`, `stardew`, `valheim`, `silksong`, `minecraft-java` |
| `creator`, `creatorId`, `creatorUrl` | Who made it (and their entry in `creators`), and their channel |
| `videoUrl`, `thumbnail` | The video, and its thumbnail image |
| `summary` | One or two sentences, in our own words |
| `added` | Date added, `YYYY-MM-DD` |
| `minecraft` | Minecraft only: the version and loader the mods are for, like `1.7.10-forge` or `1.21.4-fabric`. Modnip switches to it when installing the loadout |
| `mods` | The mods: each has a `url` (its page on Nexus Mods, CurseForge, Thunderstore or Modrinth), a `name`, and optionally a `group` (a heading) and a `note` |

Mod links must be pages on Nexus Mods, CurseForge, Thunderstore or Modrinth, for the loadout's game.

`creators` lists the creators: an `id`, `name`, `url` (their channel), a short `bio` in our own words, an optional `avatar` image, and `links` (each a `label` and `url`).

## For creators

If you're a creator and want your loadout changed or removed, open an issue and it'll be done.

## Shared loadouts

Shared loadouts aren't kept here. Modnip's **Share** button makes a link to https://modnip.app/share/, and the loadout travels after the `#` in the link, so it's never sent to or stored on a server. Older links to this repository's share page still open in Modnip.

To show a shared loadout on your own website, embed its link with `?embed`:

```html
<iframe src="https://modnip.app/share/?embed#YOUR-CODE" width="420" height="360" style="border:0"></iframe>
```
