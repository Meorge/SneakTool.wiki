Sneaksters and SneakTool use a custom file format for storing level information. Version 2 of the file format didn't have much in the way of space for level-wide metadata. Version 3 will hopefully address this.

# File header

|        Data        |    Type/Length.    |
| ------------------ | ------------------ |
| File marker "LEVL" | 4-character string |
| Offset of TILE section | Unsigned int (4 bytes) |
| Length of TILE section | Unsigned int (4 bytes) |
| Offset of ACTR section | Unsigned int (4 bytes) |
| Length of ACTR section | Unsigned int (4 bytes) |
| Offset of NODE section | Unsigned int (4 bytes) |
| Length of NODE section | Unsigned int (4 bytes) |
| Offset of NAME section | Unsigned int (4 bytes) |
| Length of NAME section | Unsigned int (4 bytes) |

All offsets here are relative to the start of the file.

# TILE Section
The TILE section contains a list of all of the tiles (or rooms) in the level.

## TILE section header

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


# ACTR Section
The ACTR section contains a list of all of the actors in the level.

## ACTR section header

| Data | Type/Length |
| ---- | ----------- |
| Section marker "ACTR" | 4-character string |
| Number of actors | Unsigned int (4 bytes) |


## Per-actor data
Following the ACTR section header is the first actor item. Actor items are formatted as follows:

| Data | Type/Length |
| ---- | ----------- |
| Actor ID | Unsigned short (2 bytes) |
| X position | Unsigned short (2 bytes) |
| Y position | Unsigned short (2 bytes) |
| Data/settings | 8 bytes |

Read the Actor Documentation for more info on how each actor works individually.

# NODE Section
The NODE section contains node set data, used for guard paths (and maybe other things too).

## NODE Section header
| Data | Type/Length |
| ---- | ----------- |
| Section marker "NODE" | 4-character string |
| Number of node sets | Unsigned int (4 bytes) |

## Per-Node-Set data
| Data | Type/Length |
| ---- | ----------- |
| Length | Unsigned short (2 bytes) |
| Nodes | Node data (Length x 6 bytes) |

### Per-Node data
| Data | Type/Length |
| ---- | ----------- |
| X position | Unsigned short (2 bytes) |
| Y position | Unsigned short (2 bytes) |
| Flags | Unsigned short (2 bytes) |


# NAME Section
The NAME section contains the level's name, translated into multiple languages.

## NAME Section header
| Data | Type/Length |
| ---- | ----------- |
| Section marker "NAME" | 4-character string |
| Number of name translations | Unsigned int (4 bytes) |

## Per-Name Data
| Data | Type/Length |
| ---- | ----------- |
| Language code | 2-character string |
| Translated name | Null-terminated string |

