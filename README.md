<p align="left"><img src="assets/icon.png" width="96" alt="XentientThumbnails2 icon"></p>

# Xentient Thumbnails Modern v2.0 (32-bit & 64-bit)

A modernized, high-performance Windows Shell Extension that replaces standard file icons with real-time thumbnail previews across **Windows Explorer Details view, List view, Content view, Small Icons, Desktop, and File Dialogs**.

---

## What's New in v2.0

1. **Native 64-bit and 32-bit Architecture**:
   - Modern Windows Explorer (64-bit) loads `bin\x64\XentientThumbnails.dll` directly in-process.
   - 32-bit applications (32-bit file managers like Total Commander, 32-bit Open/Save dialogs) load `bin\x86\XentientThumbnails.dll` via WOW64 registry registration.
   - Also includes a universal `bin\AnyCPU\XentientThumbnails.dll`.

2. **System Thumbnail Preview Integration**:
   - Integrates with the Windows `IShellItemImageFactory` pipeline.
   - Generates thumbnail icons for **ANY file format** that Windows or third-party codecs can preview:
     - **Videos**: MP4, MKV, AVI, MOV, WMV, FLV, WEBM, M4V
     - **Documents**: PDF, XPS
     - **RAW Camera**: CR2, CR3, NEF, ARW, DNG
     - **Graphics/Design**: SVG, PSD, WebP, AVIF, HEIC, TIFF

3. **Built-in Zero-Dependency Decoders**:
   - Direct GDI+ decoding for JPG, JPEG, PNG, GIF, BMP, EMF, WMF, ICO.
   - Built-in decoders for classic formats: TGA, PCX, PNM (PPM/PGM/PBM), Sun RAS.
   - EXIF orientation correction so portrait photos are never rendered sideways.

4. **Thumbnails in Details, List, and Content Panes**:
   - Implements `IExtractIconW` with `GIL_NOTFILENAME | GIL_PERINSTANCE | GIL_DONTCACHE`.
   - Supports asynchronous thumbnail generation (`GIL_ASYNC` / `E_PENDING`), ensuring Explorer never stutters or hangs when opening large folders.
   - Aspect-ratio preserving 32-bit ARGB icon compositor with crisp anti-aliasing.
   - Thread-safe high-speed LRU memory cache for instant scrolling and sorting.

5. **Foolproof Backup & Restore ("In Case Anything Goes South")**:
   - Automated timestamped registry backup before any modifications are made.
   - One-click emergency restore script (`Restore_Defaults_Admin.cmd`) to immediately purge all extension associations and reset Windows factory icon defaults.
   - Registry backup restoration script (`Restore_From_Backup_Admin.cmd`).

6. **Modern Configuration GUI (`XentientThumbnailsConfig.exe`)**:
   - Replaces the obsolete 2005 Control Panel applet (`MMCPL`).
   - Toggle Details/List/Content pane thumbnail icons.
   - Select individual formats or presets (Images Only, Images + Videos, All Media).
   - Adjust border styling (None, Subtle Border, Photo Card).
   - Adjust cache size and clear memory cache with one click.
   - One-click Register / Unregister and Explorer restart.

---

## Quick Start Guide

### Option 1: Modern Configuration GUI (Recommended)
Double-click **`XentientThumbnailsConfig.exe`**.
- Customize your desired file types and options.
- Click **"Apply Settings & Register (32/64-bit)"**.
- If prompted, click **"Yes"** to restart File Explorer and apply changes immediately.

### Option 2: 1-Click Administrator Scripts
- **Install / Register**: Right-click `Install_Register_Admin.cmd` and select **Run as administrator**.
- **Uninstall / Clean**: Right-click `Uninstall_Clean_Admin.cmd` and select **Run as administrator**.

---

## Restore Options (In Case Anything Goes South)

If you ever experience issues or want to restore original Windows settings:

1. **Emergency Reset to Factory Defaults**:
   - Run **`Restore_Defaults_Admin.cmd`** as Administrator.
   - Or open `XentientThumbnailsConfig.exe`, navigate to the **Backup & Restore** tab, and click **"Emergency Reset to Windows Defaults"**.
   - This cleanly purges all Xentient associations and restarts Explorer with standard Windows icon handlers.

2. **Restore from a Saved Backup**:
   - Run **`Restore_From_Backup_Admin.cmd`** as Administrator.
   - Or in `XentientThumbnailsConfig.exe`, click **"Restore From Backup File (.reg)..."** and choose your desired timestamped backup from the `backups/` directory.

---

## Building from Source

To recompile all binaries from source using the built-in Windows C# compiler:
```cmd
build.cmd
```
Outputs are generated in:
- `bin\x64\XentientThumbnails.dll` (x64)
- `bin\x86\XentientThumbnails.dll` (x86)
- `bin\AnyCPU\XentientThumbnails.dll` (AnyCPU)
- `XentientThumbnailsConfig.exe` (WinForms GUI)

---

## Directory Structure
```
thumbs\
├── bin\
│   ├── x64\XentientThumbnails.dll
│   ├── x86\XentientThumbnails.dll
│   └── AnyCPU\XentientThumbnails.dll
├── backups\                        <-- Automated .reg backups stored here
├── src\
│   ├── Common\                     <-- Interfaces, NativeMethods, Settings, LRU Cache, Backup
│   ├── Decoders\                   <-- System provider, GDI, Legacy decoders (TGA, PCX, PNM)
│   ├── Engine\                     <-- IconCompositor, ThumbnailEngine
│   ├── ShellExtension\             <-- ThumbnailIconHandler (COM Server)
│   └── ConfigApp\                  <-- Modern GUI Configuration App
├── tests\                          <-- Unit test runner
├── XentientThumbnailsConfig.exe    <-- Main GUI tool
├── Install_Register_Admin.cmd      <-- 1-click installer
├── Uninstall_Clean_Admin.cmd       <-- 1-click uninstaller
├── Restore_Defaults_Admin.cmd      <-- Emergency factory reset
├── Restore_From_Backup_Admin.cmd   <-- Revert from backup .reg
├── build.cmd                       <-- Automated build script
└── Additional files\
    └── install_script.iss          <-- Modernized Inno Setup 64/32-bit script
```

<!-- latest-release:start -->
## Latest release: 0.1

Released 2026-12-16. [Release notes](https://gitlab.com/ibay770/xentientthumbnails2/-/releases/0.1)

Downloads:
- [XentientThumbnails2.zip](https://gitlab.com/api/v4/projects/90404540/packages/generic/xentientthumbnails2/0.1/XentientThumbnails2.zip)

<!-- latest-release:end -->

**Mirrors:** [GitHub](https://github.com/testednation/XentientThumbnails2) · [GitLab](https://gitlab.com/ibay770/xentientthumbnails2) · [GitFlic](https://gitflic.ru/project/ibay770/xentientthumbnails2)
