# 🛠 Configuration

StrictCraft uses a simple and clean `config.yml` file located in the plugin folder.  
No clutter, just what you need to control your server’s integrity.

---

## 📁 File Location

/plugins/StrictCraft/config.yml

This file is created automatically the first time the server runs with the plugin.  
You can edit it with any text editor — like Notepad++, VS Code or even nano.

---

## 🔧 Available Settings

```yaml
enforce-survival: true
block-creative: true
disable-commands:
  - give
  - enchant
  - gamemode
check-interval: 40
```

| Setting            | Description                                                  |
|--------------------|--------------------------------------------------------------|
| `enforce-survival` | Forces all players into Survival mode periodically           |
| `block-creative`   | Prevents switching to Creative mode via command or manually  |
| `disable-commands` | Commands that will be completely blocked by the plugin       |
| `check-interval`   | Time in seconds between survival enforcement checks          |

---

## 💡 Tips

- Add or remove commands freely under `disable-commands`  
- Set `check-interval` lower (like `30`) for more frequent enforcement  
- After modifying the file, apply changes using:

/strictcraft reload

You can also restart your server for good measure.

---

## 🧘 Minimal by Design

StrictCraft avoids bloated configs and obscure flags.  
Every setting matters — clean, precise, purposeful.

---

Simple YAML. Serious protection.