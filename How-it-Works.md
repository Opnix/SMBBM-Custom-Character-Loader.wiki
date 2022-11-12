## Contents
[Game States](https://github.com/Opnix/SMBBM-Custom-Character-Loader/wiki/How-it-Works#game-states)

## Game States
The mod functions by performing specific tasks depending on the current unity scene.
<img width="740" alt="image" src="https://user-images.githubusercontent.com/94324518/172409692-f1f3e744-52c6-4f51-a503-a1c468722483.png">

* **Title:**
     * Load all custom character asset bundles from the characters folder.
* **Main Menu**
     * Create a `SelMgCharaItemData` object for each custom character. This object is a character cell for the main game character select screen.
* **Character Select**
     * Constantly update the modded character pictures so they won't revert to Aiai (Base monkey used for custom characters).
     * Update the name banner if the player is selecting a modded character.
     * Once the player has selected their character, check if its a modded character and if so prepare to load in that character.
* **Main Game**
     * Make the Aiai model invisible once its loaded (Base monkey for all custom characters is Aiai)
     * Load in the modded character in its place.