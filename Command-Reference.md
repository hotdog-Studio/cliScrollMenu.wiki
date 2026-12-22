# Command reference

The [user guide](User-Guide) shows how the commands are used together.

## `Set-MenuOption`

Sets visual and layout options. Only the parameters you pass are updated. Call it multiple times to set different groups.

| Parameter | Type | Description |
|---|---|---|
| `-Heading` | string | Title shown at the top of every menu |
| `-HeadingColor` | ConsoleColor | Colour of the heading |
| `-SubHeading` | string | Subtitle shown below the heading |
| `-SubHeadingColor` | ConsoleColor | Colour of the sub-heading |
| `-MenuFillChar` | string | Character used to draw the border (e.g. `#`, `*`) |
| `-MenuFillColor` | ConsoleColor | Colour of the border |
| `-MenuItemColor` | ConsoleColor | Colour of unselected menu items |
| `-MenuNameColor` | ConsoleColor | Colour of the menu display name |
| `-FooterText` | string | Line of text shown at the top of the footer display area |
| `-FooterTextColor` | ConsoleColor | Colour of footer display area text |
| `-MaxWidth` | int | Maximum menu width in columns. Default 80, `0` for the whole window |
| `-MaxHeight` | int | Maximum menu height in rows. Default 80, `0` for the whole window |

```powershell
Set-MenuOption -Heading "Helpdesk" -SubHeading "Contoso" -MenuFillChar "#" -MenuFillColor DarkYellow
Set-MenuOption -HeadingColor DarkCyan -MenuNameColor DarkGray -SubHeadingColor Green -FooterTextColor DarkGray
Set-MenuOption -MaxWidth 0 -MaxHeight 0
```

The menu is never drawn bigger than the console window, whatever the maximum is. `Get-MenuOption` returns the current options.

## `New-Menu`

Creates a new menu. The first menu created becomes the main menu. Menu names have to be unique, creating a second menu with the same name is an error.

```powershell
$mainMenu = New-Menu -Name "Main" -DisplayName "* * * Main Menu * * *"
$subMenu  = New-Menu -Name "SubMenu" -DisplayName "* * * Sub Menu * * *"
```

Returns the menu object, which can be piped to `New-MenuItem`.

## `New-MenuItem`

Creates a menu item and optionally adds it to a menu.

| Parameter | Description |
|---|---|
| `-Name` | Identifier for the item, unique within its menu |
| `-DisplayName` | Label shown to the user |
| `-Action` | ScriptBlock to run when selected |
| `-DisableConfirm` | Skip the "are you sure?" prompt |
| `-DisableMultiSelect` | Prevent this item from being toggled in multi-select mode |
| `-MenuName` | Add directly to this named menu |
| `-MenuObject` | Add directly to this menu object (pipeline) |

```powershell
# Create and add in one line via pipeline
New-Menu -Name Main -DisplayName "Main Menu" | New-MenuItem -Name "Go" -DisplayName "Go somewhere" -DisableConfirm -Action { Write-Output "Going!" }

# Create then add separately
$item = New-MenuItem -Name "Greet" -DisplayName "Say hello" -DisableConfirm -Action { Write-Output "Hello!" }
$item | Add-MenuItem -Menu Main
```

An `-Action` that has a `param()` block gets its own menu item as the first argument.

## `Add-MenuItem`

Adds an existing menu item to a named menu. It is an error if the menu does not exist or already has an item with that name.

```powershell
$item | Add-MenuItem -Menu Main
```

## `Add-BuiltInMenuItem`

Adds a pre-built navigation or utility item to a menu.

| Item key | Display name | Behaviour |
|---|---|---|
| `Exit` | Exit | Closes all menus and returns to your script |
| `GoToParent` | Go Back | Returns to the parent menu |
| `GoToMainMenu` | Go to Main Menu | Jumps to the top-level menu |
| `Timestamp` | Show current date/time | Prints the current timestamp |
| `PSVersion` | Show PowerShell version | Prints the PS version |

```powershell
Add-BuiltInMenuItem -MenuName Main -Item Exit
Add-BuiltInMenuItem -MenuName SubMenu -Item GoToParent
Add-BuiltInMenuItem -MenuName SubMenu -Item GoToMainMenu
Add-BuiltInMenuItem -MenuName SubMenu -Item Exit
```

Use `Get-BuiltInMenuItems` to list all available keys. `Get-BuiltInMenuItem -Item Exit` returns the item without adding it to a menu.

## `Show-SubMenu`

Displays a named menu and keeps it running until the user navigates away. This is the normal way to show any menu, main or sub.

Navigation is fully automatic: `GoToParent` returns to the caller, `GoToMainMenu` unwinds to the top, and `Exit` closes every open menu and returns to the script that showed the first one. Esc does the same as `GoToParent`.

