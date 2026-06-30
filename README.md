# LuckyHook

A configurable **custom fishing** plugin for Spigot. Replaces vanilla fishing catches with
weighted custom loot organized by rarity, pays economy rewards on catch, tracks per-player stats,
and grants configurable achievements. Optional Vault and PlaceholderAPI integrations.

---

## Features

- **Loot tables** with per-item weights, custom names/lore, enchantments, and on-catch commands.
- **Conditioned loot** — gate any fish by world, biome, weather, time of day, and player level.
- **Fish weights & records** — each catch rolls a realistic weight (kg, biased toward smaller); weight
  scales the payout, sets per-player records, and powers a biggest-catch leaderboard. Big/rare/special
  catches are broadcast server-wide.
- **Levels & XP** — gain XP per catch (by rarity + weight), level up with perks (sell bonus, luck that
  favours rarer fish), and gate loot behind levels.
- **Leaderboards** — cached top-10 by catches, money, biggest catch, and level; exposed as placeholders
  for holograms and via `/luckyhook leaderboard <type>`.
- **Rarity system** — five tiers with colors, particles, and per-rarity XP.
- **Economy rewards** via Vault — each loot item's `economy_reward` is paid on catch, scaled by a
  global `reward_multiplier` and an optional permission-based bonus multiplier. Disables itself
  gracefully (with a warning) if Vault is absent.
- **Achievements** with predicate-based conditions, money + command rewards, and a title + firework
  on unlock, evaluated automatically after each catch.
- **Player stats** (catches, per-rarity, earnings, longest session, last-fished) persisted to
  `data.yml` via a **swappable storage layer** (`StorageInterface`), with a `/luckyhook top` leaderboard.
- **PlaceholderAPI** expansion (`%luckyhook_...%`).
- Fully reloadable at runtime (`/luckyhook reload`).

---

## Requirements

| Component         | Version / Notes                                                        |
|-------------------|-----------------------------------------------------------------------|
| Server            | Spigot / Paper **1.20.x – 1.21.x**                                     |
| Java (build)      | 17 (bytecode target)                                                   |
| Java (runtime)    | 17 for MC ≤ 1.20.4; **21** for MC 1.20.5+/1.21+                        |
| **Vault**         | Optional — required for economy rewards (the bridge plugin)            |
| **Economy plugin**| Optional — a Vault economy provider, e.g. **EssentialsX** (`EssentialsX`), CMI, or any economy plugin that registers with Vault. Vault alone provides no balances. |
| **PlaceholderAPI**| Optional — required only for the `%luckyhook_…%` placeholders          |

> The jar is compiled to **Java 17 bytecode**, which runs unchanged on newer JVMs (Java 21). You do
> not need to rebuild for 1.21 — only run the server on the JVM that version requires.

All three integrations are `softdepend`: the plugin loads and runs without them (economy and
placeholders simply switch off, with a console note).

---

## Building

Requires JDK 17+ and Maven. From the project root:

```bash
mvn clean package
```

The jar is produced at **`target/LuckyHook-1.0-SNAPSHOT.jar`**. (Dependencies are `provided`, so the
jar is small — the server supplies Spigot/Vault/PlaceholderAPI at runtime.)

## Installation

1. Build the jar (above), or download a release.
2. (Optional) Install **Vault** + an **economy plugin** (e.g. EssentialsX) for economy rewards.
3. (Optional) Install **PlaceholderAPI** for placeholders.
4. Drop `LuckyHook-1.0-SNAPSHOT.jar` into the server's `plugins/` folder.
5. Start the server once — this generates `plugins/LuckyHook/config.yml`, `messages.yml`, and
   `data.yml`.
6. Edit `config.yml` (loot tables, rarities, economy, achievements) and `messages.yml` (text), then
   run `/luckyhook reload`.
7. **Update checker:** set your SpigotMC resource id in `LuckyHook.java`
   (`SPIGOT_RESOURCE_ID`) and rebuild, or disable it with `settings.update-checker: false`.

---

## Commands

| Command                                      | Permission                | Description                              |
|----------------------------------------------|---------------------------|------------------------------------------|
| `/luckyhook help`                            | `luckyhook.use`           | Show help.                               |
| `/luckyhook stats [player]`                  | `luckyhook.stats`         | Show fishing stats in chat.              |
| `/luckyhook achievements`                    | `luckyhook.achievements`  | Open the achievements chest GUI.         |
| `/luckyhook leaderboard [type]`              | `luckyhook.leaderboard`   | Top 10 by `catches` (default), `earned`, `biggest`, or `level`. |
| `/luckyhook give <player> <lootTable>`       | `luckyhook.admin`         | Roll the named loot table and give it.   |
| `/luckyhook reload`                          | `luckyhook.admin`         | Reload `config.yml` + loot tables.       |

