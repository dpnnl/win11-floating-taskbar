# Win11 Floating Taskbar

A [Windhawk](https://windhawk.net) mod that turns the Windows 11 taskbar into a floating bar that hides automatically.

![Screenshot](screenshot.png)

## Features

- Widgets, Start, apps, tray icons and clock on one rounded background
- Auto-hide, without changing your Windows setting
- Quick Settings, calendar, hidden icons and Widgets open next to the bar
- Multiple monitors
- Taskbar at the bottom or at the top; on the left or right side the mod steps aside

## Settings

| Setting | Default | Description |
| --- | --- | --- |
| Width | 0 | Percentage of the screen width (1-100); 0 fits the content |
| Show the taskbar on the empty desktop | off | Keeps the bar shown on a monitor without app windows |
| Hide delay (ms) | 1000 | Time the bar stays shown after the mouse leaves it; a click outside hides it right away |

## Install

In Windhawk, create a new mod, paste the contents of [win11-floating-taskbar.wh.cpp](win11-floating-taskbar.wh.cpp) and click **Compile Mod**.

Don't enable it together with another floating taskbar mod.