```powershell
# Entry point: show the main menu
Show-SubMenu -MenuName Main

# From inside a menu item's Action block: open a sub-menu and wait
$goToSub = @{
    Name = "GoToSub"
    DisplayName = "Open Sub Menu"
    Action = { Show-SubMenu -MenuName SubMenu }
}
```

`Show-SubMenu` passes the last action result back to the menu so it is visible on screen between selections. It is shown as `DONE=>[...]`. When an action throws, the menu stays open and shows `ERROR=>[...]` with the message. The cursor stays on the item that was run.

## `Show-Menu`

Lower-level function that shows a menu once, runs the selected item and returns what its action returned. Use `Show-SubMenu` for most cases. Use `Show-Menu` directly when you need to control the loop yourself or invoke a specific item programmatically. When `-Multi` is present all selected items will be invoked and the results returned as an array.

Esc runs nothing and returns `[PSCustomObject]@{ menu = "back" }`, the same object the `GoToParent` item returns.

| Parameter | Description |
|---|---|
| `-MenuName` | The menu to display, the main menu when left out |
| `-InvokeItem` | Index of item to invoke directly (no UI) |
| `-Force` | Skip confirmation prompts |
| `-Multi` | Enable multi-select mode (Space to toggle, Enter to confirm) |
| `-LastResult` | Result from the previous action, shown on screen |

## `Show-ListMenu`

Displays a temporary, one-shot selection menu built from an array of objects. Cleans itself up after the user makes a selection.

Each entry in `-MenuItems` is a `[pscustomobject]` with:

| Property | Description |
|---|---|
| `DisplayName` | Label shown to the user |
| `Value` | The object returned when this item is selected |
| `DisableMultiSelect` | Prevent toggling in `-Multi` mode |

```powershell
$items = @(
    [pscustomobject]@{ DisplayName = "Option 1"; Value = 1; },
    [pscustomobject]@{ DisplayName = "Option 2"; Value = 2; },
    [pscustomobject]@{ DisplayName = "Option 3"; Value = 3; },
    [pscustomobject]@{ DisplayName = "Cancel";   Value = $null; DisableMultiSelect = $true  }
)

# Single selection
$choice = Show-ListMenu -MenuItems $items -MenuName "Pick one"

# Multi-select: Space to toggle, Enter to confirm
$choices = Show-ListMenu -MenuItems $items -MenuName "Pick many" -Multi
```

Returns the `Value` of the selected item (or an array of values when using `-Multi`). Nothing is returned when Esc is pressed or the selected item has a `Value` of `$null`.

With `-Multi` every item gets a `[ ]` box in front of it, apart from the ones with `DisableMultiSelect`. If only one item is ticked you get that one value back and not an array, wrap the call in `@()` if you always want an array.

The entries do not have to be objects with a `DisplayName` and a `Value`. A list of strings, files or anything else works too, the entry is shown as text and the selected entry itself is returned.

```powershell
$colour = Show-ListMenu -MenuItems "Red", "Green", "Blue" -MenuName "Pick a colour"
```

## `Invoke-MenuCommand`

Runs a command in a terminal that is drawn where the menu items normally are. The command can be typed to, so a question, a "press any key" or a menu of its own works in there. When the command has finished or was stopped, what it printed stays on screen until Enter is pressed.

| Parameter | Description |
|---|---|
| `-Command` | What to run, as text or as a script block. Anything that can be typed at the prompt: a program, a cmdlet, a script |
| `-Title` | Shown at the top of the frame, the command itself when left out |
| `-PassThru` | Return an object with the `Output`, the `ExitCode` and whether it was `Stopped` |
| `-NoInput` | Run the command without a keyboard and only show what it prints, the way versions before 2.1 did |

```powershell
Invoke-MenuCommand -Command "ping -n 10 localhost"

# From a menu item
New-MenuItem -Name Pull -DisplayName "Update the repo" -DisableConfirm -MenuName Main -Action {
    Invoke-MenuCommand -Command { git pull } -Title "git pull"
}
```

While the command runs every key goes to it. Shift+Page Up and Shift+Page Down scroll back. The first Ctrl+C goes to the command, a second one within 2 seconds ends it and the programs it started. Once it has ended the arrows, Page Up / Page Down and Home / End scroll, and Enter goes back.

The command runs in a PowerShell process of its own and does not see the variables and functions of your script. The last 5000 rows are kept for scrolling back.

With `-PassThru` the `Output` is the text that was on the terminal, so a long line comes back as the rows it took in the frame. With `-NoInput` it is the lines the command printed, which is what a script that reads it wants:

```powershell
$result = Invoke-MenuCommand -Command "git status --porcelain" -NoInput -PassThru
```

The terminal needs Windows 10 version 1809 or later and a console that understands escape codes. Where it can not be used the command runs as with `-NoInput`.
