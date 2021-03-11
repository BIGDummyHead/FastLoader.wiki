# Bootstrap 

There is 3 different Classes inside of the Bootstrap namespaces along with different structs. 
The three classes are as follows
* Boot
* ConsoleLoader
* ModLoader

## Boot
The Boot is the class accessed when the game is launched, the boot is completely internalized and private, while the Boot does not actually control anything with the mods we will later go into this. If you are interested in more about this class view it here [Boot Class](https://github.com/BIGDummyHead/FastLoader/blob/master/FastLoader/Bootstrap/Boot.cs)

## Mod Loader
The Mod Loader class does exactly as specified. Everything in this class is private and internal, this class is also sealed. To point something else out this class is not static and is initialized with a string path. This path points to the Mods folder in the game, this class is different from the Boot class and actually loads the mods and invokes the mods. 
The methods, properties, and structs inside this class are as follow

Structures:
* Data - Struct - Contains data about a mod before it is loaded, Please see the Mod Property below
* LoadedMod - Struct - Created when a mod is sucessfully loaded and then proceeds to be added to the ModsLoaded List

Properties:
* Mods - Returns and IEnumerable<Data> and reports all the possible mods that can be loaded but are not guaranteed to be loaded

Methods:
* GetMod(string baseDir) - Returns a ModInfo file for invoking the Mod.LoadMod(ModInfo info) method
* LoadMods() - Returns an Int of the number of mods loaded after completion
* ReloadMods() - UnLoads and then Reloads all mods in the ModsLoaded list

See more here: [Mod Loader Class](https://github.com/BIGDummyHead/FastLoader/blob/master/FastLoader/Bootstrap/ModLoader.cs)

## Console Loader

To finish this page off let's talk about the ConsoleLoader. The ConsoleLoader can open a Console end log messages easily for you, now this class is invoked if you have the console.info enabled in your Game directory. A Modder can invoke this class if needed since it is all public and static. Note if the Console is already open this means that it will just bring the Console to the front of all screens. You can use this to notify the user of something important or even your self if you have one monitor

The class methods are self explanatory so have at it
[Console Loader Class](https://github.com/BIGDummyHead/FastLoader/blob/master/FastLoader/Bootstrap/ConsoleLoader.cs)
