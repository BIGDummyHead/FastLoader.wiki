## (Class - Internal/Private/Public)

The Boot class is invoked and is responsible for the Invocation of Mods 

Public Properties:

* LoadedMods - Have mods been loaded?
* ModsFolder - Path To GameFolder\Mods

Internal Properties/Fields:

* assembliesLoaded(Dictionary<string, Assembly>) - Contains a String Key based to assembly of all the Assemblies that have been loaded at runtime
* _loadedMods - Backer For LoadedMods
* loader(ModLoader) - The Mod Loader in use

Internal/Private Methods:

* StartMods - Invoked by the Game
* ReloadMods - Reloads all Mods that have been loaded - Uses ModLoader.ReloadMods()
* NotifyUser(int number) - Notifies the user how many mods have been loaded into the game