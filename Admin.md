## Packwiz
setup
1. clone repo https://github.com/John1740/packwiz_modpack at `C:\repo\location\`
2. make new clean neoforge 21.1.250 instance with about 8 GB ram
3. in minecraft folder do `C:\repo\location\update-pack-here.cmd`

add mod
````
.\.tools\packwiz-download\packwiz.exe modrinth add <project>
````

update mod
````
.\.tools\packwiz-download\packwiz.exe update <project>
````

## Chunk protection
https://z0rdak.github.io/yawp-docs/docs/intro

https://chatgpt.com/share/6ac13db9-5918-83eb-99f3-7b984786e682
#### Parkour Example
```
/yawp create parkour Cuboid -50 60 -50 50 90 50
```
```
/yawp local minecraft:overworld spawn area expand Cuboid
```
```
/yawp local minecraft:overworld parkour add flags enderpearl-to enderpearl-from use-items use-elytra no-flight use-portal-players place-blocks break-blocks place-fluids scoop-fluids use-blocks use-entities spawning-all
```
## Worldedit
to fill an area:
````
//set air
````

## Forgematica
- item: wooden stick
- open mod config -> set hotkeys: `open GUI main menu` & `execute operation`

copy/paste:
- ctrl + scroll wheel to change mode
- go to area selection mode
- save schematic
- load schematic
- go to paste schematic mode
- use `execute operation`

## Creating Quests
# FTB Quest + CustomNPC Dialogue Workflow

## 1. Build the Quest Line in FTB Quests

- Put the quest line in the correct chapter.
- Use **one quest per stage**, all with the same base name and a different number:
  - `Quest Name 1`
  - `Quest Name 2`
  - `Quest Name 3`
- Give each task a short description.
- Use a **Custom task** for stages where the player needs to talk to an NPC.
- Make every stage depend on the previous stage.
- Add rewards to the final stage.
- Copy the **Quest ID** for each stage.

---

## 2. Build the Dialogue in CustomNPCs

Go to:

**Global → Dialogues → Create Category**

Create one category for the entire quest line, then create one dialogue for each NPC-related stage.

### Dialogue Availability

Go to:

**Availability Options → Select FTB Quest**

Then:

1. Paste the Quest ID.
2. Set the quest state to **Active**.

### Dialogue Options

Available option types:

- **Command Block** — runs a command.
- **Dialogue** — opens another dialogue.
- **Close** — closes the dialogue.

### Complete a Talk / Custom Task

```mcfunction
ftbquests change_progress @dp complete <quest_id>
```

### Submit an FTB Item Task

```mcfunction
customnpcsftbquests submit_items @dp <quest_id>
```

### Optional: Finished Dialogue

To show a dialogue after the entire quest line is complete:

**Availability → Select FTB Quest → Final Quest ID → Completed**

---

## 3. Assign the Dialogue to the NPC

Open the NPC's **Dialogue** tab and add the dialogue category you created.

---

# Example Quest Line: Help Bob

## Stage 1 — Help Bob 1

**Quest**
- **Task Type:** Custom
- **Task Name:** Talk to Bob
- **Quest ID:** `101`

**Dialogue**

> Can you bring me 3 apples?

**Availability**
- FTB Quest `101`
- State: **Active**

**Options**
- **No** → Close
- **Yes** → Command Block:

```mcfunction
ftbquests change_progress @dp complete 101
```

---

## Stage 2 — Help Bob 2

**Quest**
- **Task Type:** Item
- **Task Name:** Bring Bob 5 apples
- **Quest ID:** `102`

**Dialogue**

> Do you have my apples?

**Availability**
- FTB Quest `102`
- State: **Active**

**Options**
- **No** → Close
- **Yes** → Command Block:

```mcfunction
customnpcsftbquests submit_items @dp 102
```

---

## Stage 3 — Help Bob 3

**Quest**
- **Task Type:** Custom
- **Task Name:** Talk to Bob again
- **Quest ID:** `103`
- **Reward:** 2× Gold Coin

**Dialogue**

> Thanks for the apples.

**Availability**
- FTB Quest `103`
- State: **Active**

**Options**
- **No Problem** → Command Block:

```mcfunction
ftbquests change_progress @dp complete 103
```