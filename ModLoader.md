## (Public - Sealed)

Does what it says, invokes mods

Contains two nested structs:

1. Data - Data on a mod that will be loaded
2. LoadedMod - Data on a mod that is loaded

Important Info:

* Mods - IEnumerable<Data> - This yields a complete list of Mods that can be loaded
* ReloadMods() - Reloads all Mods - Invoke UnLoad then Load(ModInfo)
* LoadMods() - Int - Loads all mods and returns an Integer of how many mods have been invoked
* GetMod(string baseDir) - ModInfo - Searches for a .mod file inside of your Mod Folder - Returns ModInfo.None if there is none or is not readable by Json