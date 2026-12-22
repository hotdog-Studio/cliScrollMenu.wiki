# User guide

The sections are in the order you will probably need them. The [command reference](Command-Reference) has the parameters of each command.

## Install

```powershell
Install-Module -Name CliScrollMenu
```

## Menus and items

A menu has a name and a list of items. An item has a label and an action, which is a script block that runs when the user picks the item.

```powershell
New-Menu -Name Main -DisplayName "Main Menu" | Out-Null

New-MenuItem -Name Disk -DisplayName "Show free disk space" -MenuName Main -DisableConfirm -Action {
    $drive = Get-PSDrive -Name C
    "{0:N0} GB free" -f ($drive.Free / 1GB)
} | Out-Null

Add-BuiltInMenuItem -MenuName Main -Item Exit
Show-SubMenu -MenuName Main
```

`Show-SubMenu` keeps the menu on screen. After each action the menu is drawn again with the cursor on the same item, and the script only carries on when the user leaves the menu.

Menu names have to be unique, and so do the item names inside one menu. `New-Menu` and `New-MenuItem` return the object they made, which is why the examples send it to `Out-Null`.

## What an action can do

Whatever the action returns is shown under the menu as `DONE=>[...]`. If the action throws, the menu stays open and shows `ERROR=>[...]` with the message.

One line written with `Write-Host` stays visible under the menu until the next key press. For more output than that, use [`Invoke-MenuCommand`](#running-a-command).

An item asks for confirmation before it runs. Leave that on for anything that deletes or overwrites, and add `-DisableConfirm` to the rest.

The action runs in your script, so it sees your functions and your variables. To change a variable from inside an action, make it a `$script:` or `$global:` one.

## Sub-menus

A sub-menu is another menu that an item opens with `Show-SubMenu`.

```powershell
New-Menu -Name Tools -DisplayName "Tools" | Out-Null

New-MenuItem -Name OpenTools -DisplayName "Tools..." -MenuName Main -DisableConfirm -Action {
    Show-SubMenu -MenuName Tools
} | Out-Null

Add-BuiltInMenuItem -MenuName Tools -Item GoToParent
Add-BuiltInMenuItem -MenuName Tools -Item GoToMainMenu
Add-BuiltInMenuItem -MenuName Tools -Item Exit
```

The built-in items do the moving around:

| Item | What it does |
|---|---|
| `GoToParent` | Back to the menu this one was opened from |
| `GoToMainMenu` | Closes sub-menus until the main menu is on screen |
| `Exit` | Closes every menu, your script carries on |

Esc does the same as `GoToParent`, so a menu without any of these items can still be left.

## Picking from a list

`Show-ListMenu` shows a list once and returns what the user picked. It does not need a menu to be created first.

```powershell
$colour = Show-ListMenu -MenuItems "Red", "Green", "Blue" -MenuName "Pick a colour"

$file = Show-ListMenu -MenuItems (Get-ChildItem -File) -MenuName "Pick a file"
```

To show one text and return another, pass objects with a `DisplayName` and a `Value`:

```powershell
$sizes = @(
    [pscustomobject]@{ DisplayName = "Small (10 GB)";  Value = 10 },
    [pscustomobject]@{ DisplayName = "Large (100 GB)"; Value = 100 }
)
$gb = Show-ListMenu -MenuItems $sizes -MenuName "Disk size"
```

With `-Multi` every entry gets a `[ ]` box. Space ticks it and Enter returns all the ticked entries. Put the call in `@()` if the code after it expects an array, because one ticked entry comes back on its own.

```powershell
$picked = @(Show-ListMenu -MenuItems $sizes -MenuName "Disk sizes" -Multi)
```

Nothing is returned when the user presses Esc.

## Running a command

`Invoke-MenuCommand` runs a command in a terminal that is drawn inside the frame, where the items normally are. The command has a screen and a keyboard in there, so it can ask a question, wait for a key or show a menu of its own.

```powershell
New-MenuItem -Name Ping -DisplayName "Ping the server" -MenuName Main -DisableConfirm -Action {
    Invoke-MenuCommand -Command "ping -n 10 server01" -Title "Ping"
} | Out-Null
```

While the command runs every key goes to the command, also Enter, Esc and the arrows. Two things stay with the menu:

- Shift+Page Up and Shift+Page Down scroll back through what the command printed. Typing anything goes back to where the command is.
- The first Ctrl+C goes to the command. A second one within 2 seconds ends the command and the programs it started. Your script and the menu are left alone.

When the command has ended, what it printed stays on screen until Enter is pressed.

The command runs in a PowerShell process of its own. It does not see the variables and functions of your script, so put what it needs in the command text.

The terminal needs Windows 10 version 1809 or later and a console that understands escape codes. Anywhere else, and with `-NoInput`, the command runs without a keyboard: its output is shown and can be scrolled, one Ctrl+C stops it, and a program that asks for input is told there is none. `-NoInput` is also the quicker way for a command that prints megabytes.

## Keys

| Key | Action |
|---|---|
| Up arrow | Move selection up, from the first item it goes to the last |
| Down arrow | Move selection down, from the last item it goes to the first |
| Left arrow | Page up (half a screen) |
| Right arrow | Page down (half a screen) |
| Page Up / Page Down | Move a whole screen of items |
| Home / End | Jump to the first / last item |
| Enter | Confirm selection |
| Space | Toggle item (multi-select mode only) |
| Esc | Go back without selecting anything |

While `Invoke-MenuCommand` runs a command the keys go to the command. Shift+Page Up and Shift+Page Down scroll, and Ctrl+C twice stops it. Once the command has ended the Up and Down arrows, Page Up / Page Down and Home / End scroll through what it printed, and Enter goes back.

## Look and size

`Set-MenuOption` sets the headings, the border character and the colours. Only the options you pass are changed.

```powershell
Set-MenuOption -Heading "Server tools" -SubHeading "server01" -MenuFillChar "#" -MenuFillColor DarkYellow
Set-MenuOption -MaxWidth 0 -MaxHeight 0
```

`-MaxWidth` and `-MaxHeight` are the biggest the menu may get. The default for both is 80, and `0` means the whole window. The menu is never bigger than the window and follows it when the window is resized.

## The footer

The box at the bottom of every menu shows what is in the `$global:Display` hashtable. Use it for things the user should see all the time, such as the selected file or the server they are connected to.

```powershell
$global:Display = [ordered]@{
    Server = "server01"
    File   = "nothing selected"
}

# from inside an action
$global:Display.File = $file.FullName
```

An `[ordered]` hashtable keeps the order you wrote. A plain `@{}` is shown sorted by name. `Set-MenuOption -FooterText` puts a line of text above the values.

Long values are wrapped. A footer that needs more than half of the available height is cut off, so it can not push the menu items off the screen.

## A complete example

[Scripts/Example.ps1](https://github.com/hotdog-Studio/cliScrollMenu/blob/main/Scripts/Example.ps1) is a small file browser with three levels of menus, a multi-select list and a footer.
