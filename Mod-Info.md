# ModInfo
## (Struct - Public)

This structure serves as data for when a Mod is loaded, this structure is used to invoke Load(ModInfo) method

See More About The [Mod](https://github.com/BIGDummyHead/FastLoader/wiki/Mod) Type

Properties:

* **Name** - Serialized JsonName ("name")
* **Author** - Serialized JsonName ("auth")
* **Description** - Serialized JsonName ("desc")
* **Version** - Serialized JsonName ("ver")
* **Load** - Serialized JsonName ("load")

* None - Static - Returns an empty complete Structure

Methods:

* Compare(ModInfo info, bool compareDir = false) - Compares another ModInfo to this current ModInfo instance

