# Plugin API

You can create your own plugins with custom effects for **XmasLights**.

To create plugin create empty .NET Framework project in your IDE and add link to library `PlugInSystem.dll`.

Then create `class` that inherit interface `IEffectCollection`

Example of plugin code:
`
using System;
using XMasLights;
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
`