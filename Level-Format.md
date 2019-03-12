Sneaksters and SneakTool use a custom file format for storing level information.

# File header

|        Data        |    Type/Length.    |
| ------------------ | ------------------ |
| File marker "LEVL" | 4-character string |
| Offset of TILE section | Unsigned int |
| Length of TILE section | Unsigned int |
| Offset of GEMS section | Unsigned int |
| Length of GEMS section | Unsigned int |
| Offset of PTRL section | Unsigned int |
| Length of PTRL section | Unsigned int |
| Offset of GSAC section | Unsigned int |
| Length of GSAC section | Unsigned int |

# TILE Section
The TILE section contains a list of all of the tiles (or rooms) in the level.

TILE section header:

| Data | Type/Length |
| ---- | ----------- |
| Section marker "TILE" | 4-character string |
| Number of tiles | Unsigned int |

## Per-tile data
Following the TILE header is the first individual tile item. Tile items are formatted as follows:

| Data | Type/Length |
| ---- | ----------- |
| X position | Unsigned short |
| Y position | Unsigned short |
| Flags | Unsigned short |

TODO: Write more about flags

# GEMS Section
The GEMS section contains a list of all of the gemstones in the level.

GEMS section header:

| Data | Type/Length |
| ---- | ----------- |
| Section marker "GEMS" | 4-character string |
| Number of gems | Unsigned int |

## Per-gem data
Following the GEMS header is the first individual gem item. Gem items are formatted as follows:

| Data | Type/Length |
| ---- | ----------- |
| X position | Unsigned short |
| Y position | Unsigned short |
| Flags | Unsigned short |

TODO: Write more about flags
