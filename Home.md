# CliScrollMenu

CliScrollMenu is a PowerShell module for menus in the console. You describe a menu and its items in a script. The module draws it, handles the keys and runs the item the user picks. A menu scrolls when it has more items than fit in the window, and an item can open another menu.

It is a fork of [torgro/cliMenu](https://github.com/torgro/cliMenu) and is published on the [PowerShell Gallery](https://www.powershellgallery.com/packages/CliScrollMenu). It needs Windows PowerShell 5.1 or PowerShell 7.

## Pages

- [User guide](User-Guide): how to build menus with it
- [Command reference](Command-Reference): every command with its parameters
- [How it works](How-It-Works): what the module does while a menu is on screen
- [Building and publishing](Building-and-publishing): running the tests and making a release

## A first menu

```powershell
Install-Module -Name CliScrollMenu

New-Menu -Name Main -DisplayName "Main Menu" | Out-Null

New-MenuItem -Name Hello -DisplayName "Say hello" -MenuName Main -DisableConfirm -Action {
    "Hello, world!"
} | Out-Null
Add-BuiltInMenuItem -MenuName Main -Item Exit

Show-SubMenu -MenuName Main
```

This shows a menu with two items. Pick the first one and `DONE=>[Hello, world!]` appears under the menu. Pick `Exit` and the script carries on after `Show-SubMenu`.
