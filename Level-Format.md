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