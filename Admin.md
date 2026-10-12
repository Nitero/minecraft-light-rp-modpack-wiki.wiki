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
FTB QUEST + CUSTOMNPC DIALOGUE WORKFLOW

1. Build the quest line in FTB Quests
- Put it in the correct chapter.
- Use one quest per stage all with the same name but different number: "Quest Name 1", "Quest Name 2", etc.
- Give each task a short description. Use a Custom task for talking to an NPC.
- Make every stage depend on the previous stage.
- Add rewards to the final stage and copy each quest ID.

2. Build the dialogue in CustomNPCs
- Global -> Dialogues -> create a category for the quest line.
- Create one dialogue for each NPC-related stage.
- Edit dialogue:
- - Availability options -> Select FTB Quest -> paste its ID -> Active.
- - Dialogue options: Command Block runs a command; Dialogue opens another dialogue; Close ends it.

Dialogue command to complete a talk/custom stage:
ftbquests change_progress @dp complete <quest_id>

Dialogue command to hand in an FTB item task:
customnpcsftbquests submit_items @dp <quest_id>

Optional finished dialogue:
Availability -> Select FTB Quest -> final quest ID -> Completed.

3. Add the dialogue category to the NPC's Dialogue tab.




Example Questline: Help Bob

1.
Quest: Help Bob 1
 - Task type: Custom
 - Task name: Talk to Bob
 - ID: 101

Dialogue: "Can you bring me 3 Appels"
 - availability option: FTB quest: (active) 101
 - dialogue options: No -> close ; Yes -> Command Block: "ftbquests change_progress @dp complete 101"

2.
Quest: Help Bob 2
- Task type: Item
 - Task name: Bring Bob 5 apples
 - ID: 102

Dialogue: "Do you have my apples?"
 - availability option: FTB quest: (active) 102
 - dialogue options: No -> close ; Yes -> Command Block: "customnpcsftbquests submit_items @dp 102"

3.
Quest: Help Bob 3
 - Task type: Custom
 - Task name: Talk to bob again
 - ID: 103
 - Reward: 2x Gold Coin

Dialogue: "Thanks for the apples"
 - availability option: FTB quest: (active) 103
 - dialogue options: No Problem -> Command Block: "ftbquests change_progress @dp complete 103"