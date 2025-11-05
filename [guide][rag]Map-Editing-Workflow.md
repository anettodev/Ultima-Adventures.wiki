# Map Editing Workflow - Complete Guide

## Executive Summary

This document consolidates the complete solution for editing Ultima Online maps with CentrED+ and ensuring those changes are visible in ClassicUO client. The workflow involves converting `.mul` files to `.uop` format and using ClassicUO's Files Override system to load custom content without modifying the original game installation.

---

## Table of Contents

1. [Problem Statement](#problem-statement)
2. [Root Cause Analysis](#root-cause-analysis)
3. [Solution Overview](#solution-overview)
4. [File Format Understanding](#file-format-understanding)
5. [Complete Workflow](#complete-workflow)
6. [Tools and Scripts](#tools-and-scripts)
7. [File Locations and Sync](#file-locations-and-sync)
8. [Configuration Files](#configuration-files)
9. [Key Insights](#key-insights)
10. [Troubleshooting](#troubleshooting)

---

## Problem Statement

### The Issue

When editing maps with **CentrED+**, the following occurs:
- ✅ CentrED+ successfully updates `.mul` files (`map{N}.mul`, `statics{N}.mul`, `staidx{N}.mul`)
- ❌ ClassicUO client does not display the changes
- ❌ Static items show "UNUS" labels or fail to render
- ❌ Map changes are not visible in-game

### Why This Happens

1. **Format Mismatch**: Modern UO clients (7.0.24+) use `.uop` (Ultima Online Package) files, not `.mul` files
2. **File Priority**: ClassicUO loads from `C:\Program Files (x86)\Electronic Arts\Ultima Online Classic` by default
3. **Missing Conversion**: Edited `.mul` files need to be converted to `.uop` format for the client
4. **File Sync**: Server and client must use matching files for proper rendering

---

## Root Cause Analysis

### File Format Evolution

**Legacy Format (`.mul` files):**
- Used by older clients and server emulators
- Direct binary format
- CentrED+ reads/writes this format natively

**Modern Format (`.uop` files):**
- Used by modern UO Classic client (7.0.24+)
- Package format (similar to ZIP)
- Can contain compressed or combined data
- Client prefers `.uop` over `.mul` if both exist

### File Loading Priority

**ClassicUO Loading Order:**
1. **Files Override Map** (highest priority) ← Our solution
2. `UltimaOnlineDirectory` setting (default: EA UO Classic folder)
3. Executable directory (fallback only)

**Server Loading:**
- Server reads from `MyServerSettings.FilesPath()` (typically `C:\UOShard\Ultima-Adventures\Files\`)
- Configured in `Scripts/MyServerSettings.cs` → `DataPath.cs`

---

## Solution Overview

### The Complete Solution

1. **Edit maps with CentrED+** → Updates `.mul` files in `Files\` directory
2. **Convert `.mul` to `.uop`** → Use LegacyMULConverter-N for map files
3. **Configure Files Override** → Point ClassicUO to custom files
4. **No file copying needed** → ClassicUO reads directly from `Files\`

### Key Components

- **LegacyMULConverter-N**: Converts `.mul` → `.uop` format
- **Files Override System**: ClassicUO feature to load custom files
- **Automated Scripts**: Batch/shell scripts for conversion workflow

---

## File Format Understanding

### MUL Files (Used by CentrED+ and Server)

**Map Files:**
- `map{N}.mul` - Terrain/land tiles (e.g., `map0.mul`, `map1.mul`)
- `statics{N}.mul` - Static items data (buildings, decorations)
- `staidx{N}.mul` - Static items index (points to data in statics{N}.mul)

**Common Files:**
- `tiledata.mul` - Tile/item definitions (used by all maps)
- `radarcol.mul` - Radar colors for minimap

**Total Required:**
- 6 map files (map0-5.mul)
- 6 statics files (statics0-5.mul)
- 6 staidx files (staidx0-5.mul)
- 1 tiledata.mul
- 1 radarcol.mul
- **= 20 MUL files total**

**Standard Maps:**
- **Map 0**: Felucca (896 x 512 blocks, 7168 x 4096 tiles)
- **Map 1**: Trammel (896 x 512 blocks, 7168 x 4096 tiles)
- **Map 2**: Ilshenar (288 x 200 blocks, 2304 x 1600 tiles) - Legacy version
- **Map 3**: Ilshenar (320 x 256 blocks, 2560 x 2048 tiles) - Current version
- **Map 4**: Malas (181 x 181 blocks, 1448 x 1448 tiles)
- **Map 5**: Tokuno (160 x 512 blocks, 1280 x 4096 tiles)

**Special Variations:**
- **Felucca (Post-SA)**: Uses `map0x.mul`, `staidx0x.mul`, `statics0x.mul` (with `x` suffix)
- **Note**: Most servers use the standard naming without the `x` suffix

### UOP Files (Used by ClassicUO Client)

**Map Files:**
- `map{N}LegacyMUL.uop` - Converted map data (e.g., `map0LegacyMUL.uop`)

**Important Notes:**
- ✅ **Map files** can be converted to `.uop` format
- ❌ **Statics files** remain as `.mul` (no UOP conversion needed/available)
- ✅ **tiledata.mul** and **radarcol.mul** remain as `.mul` format

### DIF Patch Files (Can Override Custom Maps)

**Dangerous Files:**
- `mapdif{N}.mul` / `mapdifl{N}.mul` - Override map terrain
- `stadif{N}.mul` / `stadifl{N}.mul` / `stadifi{N}.mul` - Override statics

**Solution**: Remove or disable these files when using custom maps

---

## Complete Workflow

### Step 1: Obtain Correct MUL Files

**Source**: [Ultima-Adventures Releases](https://github.com/FinalTwist/Ultima-Adventures/releases)

Download the client package:
```
https://github.com/FinalTwist/Ultima-Adventures/releases/download/v2.10/Ultima-Adventures-Client.zip
```

**Why**: The official EA UO Classic files may not match your server's custom content. The Ultima-Adventures release contains the correct MUL files that match the server.

**Extract to**: `C:\UOShard\Ultima-Adventures\Files\`

### Step 2: Edit Maps with CentrED+

1. Launch CentrED+ server: `Utilities\CentrED+\PEBinaries\cedserver.exe`
2. Launch CentrED+ client and connect
3. Edit map as needed
4. **Save changes** → Files automatically updated in `Files\` directory

**Files Updated:**
- `map{N}.mul` (terrain changes)
- `statics{N}.mul` (static item changes)
- `staidx{N}.mul` (static index updated)

### Step 3: Convert MUL to UOP (Map Files Only)

**Windows:**
```bash
cd C:\UOShard\Ultima-Adventures\Files
ConvertMULtoUOP.bat
# Select map number when prompted (0, 1, 2, 3, 4, or 5)
```

**Linux/Mac:**
```bash
cd C:\UOShard\Ultima-Adventures\Files
chmod +x ConvertMULtoUOP.sh
./ConvertMULtoUOP.sh
# Select map number when prompted (0, 1, 2, 3, 4, or 5)
```

**What it does:**
- Temporarily moves `multi.mul`/`multi.idx` out of the way (converter tries to process them)
- Converts `map{N}.mul` → `map{N}LegacyMUL.uop`
- Creates `.uop` file in `Files\` directory
- Restores `multi` files

**Note**: Statics files (`statics{N}.mul`, `staidx{N}.mul`) do NOT need conversion - ClassicUO reads them directly as `.mul` files.

**Special Cases:**
- **Felucca Post-SA variation**: If your server uses `map0x.mul`, `staidx0x.mul`, `statics0x.mul` (with `x` suffix), you'll need to handle these separately. Most servers use the standard naming without the `x` suffix.
- **Map 2 (Ilshenar Legacy)**: Rarely used in modern servers. Most servers use Map 3 (Ilshenar Current) instead.

### Step 4: Configure ClassicUO Files Override

**File**: `ClassicUO Launcher\ClassicUO\settings.json`

**Current Configuration:**
```json
{
  "ultimaonlinedirectory": "C:\\Program Files (x86)\\Electronic Arts\\Ultima Online Classic",
  "files_override": "C:\\UOShard\\Ultima-Adventures\\Files\\files_override.txt"
}
```

**Override File**: `Files\files_override.txt`

**Contents:**
```
# Map 0 (Felucca)
map0legacymul.uop=C:\UOShard\Ultima-Adventures\Files\map0LegacyMUL.uop
statics0.mul=C:\UOShard\Ultima-Adventures\Files\statics0.mul
staidx0.mul=C:\UOShard\Ultima-Adventures\Files\staidx0.mul

# Map 1 (Trammel)
map1legacymul.uop=C:\UOShard\Ultima-Adventures\Files\map1LegacyMUL.uop
statics1.mul=C:\UOShard\Ultima-Adventures\Files\statics1.mul
staidx1.mul=C:\UOShard\Ultima-Adventures\Files\staidx1.mul

# Common Files
tiledata.mul=C:\UOShard\Ultima-Adventures\Files\tiledata.mul
radarcol.mul=C:\UOShard\Ultima-Adventures\Files\radarcol.mul
```

### Step 5: Launch ClassicUO

1. Launch ClassicUO normally
2. ClassicUO automatically:
   - Checks `files_override.txt` first
   - Loads files from `Files\` directory
   - Falls back to EA folder for files not in override
3. **No file copying needed!**

---

## Tools and Scripts

### LegacyMULConverter-N

**Purpose**: Converts `.mul` map files to `.uop` format

**Download**: https://github.com/cbnolok/LegacyMULConverter-N/releases

**Files Required:**
- `LegacyMULCL-N.exe` - Main converter executable
- `LegacyMUL-N.dll` - Required library
- `Zlib32.dll` / `Zlib64.dll` - Compression libraries

**Location**: `C:\UOShard\Ultima-Adventures\Files\`

**Usage:**
```bash
LegacyMULCL-N.exe "C:\UOShard\Ultima-Adventures\Files"
```

**Behavior**: Automatically processes all recognized files in the directory (art, gumpart, multi, sound, maps). Errors for missing files are normal - only map files are needed.

### ConvertMULtoUOP.bat

**Purpose**: Automated conversion script for Windows

**Features:**
- Prompts for map number (0, 1, 2, 3, 4, or 5)
- Temporarily moves `multi.mul`/`multi.idx` to avoid converter errors
- Converts `map{N}.mul` → `map{N}LegacyMUL.uop`
- Creates `.uop` file in `Files\` directory
- Handles errors gracefully

**Usage:**
```bash
cd C:\UOShard\Ultima-Adventures\Files
ConvertMULtoUOP.bat
```

### ConvertMULtoUOP.sh

**Purpose**: Automated conversion script for Linux/Mac

**Features:** Same as Windows script, but for Unix systems (may require Wine/Mono for Windows executable)

**Usage:**
```bash
cd C:\UOShard\Ultima-Adventures\Files
chmod +x ConvertMULtoUOP.sh
./ConvertMULtoUOP.sh
```

### CopyStaticsToClient.bat (Legacy - Not Needed with Override)

**Purpose**: Alternative method to copy files to EA UO Classic folder

**When to use**: Only if NOT using Files Override system

**Note**: With Files Override configured, this script is **not needed**.

---

## File Locations and Sync

### Directory Structure

```
C:\UOShard\Ultima-Adventures\
├── Files\                          # Master directory for all game files
│   ├── map{N}.mul                  # Edited by CentrED+
│   ├── statics{N}.mul              # Edited by CentrED+
│   ├── staidx{N}.mul               # Edited by CentrED+
│   ├── map{N}LegacyMUL.uop         # Created by converter
│   ├── tiledata.mul                # Common file
│   ├── radarcol.mul                # Common file
│   ├── files_override.txt          # ClassicUO override configuration
│   ├── LegacyMULCL-N.exe           # Converter tool
│   └── ConvertMULtoUOP.bat         # Conversion script
│
├── ClassicUO Launcher\
│   └── ClassicUO\
│       ├── ClassicUO.exe           # Client executable
│       └── settings.json           # Client configuration
│
├── Utilities\
│   └── CentrED+\
│       └── PEBinaries\
│           └── cedserver.xml       # CentrED+ config (points to Files\)
│
└── Server\
    └── (server reads from Files\ via MyServerSettings.FilesPath())
```

### Server File Loading

**Server Configuration**: `Scripts/MyServerSettings.cs`
- Server reads from: `MyServerSettings.FilesPath()` → Typically `C:\UOShard\Ultima-Adventures\Files\`
- Server uses `.mul` files directly (no conversion needed)

### Client File Loading

**ClassicUO Configuration**: `ClassicUO Launcher\ClassicUO\settings.json`
- Primary: Files Override Map (`files_override.txt`)
- Fallback: `UltimaOnlineDirectory` → EA UO Classic folder

### CentrED+ File Loading

**CentrED+ Configuration**: `Utilities\CentrED+\PEBinaries\cedserver.xml`
- All configs point to: `C:\UOShard\Ultima-Adventures\Files\`
- Reads/writes `.mul` files directly

---

## Configuration Files

### ClassicUO settings.json

**Location**: `ClassicUO Launcher\ClassicUO\settings.json`

**Key Settings:**
```json
{
  "ultimaonlinedirectory": "C:\\Program Files (x86)\\Electronic Arts\\Ultima Online Classic",
  "files_override": "C:\\UOShard\\Ultima-Adventures\\Files\\files_override.txt"
}
```

### Files Override Map

**Location**: `Files\files_override.txt`

**Format:**
```
# Comments start with # or ;
filename=full_path_to_file

map0legacymul.uop=C:\UOShard\Ultima-Adventures\Files\map0LegacyMUL.uop
statics0.mul=C:\UOShard\Ultima-Adventures\Files\statics0.mul
staidx0.mul=C:\UOShard\Ultima-Adventures\Files\staidx0.mul
tiledata.mul=C:\UOShard\Ultima-Adventures\Files\tiledata.mul
radarcol.mul=C:\UOShard\Ultima-Adventures\Files\radarcol.mul
```

**Rules:**
- Filenames are case-insensitive (use lowercase)
- One entry per line
- Format: `filename=full_path` (no spaces around `=`)
- Comments with `#` or `;`

### CentrED+ Configuration

**Location**: `Utilities\CentrED+\PEBinaries\cedserver.xml`

**Example:**
```xml
<Map>
  <Map>c:\UOShard\Ultima-Adventures\Files\map1.mul</Map>
  <StaIdx>c:\UOShard\Ultima-Adventures\Files\staidx1.mul</StaIdx>
  <Statics>c:\UOShard\Ultima-Adventures\Files\statics1.mul</Statics>
  <Width>896</Width>
  <Height>512</Height>
</Map>
<Tiledata>c:\UOShard\Ultima-Adventures\Files\tiledata.mul</Tiledata>
<Radarcol>c:\UOShard\Ultima-Adventures\Files\radarcol.mul</Radarcol>
```

---

## Key Insights

### Critical Understanding

1. **Server and Client Must Match**
   - Server reads `.mul` files from `Files\`
   - Client must use matching files (via override or direct copy)
   - Mismatched files cause rendering issues ("UNUS" labels, missing items)

2. **Format Difference**
   - **CentrED+**: Works with `.mul` files (native format)
   - **Server**: Uses `.mul` files directly
   - **Client**: Prefers `.uop` files for maps, but can use `.mul` for statics

3. **Files Override is Superior**
   - ✅ No file copying needed
   - ✅ Keeps EA folder intact
   - ✅ Easy to enable/disable
   - ✅ Perfect for development workflow

4. **Why Official EA Files Don't Work**
   - Official EA UO Classic files may not match your server's custom content
   - **Solution**: Use files from [Ultima-Adventures releases](https://github.com/FinalTwist/Ultima-Adventures/releases)
   - These files match the server's custom content

5. **Conversion Only Needed for Maps**
   - ✅ Map files: `map{N}.mul` → `map{N}LegacyMUL.uop` (conversion required)
   - ❌ Statics files: `statics{N}.mul` / `staidx{N}.mul` (no conversion needed)
   - ❌ Common files: `tiledata.mul`, `radarcol.mul` (no conversion needed)

6. **Multi Files Are Not Needed**
   - `multi.mul`/`multi.idx` are not required for map editing
   - Converter tries to process them but fails (this is normal)
   - Scripts handle this by temporarily moving multi files

---

## Troubleshooting

### Issue: "UNUS" Labels or Missing Items

**Symptoms:**
- Static items show "UNUS" labels
- Items don't render in client
- Map changes not visible

**Causes:**
1. Client using wrong files (not matching server)
2. Files override not configured correctly
3. Missing files in override map
4. DIF patch files overriding custom content

**Solutions:**
1. ✅ Ensure `files_override.txt` includes all map files you edited
2. ✅ Verify override file path in `settings.json`
3. ✅ Check that files exist at paths specified in override
4. ✅ Remove DIF patch files (`mapdif*.mul`, `stadif*.mul`) from client directory

### Issue: Converter Shows Errors

**Symptoms:**
- Converter reports errors for `multi.mul`, `art.mul`, etc.
- But map conversion succeeds

**Solution:**
- ✅ **This is normal!** Converter processes all files, but only map files are needed
- ✅ Check if `map{N}LegacyMUL.uop` was created successfully
- ✅ Errors for other files can be ignored

### Issue: Files Override Not Working

**Symptoms:**
- ClassicUO still uses files from EA folder
- Changes not visible

**Solutions:**
1. ✅ Verify `files_override` path in `settings.json` is correct
2. ✅ Check override file exists and is readable
3. ✅ Verify file paths in override file are absolute and correct
4. ✅ Use lowercase filenames in override file
5. ✅ Check ClassicUO logs for override loading messages

### Issue: "Could not find file multiidx.mul"

**Symptoms:**
- Converter error when processing `multi.mul`

**Solution:**
- ✅ Scripts handle this automatically by moving `multi.mul`/`multi.idx` temporarily
- ✅ If running converter manually, move multi files before conversion

---

## Quick Reference

### File Locations

| Component | Reads From | Writes To |
|-----------|-----------|-----------|
| **CentrED+** | `Files\` | `Files\` |
| **Server** | `Files\` | `Files\` |
| **ClassicUO** | `Files\` (via override) | N/A |
| **Converter** | `Files\` | `Files\` |

### Standard Map Information

| Map # | Facet Name | Blocks | Tiles | Files |
|-------|-----------|--------|-------|-------|
| 0 | Felucca | 896 x 512 | 7168 x 4096 | map0.mul, statics0.mul, staidx0.mul |
| 1 | Trammel | 896 x 512 | 7168 x 4096 | map1.mul, statics1.mul, staidx1.mul |
| 2 | Ilshenar (Legacy) | 288 x 200 | 2304 x 1600 | map2.mul, statics2.mul, staidx2.mul |
| 3 | Ilshenar (Current) | 320 x 256 | 2560 x 2048 | map3.mul, statics3.mul, staidx3.mul |
| 4 | Malas | 181 x 181 | 1448 x 1448 | map4.mul, statics4.mul, staidx4.mul |
| 5 | Tokuno | 160 x 512 | 1280 x 4096 | map5.mul, statics5.mul, staidx5.mul |

**Note**: Map 2 (Ilshenar Legacy) is rarely used in modern servers. Most servers use Map 3 (Ilshenar Current).

### Workflow Summary

```
1. Download correct MUL files from Ultima-Adventures releases
   ↓
2. Edit map with CentrED+ → Updates Files\*.mul
   ↓
3. Run ConvertMULtoUOP.bat → Creates Files\*.uop
   ↓
4. ClassicUO loads via files_override.txt → Displays changes
```

### Files Needed Per Map

**For Map Editing:**
- `map{N}.mul` + `map{N}LegacyMUL.uop` (after conversion)
- `statics{N}.mul`
- `staidx{N}.mul`

**For All Maps:**
- `tiledata.mul`
- `radarcol.mul`

---

## References

### Tools and Resources

- **LegacyMULConverter-N**: https://github.com/cbnolok/LegacyMULConverter-N/releases
- **ClassicUO**: https://github.com/ClassicUO/ClassicUO
- **Ultima-Adventures Releases**: https://github.com/FinalTwist/Ultima-Adventures/releases

### Documentation Files

- `Documentation/Map-Editing-Workflow-Complete-Guide.md` - This comprehensive guide (everything you need)
- `Documentation/CentrED-Files-Reference.md` - Quick reference for CentrED+ file configuration

### Scripts

- `Files/ConvertMULtoUOP.bat` - Windows conversion script
- `Files/ConvertMULtoUOP.sh` - Linux/Mac conversion script
- `Files/files_override.txt` - ClassicUO files override configuration

---

## Conclusion

The complete solution involves:

1. ✅ Using correct MUL files from Ultima-Adventures releases
2. ✅ Editing maps with CentrED+ (updates `.mul` files)
3. ✅ Converting map files to `.uop` format (for client)
4. ✅ Configuring ClassicUO Files Override (loads from `Files\`)
5. ✅ **No file copying needed** - Everything works from one directory

This workflow ensures:
- Server and client use matching files
- Changes are immediately visible
- Original EA files remain untouched
- Easy to maintain and update


