## Contents
[Setup Unity Project](#setup-unity-project)                                                     
[Creating An Asset Bundle](#creating-an-asset-bundle)


## Setup Unity Project
1. Download and Install [Unity Hub](https://unity.com/)

2. Download the `CustomCharacter_AssetTools.zip` from latest release of [Custom_Character_Loader](https://github.com/Opnix/SMBBM-Custom-Character-Loader/releases)
![image](https://user-images.githubusercontent.com/94324518/201495432-432ec929-3ddb-40e2-b4dd-cde5e335d35c.png)

3. Create and open a new 3D Project in Unity
![image](https://user-images.githubusercontent.com/94324518/201495220-3de73ed9-866d-48cf-b054-d511bed2be89.png)

4. Extract `CustomCharacter_AssetTools.zip` then open the `CharacterCreationTools.unitypackage`
![image](https://user-images.githubusercontent.com/94324518/201495774-08fe6373-9595-4d6c-9cd8-866a68a5ebcc.png)

5. Import everything from the unity package into your project                               
![image](https://user-images.githubusercontent.com/94324518/201495889-ce16c0d8-818c-4ce8-928f-0cf6dc0cd4bf.png)

6. Install the [Asset Bundle Browser Tool](https://docs.unity3d.com/Manual/AssetBundles-Browser.html) to your project via package manager        
(If the git URL isn't working, you can download it from their [GitHub](https://github.com/Unity-Technologies/AssetBundles-Browser/releases) then `add the package from disk` to install it)

## Parts of an Asset Bundle
A character's asset bundle is made up of a few key parts (Please blame VR-chat for knuckles. It was the most compatible unity thing I could find with animations)
* **character.prefab:** A prefab containing the character game object that the player will be controlling in-game                                
_The Prefab Must Be Named `character.prefab`, but the names of anything inside the prefab doesn't matter_
![image](https://user-images.githubusercontent.com/94324518/201502129-b36ed041-c276-4295-9ef5-7bc80ec8a985.png)
   * Skinned Mesh Renderer:
   * Material: 
   * Animator: 
* **