Aliases: `/lh`, `/lhook`.

### Permissions

| Node                       | Default | Meaning                                  |
|----------------------------|---------|------------------------------------------|
| `luckyhook.*`              | op      | Everything.                              |
| `luckyhook.use`            | true    | Catch custom loot + run the base command.|
| `luckyhook.stats`          | true    | View fishing stats (`/luckyhook stats`). |
| `luckyhook.achievements`   | true    | Open the achievements GUI.               |
| `luckyhook.leaderboard`    | true    | View the leaderboard.                    |
| `luckyhook.admin`          | op      | Admin commands: reload + give.           |
| `luckyhook.bonus.double`   | false   | Doubles economy rewards.                 |

---

## Configuration

Two files in `plugins/LuckyHook/`: [`config.yml`](src/main/resources/config.yml) (behavior) and
[`messages.yml`](src/main/resources/messages.yml) (all text). Player data lives in `data.yml`.
After editing either, run `/luckyhook reload`. Colors use `&` codes or `&#RRGGBB` hex.

### config.yml

**`settings`**

| Key                         | Default | Meaning                                                              |
|-----------------------------|---------|---------------------------------------------------------------------|
| `debug`                     | `false` | Verbose console logging for loot rolls and achievement checks.      |
| `update-checker`            | `true`  | Check SpigotMC for a newer version on startup (console-only).        |
| `autosave-interval-seconds` | `300`   | Async player-data save interval (also the stats save). `0` disables. |
| `catch-cooldown-seconds`    | `0`     | Per-player cooldown between custom catches. `0` = none.              |
| `catch-feedback`            | `ACTION_BAR` | Catch feedback: `TITLE`, `ACTION_BAR`, `BOTH`, or `NONE`.       |
| `notify-on-catch`           | `false` | Also send the `catch` chat line (off by default to avoid duplicating feedback). |
| `catch-sound`               | `entity.experience_orb.pickup` | Namespaced sound **key** played on catch (`""` to disable). |
| `catch-sound-volume` / `-pitch` | `1.0` / `1.2` | Catch sound volume and pitch.                            |

**`economy`** (read by `EconomyManager`; needs Vault + a provider)

| Key                           | Default | Meaning                                                    |
|-------------------------------|---------|------------------------------------------------------------|
| `enabled`                     | `true`  | Master switch for economy rewards.                         |
| `reward_multiplier`           | `1.0`   | Multiplies each loot item's `economy_reward` (legacy `reward-multiplier` still read). |
| `bonus-permission-multiplier` | `2.0`   | Extra multiplier for players with `luckyhook.bonus.double`. |
| `currency-symbol`             | `$`     | Cosmetic symbol used in `{currency}` placeholders.         |

**`levels`** — `max-level`, `base-xp`, `xp-multiplier` (XP to reach level N = `base-xp * xp-multiplier^(N-1)`),
`xp-per-kg`, `xp-per-rarity.<RARITY>`, and `perks.sell-bonus-per-level` / `perks.luck-per-level`.

**`leaderboards`** — `refresh-seconds` (how often the cached boards rebuild, async).

