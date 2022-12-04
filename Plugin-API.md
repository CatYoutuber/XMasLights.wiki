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
         return new ILightsEffect[] { new Effect1() };
      }

      public string GetPlugInDescription() {
         return "Тест Еффектс Плагин дескрипшын";
      }

      public string GetPlugInName() {
         return "Тест Еффектс Плагин бай КетЮтубер";
      }
   }
}
```

`Effect1` is an effect
Example effect code:
```
using System;
using System.Drawing;
using XMasLights;
using XMasLights.PlugInSystem;

namespace TestEffects
{
	class Effect1 : ILightsEffect
	{
		public void FillColors(Color[] arr, int nLights)
		{
			Color[] cls = { Color.Red, Color.Lime, Color.Blue, Color.Aqua, Color.Yellow, Color.Magenta };
			for(int i = 0; i < nLights; i++)
				arr[i] = cls[(Environment.TickCount / 500) % 6];
		}

		public string GetDescription()
		{
			return "Дескрипшин";
		}

		public string GetName()
		{
			return "Нейм";
		}

		public int GetRequiredFrameRate()
		{
			return 10;
		}
	}
}
```