# DeskBandSDKSample
[Original Microsoft DeskBand sample for Win7](https://learn.microsoft.com/en-us/samples/microsoft/windows-classic-samples/deskbands/) fixed for modern Visual Studio and shipped with CMake.

## Build

```powershell
cmake --preset x64
cmake --build build/x64 --config Debug
```

The DLL is produced at `build/x64/Debug/DeskBandSDKSample.dll`.

Release: `cmake --build build/x64 --config Release`.

## Install

The DLL registers itself per user (HKCU), so run

```powershell
regsvr32 build\x64\Debug\DeskBandSDKSample.dll
```

## Run

Right-click the taskbar, open **Toolbars** and enable **DeskBand Sample**.
The band may only appear after opening the Toolbars menu a second time.

## Reload after rebuilding

Explorer keeps the DLL loaded while the toolbar is enabled, so the linker
cannot overwrite it. Either:

1. Disable the toolbar, rebuild, then enable it again, or
2. Restart Explorer: `taskkill /f /im explorer.exe & start explorer.exe`.

## Uninstall

```powershell
regsvr32 /u build\x64\Debug\DeskBandSDKSample.dll
```

Then disable the toolbar in the taskbar menu.