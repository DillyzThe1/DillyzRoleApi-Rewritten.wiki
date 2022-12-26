*Warning: Lack of proper links!*

*Warning: This tutorial was written for a Windows 10 user who has among us on Steam! You'll be able to mod with other desktop builds, but I may need testing done from volunteers!*

# The Basics
## Summary
In this tutorial you will create a .NET class library containing a custom made Jester, Sheriff, & Detective role.

Yes, this is going to be a total recreation of the `ClassicRolePackage.dll` found in your installed [`DillyzRoleApi_2.x.x_BepInExBundle.zip`](https://github.com/DillyzThe1/DillyzRoleApi-Rewritten/releases/download/2.0.0/DillyzRoleApi_2.0.0_BepInExBundle.zip)'s plugins.

## Requirements
You will need the following to modify the game using this API:
- Windows 10 or 11 Computer (Maybe Mac or Linux if you can get it to work, but tell me that it does)
- Visual Studio 2022 (Community)
- A desktop copy of Among Us, preferrably on Steam.
- .NET Visual Studio libraries
- Your favorite search engine

## Preparations
Alright, in order to prepare Among Us to be modded, you first need to load my mod into the game with bepinex.

Find the installation folder of Among Us, then duplicate and name it something like `Among Us - DRAPI Modding`.

Head over to the Releases tab and download [`DillyzRoleApi_2.x.x_BepInExBundle.zip`](https://github.com/DillyzThe1/DillyzRoleApi-Rewritten/releases/download/2.0.0/DillyzRoleApi_2.0.0_BepInExBundle.zip). Once you've done that, you must extract the ZIP and put the files inside of the clone of your Among Us install.

Boot up the game for the first time.

Locate the `BepInEx/plugins` folder now in the game and locate my `ClassicRolePackage.dll`. You should either remove it or store it elsewhere, as it will get in the way of what we're doing.

## S1 - Setup
#### Create Project
First off, open VS2022 and hit `Create a new project`.<br>
Now you need to create a Class Library, however...<br>
![how to save an hour of your life](https://github.com/DillyzThe1/DillyzRoleApi-Rewritten/raw/main/docs/assets/classlibs.png)<br>
<br>
Now, replacing any instance of `ExampleRolePackage`'s `Example` part with your own name from here on, create the Class Library with the following arguments:<br>
![Example Role Package - Don't place in same dir - .Net 4.8](https://github.com/DillyzThe1/DillyzRoleApi-Rewritten/raw/main/docs/assets/makeclasslibs.png)<br>

#### Import References
Great, now we have a small C# class library to develop.<br>
Begin by right clicking references, hitting `Add Reference`, & locating your Among Us game's cloned folder.<br>
In this cloned folder, import everything from `BepInEx/core` & `BepInEx/unhollowed`, then import my dll from the `BepInEx/plugins` folder.<br>
Now you should be able to see the references pop up!<br>
![libs](https://github.com/DillyzThe1/DillyzRoleApi-Rewritten/raw/main/docs/assets/imported-libs.png)<br>
<br>
([click here](https://github.com/DillyzThe1/DillyzRoleApi-Rewritten/blob/main/docs/list%20of%20imported%20libraries.txt) for an entire list of imported libs)

#### ExampleRPMain Setup
First, type `using HarmonyLib;` at the top of your file, alongside `using BepInEx;`,`using BepInEx.IL2CPP;`, & `using DillyzRoleApi_Rewritten;`.<br>
After that, got to the line `public class ExampleRPMain` and type ` : BasePlugin` after such. This extends a basic BepInEx plugin.<br>
<br>
Inside of your class, type `public override void Load() {}` and hit enter twice between the curly brackets.<br>
Now above your `public class ExampleRPMain : BasePlugin` line, type both `[BepInPlugin("com.github.exampleperson.dillyzrolepackages.example", "ExampleRolePackage","1.0.0")]` and `[BepInDependency(DillyzRoleApiMain.MOD_ID)]`<br>
Replace the `exampleperson` part with your username, then replace `example` with your own text.<br>
<br>
Above your Load() function, place `public Harmony harmony = new Harmony("yourpackage");`, replacing `yourpackage` with the package we used before.<br>
In the load function, you now want to call `harmony.PatchAll();`, then drop down a line and type `Log.LogInfo("The role package has loaded!");`<br>
<br>
Code if you're stuck:
```cs
using BepInEx;
using BepInEx.IL2CPP;
using DillyzRoleApi_Rewritten;
using HarmonyLib;

namespace ExampleRolePackage
{
    [BepInPlugin("com.github.exampleperson.dillyzrolepackages.example", "ExampleRolePackage", "1.0.0")]
    [BepInDependency(DillyzRoleApiMain.MOD_ID)]
    public class ExampleRPMain : BasePlugin
    {
        public Harmony harmony = new Harmony("com.github.exampleperson.dillyzrolepackages.example");
        public override void Load()
        {
            harmony.PatchAll();
            Log.LogInfo("The role package has loaded!");
        }
    }
}
```
Now hit `Build > Build Solution` at the top of your screen to check if it compiles!

#### Among Us Auto-Launching
Make sure you have an environment variable set as `AmongUsModDir` pointing to your Among Us Directory.<br>
[[Windows]](https://docs.oracle.com/en/database/oracle/machine-learning/oml4r/1.5.1/oread/creating-and-modifying-environment-variables-on-windows.html) 
[[Linux]](https://www.google.com/search?q=Set+environment+variable+Linux+terminal) 
[[Mac]](https://apple.stackexchange.com/questions/106778/how-do-i-set-environment-variables-on-os-x)<br>
![environment variables](https://github.com/DillyzThe1/DillyzRoleApi-Rewritten/raw/main/docs/assets/envar.png)<br>
<br>
Right click your csproj in Visual Studio and hit `Alt + Enter` (alternatively, hit `Properties` at the bottom of the dropdown).<br>
Click on `Build Events` and navigate to `Post-build event command line`.<br>
Paste the following code into the prompt:<br>
```batch
xcopy ".\$(AssemblyName).dll" "%AmongUsModDir%\BepInEx\plugins\" /y
start "Among Us" "%AmongUsModDir%/Among Us.exe"
```
Restart Visual Studio 2022.<br>
Build your mod again and the game should open!

#### Enabling Console
In order to verify that your mod is loading, we may need to check a console.<br>
Navigate to your Among Us clone's folder and go to `BepInEx/config`.<br>
Open `BepInEx.cfg` in a text editor and enable the console. Typically, this should be on line 85.<br>
<br>
Build your mod's solution again & check the opened console for `[Info   :ExampleRolePackage] The role package has loaded!`.<br>
If your mod failed to load, it should cause an error. Otherwise, it isn't in the plugins folder.<br>
*NOTE: If your mod is built and Among US fails to open, add a single space in a C# file and build solution again.*