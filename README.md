![modernCrates: physical keys, virtual keys and lootboxes with an in-game editor](.github/banner.jpg)

# ModernCrates

**[Open a crate in your browser](https://nyxon-dun.vercel.app/minecraft#crates)**, no download needed.

Crates for Paper 26.2 (`paper-api` 26.2.build.134, Java 25, version 1.0.1). Physical keys, virtual keys, and lootboxes, an in-game editor, and a per-slot preview. Rewards can be vanilla, MMOItems, ItemsAdder, or Nexo.

Data folder: `plugins/modernCrates/`
JAR: `build/libs/modernCrates-1.0.1.jar`

## Requirements

| Dependency | Version | Required |
| :--- | :--- | :--- |
| Paper | 26.2 | Yes |
| Java | 25 | Yes |
| PlaceholderAPI | 2.11+ | No |
| MMOItems | 6.9+ | No |
| ItemsAdder | 3.x / 4.x | No |
| Nexo | 1.10+ | No |

## Install

1. Put the JAR in `plugins/`.
2. Start the server. It creates `config.yml`, `messages.yml`, `animations.yml`, `keys.yml`, and `crates/example.yml`.
3. For MySQL or MariaDB, edit `database` in `config.yml`. SQLite works on its own (`plugins/modernCrates/data.db`).
4. `/crate reload` or restart.

## Quick start

```
/hc editor
/crate item example
/crate give <player> example 10
/crate preview example
/chiave
```

## Commands

Permissions: `nyxoncrates.admin` (op), `nyxoncrates.key` (give/take/set), `nyxoncrates.item`, `nyxoncrates.preview` (declared; the preview does not check it), `nyxoncrates.open.*` (default true).

### `/crate`

| Command | What it does | Permission |
| :--- | :--- | :--- |
| `/crate give <player> <crate> [qty]` | Physical key or virtual balance, depending on `key-type` | `admin` or `key` |
| `/crate take <player> <crate> [qty]` | Removes inventory keys first, then the virtual balance | `admin` or `key` |
| `/crate set <player> <crate> <qty>` | Sets the virtual balance only | `admin` or `key` |
| `/crate lootbox <player> <crate> [qty]` | Gives the chest item | `admin` or `key` |
| `/crate item <crate> [qty]` | Item used to place the crate block | `item` or `admin` |
| `/crate place <crate>` | Places the crate on the targeted block | `admin` |
| `/crate break` | Removes the targeted crate, including holograms | `admin` |
| `/crate preview <crate>` | Opens the preview GUI | none in code |
| `/crate open <crate>` | Opens if you have a key or a lootbox | `nyxoncrates.open.<crate>` or `open.*` |
| `/crate open <player> <crate>` | Same check on the **target** | `admin` |
| `/open …` | Alias of `/crate open` | same |
| `/crate stats [player]` | Open count | `admin` |
| `/crate reload` | Reloads config and crates | `admin` |

### `/hc` and `/chiave`

| Command | What it does | Permission |
| :--- | :--- | :--- |
| `/hc editor` | Crate list | `admin` |
| `/hc editor <crate>` | Editor for that crate | `admin` |
| `/chiave` (`/chiavi`, `/keys`) | Inventory plus virtual balance | none |
| `/chiave <crate>` | Balance of one crate | none |
| `/chiave give\|take\|set …` | Same as `/crate give\|take\|set` | `admin` or `key` |

## Keys

- **PHYSICAL** — an item (`key.item`). Right-click the crate block. For Nexo: `item: nexo:<id>` (the same id as `/nexo give`). The Nexo model is left intact.
- **VIRTUAL** — a balance in SQLite or MySQL. Right-click the block, or press Open in the preview.
- **LOOTBOX** — a chest in hand, right-click anywhere. Always uses the `lootbox` animation.

`keys.yml` is looks and sounds. The id under `keys:` must match the crate file name. `item: nexo:<id>` there overrides the crate's `key.item`.

`/crate give` on a PHYSICAL or LOOTBOX crate gives the item. On VIRTUAL it updates the database.

In `/hc editor`, hold the Nexo item and click the **key item** slot.

## Rewards

The preview item is display only, **unless** the reward has no `commands`.

- With `commands:`, only the commands run (money, give, and so on). The icon is not given.
- Without `commands:`, the plugin gives the item in `item:` (vanilla, MMOItems, Nexo, ItemsAdder).

`give` accepts both orders and resolves custom ids:

```
give %player% diamond 3
give diamond %player% 3
mi give SWORD EXCALIBUR %player% 1
nexo give %player% ruby_sword 1
money give %player% 5000
```

Placeholder in commands: `%player%`.

## Open animations

Five types (`animation:` on the crate). Lootboxes ignore the field and use `lootbox`.

| Name | Where |
| :--- | :--- |
| `csgo` | GUI, horizontal ticker |
| `roulette` | GUI, wheel with a pointer |
| `roll` | World, rewards above the block |
| `spiral` | World, particle spiral |
| `lootbox` | World, a chest that opens |

Idle (`idle-effect:`): `gold_orbit`, `rune_helix`, `amethyst_pulse`, `soul_helix`, `flame_ring`, `portal_spiral`, `cherry_rain`, or `none`.

## Preview

Each slot is set in `preview.slots`. Slots `0`–`53`. A range `"10-16"`, a list `"10,13,16"`. `reward` marks reward slots (paged).

Button actions: `OPEN_CRATE`, `CLOSE`, `NEXT_PAGE`, `PREVIOUS_PAGE`, `COMMAND:<cmd>`, `PLAYER_COMMAND:<cmd>`, `MESSAGE:<msg>`.

If `slots:` is missing, the old layout is still read (`pattern` / `items` / `reward-slots`).

`%keys%` in the preview is the count of **physical keys** in the inventory, not the virtual balance.

## PlaceholderAPI (`%nyxoncrates_…%`)

| Placeholder | Value |
| :--- | :--- |
| `opened_<crate>` | Opens by that player |
| `keys_<crate>` | **Virtual** balance |
| `milestone_<crate>_<id>` | `n/required` or `Completed` |
| `leaderboard_<crate>_<page>_<row>` | `name - opens` |
| `leaderboard_<crate>_<page>_<row>_name` | Name |
| `leaderboard_<crate>_<page>_<row>_amount` | Opens |

In the preview GUI (title and lore): `%crate%`, `%crate_plain%`, `%player%`, `%keys%`, `%rewards%`, `%totalweight%`, `%page%`, `%total_pages%`, `%prev_page%`, `%next_page%`. On reward lore: `%chance%`, `%rarity%`, `%weight%`, `%id%`, `%permission%`.

## External items

| Format | Example |
| :--- | :--- |
| Vanilla | `item: DIAMOND` |
| ItemsAdder | `item: 'itemsadder:pack:ruby_sword'` |
| MMOItems | `item: 'mmoitems:SWORD:EXCALIBUR'` |
| Nexo | `item: 'nexo:ruby_sword'` |

`lore-override: false` (and no `name`) keeps the item plugin's name and lore. After `/mi reload`, a Nexo load, or an ItemsAdder pack load, crate icons refresh.

Display block: `display.block: 'nexo:my_crate'` places a Nexo block or furniture when that id has one.

In `/hc editor`, hold the item and click the reward material slot or the **key item** slot (without shift).

## Example crate

```yaml
display-name: '<gold>Example crate</gold>'
key-type: PHYSICAL
key:
  item: TRIPWIRE_HOOK
animation: csgo
idle-effect: gold_orbit
preview-on-left-click: true

preview:
  enabled: true
  title: '%crate_plain%'
  rows: 5
  slots:
    "10-16": reward
    "19-25": reward
    "39":
      item: NETHER_STAR
      name: '<green>Open</green>'
      action: OPEN_CRATE

rewards:
  - id: diamonds
    item: DIAMOND
    amount: 3
    commands:
      - 'give %player% diamond 3'
    weight: 80

  - id: money
    item: GOLD_INGOT
    amount: 1
    commands:
      - 'money give %player% 5000'
    weight: 20
```

The second reward shows an ingot in the preview and pays money only.

## Database

```yaml
database:
  enabled: true
  driver: sqlite   # sqlite | mysql | mariadb
```

SQLite: `plugins/modernCrates/data.db` (opens, leaderboard, virtual keys, milestones). MySQL: `driver: mysql`, plus `host`, `port`, `database`, `user`, `password`.

## License

MIT. Nyxon / ModernCrates.
