# Picture

## Picture Mode

| Name         | Code | Control | Query | Standby | Power On |
| ------------ | ---- | ------- | ----- | ------- | -------- |
| Picture Mode | 0x20 | Yes     | No    | Disable | Enable   |

### Range/Switch Code

| Length (Including Check Sum) | byte0: Syntax | byte0: Code | byte1: Syntax | byte1: Code | byte2-n: Syntax&code | Notes |
| ---------------------------- | ------------- | ----------- | ------------- | ----------- | -------------------- | ----- |
| 0x02                         | Toggle        | 0x00        |               |             |                      | [1]   |
| 0x03                         | Direct        | 0x01        | Vivid         | 0x00        |                      |       |
| 0x03                         | Direct        | 0x01        | Standard      | 0x01        |                      |       |
| 0x03                         | Direct        | 0x01        | Cinema        | 0x02        |                      |       |
| 0x03                         | Direct        | 0x01        | Custom        | 0x03        |                      |       |
| 0x03                         | Direct        | 0x01        | Game          | 0x08        |                      |       |
| 0x03                         | Direct        | 0x01        | Graphics      | 0x09        |                      |       |

[1]: Values in the cycle are defined as byte1 of the Direct command.

## Picture

| Name    | Code | Control | Query | Standby | Power On |
| ------- | ---- | ------- | ----- | ------- | -------- |
| Picture | 0x23 | Yes     | No    | Disable | Enable   |

### Range/Switch Code

| Length (Including Check Sum) | byte0: Syntax | byte0: Code | byte1: Syntax | byte1: Code | byte2-n: Syntax&code | Notes |
| ---------------------------- | ------------- | ----------- | ------------- | ----------- | -------------------- | ----- |
| 0x03                         | Up/Down       | 0x00        | Up            | 0x00        |                      |       |
| 0x03                         | Up/Down       | 0x00        | Down          | 0x01        |                      |       |
| 0x03                         | Direct        | 0x01        | Values        | 0xXX        |                      | [2]   |

[2]: Max./min. values are defined for each regional spec.

## Brightness

| Name       | Code | Control | Query | Standby | Power On |
| ---------- | ---- | ------- | ----- | ------- | -------- |
| Brightness | 0x24 | Yes     | No    | Disable | Enable   |

### Range/Switch Code

| Length (Including Check Sum) | byte0: Syntax | byte0: Code | byte1: Syntax | byte1: Code | byte2-n: Syntax&code | Notes |
| ---------------------------- | ------------- | ----------- | ------------- | ----------- | -------------------- | ----- |
| 0x03                         | Up/Down       | 0x00        | Up            | 0x00        |                      |       |
| 0x03                         | Up/Down       | 0x00        | Down          | 0x01        |                      |       |
| 0x03                         | Direct        | 0x01        | Values        | 0xXX        |                      | [3]   |

[3]: Max./min. values are defined for each regional spec.

## Color (Colour)

| Name           | Code | Control | Query | Standby | Power On |
| -------------- | ---- | ------- | ----- | ------- | -------- |
| Color (Colour) | 0x25 | Yes     | No    | Disable | Enable   |

### Range/Switch Code

| Length (Including Check Sum) | byte0: Syntax | byte0: Code | byte1: Syntax | byte1: Code | byte2-n: Syntax&code | Notes |
| ---------------------------- | ------------- | ----------- | ------------- | ----------- | -------------------- | ----- |
| 0x03                         | Up/Down       | 0x00        | Up            | 0x00        |                      |       |
| 0x03                         | Up/Down       | 0x00        | Down          | 0x01        |                      |       |
| 0x03                         | Direct        | 0x01        | Values        | 0xXX        |                      | [4]   |

[4]: Max./min. values are defined for each regional spec.

## Hue

| Name | Code | Control | Query | Standby | Power On |
| ---- | ---- | ------- | ----- | ------- | -------- |
| Hue  | 0x26 | Yes     | No    | Disable | Enable   |

### Range/Switch Code

| Length (Including Check Sum) | byte0: Syntax | byte0: Code | byte1: Syntax | byte1: Code | byte2-n: Syntax&code | byte2-n: Code | Notes |
| ---------------------------- | ------------- | ----------- | ------------- | ----------- | -------------------- | ------------- | ----- |
| 0x04                         | Up/Down       | 0x00        | Red           | 0x00        | Up                   | 0x00          | [5]   |
| 0x04                         | Up/Down       | 0x00        | Green         | 0x01        | Down                 | 0x01          | [5]   |
| 0x04                         | Direct        | 0x01        | Red           | 0x00        | Values               | 0xnn          | [5]   |
| 0x04                         | Direct        | 0x01        | Green         | 0x01        | Values               | 0xnn          | [5]   |

[5]: Max./min. values are defined for each regional spec.

## Sharpness

| Name      | Code | Control | Query | Standby | Power On |
| --------- | ---- | ------- | ----- | ------- | -------- |
| Sharpness | 0x28 | Yes     | No    | Disable | Enable   |

### Range/Switch Code

| Length (Including Check Sum) | byte0: Syntax | byte0: Code | byte1: Syntax | byte1: Code | byte2-n: Syntax&code | Notes |
| ---------------------------- | ------------- | ----------- | ------------- | ----------- | -------------------- | ----- |
| 0x03                         | Up/Down       | 0x00        | Up            | 0x00        |                      |       |
| 0x03                         | Up/Down       | 0x00        | Down          | 0x01        |                      |       |
| 0x03                         | Direct        | 0x01        | Values        | 0xXX        |                      | [6]   |

[6]: Max./min. values are defined for each regional spec.

## Cine Motion (Cinema Drive)

| Name                       | Code | Control | Query | Standby | Power On |
| -------------------------- | ---- | ------- | ----- | ------- | -------- |
| Cine Motion (Cinema Drive) | 0x2A | Yes     | No    | Disable | Enable   |

### Range/Switch Code

| Length (Including Check Sum) | byte0: Syntax | byte0: Code | byte1: Syntax | byte1: Code | byte2-n: Syntax&code | Notes |
| ---------------------------- | ------------- | ----------- | ------------- | ----------- | -------------------- | ----- |
| 0x02                         | Off           | 0x00        |               |             |                      | [7]   |
| 0x02                         | Auto          | 0x01        |               |             |                      | [7]   |

[7]: Changes only current input. Values which are supported are defined for each regional spec.

Last modified: 29 Jul 2024