**`broadcast`** — `enabled`, `rarities` (which rarities announce server-wide), `trophy-percentile`
(a catch at/above this fraction of a fish's max weight is announced as a trophy). Special fish always announce.

**`loot_tables.<table>`** — a **list** of entries; fishing rolls the `default` table. Other tables
are usable via `/luckyhook give <player> <table>`. Per entry:

| Field             | Required | Meaning                                                            |
|-------------------|----------|--------------------------------------------------------------------|
| `item`            | yes      | Bukkit `Material` (unknown names are logged + skipped).            |
| `rarity`          | no       | `COMMON`/`UNCOMMON`/`RARE`/`EPIC`/`LEGENDARY` (default `COMMON`).   |
| `weight`          | no       | Relative roll weight within the table (default 1).                 |
| `amount`          | no       | Stack size on catch (default 1).                                   |
| `economy_reward`  | no       | **Base** money on catch; scales by weight when `min/max_weight` is set. |
| `min_weight` / `max_weight` | no | Fish weight range (kg). Rolled per catch, biased toward the lighter end; omit for non-fish. |
| `special`         | no       | `true` = always broadcast this catch server-wide.                  |
| `conditions`      | no       | Gating: `worlds: [..]`, `biomes: [RIVER, ..]`, `weather: ANY/CLEAR/RAIN/THUNDER`, `time: ANY/DAY/NIGHT`, `min-level`, `max-level`. |
| `display_name`    | no       | Custom item name.                                                  |
| `lore`            | no       | List of lore lines.                                                |
| `enchantments`    | no       | Map of `<key>: <level>` (modern keys; legacy enum names auto-mapped). |
| `command_rewards` | no       | Console commands run on catch; `%player%` is replaced.            |

Compact entries need braces — `- { item: COD, rarity: COMMON, weight: 50 }`; use the expanded block
form for `lore`/`enchantments`/`command_rewards`.

Rarities are **built into** the `FishingRarity` enum (color, display name, weight); the catch
particle per rarity lives in `ParticleUtil`.

**`achievements.<id>`**

| Field            | Required | Meaning                                                             |
|------------------|----------|---------------------------------------------------------------------|
| `display-name`   | yes      | Shown in the unlock title / GUI.                                    |
| `description`    | no       | Flavour text (GUI + `/stats`).                                      |
| `icon`           | no       | `Material` for the GUI (default `FISHING_ROD`).                     |
| `condition`      | yes      | A built-in `AchievementCondition` (below).                          |
| `reward-economy` | no       | Money paid on unlock.                                               |
| `reward-command` | no       | Console command on unlock; `%player%` is replaced.                 |

Conditions: `FIRST_CATCH`, `TOTAL_CATCHES_10/100/1000`, `CATCH_UNCOMMON/RARE/EPIC/LEGENDARY`,
`ALL_RARITIES_CAUGHT`, `EARN_100/1000/10000`. Add a constant to `AchievementCondition` to extend —
no other code changes needed.

### messages.yml

Every player-facing string, with `{placeholder}` tokens and `&`/`&#RRGGBB` colors. `prefix` is
prepended to chat messages (not to action bars, titles, or GUI text). Keys by area:

| Group        | Keys                                                                                  |
|--------------|---------------------------------------------------------------------------------------|
| Prefix       | `prefix`                                                                               |
| Errors       | `no-permission`, `player-only`, `unknown-command`, `reload-success`, `no-data` `{player}`, `player-not-found` `{player}` |
| `/stats`     | `stats-header` `{player}`, `stats-total-catches` `{value}`, `stats-total-earned` `{currency}{value}`, `stats-longest-session` `{value}`, `stats-last-fished` `{value}`, `stats-achievements` `{unlocked}{total}`, `stats-rarity-line` `{rarity}{value}` |
| `/leaderboard` | `leaderboard-header`, `leaderboard-empty`, `leaderboard-entry` `{rank}{player}{catches}` |
| `/help`      | `help-header`, `help-stats`, `help-achievements`, `help-leaderboard`, `help-give`, `help-reload` |
| `/give`      | `give-usage`, `invalid-table` `{table}`, `give-success` `{player}{item}{amount}`, `give-received` `{item}{amount}` |
| Catch        | `catch` / `catch-title` / `catch-subtitle` / `catch-actionbar` `{item}{rarity}{amount}{currency}{money}`, `cooldown` `{seconds}`, `economy-reward` `{currency}{amount}` |
| Achievements | `achievement-unlocked` / `achievement-subtitle` `{achievement}`, `achievement-title`   |
| GUI          | `gui-title`, `gui-name-unlocked`/`gui-name-locked` `{name}`, `gui-desc` `{description}`, `gui-status-unlocked`, `gui-status-locked`, `gui-how` `{condition}` |

Unknown placeholders are left as-is; a missing key shows `&cMissing message: <key>` so typos are obvious.

### Debug mode

Set `settings.debug: true` to log verbose `[DEBUG]` lines to the console during loot rolls
(rolled item + rarity, deposits) and achievement checks (per-catch evaluation + unlocks). Leave it
`false` in production.

### PlaceholderAPI

Expansion identifier: **`luckyhook`** (provided by `FishingPlaceholders`).

| Placeholder                            | Returns                              |
|----------------------------------------|--------------------------------------|
| `%luckyhook_total_catches%`            | Total custom catches.                |
| `%luckyhook_total_earned%`             | Lifetime fishing earnings.           |
| `%luckyhook_rare_catches%`             | Rare-rarity catches.                 |
| `%luckyhook_legendary_catches%`        | Legendary-rarity catches.            |
| `%luckyhook_common_catches%` / `_uncommon_catches%` / `_epic_catches%` | Other rarity tiers. |
| `%luckyhook_longest_session%`          | Longest fishing session (minutes).   |
| `%luckyhook_level%` / `_xp%` / `_xp_required%` / `_xp_percent%` | Fishing level and XP progress. |
| `%luckyhook_biggest_catch%` / `_biggest_catch_item%` | Heaviest catch (kg) and its name. |
| `%luckyhook_achievements_unlocked%`    | Achievements unlocked.               |
| `%luckyhook_achievements_total%`       | Achievements defined.                |
| `%luckyhook_rarity_<id>%`              | Catches of any rarity (e.g. `_rarity_epic`). |
| `%luckyhook_item_<material>%`          | Catches of a material (e.g. `_item_trident`). |
| `%luckyhook_top_<board>_<rank>_name%` / `_value%` | **Leaderboard** rows (cached). `board` = `catches`/`earned`/`biggest`/`level`, `rank` = 1–10. |

### Holographic leaderboards

No hologram dependency needed — the `top_*` placeholders work with any PlaceholderAPI-aware hologram
plugin (e.g. **DecentHolograms**). Example DecentHologram lines:

```
&6&lTop Anglers
&e#1 &f%luckyhook_top_catches_1_name% &7- &b%luckyhook_top_catches_1_value%
&e#2 &f%luckyhook_top_catches_2_name% &7- &b%luckyhook_top_catches_2_value%
```

Swap `catches` for `biggest` (kg), `earned` (money), or `level`. Leaderboards are cached and refreshed
every `leaderboards.refresh-seconds` (async), so placeholders never sort on lookup.

---

## Project structure

```
src/main/java/me/reuwdev/luckyhook/
├── LuckyHook.java                 # Main plugin class (onEnable/onDisable, wiring)
├── managers/
│   ├── ConfigManager.java         # config.yml access + messages
│   ├── EconomyManager.java        # Vault bridge (only class referencing Vault)
│   ├── LootTableManager.java      # reads loot_tables, builds LootTable objects, reloadTables()
│   ├── StatsManager.java          # FishingStats cache; hooks FishCatchEvent; async autosave
│   ├── AchievementManager.java    # achievement loading + evaluation/awards
│   └── FishingPlaceholders.java   # PlaceholderAPI 'luckyhook' (only class referencing PAPI)
├── storage/
│   ├── StorageInterface.java      # swappable persistence contract (load/save/getAll)
│   └── YamlStorageImpl.java       # flat-file data.yml backend
├── events/
│   └── FishCatchEvent.java        # custom cancellable event fired on a custom catch
├── listeners/
│   ├── FishingListener.java       # PlayerFishEvent → event + custom loot + rewards + feedback + particle
│   └── PlayerConnectionListener.java
├── models/
│   ├── FishingRarity.java         # enum: display name, color, weight
│   ├── FishingStats.java          # per-player stats POJO (catches, rarity, earnings, session, achievements)
│   ├── LootItem.java              # material, name, lore, enchantments, rarity, rewards, weight
│   ├── LootTable.java             # weighted list of LootItems + rollLoot()
│   ├── Achievement.java           # id, displayName, description, icon, rewards, condition
│   └── AchievementCondition.java  # enum: named Predicate<FishingStats> + label
├── commands/
│   └── FishingCommand.java        # TabExecutor: stats / achievements / leaderboard / give / reload
├── gui/
│   └── StatsGUI.java              # 54-slot achievements chest GUI + click-protection listener
└── utils/
    ├── ColorUtil.java             # & + hex color translation
    ├── ItemBuilder.java           # fluent ItemStack builder (name/lore/enchants/PDC)
    ├── ParticleUtil.java          # rarity → particle mapping + cross-version spawn
    └── MessageUtil.java           # chat / action-bar / title helpers
```

### Storage layer

Per-player stats live in `FishingStats` and are persisted through `StorageInterface`
(`loadStats` / `saveStats` / `getAllStats`, plus a default batch `saveAll`). The default backend is
`YamlStorageImpl` (flat-file `data.yml`); `StatsManager` warms the cache on enable, saves every
`settings.autosave-interval-seconds` (default 300 = 5 min) on an async thread, and flushes on disable.
To use SQL/Mongo instead, implement `StorageInterface` and change the one `new YamlStorageImpl(this)`
line in `LuckyHook#onEnable`.

### Developer API — `FishCatchEvent`

Other plugins can hook the catch. The event fires after the loot roll but before the item/rewards
are granted; cancelling it makes LuckyHook leave the vanilla loot and skip its rewards:

```java
@EventHandler
public void onLuckyCatch(me.reuwdev.luckyhook.events.FishCatchEvent event) {
    org.bukkit.entity.Player player = event.getPlayer();
    me.reuwdev.luckyhook.models.FishingRarity rarity = event.getRarity();
    if (rarity == me.reuwdev.luckyhook.models.FishingRarity.LEGENDARY) {
        // e.g. announce, or event.setCancelled(true) to veto
    }
}
```

---

## Version-compatibility notes (1.20.x → 1.21.x and forward)

These are the API areas that actually shifted across this range, and how LuckyHook stays safe:

- **Java runtime.** MC 1.20.5+/1.21+ require Java 21 to *run*; the plugin is compiled to Java 17
  bytecode, which those JVMs accept. Nothing to change.
- **`Sound` enum → registry.** Newer builds turned `Sound` from an enum into a registry interface,
  which breaks `Sound.valueOf(...)`. LuckyHook plays sounds via the **String-key overload**
  `player.playSound(loc, "entity.experience_orb.pickup", v, p)`, which is stable. Configure the key
  in `settings.catch-sound`.
- **Enchantment registry changes.** Static fields (`Enchantment.LURE`) and `Enchantment.getByKey`/
  `getByName` are deprecated as the API moved to a registry. LuckyHook resolves enchantments with
  the non-deprecated `Registry.ENCHANTMENT.get(NamespacedKey.minecraft(key))`, which is stable on
  1.20.x–1.21.x. Config uses modern keys (`lure`, `luck_of_the_sea`, `unbreaking`); common legacy
  enum names (`DURABILITY`, `DAMAGE_ALL`, …) are auto-mapped, and unknown keys are logged + skipped.
- **`Particle` enum renames.** Several constants were renamed in 1.20.5/1.21:
  `VILLAGER_HAPPY` → `HAPPY_VILLAGER`, `TOTEM` → `TOTEM_OF_UNDYING`, `ENCHANTMENT_TABLE` → `ENCHANT`,
  `SPELL_WITCH` → `WITCH`. `ParticleUtil` stores the 1.20.4 names and resolves them defensively:
  it tries the name as-is, then its cross-version alias, then returns `null` (skip) — verified that
  e.g. `resolve("HAPPY_VILLAGER")` returns `VILLAGER_HAPPY` on 1.20.4 and vice-versa on 1.21.
- **Titles / action bars.** Feedback uses `sendTitle(title, subtitle, fadeIn, stay, fadeOut)` and the
  Spigot `player.spigot().sendMessage(ChatMessageType.ACTION_BAR, …)` — both non-deprecated Spigot API
  across this range (the deprecated form is the 2-arg `sendTitle(String, String)`, not used). Mode is
  set by `settings.catch-feedback` (`TITLE` / `ACTION_BAR` / `BOTH` / `NONE`).
- **`ItemMeta#setCustomModelData(int)`.** Still present and working in this range; the call is wrapped
  in a guard so a future component-only server cannot throw.
- **`ChatColor` vs Adventure.** On Spigot, `org.bukkit.ChatColor.translateAlternateColorCodes` is
  stable and used here. Hex (`&#RRGGBB`) goes through `net.md_5.bungee.api.ChatColor.of` (bundled
  since 1.16) inside a guard that degrades gracefully if unavailable.
- **`PlayerFishEvent`.** `State.CAUGHT_FISH`, `getCaught()`, `getExpToDrop()/setExpToDrop()` are all
  stable across 1.20.x–1.21.x. The caught entity is cast with an `instanceof` guard.
- **New materials.** `Material.matchMaterial(...)` is used for loot, so unknown names are logged and
  skipped rather than crashing — handy if you add items only present on newer versions.
- **Folia.** Not targeted. On Folia the global scheduler used for autosave would need migration to
  Folia's region/async schedulers.

---

## License

Copyright (c) 2026 ReuwDev. All Rights Reserved.
