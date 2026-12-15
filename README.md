# Pearl Harbor Minecraft Server Modpack

The client modpack for joining the **Pearl Harbor Minecraft server**.

[**Download the modpack**](Pearl-Harbor-Server-Modpack.zip) · [**View the complete mod list**](MODLIST.md)

## Server connection

The current **server IP is posted in the Pearl Harbor Discord → #announcements channel**.

Check that channel for the address before connecting. The IP is intentionally not stored in this repository so the published address can be updated without leaving stale connection details in Git history.

## Modpack details

| Setting | Value |
| --- | --- |
| Minecraft | **Java Edition 26.3** |
| Mod loader | **Fabric** |
| Fabric Loader | **0.20.1** |
| Distribution | CurseForge modpack export |
| Included project entries | 75 (61 mods, 6 resource packs, 8 shader packs) |

This is a **Fabric** pack. It is not a Forge or NeoForge profile.

## Included shaders and resource packs

The modpack export also includes **6 resource packs and 8 shader packs**. They are part of the pack, alongside the mods, and are included when the launcher imports the profile. You do not need to track them down and install them one by one.

After importing and launching:

- Open **Options → Resource Packs** to review and enable the included resource packs.
- Open **Options → Video Settings → Shader Packs** (provided by Iris) to choose a shader.
- You can leave visual extras disabled, switch between them, or choose the options that perform best on your PC. You do not need to enable every pack at once.

See [MODLIST.md](MODLIST.md) for the complete names and CurseForge pages of all included mods, resource packs, and shaders.


## Installation

### CurseForge (recommended)

1. Download [Pearl-Harbor-Server-Modpack.zip](Pearl-Harbor-Server-Modpack.zip) from this repository.
2. Open the CurseForge app and select **Minecraft**.
3. Choose **Create Custom Profile**, then **Import**.
4. Select the downloaded ZIP file.
5. Let CurseForge download the referenced projects and apply the included configuration overrides.
6. Launch the imported **Minecraft 26.3 / Fabric** profile.

**Import the ZIP through the launcher.** Do not drop the exported ZIP directly into your Minecraft `mods` folder. The archive is a CurseForge manifest export, not a folder of standalone mod JARs.


### Prism Launcher

1. Download and install [Prism Launcher](https://prismlauncher.org/), then sign in with your Microsoft account.
2. Download [Pearl-Harbor-Server-Modpack.zip](Pearl-Harbor-Server-Modpack.zip) from this repository.
3. Open Prism Launcher and click **Add Instance**.
4. Select **Import** in the left sidebar.
5. Choose the downloaded `Pearl-Harbor-Server-Modpack.zip` file (or paste its direct download URL if you prefer importing from a URL).
6. Confirm the import and let Prism download the required files and apply the included configuration overrides.
7. Once the instance appears, launch it. Check the instance's version settings if needed: it must use **Minecraft 26.3** and **Fabric Loader 0.20.1**.

**Prism download note:** Some CurseForge-hosted files may require a browser download or an extra confirmation. Follow any download prompts Prism displays and use the exact file/version it requests. If a required file cannot be obtained through Prism, import the same ZIP with the CurseForge app instead.

Do not extract this ZIP into the `mods` folder. Import the archive as a modpack so the launcher can read its manifest and install the correct files.


### Before joining

- Make sure the profile is running **Minecraft 26.3** with **Fabric Loader 0.20.1**.
- Do not switch the profile to Forge or NeoForge.
- Open Pearl Harbor Discord → **#announcements** for the current server IP.
- The pack includes several shader and resource-pack choices. Pick settings your PC can run comfortably.

## Repository contents

| File | Purpose |
| --- | --- |
| `Pearl-Harbor-Server-Modpack.zip` | Importable CurseForge modpack export, including the manifest and configuration overrides |
| `MODLIST.md` | Linked list of all mods, resource packs, and shader packs in the export |
| `.gitignore` | Keeps common local Minecraft runtime files out of Git |
| `.gitattributes` | Keeps text files normalized and ZIP archives treated as binary |

## Notes

- The mod list is transcribed from the modpack export. The manifest stores the exact CurseForge project and file IDs used by the pack.
- CurseForge resolves and downloads the referenced projects when the profile is imported.
- This repository describes the **player/client profile**. Do not copy every listed mod into a dedicated server's `mods` directory without checking that mod's server-side requirements.
- Individual mods, resource packs, and shaders remain the property of their respective authors and are subject to their own licences and distribution terms.
