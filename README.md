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

## Installation

### CurseForge (recommended)

1. Download [Pearl-Harbor-Server-Modpack.zip](Pearl-Harbor-Server-Modpack.zip) from this repository.
2. Open the CurseForge app and select **Minecraft**.
3. Choose **Create Custom Profile**, then **Import**.
4. Select the downloaded ZIP file.
5. Let CurseForge download the referenced projects and apply the included configuration overrides.
6. Launch the imported **Minecraft 26.3 / Fabric** profile.

**Import the ZIP through the launcher.** Do not drop the exported ZIP directly into your Minecraft `mods` folder. The archive is a CurseForge manifest export, not a folder of standalone mod JARs.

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
