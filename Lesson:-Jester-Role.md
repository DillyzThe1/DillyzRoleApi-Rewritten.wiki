*Warning: This document is unfinished! Abrupt endings may occur.*

*Warning: This tutorial was written for a Windows 10 user who has among us on Steam! You'll be able to mod with other desktop builds, but I may need testing done from volunteers!*

# Lesson - Jester
## Summary
In this lesson, you will learn how to make a high quality recreation of the Jester role in Among Us using DillyzRoleApi.<br>
To begin, first make sure you've read and followed [the basic setup instructions](https://github.com/DillyzThe1/DillyzRoleApi-Rewritten/wiki/The-Basics) to get your mod started.

## Creating The Jester Role
First, we need to create role to load it. **_<sub><sup><s>(no, really?!)</s></sup></sub>_**<br>
We should look at the [`DillyzUtil`](https://github.com/DillyzThe1/DillyzRoleApi-Rewritten/wiki/Class:-DillyzUtil) class, which contains a lot of useful functionality.<br>
What we need is the function `DillyzUtil.createRole(String name, String subtext, bool nameColor, bool nameColorPublic, Color32 roleColor, bool canSeeTeam, CustomRoleSide side, VentPrivilege ventPrivilege, bool canKill, bool showEjectText)`, which will automatically inject the role for us and make it compatible with other DillyzRoleApi roles.<br>

First, let's add an empty call 2 lines below `Log.LogInfo("The role package has loaded!");`.<br>
```cs
DillyzUtil.createRole(); // this is gonna error until we put arguments.
```
Now, we need some arguments.<br>
The first two arguments are as follows: `String name` & `String subtext`.<br>
I will choose the name `"Jester"`, followed by the description `"Get voted out to win."`.
```cs
DillyzUtil.createRole("Jester", "Get voted out to win."); // this is gonna error until we put all of the arguments.
```
Great! Now we just need to select the next two options: `bool nameColor` & `bool nameColorPublic`.<br>
I want the Jester's name color to change on the UI from white to purple, but I only want the jester to see it
```cs
DillyzUtil.createRole("Jester", "Get voted out to win.", true, false);
```
Perfect! Now let's make a color.<br>
Before the function call, I'm going to add a Color32 variable called `jesterColor` & I'm going to use it.<br>
The color arguments must be in the order of red, green, blue, & alpha, so I'll pass a purple I made.<br>
Now let's pass it as an argument.
```cs
Color32 jesterColor = new Color32(90, 50, 200, 255);
DillyzUtil.createRole("Jester", "Get voted out to win.", true, false, jesterColor);
```
Now for some team arguments: `bool canSeeTeam` & `CustomRoleSide side`.<br>
`canSeeTeam` means that the team they're on can see each other and know who they are. I'll just set this to false for the reasons below.<br>
<br>
A [`CustomRoleSide`](https://github.com/DillyzThe1/DillyzRoleApi-Rewritten/blob/main/CustomRole.cs#L176) is a custom enum which can be `Impostor`, `Crewmate`, `Independent`, or `LoneWolf`.<br>
Impostor/Crewmate means they work on that side of the ship, while `Independent` means it's it own team while `LoneWolf` is on none with no teammates.<br>
Even if there are multiple Jesters, I do not wish for them to work together. I will use `LoneWolf`.
```cs
Color32 jesterColor = new Color32(90, 50, 200, 255);
DillyzUtil.createRole("Jester", "Get voted out to win.", true, false, jesterColor, false, CustomRoleSide.LoneWolf);
```
We're almost there! Two more abilities, though: `VentPrivilege ventPrivilege` & `bool canKill`.<br>
A [`VentPrivilege`](https://github.com/DillyzThe1/DillyzRoleApi-Rewritten/blob/main/CustomRole.cs#L183) is the access to a vent oneself is allowed.<br>
Currently, the two usable values are `None` & `Impostor`, as `Engineer` is unfinished and causes an error to prevent you from using it.<br>
I do not want my Jester to vent, so I will set it to `None`.<br>
<br>
`bool canKill` is exactly what it sounds like; it means that the role can use the default kill button built into Among Us.<br>
For information on how to recreate the default kill button, there may be a code sample within the `Code Samples` part of your sidebar.<br>
I, however, do not want the Jester to kill, so I will pass `false`.
<br>
Finally, we have another argument called `bool showEjectText`.<br>
When the Jester is ejected, I do actually want it to say `Player was The Jester`, rather than `Player was not The Impostor`, so I will set this to `true`.
```cs
Color32 jesterColor = new Color32(90, 50, 200, 255);
DillyzUtil.createRole("Jester", "Get voted out to win.", true, false, jesterColor, false, CustomRoleSide.LoneWolf, VentPrivilege.None, false, true);
```
You may notice that the grammar is a little off, so here's a fixed variant!<br>
```cs
Color32 jesterColor = new Color32(90, 50, 200, 255);
CustomRole jesterRole = DillyzUtil.createRole("Jester", "Get voted out to win.", true, false, jesterColor, false, CustomRoleSide.LoneWolf, VentPrivilege.None, false, true);
jesterRole.a_or_an = "a";
```
You may now hit `Build` > `Build Solution` and test out your gameplay!

## Making the Jester win
*TODO: Role winning instructions here.*