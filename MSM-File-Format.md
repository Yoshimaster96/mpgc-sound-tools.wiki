# MSM File Format
Description of the .msm file format

## Header
| Offset | Size | Description |
| ------ | ---- | ----------- |
| 00     | 04   | Magic "GSND" |
| 04     | 04   | ??? |
| 08     | 04   | Total file size |
| 0C     | 04   | ??? |
| 10     | 04   | Chunk 0 offset |
| 14     | 04   | Chunk 0 size |
| 18     | 04   | Chunk 1 offset |
| 1C     | 04   | Chunk 1 size |
| 20     | 04   | Chunk 2 offset |
| 24     | 04   | Chunk 2 size |
| 28     | 04   | Chunk 3 offset |
| 2C     | 04   | Chunk 3 size |
| 30     | 04   | Chunk 4 offset |
| 34     | 04   | Chunk 4 size |
| 38     | 04   | Chunk 5 offset |
| 3C     | 04   | Chunk 5 size |
| 40     | 04   | Chunk 6 offset |
| 44     | 04   | Chunk 6 size |
| 48     | 04   | Chunk 7 offset |
| 4C     | 04   | Chunk 7 size |
| 50     | 04   | Chunk 8 offset |
| 54     | 04   | Chunk 8 size |
| 58     | 08   | ??? (padding?) |

## Chunk 0
| Offset | Size | Description |
| ------ | ---- | ----------- |
| 00     | 01   | sndInit() parameter 0 (u8 voices) |
| 01     | 01   | sndInit() parameter 1 (u8 music) |
| 02     | 01   | sndInit() parameter 2 (u8 sfx) |
| 03     | 01   | ??? |
| 04     | 04   | ??? |
| 08     | 01   | ??? |
| 09     | 01   | ??? |
| 0A     | 01   | ??? |
| 0B     | 01   | ??? |
| 0C     | 01   | ??? |
| 0D     | 01   | ??? |
| 0E     | 01   | ??? |
| 0F     | 01   | ??? |
| 10     | 04   | ??? |
| 14     | 04   | sndInit() parameter 5 (???) |
| 18     | 04   | ??? |
| 1C     | 04   | ??? |
| 20     | 08   | ??? (padding?) |
| 28     | 01   | Number of ??? entries? |
| 29     | NN   | 1 byte per ??? entry? |

## Chunk 1
(TODO)

## Chunk 2
An array of structs with the following format fill the entire chunk:
| Offset | Size | Description |
| ------ | ---- | ----------- |
| 00     | 02   | Group ID |
| 02     | 02   | ??? |
| 04     | 04   | Group data offset (in chunk 5) |
| 08     | 04   | Group data size |
| 0C     | 04   | .samp data offset (in chunk 6) |
| 10     | 04   | .samp sata size |
| 14     | 0C   | ??? (padding?) |

## Chunk 3
An array of structs with the following format fill the entire chunk:
| Offset | Size | Description |
| ------ | ---- | ----------- |
| 00     | 02   | Sequence group ID |
| 02     | 02   | ??? |
| 04     | 04   | Sequence data offset (from .SNG base offset in chunk 5) |
| 08     | 04   | Sequence data size |
| 0C     | 01   | ??? |
| 0D     | 01   | ??? |
| 0E     | 02   | ??? (padding?) |

## Chunk 4
(TODO)

## Chunk 5
Each group begins with the following header (no sizes are given):
| Offset | Size | Description |
| ------ | ---- | ----------- |
| 00     | 04   | .pool data offset |
| 04     | 04   | .proj data offset |
| 08     | 04   | .sdir data offset |
| 0C     | 04   | .SNG data base offset |

## Chunk 6
.samp data is located here

## Chunk 7
(TODO)

## Chunk 8
| Offset | Size | Description |
| ------ | ---- | ----------- |
| 00     | 01   | Number of ??? entries? |
| 01     | 01   | Size of each ??? entry? |
| 02     | NN   | 6 (always?) bytes per ??? entry? |
