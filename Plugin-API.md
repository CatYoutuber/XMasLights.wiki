# Creating Plugin

You can create your own plugins with custom effects for **XmasLights**.

To create plugin create empty .NET Framework project in your IDE and add link to library `PlugInSystem.dll`.

Then create `class` that inherit interface `IEffectCollection`

Example of plugin code:
```
using System;
using XMasLights.PlugInSystem;

namespace TestEffects
{
   class TestEffects : IEffectCollection
   {
      public ILightsEffect[] GetEffects() {
         return new ILightsEffect[] { new Effect1() }; //Effect collection
      }

      public string GetPlugInDescription() {
         return "Plugin Description";
      }

      public string GetPlugInName() {
         return "Plugin Name";
      }

      public string HasWebsite() {
         return true;
      }
      public string GetPlugInWebsite() {
         return "http://webisite.com";
      }
   }
}
```

`Effect1` is a class that inherits `ILightsEffect`\
Example effect code:
```
using System;
using System.Drawing;
using XMasLights.PlugInSystem;

namespace TestEffects
{
   class Effect1 : ILightsEffect
   {
      public void FillColors(Color[] arr, int nLights) {
         for(int i = 0; i < nLights; i++)
            arr[i] = Color.White; //Enables all lights
      }

      public string GetDescription() {
         return "Effect Description";
      }

      public string GetName() {
         return "Effect Name";
      }

      public int GetRequiredFrameRate() {
         return 10; //Update Rate (in frames per second(FPS))
      }
   }
}
```

Now compile it and put your plugin into _plugins_ folder in app root directory.
Don't forget to put `PlugInSystem.dll` and all libs used by your plugin in the _plugins_ folder.