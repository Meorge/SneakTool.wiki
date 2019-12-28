# Table of actors
| Actor ID | Actor Name |
| -------- | ---------- |
| 0 | [Spawn Point](#0---Spawn-Point) |
| 1 | [Exit Point](#1---Exit-Point) |
| 2 | [Visibility Beacon](#2---Visibility-Beacon) |
| 3 | [Gemstone](#3---Gemstone) |
| 4 | [Gemstone Sack](#4---Gemstone-Sack) |
| 5 | [Guard](#5---Guard) |
| 6 | [Security Camera](#6---Security-Camera) |
| 7 | [Step Switch](#7---Step-Switch) |
| 8 | [Cage] (#8---Cage) |
| 9 | [Rotating Room](#9---Rotating-Room) |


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

## 7 - Step Switch
**UNIMPLEMENTED**

Thieves can trigger a Step Switch by standing on top of it. When triggered, the Target Event they are attached to will be set *continually* to `true`.

If a Prerequisite Event ID is set, Thieves will be unable to activate the switch unless the Prerequisite Event is set to `true`.

If bit 32 is true, then the Step Switch will only set the Target Event to `true` when there is something on top of it.

| Bits | Data | Type/Length |
| ---- | ---- | ----------- |
| 0-15 | Target Event ID | Unsigned short (2 bytes) |
| 16-31 | Prerequisite Event ID | Unsigned short (2 bytes) |
| 32 | Needs Constant Pressure | Boolean |
| 33-63 | Unused | n/a |

## 8 - Cage
**UNIMPLEMENTED**

Cages will reflect the state of their Trigger Event. They can be initialized either raised or lowered.

| Bits | Data | Type/Length |
| ---- | ---- | ----------- |
| 0-15 | Trigger Event ID | Unsigned short (2 bytes) |
| 16 | Start lowered | Boolean |
| 17-63 | Unused | n/a |

## 9 - Rotating Room
**UNIMPLEMENTED**

Rotating Rooms take up a space of 3 tiles by 3 tiles. They can be rotated either by the Eyes or via the Trigger Event.

Whenever the Rotating Room is "at rest" (meaning it is not currently rotating), it will continuously check its Trigger Events and begin to rotate if they are `true`. If you only want it to rotate when its Trigger Event is *set to `true`*, set bit 53 "Listen to stale events" to `true`.

The sprite has four bits for determining which of its sides are open.

| Bits | Data | Type/Length |
| ---- | ---- | ----------- |
| 0-15 | CW Trigger Event ID | Unsigned short (2 bytes) |
| 16-31 | CCW Trigger Event ID | Unsigned short (2 bytes) |
| 32-47 | Prerequisite Event ID | Unsigned short (2 bytes) |
| 48 | Eyes Can Rotate? | Boolean |
| 49 | North Open | Boolean |
| 50 | West Open | Boolean |
| 51 | East Open | Boolean |
| 52 | South Open | Boolean |
| 53 | Listen to stale events | Boolean |
| 54-63 | Unused | n/a |