# SIRCS

## SIRCS Emulation

| Name            | Code | Control | Query | Standby | Power On |
| --------------- | ---- | ------- | ----- | ------- | -------- |
| SIRCS Emulation | 0x67 | Yes     | No    | Disable | Enable   |

### Range/Switch Code

| Length (Including Check Sum) | byte0:         |        | byte1:     |        | byte2-n:    |     | Notes |
| ---------------------------- | -------------- | ------ | ---------- | ------ | ----------- | --- | ----- |
|                              | Syntax         | Code   | Syntax     | Code   | Syntax&code |     |       |
| 0x03                         | SIRCS Category | _0xXX_ | SIRCS Data | _0xXX_ |             |     |       |

## SIRCS Code List

| Button Label on Remote Commander | SIRCS Category | SIRCS Data |
| -------------------------------- | -------------- | ---------- |
| INPUT                            | 0x01           | 0x25       |
| POWER                            | 0x01           | 0x15       |
| WIDE MODE                        | 0xA4           | 0x3D       |
| dot                              | 0x97           | 0x1D       |
| DISPLAY                          | 0x01           | 0x3A       |
| RETURN                           | 0x97           | 0x23       |
| OPTIONS                          | 0x97           | 0x36       |
| HOME                             | 0x01           | 0x60       |
| CURSOR UP                        | 0x01           | 0x74       |
| CURSOR DOWN                      | 0x01           | 0x75       |
| CURSOR LEFT                      | 0x01           | 0x34       |
| CURSOR RIGHT                     | 0x01           | 0x33       |
| SELECT                           | 0x01           | 0x65       |
| 1                                | 0x01           | 0x00       |
| 2                                | 0x01           | 0x01       |
| 3                                | 0x01           | 0x02       |
| 4                                | 0x01           | 0x03       |
| 5                                | 0x01           | 0x04       |
| 6                                | 0x01           | 0x05       |
| 7                                | 0x01           | 0x06       |
| 8                                | 0x01           | 0x07       |
| 9                                | 0x01           | 0x08       |
| 0                                | 0x01           | 0x09       |
| CC(Only U/C/M/LA)                | 0xA4           | 0x10       |
| VOLUME UP                        | 0x01           | 0x12       |
| VOLUME DOWN                      | 0x01           | 0x13       |
| MUTING                           | 0x01           | 0x14       |
| CH/PROG UP                       | 0x01           | 0x10       |
| CH/PROG DOWN                     | 0x01           | 0x11       |
| JUMP                             | 0x01           | 0x3B       |

Last modified: 29 Jul 2024
