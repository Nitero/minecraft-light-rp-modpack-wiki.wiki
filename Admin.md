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
/yawp local minecraft:overworld parkour add flags enderpearl-to enderpearl-from use-items use-elytra no-flight use-portal-players place-blocks break-blocks place-fluids scoop-fluids use-blocks use-entities exec-command set-spawn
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