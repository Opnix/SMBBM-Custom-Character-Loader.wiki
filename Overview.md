## Overview

**This project is still in early development.**

A mod for Super Monkey Ball: Banana Mania. This mod adds the ability to add custom characters into the game by importing asset bundles.

The example character's 3d model and animations are from [Wardd's knuckles VR-Chat model (.fbx)](https://sketchfab.com/3d-models/ugandan-knuckles-d6d71193eaf7498e81d84ec10eb2b576). I have no clue how to animate so I'm grateful this model is free (:

### Requirements
* [Banana Mod Manager](https://github.com/MorsGames/BananaModManager)

### Installing
* [Download the latest Custom Character Loader](https://github.com/Opnix/SMBBM-Custom-Character-Loader/releases)
* Extract the mod into your mods folder `./smbbm/mods`
![image](https://user-images.githubusercontent.com/94324518/201496466-89e1ead0-9678-4f94-877c-5af5ccd2c567.png)
* Disable SpeedRun Mode in the Banana Mod Manager Settings
* Activate it in Banana Mod Manager

### Adding Characters
* All custom character files should be placed inside the `Characters` folder within the `./smbbm/mods/CustomCharacterLoader` mod folder
![image](https://user-images.githubusercontent.com/94324518/201496642-6b3bc6ce-01e9-4700-924c-7f1675a2d2a8.png)

* Each custom character comes with 2 files. These files must have the same name.               
![image](https://user-images.githubusercontent.com/94324518/201497233-7bccf77a-4c7f-4f48-abb2-a0ab7be9d934.png)
  * An Asset Bundle: contains all the unity character stuff
  * A Json File: contains the display name of the custom character             
![image](https://user-images.githubusercontent.com/94324518/201496956-16d1345f-8162-47f2-84ef-3c9793057356.png)