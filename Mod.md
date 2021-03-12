## (Class - Public - Abstract - Non-Static)

This class serves as a base class for any mod and has two different virtual methods

The methods are as follow 
* Load(ModInfo info)
* UnLoad()

### Load([ModInfo](https://github.com/BIGDummyHead/FastLoader/wiki/Mod-Info) info)

This Method Is Called When Mods are First Being Loaded Into The Game and Called Once when Mods are Reloaded
This Method Also Provides Info from modName.info file

### UnLoad()
This Method Is Called When Mods are Reloaded and should server as undoing anything that the Load(ModInfo) method has done