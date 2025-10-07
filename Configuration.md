# 🛠 Configuration

StrictCraft uses a simple and clean `config.yml` file located in the plugin folder.  
No clutter, just what you need to control your server’s integrity.

---

## 📁 File Location

/plugins/StrictCraft/config.yml

This file is created automatically the first time the server runs with the plugin.  
You can edit it with any text editor like Notepad++, VS Code or even nano.

---

## 🔧 Available Settings

```yaml
# -----------------------------
# 🔐 CORE PROTECTION SETTINGS
# -----------------------------
strictcraft:
  # Whether StrictCraft is active globally
  enabled: true

  # List of players excluded from restrictions
  # These players will NOT be affected by command, gamemode, or block protections

  excluded-players:
    - "ExampleUser"

# -----------------------------
# 🚫 BLOCKED COMMAND SETTINGS
# -----------------------------
blocked-commands:
  # List of command prefixes to block for non-whitelisted players
  # Matching is case-insensitive and based on the start of the command
  #
  # To disable command blocking entirely, use:
  #   list:
  #     - ""
  # (Do not remove the list or leave it undefined, as this may cause all commands to be blocked by default)

  list:
    - "/gmc"
    - "/gm 1"
    - "/gm c"
    - "/gamemode creative"
    - "/gamemode 1"
    - "/gamemode c"
    - "/creative"
    - "/build"
    - "/instantbuild"
    - "/creativefly"
    - "/fly creative"
    - "/give"
    - "/minecraft:give"
    - "/enchant"
    - "/minecraft:enchant"
    - "/effect"
    - "/minecraft:effect"
    - "/item"
    - "/minecraft:item"

  # ⛔ F3+F4 shortcut blocking:
  # To block the F3+F4 shortcut that allows players to switch between Minecraft game modes,
  # you need to add specific commands like /gamemode spectator or /gamemode creative to the blocked-commands list.
  # If one of these commands is listed, the shortcut will be blocked for that mode — and the command itself will also be blocked.
  #
  # NOTE: commands like /minecraft:gamemode creative are treated the same way,
  # as long as they include both "gamemode" and the name of a Minecraft game mode (creative, spectator, survival, adventure).
  #
  # For example, a command like /customplugin:gamemode adventure will still block the shortcut to Adventure mode,
  # because it contains both "gamemode" and one of the Minecraft game mode names.
  # It doesn't matter what other words or prefixes are included, if those two parts are present,
  # the shortcut to that specific game mode will be blocked.

# -----------------------------
# 🎮 GAME MODE MONITORING
# -----------------------------
gamemode-enforcement:
  # Whether to activate periodic enforcement of Survival mode
  # If set to false, StrictCraft will not force gamemode changes automatically
  enabled: true

  # Frequency in ticks for verifying that players are in SURVIVAL mode (20 ticks = 1 second)
  check-interval: 40

# -----------------------------
# 📦 COMMAND BLOCK PROTECTION
# -----------------------------
command-blocks:
  # Whether to block placing and interacting with command blocks
  block-usage: true

# -----------------------------
# 💬 CUSTOM PLAYER MESSAGES
# -----------------------------
messages:
  # Message shown when a blocked command is used
  command-blocked: "&cThis command is blocked by StrictCraft."

  # Message shown when a player is automatically switched back to Survival
  gamemode-enforced: "&cCreative mode is not allowed. You were switched to Survival."

  # Message shown when a player tries to place or interact with command blocks
  commandblock-blocked: "&cYou cannot place or interact with command blocks."

  # ⛔ F3+F4 shortcut blocking messages:
  # Message shown when a player attempts to switch to Creative mode
  creative-blocked: "&cCreative mode is blocked by StrictCraft."

  # Message shown when a player attempts to switch to Spectator mode
  spectator-blocked: "&cSpectator mode is blocked by StrictCraft."

  # Message shown when a player attempts to switch to Survival mode
  survival-blocked: "&cSurvival mode is blocked by StrictCraft."

  # Message shown when a player attempts to switch to Adventure mode
  adventure-blocked: "&cAdventure mode is blocked by StrictCraft."
```

| Setting                      | Description                                                                 |
|------------------------------|-----------------------------------------------------------------------------|
| `strictcraft.enabled`        | Toggles whether StrictCraft is active globally                              |
| `excluded-players`           | List of players exempt from all protections                                 |
| `blocked-commands.list`      | Commands blocked from use (case-insensitive prefix match)                   |
| `gamemode-enforcement.enabled.check-interval` | Time in ticks (20 ticks = 1 second) between Survival mode enforcement |
| `command-blocks.block-usage` | Whether command blocks can be placed or interacted with                     |
| `messages` | Customize individual messages                                                                 |

---

## 🔍 Notes

- `check-interval: 40` means checks happen every **2 seconds**
- Use `/strictcraft reload` to apply changes after editing the config file
- `excluded-players` bypass all command, gamemode, and block protections

---

## 🧘 Minimal by Design

StrictCraft avoids bloated configs and obscure flags.  
Every setting matters clean, precise, purposeful.

---

Simple YAML. Serious protection.