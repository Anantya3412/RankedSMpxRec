# RECXMC Rank Roulette

Source project for Paper 1.21.11 / Java 21. Build with the GitHub Actions workflow at `.github/workflows/build.yml`.

## Commands
- `/rankedsmp reroll` or `/rankedsmp reroll all` — assign new unique ranks to all online players.
- `/rankedsmp reroll <player>` — reroll one online player.
- `/rankedsmp rank [player]` — view an assigned rank.
- `/rankedsmp setrank <player> <number>` — assign a unique rank to a known player.
- `/rankedsmp removerank <player>` — remove a player's rank.
- `/rankedsmp reload` — reload config.yml.

Admin permission: `recxmc.rankedsmp.admin` (default OP).

## PlaceholderAPI + TAB
PlaceholderAPI is optional at compile time but required for TAB placeholders. Install PlaceholderAPI, then this plugin registers:
- `%recxmc_rank%` — `#11` or `UNRANKED`.
- `%recxmc_rank_number%` — number only, blank if unranked.
- `%recxmc_prefix%` — configured rank prefix from `config.yml`.

LuckPerms prefix can be placed before the RECXMC rank in TAB `groups.yml`, for example:

```yaml
_DEFAULT_:
  tabprefix: "%luckperms-prefix%%recxmc_prefix%"
  tagprefix: "%luckperms-prefix%%recxmc_prefix%"
```

Use the same two lines under each TAB group you want formatted. Do not duplicate existing group keys. `%luckperms-prefix%` requires the LuckPerms PlaceholderAPI expansion. Then run `/tab reload`. TAB controls the tab list and overhead nametag; this plugin does not overwrite TAB's formatting.

## Rank perks
`rank-perks.hearts-by-rank` values are maximum hearts (20 hearts = 40 health points). The configured health is applied on join and when an online player's rank changes.

## Build
Push the project contents to a GitHub repository's `main` branch, or manually run the workflow. Download the `RECXMC-RankRoulette` artifact from the Actions run. The JAR is in `build/libs/`.

Note: this source ZIP has not been compiled against your exact server/plugin stack here. Test on a backup server before replacing a live plugin.
