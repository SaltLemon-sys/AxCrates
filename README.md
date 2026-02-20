# AxCrates

A feature-rich crate plugin for Minecraft servers, forked and updated with **Minecraft 1.21.1+ support** and **ExcellentCrates migration**.

## Features

- 🎁 Crate system with animated openings and hologram displays
- 🔑 Virtual & physical key support
- 🎨 Fully customizable rewards with items and commands
- 📦 Lootbox mode (open anywhere, no placed crate needed)
- 🌟 Particle effects and hologram displays on placed crates
- 🖥️ In-game GUI editor
- 📊 Preview templates for crate contents
- 🔄 **ExcellentCrates migration** — migrate keys, crates, and virtual key balances in one command

## Requirements

- **Minecraft:** 1.20.2 – 1.21.x (including 1.21.1, 1.21.4, 1.21.11)
- **Server software:** Paper / Purpur
- **Java:** 21+

## Installation

1. Download the latest JAR from [Releases](../../releases).
2. Drop it into your `plugins/` folder.
3. Restart the server.
4. Configure crates in `plugins/AxCrates/crates/` and keys in `plugins/AxCrates/keys/`.

## Commands

| Command | Description |
|---|---|
| `/axcrates reload` | Reload all crates, keys, and config |
| `/axcrates give <player> <key> <amount>` | Give a physical key item |
| `/axcrates givevirtual <player> <key> <amount>` | Give a virtual key |
| `/axcrates migrate <plugin>` | Migrate data from another crate plugin |

## Permissions

| Permission | Description |
|---|---|
| `axcrates.admin` | Access to all admin commands |
| `axcrates.reload` | Reload the plugin |
| `axcrates.give` | Give keys to players |
| `axcrates.migrate` | Run migrations |

---

## Migrating from ExcellentCrates

AxCrates includes a built-in migration tool that converts your ExcellentCrates data automatically.

### What gets migrated

| Data | Details |
|---|---|
| **Key files** | Converts `plugins/ExcellentCrates/keys/*.yml` → `plugins/AxCrates/keys/*.yml` with correct item format |
| **Crate files** | Converts `plugins/ExcellentCrates/crates/*.yml` → `plugins/AxCrates/crates/*.yml` including all rewards, weights, commands, and key associations |
| **Virtual keys** | Reads `plugins/ExcellentCrates/data.db` and transfers each player's virtual key balances to AxCrates |

### Steps

1. Make sure both **ExcellentCrates** and **AxCrates** are installed on the server.
2. Run the migration command:
   ```
   /axcrates migrate ExcellentCrates
   ```
3. The command will print progress for each key file, crate file, and player migrated.
4. Once complete, run:
   ```
   /axcrates reload
   ```
5. If any virtual keys showed *"No key found"* warnings, run the migrate command **once more** after the reload (keys need to be loaded first).

### Notes

- Existing AxCrates files are **never overwritten** — migration skips files that already exist.
- Reward materials are extracted from ExcellentCrates' NBT data format automatically.
- Commands in rewards (e.g. `eco give %player_name% 1000000`) are preserved as-is.
- The migration auto-detects the UUID column in the ExcellentCrates SQLite database regardless of schema version.

---

## Crate Configuration

```yaml
name: "&#FF4400Example &fCrate"
material: chest

key:
  mode: "crate"       # crate or lootbox
  allowed:
    - "example"       # key file name (without .yml)

rewards:
  "Basic":
    - roll-amount: 1
    - chance: 25.0
      display:
        material: diamond
        name: "&bDiamond"
      items:
        - amount: 1
          material: diamond
          name: "&bDiamond"
    - chance: 10.0
      display:
        material: netherite_ingot
        name: "&5Netherite Ingot"
      commands:
        - "give %player% netherite_ingot 1"
```

## Key Configuration

```yaml
item:
  material: tripwire_hook
  name: "&6Example Key"
  glow: true
  lore:
    - "&7Use on a crate to open it."
```

---

## Building from Source

```bash
git clone https://github.com/YOUR_USERNAME/AxCrates.git
cd AxCrates
mvn package -DskipTests
```

The compiled JAR will be at `target/AxCrates-*.jar`.

## License

This project is based on [AxCrates by Artillex-Studios](https://github.com/Artillex-Studios/AxCrates).
