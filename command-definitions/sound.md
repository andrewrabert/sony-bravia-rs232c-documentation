# Sound

## Sound Mode

| Name       | Code | Control | Query | Standby | Power On |
| ---------- | ---- | ------- | ----- | ------- | -------- |
| Sound Mode | 0x30 | Yes     | No    | Disable | Enable   |

### Range/Switch Code

| Length (Including Check Sum) | byte0: Syntax | byte0: Code | byte1: Syntax | byte1: Code | byte2-n: Syntax&code | Notes |
| ---------------------------- | ------------- | ----------- | ------------- | ----------- | -------------------- | ----- |
| 0x02                         | Toggle        | 0x00        |               |             |                      | [1]   |
| 0x03                         | Direct        | 0x01        | Standard      | 0x01        |                      |       |
| 0x03                         | Direct        | 0x01        | Cinema        | 0x04        |                      |       |
| 0x03                         | Direct        | 0x01        | Sports        | 0x05        |                      |       |
| 0x03                         | Direct        | 0x01        | Music         | 0x06        |                      |       |
| 0x03                         | Direct        | 0x01        | Game          | 0x07        |                      |       |

[1]: Values in the cycle are defined as follows.

## Speaker Off

| Name        | Code | Control | Query | Standby | Power On |
| ----------- | ---- | ------- | ----- | ------- | -------- |
| Speaker Off | 0x36 | Yes     | No    | Disable | Enable   |

### Range/Switch Code

| Length (Including Check Sum) | byte0: Syntax | byte0: Code | byte1: Syntax | byte1: Code | byte2-n: Syntax&code | Notes |
| ---------------------------- | ------------- | ----------- | ------------- | ----------- | -------------------- | ----- |
| 0x02                         | Toggle        | 0x00        |               |             |                      |       |
| 0x03                         | Direct        | 0x01        | OFF           | 0x00        |                      |       |
| 0x03                         | Direct        | 0x01        | ON            | 0x01        |                      |       |

Last modified: 29 Jul 2024
