# Win11 Floating Taskbar

A [Windhawk](https://windhawk.net) mod that turns the Windows 11 taskbar into a floating bar that hides automatically.

![Screenshot](screenshot.png)

## Features

- Widgets, Start, apps, tray icons and clock on one rounded background
- Auto-hide, without changing your Windows setting
- Quick Settings, calendar, hidden icons and Widgets open next to the bar (on secondary monitors, only hidden icons)
- A hidden bar is revealed only at the stretch of screen edge right under (or over) it
- Multiple monitors
- Taskbar at the bottom or at the top; also on the left or right side from build 26340 (the calendar stays where Windows puts it there)

## How it differs from similar mods

[Floating Taskbar](https://windhawk.net/mods/floating-taskbar) also floats the taskbar and offers colors, gradient, blur and corner radius, which this mod doesn't. This one is about an auto-hiding bar: forced auto-hide with a delay and click-outside, empty desktop option, width in percent, top taskbar support, and placement of the Widgets board and calendar.

## Settings

| Setting | Default | Description |
| --- | --- | --- |
| Width | 0 | Percentage of the screen width, or of its height with the taskbar on a side (1-100); 0 fits the content |
| Show the taskbar on the empty desktop | off | Keeps the bar shown on a monitor without app windows |
| Hide delay (ms) | 1000 | Time the bar stays shown after the mouse leaves it; a click outside hides it right away (on apps running as administrator this needs Windhawk 2.0) |
| Show and hide animation | Windows slide | "Elastic bounce" replaces the Windows slide with a springy motion of the mod |

## Install

In Windhawk, create a new mod, paste the contents of [win11-floating-taskbar.wh.cpp](win11-floating-taskbar.wh.cpp) and click **Compile Mod**.

Don't enable it together with another floating taskbar mod.
