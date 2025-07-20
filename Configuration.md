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
strictcraft:
  enabled: true
  excluded-players:
    - "ExampleUser"

blocked-commands:
  list:
    - "/gmc"
    - "/gm 1"
    - "/gm c"
    - "/gamemode creative"
    - "/gamemode c"
    - "/gamemode 1"
    - "/creative"
    - "/build"
    - "/instantbuild"
    - "/fly creative"
    - "/creativefly"
    - "/give"
    - "/minecraft:give"
    - "/enchant"
    - "/effect"
    - "/minecraft:enchant"
    - "/minecraft:effect"
    - "/item"
    - "/minecraft:item"

gamemode-enforcement:
  enabled: true
  check-interval: 40

command-blocks:
  block-usage: true
```

| Setting                      | Description                                                                 |
|------------------------------|-----------------------------------------------------------------------------|
| `strictcraft.enabled`        | Toggles whether StrictCraft is active globally                              |
| `excluded-players`           | List of players exempt from all protections                                 |
| `blocked-commands.list`      | Commands blocked from use (case-insensitive prefix match)                   |
| `gamemode-enforcement.check-interval` | Time in ticks (20 ticks = 1 second) between Survival mode enforcement |
| `command-blocks.block-usage` | Whether command blocks can be placed or interacted with                     |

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