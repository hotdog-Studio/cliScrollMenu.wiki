# How it works

This page explains what the module does while a menu is on screen. It is for anyone who wants to change the module or wonders why it behaves the way it does.

## What the module keeps

The module keeps a list of the menus you made with `New-Menu`. A menu is a plain object with a name, a display name and a list of items. An item is a plain object too: a name, a display name, the action and whether to ask before running it.

The options from `Set-MenuOption` are kept the same way, in one object. Nothing is saved to disk.

The code is in two folders. [Functions](https://github.com/hotdog-Studio/cliScrollMenu/tree/main/Functions) has the commands you call, one per file. [Private](https://github.com/hotdog-Studio/cliScrollMenu/tree/main/Private) has the helpers they share.

## Picking and running

Showing a menu is two jobs, and each has one function:

- `Select-MenuItem` draws the menu and lets the user move around until Enter or Esc. It runs nothing. It reports which item was picked.
- `Invoke-MenuItem` asks for confirmation when the item wants that, and then runs the action.

`Show-Menu`, `Show-SubMenu` and `Show-ListMenu` are built from those two. `Show-ListMenu` only uses the first, because picking is all it does. Having one place that runs actions means the confirmation rules are the same everywhere.

## One frame

Every key press draws the whole menu again. A frame is made in four steps:

1. `Get-MenuSize` reads the size of the window. It does this for every frame, which is how the menu follows a resize.
2. `Get-MenuFrame` builds the rows as text: the header, the items that fit and the footer. Every row is padded or cut to exactly the width of the frame, so a long name cannot push the border out.
3. `ConvertTo-MenuScreen` joins the rows into one string. The colours and the cursor moves go in as escape codes.
4. `Write-MenuScreen` writes that string to the console in one go.

The frame is drawn over the previous one. The screen is not cleared first, which is why it does not flicker. Writing once per frame is also what makes it quick. On 2026-12-19, with 200 items in a window of 120 by 40, a frame took about 11 ms on Windows PowerShell 5.1 and about 6 ms on PowerShell 7.

On a console that does not understand escape codes, `Write-MenuScreen` takes the codes out and clears the screen before each frame. The menu works there, without colours.

## How the rows are shared out

Four rows of the window are kept free: the line with the key hints, the line with the result of the last action, the line where a confirmation is typed, and one spare.

The frame itself has nine fixed rows for the borders, the title, the two headings and the empty rows around the items. The footer gets at most half of what is left, and the items get the rest.

In a small window there is not room for all of that. The module then leaves out the empty rows, then the footer, then the headings, until there are three rows for items.

## Scrolling

The module remembers which item is at the top of the visible part. It only moves that when the selection would go off screen. When there are items below the visible part, the last row says how many.

## Moving between menus

A sub-menu is opened by an action that calls `Show-SubMenu`. That call sits inside the `Show-SubMenu` of the parent menu, so three menus deep means three calls inside each other.

The built-in items do not move anywhere themselves. Their action returns a small object that says `back`, `main` or `exit`, and `Show-SubMenu` looks for that in the result of every action:

- `back` ends the loop of the current menu, which returns to the action of the parent.
- `main` and `exit` have to end more than one loop. The menu that receives one leaves a note in the module for the menus above it and ends. Each menu above reads the note and ends too, until the main menu is reached (for `main`) or no menu is left (for `exit`).

`Exit` returns to your script. It does not end the PowerShell session.

## Running a command

`Invoke-MenuCommand` starts the command in a new PowerShell process on a pseudo console. That is a console without a window, which Windows has since Windows 10 version 1809. The process can not tell it from a real one, so it can ask for a key or move the cursor. What it draws comes out as text with escape codes in it.

Two pieces of C# do the work. They are source files in the [Private](https://github.com/hotdog-Studio/cliScrollMenu/tree/main/Private) folder and get compiled with `Add-Type` the first time a command is run. Importing the module compiles nothing.

- `PseudoConsole.cs` starts the process. One thread collects what it sends and another hands over what is typed.
- `TerminalScreen.cs` reads that text the way a terminal does and keeps the screen: the characters, their colours, where the cursor is, and the last 5000 rows that scrolled off the top.

`Show-MenuTerminal` is the loop. About twenty times a second it takes what has arrived and feeds it to the screen, then looks whether a key was pressed and sends that to the process. It only draws when something changed. A frame is a normal menu frame with the rows of the screen where the items would be. When the window or the footer changes size, the screen and the pseudo console are resized to fit.

Ctrl+C normally stops the whole script. While the command is on screen the module asks the console to hand Ctrl+C over as an ordinary key. The first one is sent to the process as the character a terminal sends for it. A second one within 2 seconds ends the process. The process is in a Windows job, which is how everything it started ends with it, also when PowerShell itself gets closed. A program the command left running on purpose, an editor for example, is not touched when the command ends by itself. The console is put back the way it was afterwards.

A command that prints faster than the screen can show is made to wait once a million characters are unread, so it can not fill the memory.

With `-NoInput`, and where there is no pseudo console, the command runs in a process without a window whose lines are collected and shown. It gets no keyboard there. A program that asks for input is told there is none and carries on or gives up.

## Tests

The tests are in [Tests](https://github.com/hotdog-Studio/cliScrollMenu/tree/main/Tests). [Building and publishing](Building-and-publishing#tests) says how to run them.

A few private functions are the only ones that touch the console, such as the ones that read a key, write a frame and ask for the window size. The tests replace those with fakes. Keys come from a list the test wrote, and every frame ends up in a variable where the test can read it as text. That way the tests run without a console, on a build server too.

Because a frame is built as text before anything is written, most of the drawing can be tested by calling `Get-MenuFrame` and looking at the rows.

The tests of the pseudo console are the exception. They start real commands and type to them, which works on a build server too because a pseudo console needs no window.
