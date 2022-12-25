*Warning: This document is unfinished and may lead to problems! Please wait until 4pm CST to check back again, or you may get lost!*

*Warning: Lack of proper links!*

*Warning: This tutorial was written for a Windows 10 user who has among us on Steam! You'll be able to mod with other desktop builds, but I may need testing done from volunteers!*

# The Basics
## Summary
In this tutorial you will create a .NET class library containing a custom made Jester, Sheriff, & Detective role.

Yes, this is going to be a total recreation of the `ClassicRolePackage.dll` found in your installed [[`DillyzRoleApi_2.x.x_BepInExBundle.zip`](https://github.com/DillyzThe1/DillyzRoleApi-Rewritten/releases/download/2.0.0/DillyzRoleApi_2.0.0_BepInExBundle.zip)'s plugins.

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

## S1 - Loading In
*Note to self: Complete Later.*