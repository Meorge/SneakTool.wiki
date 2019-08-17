# Table of actors
| Actor ID | Actor Name |
| -------- | ---------- |
| 0 | Spawn Point |
| 1 | Exit Point |
| 2 | Visibility Beacon |
| 3 | Gemstone |
| 4 | Gemstone Sack |
| 5 | Guard |
| 6 | Security Camera |
| 7 | Trap Tile |


# Actors

## 0 - Spawn Point
Determines where the Thieves spawn into the level. There can be only one.
No data or settings.

## 1 - Exit Point
Determines the exit manhole the Thieves will exit the level from. There can be only one.
No data or settings.

## 2 - Visibility Beacon
When Thieves are within one of these beacons, their location will be visible to Eyes in the Sky.
Visibility Beacons can be configured to hide Thieves instead, if desired.

| Bits | Data | Type/Length |
| ---- | ---- | ----------- |
| 0-15 | Radius | Unsigned short (2 bytes) |
| 16 | Invert Visibility? | Boolean |
| 17-63 | Unused | n/a |

## 3 - Gemstone
Objects that the Thieves are searching for and putting into the Gemstone Sack.
No data or settings.

## 4 - Gemstone Sack
Object that Thieves need to deposit the Gemstones into to complete the level.
No data or settings.

## 5 - Guard
Guards patrol a given area defined by a node-set. When a Thief crosses their line of vision, they begin to pursue the Thief. If they catch the Thief... we haven't programmed that in yet.

| Bits | Data | Type/Length |
| ---- | ---- | ----------- |
| 0-15 | Node-set ID | Unsigned short (2 bytes) |
| 16-63 | Unused | n/a |

## 6 - Security Camera
**UNIMPLEMENTED**

Security Cameras watch a given area and alert all Guards if they spot a Thief.

| Bits | Data | Type/Length |
| ---- | ---- | ----------- |
| 0-7 | Initial rotation | Unsigned char (1 byte) |
| 8-15 | Rotation speed | Unsigned char (1 byte) |
| 16-63 | Unused | n/a |

## 7 - Trap Tile
**UNIMPLEMENTED**

Trap Tiles will alert all Guards in the area if a Thief steps on them. They cannot be disabled by the Eyes in the Sky.

| Bits | Data | Type/Length |
| ---- | ---- | ----------- |
| 0-15 | Width | Unsigned short (2 bytes) |
| 16-31 | Height | Unsigned short (2 bytes) |
| 32-63 | Unused | n/a |
