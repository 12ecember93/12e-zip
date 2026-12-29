# 12e-zip

Personal Windows build of [HatchZip](https://github.com/xevrion/hatchzip), an archive extractor that frees disk space as it extracts.

## Supported platform

- Windows 10 and Windows 11, x64
- Portable ZIP archive; no installer or administrator access required

## Download and run

Download [`12e-zip-x64-portable.zip`](https://github.com/12ecember93/12e-zip/releases/latest/download/12e-zip-x64-portable.zip) from [Releases](https://github.com/12ecember93/12e-zip/releases), extract it to a folder, and run `hatchzip-gui.exe`.

The archive also contains `hatchzip.exe` for command-line use. For example:

```powershell
.\hatchzip.exe check .\archive.zip
```

The app does not require installation. Its Explorer right-click entries can be enabled from Settings > Integration; the setting can remove them again. To update, download and extract the latest ZIP over the existing folder after closing the app.

## Important

Extracting in place removes data from the source archive as it runs. Keep a separate copy of anything you cannot replace, and do not interrupt a run by deleting or modifying its archive.

The upstream project's licenses and attribution are included in each download: MIT, Apache-2.0, and UnRAR's license.
