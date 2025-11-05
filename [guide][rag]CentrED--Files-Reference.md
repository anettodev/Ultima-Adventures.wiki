# CentrED+ Files Reference

## Overview

CentrED+ uses XML configuration files to specify which MUL files to load for each map. All configuration files are located in `Utilities\CentrED+\PEBinaries\`.

## MUL Files Used by CentrED+

### Map-Specific Files (per map)

Each map uses three files:
- **`map{N}.mul`** - Map terrain data (land tiles)
- **`statics{N}.mul`** - Static items data (items placed on the map)
- **`staidx{N}.mul`** - Static items index file (points to data in statics{N}.mul)

### Common Files (used by all maps)

- **`tiledata.mul`** - Tile definitions (what each tile/item looks like)
- **`radarcol.mul`** - Radar colors (for minimap display)

## Configuration Files

### Main Configuration
- **`cedserver.xml`** - Default configuration (currently set to Map 1)

### Map-Specific Configurations

| Configuration File | Map Name | Map Number | Files Used |
|-------------------|----------|------------|------------|
| `cedserver.xml` | Default | 1 | map1.mul, statics1.mul, staidx1.mul |
| `cedserver - Sosaria.xml` | Sosaria | 1 | map1.mul, statics1.mul, staidx1.mul |
| `cedserver - lodoria.xml` | Lodoria | 0 | map0.mul, statics0.mul, staidx0.mul |
| `cedserver - Ilshenar.xml` | Ilshenar | 3 | map3.mul, statics3.mul, staidx3.mul |
| `cedserver - Malas.xml` | Malas | 4 | map4.mul, statics4.mul, staidx4.mul |
| `cedserver - Tokuno.xml` | Tokuno | 5 | map5.mul, statics5.mul, staidx5.mul |
| `cedserver - TerMur.xml` | TerMur | ? | (not configured in current files) |

## Current Configuration

All CentrED+ configurations point to:
```
C:\UOShard\Ultima-Adventures\Files\
```

### File Paths Used

**Map 0 (Lodoria/Felucca):**
- `C:\UOShard\Ultima-Adventures\Files\map0.mul`
- `C:\UOShard\Ultima-Adventures\Files\statics0.mul`
- `C:\UOShard\Ultima-Adventures\Files\staidx0.mul`

**Map 1 (Sosaria/Trammel):**
- `C:\UOShard\Ultima-Adventures\Files\map1.mul`
- `C:\UOShard\Ultima-Adventures\Files\statics1.mul`
- `C:\UOShard\Ultima-Adventures\Files\staidx1.mul`

**Map 2 (Ilshenar):**
- `C:\UOShard\Ultima-Adventures\Files\map2.mul`
- `C:\UOShard\Ultima-Adventures\Files\statics2.mul`
- `C:\UOShard\Ultima-Adventures\Files\staidx2.mul`

**Map 3 (Ilshenar):**
- `C:\UOShard\Ultima-Adventures\Files\map3.mul`
- `C:\UOShard\Ultima-Adventures\Files\statics3.mul`
- `C:\UOShard\Ultima-Adventures\Files\staidx3.mul`

**Map 4 (Malas):**
- `C:\UOShard\Ultima-Adventures\Files\map4.mul`
- `C:\UOShard\Ultima-Adventures\Files\statics4.mul`
- `C:\UOShard\Ultima-Adventures\Files\staidx4.mul`

**Map 5 (Tokuno):**
- `C:\UOShard\Ultima-Adventures\Files\map5.mul`
- `C:\UOShard\Ultima-Adventures\Files\statics5.mul`
- `C:\UOShard\Ultima-Adventures\Files\staidx5.mul`

**Common Files:**
- `C:\UOShard\Ultima-Adventures\Files\tiledata.mul`
- `C:\UOShard\Ultima-Adventures\Files\radarcol.mul`

## XML Configuration Structure

Each configuration file follows this structure:

```xml
<?xml version="1.0"?>
<CEDConfig Version="6">
  <Language>..\Language\English.ini</Language>
  <Port>2597</Port>
  <Map>
    <Map>c:\UOShard\Ultima-Adventures\Files\map{N}.mul</Map>
    <StaIdx>c:\UOShard\Ultima-Adventures\Files\staidx{N}.mul</StaIdx>
    <Statics>c:\UOShard\Ultima-Adventures\Files\statics{N}.mul</Statics>
    <Width>{width}</Width>
    <Height>{height}</Height>
    <Prefix>0</Prefix>
    <Format>0x0000000C</Format>
  </Map>
  <Tiledata>c:\UOShard\Ultima-Adventures\Files\tiledata.mul</Tiledata>
  <Radarcol>c:\UOShard\Ultima-Adventures\Files\radarcol.mul</Radarcol>
  <Accounts>
    <Account>
      <Name>developer</Name>
      <PasswordHash>21232f297a57a5a743894a0e4a801fc3</PasswordHash>
      <AccessLevel>255</AccessLevel>
      <LastPos x="{x}" y="{y}"/>
      <Regions/>
    </Account>
  </Accounts>
  <Regions/>
</CEDConfig>
```

## Map Dimensions

| Map | Width | Height | Description |
|-----|-------|--------|-------------|
| 0 | 896 | 512 | Felucca/Lodoria |
| 1 | 896 | 512 | Trammel/Sosaria |
| 2 | 288 | 200 | Britannia (old) |
| 3 | 320 | 256 | Ilshenar |
| 4 | 181 | 181 | Malas |
| 5 | 160 | 512 | Tokuno |

## Summary

**CentrED+ uses these MUL files:**

### For Each Map (0-5):
1. `map{N}.mul` - Terrain data
2. `statics{N}.mul` - Static items data
3. `staidx{N}.mul` - Static items index

### For All Maps:
1. `tiledata.mul` - Tile/item definitions
2. `radarcol.mul` - Radar colors

**Total files needed:**
- 6 map files (map0.mul through map5.mul)
- 6 statics files (statics0.mul through statics5.mul)
- 6 staidx files (staidx0.mul through staidx5.mul)
- 1 tiledata.mul
- 1 radarcol.mul

**= 20 MUL files total**

## Workflow Integration

1. **CentrED+ edits** → Updates files in `C:\UOShard\Ultima-Adventures\Files\`
2. **Convert MUL to UOP** → `ConvertMULtoUOP.bat` creates `.uop` files
3. **ClassicUO loads** → Uses `files_override.txt` to load from `Files\` directory
4. **No file copying needed** → Everything works from the same `Files\` directory!

