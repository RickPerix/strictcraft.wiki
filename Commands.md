# 🎮 Commands

StrictCraft provides simple administrative commands to help you control gameplay enforcement with ease.

---

## 📜 Command List

| Command                | Description                                              | Permission           |
|------------------------|----------------------------------------------------------|-----------------------|
| `/strictcraftreload` | Reloads the plugin’s config without restarting the server | `strictcraft.reload`   |

All commands are designed to be lightweight and responsive.

---

## 🔐 Permissions

To use the reload command of the plugin, a player must have the `strictcraft.reload` permission node.  
Use a permissions plugin such as **LuckPerms** to assign roles. There is also the permission `strictcraft.bypass` that allows the player to bypass all plugin restrictions; this permission should only be assigned to trusted users such as staff or administrators, as it grants immunity from command blocking, gamemode enforcement, and any other protections enforced by StrictCraft.

Example with LuckPerms:

/lp user RickPerix permission set strictcraft.reload true

/lp user RickPerix permission set strictcraft.bypass true

---

## 💬 In-Game Feedback

StrictCraft sends quiet status messages when enforcing survival mode or blocking commands.  
If a player attempts a blocked action, they’ll receive a concise warning message.

---

## 🧪 Example Usage

Want to reload after changing `config.yml`?

/strictcraftreload

---

## 🚀 Designed for Admins

StrictCraft isn’t overloaded with commands.  
Just the essentials fast, predictable and built for control.

---

Minimal commands. Maximum protection.