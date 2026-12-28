# Radar Mouse

The mouse as on a radar system.

**English** · [Português](README.pt.md) · [Download](https://github.com/pmlgdfp/Radar-Mouse/releases/latest) · [Manual in PDF](manual/Radar-Mouse-Manual-EN.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/Radar-Mouse/total?label=downloads)

![Radar Mouse](images/radar-mouse.png)

## Install and use, in short

1. Download [`Radar-Mouse-Quick.exe`](https://github.com/pmlgdfp/Radar-Mouse/releases/latest/download/Radar-Mouse-Quick.exe), close EuroScope and double-click it. It installs everything by itself.
2. Open EuroScope: it is already on.
3. Press the mouse wheel to drag the map, and the right button to open the Radar Menu.

There is also the normal installer, the `.zip` and the single files: see [Installation](#installation).

## Introduction

### What it is

**Radar Mouse** changes what the mouse does on the radar: pressing the wheel drags the map and the right button opens the Radar Menu of TopSky. On the ground radar, the wheel zooms slowly and around the mouse.

### What it is for

- Move the map without the keyboard.
- Open the menus where the mouse is.
- Zoom the ground radar without jumps.

### What you need

- EuroScope 3.2 (Windows) with the package of your vACC working.

## Installation

### What there is to download

Everything is on the project page, in [Releases](https://github.com/pmlgdfp/Radar-Mouse/releases/latest). Choose **one** of these files:

| File | What it is for |
|---|---|
| [`Radar-Mouse-Quick.exe`](https://github.com/pmlgdfp/Radar-Mouse/releases/latest/download/Radar-Mouse-Quick.exe) | Quick. Double-click it and it is done: it finds EuroScope, installs the tool and switches it on. Double-click it again to take it out. |
| [`Radar-Mouse-Setup.exe`](https://github.com/pmlgdfp/Radar-Mouse/releases/latest/download/Radar-Mouse-Setup.exe) | Normal. Installer where you choose the folder. |
| [`Radar-Mouse.zip`](https://github.com/pmlgdfp/Radar-Mouse/releases/latest/download/Radar-Mouse.zip) | The plug-in, this manual and the licences, to copy by hand. |
| [`Radar-Mouse.dll`](https://github.com/pmlgdfp/Radar-Mouse/releases/latest/download/Radar-Mouse.dll) | Only the plug-in. |

### The quick way

1. Close EuroScope.
2. Double-click **Radar-Mouse-Quick.exe** and accept the permission request of Windows. If Windows says “Windows protected your PC”, click **More info** and then **Run anyway**: the program does not have a paid signature.
3. When it says **Done**, open EuroScope: **Radar Mouse** is already on in every profile of the package of your vACC.

> [!TIP]
> To take it out, open **Radar-Mouse-Quick.exe** again and answer **Yes**. If the vACC sends a new package and the tool no longer appears, open it too: it switches the tool on again.

### The normal way, with the installer

1. Close EuroScope.
2. Open **Radar-Mouse-Setup.exe**.
3. Choose the **Plugins** folder of the package of your vACC, inside the EuroScope folder (for example, `EuroScope\LPPC\Plugins`).
4. Press **Install** and wait until it ends. Then load the plug-in in EuroScope, as shown below.

### By hand

1. Close EuroScope.
2. Copy **Radar-Mouse.dll** to the **Plugins** folder of the package of your vACC. Do not rename the file: the name tells the plug-in which part to switch on.

### Loading the plug-in in EuroScope

Only for the normal way and by hand. The quick way already does this.

1. Open EuroScope and press **OTHER SET**, then **Plug-ins...**
2. Press **Load** and choose **Radar-Mouse.dll**.
3. Click **Radar Mouse** in the list at the top. Below it, move the displays where you want to see it (for example, **Standard ES radar screen**) from the list **Forbidden to draw on types** to the list **Allowed to draw on types**, with the **<<** button.
4. Press **Close**. When you close EuroScope, accept saving the profile.

> [!TIP]
> You can have several parts loaded at the same time: they join by themselves and do not disturb each other. If you want all of them at once, use the project **Radar-Tools**, which has everything in one file.

### Updating and removing

**To update:** open **Radar-Mouse-Quick.exe** of the new version, or close EuroScope and install over it. The positions of the windows are kept.

**To remove:** open **Radar-Mouse-Quick.exe** again and answer **Yes**. By hand: in **OTHER SET** > **Plug-ins...**, select **Radar Mouse**, press **Unload** and delete the file. EuroScope goes back to what it was.

## On the radar

### The buttons

![The buttons](images/radar-mouse-numbered.png)

## Step by step

### Dragging the map

1. Press the mouse wheel and move the mouse without releasing it.
2. Release it when the map is where you want it. The zoom does not change.

### Opening the Radar Menu

1. Right-click an empty place on the map.
2. On a label, a list or a window, the right button does the same as always.

### Zoom on the ground radar

1. Put the mouse where you want to zoom in and turn the wheel.
2. Next time it opens with the same zoom and in the same place.

### Measuring distances

1. A double click on the radar no longer shows the yellow ruler. To measure, use the tools of TopSky.

## If something goes wrong

| Problem | What to do |
|---|---|
| The right button does not open the menu. | Close and open EuroScope: TopSky only reads the new key when it opens. TopSky has to be loaded. |
| Nothing appears on the radar. | In **OTHER SET** > **Plug-ins...** check that the display you are using is in the list **Allowed to draw on types**. |
| EuroScope says that it cannot load the plug-in. | Right-click the `.dll` file > **Properties** > tick **Unblock** > **OK**. Windows blocks files that come from the internet. |

If none of this helps, open an **Issue** on the project page (https://github.com/pmlgdfp/Radar-Mouse/issues) with the EuroScope version, what you did and what appeared. A picture of the screen helps a lot.

## Source code

The code is in [`src`](src). All the tools come from the same code: the name of the DLL tells which part is switched on (the table is in `core/parts.h`).

To build it: Python 3 with `pip install ziglang`, the file `EuroScopePlugIn.h` (EuroScope plug-in development files) in the folder `src/inc`, and then

```
bash src/build.sh Radar-Mouse
```

The installers are in [`installer`](installer) (NSIS). [`plugon.cpp`](installer/plugon.cpp) is what switches the plug-ins on in the EuroScope profiles.

## Licence

GPL-3.0: [LICENSE](LICENSE). The work of other people is in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). For flight simulation only.
