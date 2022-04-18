# PDT File Format
Description of the .pdt file format

## Header
| Offset | Size | Description |
| ------ | ---- | ----------- |
| 00     | 02   | ??? |
| 02     | 02   | Number of streams in the file |
| 04     | 04   | ??? |
| 08     | 04   | Sample rate? |
| 0C     | 04   | Channel count? |
| 10     | 04   | Stream entries base offset |
| 14     | 04   | Stream DSP coefficients base offset |
| 18     | 04   | Stream headers base offset |
| 1C     | 04   | Stream data base offset |

## Stream entries
| Offset | Size | Description |
| ------ | ---- | ----------- |
| 00     | 01   | Flags (01: stereo, 02: looping) |
| 01     | 03   | ??? (padding?) |
| 04     | 04   | Sample rate |
| 08     | 04   | Nybble count |
| 0C     | 04   | Loop start |
| 10     | 04   | Channel 1 (left) start |
| 14     | 02   | Channel 1 (left) DSP coefficients index |
| 16     | 02   | ??? (padding?) |
| 18     | 04   | Channel 2 (right) start |
| 1C     | 02   | Channel 2 (right) DSP coefficients index |
| 1E     | 02   | ??? (padding?) |

## Stream DSP coefficients
| Offset | Size | Description |
| ------ | ---- | ----------- |
| 00     | 20   | 8 pairs of signed 16-bit coefficient values |

## Stream headers
(TODO)