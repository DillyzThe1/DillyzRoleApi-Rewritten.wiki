# Code Samples
## Summary
This is a page in which you can find examples of custom Code Samples made to recreate certain aspects or functions.<br>
Have fun.

## Vanilla Kill Button
*Note: This will not work unless you have an [embedded resource](https://i.stack.imgur.com/T6bva.png) of [kill.png](https://github.com/DillyzThe1/DillyzRoleApi-Rewritten/blob/main/Assets/kill.png) and replace the asset directory with one output by the game console saying your embedded resource's path.*<br>
[[Explanation]](https://github.com/DillyzThe1/DillyzRoleApi-Rewritten/wiki/Class:-DillyzUtil#addbutton)
```cs
DillyzUtil.addButton(System.Reflection.Assembly.GetExecutingAssembly(), "Kill Button", "ExampleRolePackage.kill.png", -1f, true, new string[] { "Impostor", "ShapeShifter" }, new string[] { "Impostor", "ShapeShifter" }, delegate(KillButtonCustomData button, bool success) {
    if (!success)
        return;

    DillyzUtil.RpcCommitAssassination(PlayerControl.LocalPlayer, button.killButton.currentTarget);
});
```