# HelpGUI

## overview

**HelpGUI** is a lightweight, fully configurable Minecraft Paper plugin that replaces the default **`/help`** command with a clickable gui.  
players can view server commands in a clean menu and run them instantly by clicking items.

built for **paper 1.21.11** using **java 21**.

---

## features

- replaces `/help` with a modern gui
- fully configurable via `config.yml`
- click items to execute commands as the player
- optional auto-close per item
- reload configuration without restarting
- permission based access
- no dependencies required

---

## compatibility

- **minecraft:** paper 1.21.11
- **java:** java 21
- **api-version:** 1.21

---

## commands

| command | description | permission |
| --- | --- | --- |
| `/help` | opens the help gui | `helpgui.use` |
| `/helpgui reload` | reloads the config | `helpgui.reload` |

---

## permissions

| permission | description | default |
| --- | --- | --- |
| `helpgui.use` | allows opening the help gui | true |
| `helpgui.reload` | allows reloading the config | op |

---

## configuration

all gui settings are controlled from `config.yml`.

### gui layout

```yml
gui:
  title: "&cHelp GUI"
  rows: 3
  items:
    lands:
      slot: 13
      material: "BOOK"
      amount: 1
      name: "&dLANDS"
      lore:
        - "&5protect area with lands"
        - "&7/lands create - create land"
        - "&7/land claim - claim chunk"
        - "&7/land menu - GUI LAND"
        - "&7/land info - info about land"
        - "&7/land trust - add member to land"
      command: "lands"
      close: false
    spawn:
      slot: 11
      material: "COMPASS"
      amount: 1
      name: "&aSpawn"
      lore:
        - "&7Return to spawn."
      command: "spawn"
      close: true
    rules:
      slot: 15
      material: "PAPER"
      amount: 1
      name: "&eRules"
      lore:
        - "&7Read the server rules."
      command: "rules"
      close: false 
```

### item keys

- **slot** – inventory slot (0–53)
- **material** – spigot material enum name
- **amount** – item stack size
- **name** – item display name
- **lore** – item description list
- **command** – command executed as the player
- **close** – closes gui after click (`true` / `false`)

---

## use cases

- beginner friendly command discovery
- replacing long `/help` chat spam
- hub and survival servers
- custom servers with many plugins

---

## support

if you encounter issues:

- verify **paper 1.21-1.21.11** is running
- check the console for **configuration errors**
- validate material names and slots
- reload using **`/helpgui reload`**
- open an issue [text](https://github.com/Controlbro/HelpGUI/issues)
