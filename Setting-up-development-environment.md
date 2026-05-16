## Install Visual Studio IDE

Please follow the guides below:

[- Install Visual Studio for MSCLoader](https://github.com/piotrulos/MSCModLoader/wiki/Install-Visual-Studio-for-MSCLoader)  
[- Install MSCLoader Mod Template for Visual Studio](https://github.com/piotrulos/MSCModLoader/wiki/Install-template-for-Visual-Studio)

## Clone project

Please install [Git](https://git-scm.com/install/windows) if you don't have one, and run the command below:
```
# Move to project path you want
cd D:\ProjectPath
# Clone the project
git clone https://github.com/potatosalad775/MWC_Localization_Core.git
```

If you aren't familiar with git, then you can also clone(download) project code via big green `Code` button located at the main repository page of this project.

Select `Code` button - `Open with Visual Studio`.

## Build

### From Visual Studio 2022

Open `MWC_Localization_Core.csproj` (or the `.sln`) and build with **Ctrl+Shift+B**.

### From the command line

```powershell
.\build.ps1                     # Release (default)
.\build.ps1 -Configuration Debug
```

`build.ps1` locates Visual Studio's `MSBuild.exe` via `vswhere` and invokes it on the project.

> **Note:** `dotnet build` does **not** work. The project is a legacy (non-SDK-style) csproj targeting .NET Framework 3.5, and the .NET SDK does not ship the v3.5 reference assemblies (you'll see `error MSB3644`). Visual Studio 2022 includes them, which is why `build.ps1` defers to its MSBuild.

### Game directory auto-detection

The build needs to reference assemblies inside `My Winter Car\mywintercar_Data\Managed\` (`Assembly-CSharp.dll`, `MSCLoader.dll`, `UnityEngine.dll`, etc.). The path is auto-detected:

- **`build.ps1`** reads Steam's install root from the registry, parses `libraryfolders.vdf` for every Steam library, then locates MWC via App ID **4164420** by parsing `appmanifest_4164420.acf`.
- **Visual Studio** uses [`Directory.Build.props`](https://github.com/potatosalad775/MWC_Localization_Core/blob/main/Directory.Build.props), which probes the Steam registry path and common library locations (`D:\SteamLibrary`, `E:\SteamLibrary`, `C:\SteamLibrary`).

If your install is somewhere these don't cover, override it by either:

- Setting an environment variable `MWC_GAME_DIR` to your `...\mywintercar_Data\Managed` folder (works for both VS and `build.ps1`), or
- Passing `-GameDir <path>` to `build.ps1`, or
- Passing `-p:GameDir=<path>` directly to MSBuild.

### Post-build

The build copies `MWC_Localization_Core.dll` (and `.pdb` in Debug) into the game's `Mods` folder automatically, and triggers MSCLoader's `debug.bat` when one is present.
