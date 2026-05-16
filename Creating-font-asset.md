# Creating font assetbundle

## Before Starting

`MWC_Localization_Core` mod works without `font.unity3d` asset bundle.  

You don't really need to create a new font asset if your target language can be displayed using the original in-game fonts.  

You can safely delete the (Korean) `font.unity3d` file from the Template, and it will automatically stick with the original fonts.

This font replacement feature was originally designed for non-Latin languages (including CJK and Cyrillic), which cannot be displayed using original Latin-only fonts.

## Setup Unity editor

In order to create a working AssetBundle, you need to install Unity Editor `5.0.0f4` - the same exact version used in MSC & MWC game. The other (newer) version won't work.

You can download `5.0.0f4` version of Unity either from [Unity Archive page](https://unity3d.com/get-unity/download/archive) or [Direct download link](https://download.unity3d.com/download_unity/5b98b70ebeb9/Windows64EditorInstaller/UnitySetup64-5.0.0f4.exe) or [Changelog page](https://unity.com/releases/editor/whats-new/5.0.0f4#installs).

> [!IMPORTANT]
> The license logic of Unity `5.0.0f4` is currently broken - you cannot start the editor as is.
>
> The easiest way to solve this is to download and install Unity `5.6.7f1` in a separate directory, launch it first, and generate the required license file with it.
> After logging into your Unity account with `5.6.7f1`, you'll be able to launch `5.0.0f4` without issue.
>
> You can download Unity `5.6.7f1` from [here](https://unity3d.com/get-unity/download/archive) or [here](https://download.unity3d.com/download_unity/e80cc3114ac1/Windows64EditorInstaller/UnitySetup64-5.6.7f1.exe) or [here](https://unity.com/kr/releases/editor/whats-new/5.6.7f1#installs).

## Creating font AssetBundle

<img width="911" height="319" alt="스크린샷 2026-03-08 201315" src="https://github.com/user-attachments/assets/01a13183-4248-4077-ba99-aafd226623ab" />

1. Download `MSC_AssetBundle_Template.unitypackage` file from [MSCLoader Release page](https://github.com/piotrulos/MSCModLoader/releases).

2. Open Unity 5.0.0f4 and create new project.  

<img width="747" height="441" alt="스크린샷 2026-03-08 201727" src="https://github.com/user-attachments/assets/3f3eca8c-3caf-4c6b-a2eb-3e6f9cd950ff" />

3. Drag the `MSC_AssetBundle_Template.unitypackage` file into the Unity Editor to import the template.  
  - You should then see a 'Scripts' folder in the asset window.  

<img width="1142" height="367" alt="스크린샷 2026-03-08 201940" src="https://github.com/user-attachments/assets/adf9ced1-72cd-4ab9-87dc-e33492beb168" />

4. Drag and drop the font files into the `Assets` window.  
  - Please make sure to rename the font files before importing, as the file names are used to load the font data.  

<img width="437" height="308" alt="image" src="https://github.com/user-attachments/assets/56e6d1ca-9585-4f31-a68d-2d204fde8eb6" />

5. Adjust the font size and character type. 
  - The desired font size may vary depending on the font type. Start with size 64, test the font file in-game, and adjust the size as necessary.  
  - The `Dynamic` character may have issues with MWC, so you'll need to choose an ASCII/Unicode or custom set.
  - Double-check that the font name is what you want. This plugin will use the name displayed under `Imported Object`, not the one set up in `Font Names`.  

<img width="628" height="283" alt="image" src="https://github.com/user-attachments/assets/b14c2045-8ab3-488e-a17d-1ea9019c6f37" />
<img width="629" height="271" alt="image" src="https://github.com/user-attachments/assets/816a9854-eae7-4a9d-a60d-6c135b0c9b44" />

6. Select all the font files you want, and create new `AssetBundle`, name it as `fonts.unity3d`.  

<img width="491" height="231" alt="image" src="https://github.com/user-attachments/assets/229caeee-d641-4364-830c-9745ef7398c9" />

7. Right click the selected font files, and `Build AssetBundles`.  

<img width="739" height="439" alt="image" src="https://github.com/user-attachments/assets/bc226ebb-0d79-46e4-9406-002c3da76245" />

8. After it's done, Navigate to your project root folder via `Assets` - `Show in Explorer`.  

9. In `AssetBundles` folder, you should see the new `fonts.unity3d` asset bundle file you've just created.  

<img width="270" height="218" alt="image" src="https://github.com/user-attachments/assets/084d4b81-73c1-4916-a189-1d32d67459de" />

10. Drop `fonts.unity3d` asset bundle into plugin's asset folder. (`My Winter Car\Mods\Assets\MWC_Localization_Core\`). 

```
# Font mappings - map original game fonts to localized font assets
# Format: OriginalFontName = LocalizedFontAssetName
# The localized fonts must exist in fonts.unity3d asset bundle
[FONTS]
FugazOne-Regular = NanumSquareRoundEB
Heebo-Black = PaperlogyExtraBold
AlfaSlabOne-Regular = ROKAFSlabSerifBold
ArchivoBlack-Regular = PaperlogyExtraBold
Cour10Bd = D2Coding
RAGE = KyoboHandwriting2019
Dosis-SemiBold = TmoneyRoundWindExtraBold
Dosis-SemiBold LowCase = NanumSquareRoundEB
VT323-Regular = GalmuriMono11
DroidSerif-Bold = MaruBuri-Bold
PlayfairDisplay-Bold = MaruBuri-Bold
WalterTurncoat-Regular = MaruBuri-Bold
BLUEHIGD = D2Coding
```

11. Edit the `config.txt` file to ensure that the plugin loads the correct font file that you have just bundled.