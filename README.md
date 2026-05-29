# ELEC1005 CHAD GPT FIRE SYNC

Source submission for the Fire Sync Microsoft Power Apps canvas app.

## Repository Contents

- `fire_sync_source/` - source files generated from `Fire Sync (realFinal).msapp`.
- `fire_sync_source/Src/` - readable Power Fx YAML screen and component source files.
- `fire_sync_source/Assets/` - app image assets.
- `fire_sync_source/DataSources/` - exported data source definitions.

## Conversion Command

The source folder was generated with Power Platform CLI:

```powershell
pac canvas unpack --msapp "Fire Sync (realFinal).msapp" --sources fire_sync_source
```

## Notes

This repository contains the unpacked source folder required for ELEC1005 submission, not a ZIP archive.
