Sneaksters and SneakTool use a custom file format for storing level information. Version 1 of the file format was working well enough, but the way different actors were distinguished was causing it to become quite bloated. To combat this, v2 of the format will store all actors together in a single section, differentiating them by ID.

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
The NODE section contains a list of the node-sets used by actors in the level (especially guards).

## NODE Section header
| Data | Type/Length |
| ---- | ----------- |
| Section marker "NODE" | 4-character string |
| Number of node sets | Unsigned int (4 bytes) |
| Offset of node set #n | Unsigned short (2 bytes) * n |

Following the "Number of node sets" data, the offsets of each of the node-sets as unsigned shorts will be laid out as an array.
 
## Per-node-set data
| Data | Type/Length |
| ---- | ----------- |
| X position | Unsigned short (2 bytes) |
| Y position | Unsigned short (2 bytes) |
| Flags | Unsigned short (2 bytes) |


# Less Bad NODE Section
This version of the NODE section is designed to be less bad.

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