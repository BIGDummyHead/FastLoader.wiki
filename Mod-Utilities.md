## (Public - Static)

The Mod Utilities class has many methods and properties to help the end-user be successful with creating their mods. It makes sure that the user is able to get mods done faster without having to create their own methods each time for these

Public Methods:

Misc.
________________________
* ReloadMods() - Reloads all mods that have been loaded - Bootstrap.Boot.ReloadMods() - Bootstrap.ModLoader.ReloadMods()[Non-Static]
* CallForArrest(Transform caller, float range) - Calls for all enemy and civilian arrest in a certain radius of a transform("_caller_")
* Kill(civilianHP civilian) - Kills a Civilian with no check for how they died


Audio
________________________
* RegisterAudio(string fileName, string fileBaseDir, string customName = null) - Registers an Audio Clip for Later Use
* GetAudio(string name) - Get an AUDIOCLIP from registered audio clips
* GetAudio(string name, Action<AudioClip> onLoad) - Gets an Audio clip and invokes a delegate(AudioClip)
* GetAudioType(string filePath) - Returns an AudioType


Assets
________________________
* RegisterBundle(string fileName, string fileBaseDir, string customName = null) - Registers an Asset for Later Use
* GetBundle(string name, Action<AssetBundle> onLoad) - Gets an Asset and invokes a delegate(AssetBundle)
* GetBundle<T>(string name, bool instantiate = false) where T : UnityEngine.Object - Gets an Object from a registered assetbundle
* GetBundle(string name, bool instantiate = true) - Returns a Gameobject from a Registered AssetBundle


Textures
________________________
* RegisterTexture(string fileName, string fileBaseDir, int width = 500, int height = 500, string customName = null) - Register an Image as a Texture
* GetTexture(string name) - Returns a Registered Texture

____________________

Public Properties:

* Enemies - An Array of Enemies
* Player - Instance of the FPS Player
* VRPlayer - Instance of the VR Player
* LocalActivate - a Boolean to see if both the VR/Fps are active and playing
____________________
Public Events:

The events here use the EventHandlers which can be found [**here**](https://github.com/BIGDummyHead/FastLoader/wiki/ModEventHandlers)


Enemy
________________________
* BeforeEnemyDie
* OnEnemyDie
* OnEnemyDamaged
* BeforeEnemySpawn
* OnEnemySpawn


Civilian
________________________
* BeforeCivilianDie
* OnCivilianDie
* OnCivilianDamaged
* BeforeCivilianSpawn
* OnCivilianSpawn


Player
________________________
* OnFPSPlayerSpawn
* OnVRPlayerSpawn
* OnVRPlayerDie
* OnFPSPlayerDie
* OnFpsPlayerDamage
* OnVRPlayerDamage