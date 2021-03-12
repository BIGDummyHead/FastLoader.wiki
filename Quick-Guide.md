## Making your first mod

```csharp

using FastandLow.Modding;
using static FastandLow.Modding.Utilities.Logging;
using static UnityEngine.Object;
using UnityEngine;

namespace MyMod
{
       public class BasicMod : Mod
       {
            public static GameObject userMod { get; private set; }
                                   
            //called when the mod is loaded
            public override Load(ModInfo info)
            {
                 //log the Author's name
                 Log(info.Author);

                 userMod = new GameObject("myCustomMod").AddComponent<CustomUserMod>().gameObject;
                 //if we subscribe to an event we must unsubscribe from the UnLoad
            }
                                   
            //called when a mod is reloaded
            public override UnLoad()
            {
                //everything in this should do the opposite of Load above
                Destroy(userMod);
                //unsubscibe things here
            }
        }

        public class CustomUserMod : MonoBehaviour 
        {
           //called when the gameobject is started
           private void Start(){}
                                   
           //called when the gameobject is updated(every frame)
           private void Update(){}
        }
   
}
```

### Making a .mod File

```json
{
	"name" : "Speech Arrest",
	"auth" : "BIGDummyHead",
	"desc" : "Use your voice to get more immersed in game!",
	"ver" : "1.0.0.0",
	"load" : true
}
```

### Using Settings

```csharp

using FastandLow.Modding;
using FastandLow.Modding.Serialization;
using System.IO;

namespace FastModding
{
    public class SettingsMod : Mod
    {
        public float power;
        public override void Load(ModInfo info)
        {
            power = Settings.GetValue<float>(Path.Combine(info.Directory, "settings.json"));
            base.Load(info);
        }
    }
}

```

### settings.json

```json
{
  "power" : 1.5
}
```
