Sneaksters and SneakTool use a custom file format for storing level information.

# File header

|        Data        |    Type/Length.    |
| ------------------ | ------------------ |
| File marker "LEVL" | 4-character string |
| Offset of TILE section | Unsigned int (4 bytes) |
| Length of TILE section | Unsigned int (4 bytes) |
| Offset of GEMS section | Unsigned int (4 bytes) |
| Length of GEMS section | Unsigned int (4 bytes) |
| Offset of PTRL section | Unsigned int (4 bytes) |
| Length of PTRL section | Unsigned int (4 bytes) |
| Offset of GSAC section | Unsigned int (4 bytes) |
| Length of GSAC section | Unsigned int (4 bytes) |
| Offset of BEAC section | Unsigned int (4 bytes) |
| Length of BEAC section | Unsigned int (4 bytes) |
| Offset of SPWN section | Unsigned int (4 bytes) |

All offsets here are relative to the start of the file.

# TILE Section
The TILE section contains a list of all of the tiles (or rooms) in the level.

TILE section header:

| Data | Type/Length |
| ---- | ----------- |
| Section marker "TILE" | 4-character string |
| Number of tiles | Unsigned int (4 bytes) |

## Per-tile data
Following the TILE header is the first individual tile item. Tile items are formatted as follows:

| Data | Type/Length |
| ---- | ----------- |
| X position | Unsigned short (2 bytes) |
| Y position | Unsigned short (2 bytes) |
| Flags | Unsigned short (2 bytes) |

### Room flags

| Bit | Data |
| ---- | ----------- |
| 0 (least significant) | Top wall |
| 1 | Right wall |
| 2 | Bottom wall |
| 3 | Left wall |
| 4 | Top door |
| 5 | Right door |
| 6 | Bottom door |
| 7 (most significant) | Left door |


# GEMS Section
The GEMS section contains a list of all of the gemstones in the level.

GEMS section header:

| Data | Type/Length |
| ---- | ----------- |
| Section marker "GEMS" | 4-character string |
| Number of gems | Unsigned int (4 bytes) |

## Per-gem data
Following the GEMS header is the first individual gem item. Gem items are formatted as follows:

| Data | Type/Length |
| ---- | ----------- |
| X position | Unsigned short (2 bytes) |
| Y position | Unsigned short (2 bytes) |
| Flags | Unsigned short (2 bytes) |

### Gem Flags
At present, there aren't any flag values for gems.


# PTRL Section
The PTRL section contains a list of the Patrol Guards in the level.

PTRL section header:

| Data | Type/Length |
| ---- | ----------- |
| Section marker "PTRL" | 4-character string |
| Number of guards | Unsigned int (4 bytes) |

## Per-Guard data
Following the PTRL header is the first individual guard item. Guard items are formatted as follows:

| Data | Type/Length |
| ---- | ----------- |
| X position | Unsigned short (2 bytes) |
| Y position | Unsigned short (2 bytes) |
| Number of nodes | Unsigned short (2 bytes) |
| Offset of nodes (relative to start of Guard) | Integer (4 bytes) |

### Guard Node data

| Data | Type/Length |
| ---- | ----------- |
| X position | Unsigned short (2 bytes) |
| Y position | Unsigned short (2 bytes) |


# GSAC Section
The GSAC section contains a list of the Gem Sacks in the level.

GSAC section header:

| Data | Type/Length |
| ---- | ----------- |
| Section marker "GSAC" | 4-character string |
| Number of sacks | Unsigned int (4 bytes) |

## Per-Gem Sack data
Following the GSAC header is the first individual Gem Sack item. Gem Sacks are formatted as follows:

| Data | Type/Length |
| ---- | ----------- |
| X position | Unsigned short (2 bytes) |
| Y position | Unsigned short (2 bytes) |
| Flags | Unsigned short (2 bytes) |

## Gem Sack flags
At present, there aren't any flag values for Gem Sacks.

# BEAC Section
The BEAC section contains a list of the Visibility Beacons in the level.

BEAC section header:

| Data | Type/Length |
| ---- | ----------- |
| Section marker "BEAC" | 4-character string |
| Number of beacons | Unsigned int (4 bytes) |

## Per-Beacon data
Following the BEAC header is the first individual Beacon item. Beacons are formatted as follows:

| Data | Type/Length |
| ---- | ----------- |
| X position | Unsigned short (2 bytes) |
| Y position | Unsigned short (2 bytes) |
| Radius | Unsigned short (2 bytes) |

# SPWN Section
The SPWN section contains the X and Y coordinates of the Thieves' initial spawn points, as well as the exit manhole.

| Data | Type/Length |
| ---- | ----------- |
| Section marker "SPWN" | 4-character string |
| X position of spawn point | Unsigned short (2 bytes) |
| Y position of spawn point | Unsigned short (2 bytes) |
| X position of exit manhole | Unsigned short (2 bytes) |
| Y position of exit manhole | Unsigned short (2 bytes) |