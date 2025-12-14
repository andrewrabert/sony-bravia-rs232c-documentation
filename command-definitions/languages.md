# Languages

## Language Command

| Name     | Code | Control | Query | Standby | Power On |
| -------- | ---- | ------- | ----- | ------- | -------- |
| Language | 0x07 |         |       |         |          |

**Range/Switch Code**

| Length (Including Check Sum) | byte0: Syntax | byte0: Code | byte1: Syntax             | byte1: Code | byte2-n: Syntax&code | Notes |
| ---------------------------- | ------------- | ----------- | ------------------------- | ----------- | -------------------- | ----- |
| 0x05                         | Reserved      | 0x00        | Please refer to Languages |             |                      | [1]   |

[1]: Lowercase Letter: ISO639-2 3-byte Language Code.
Uppercase Letter(ex: "CHT" "CHS"): Sony's internal definition.

## Language Codes

- Lowercase Letter: ISO639-2 (3 byte Language Code)
- Uppercase Letter: BRAVIA Professional Display definition (i.e. "CHT", "CHS")

| Language              | Byte[1]-[3] |
| --------------------- | ----------- |
| Arabic                | "ara"       |
| Bulgarian             | "bul"       |
| Catalan               | "cat"       |
| Chinese (Simplified)  | "CHS"       |
| Chinese (Traditional) | "CHT"       |
| Croatian              | "hrv"       |
| Czech                 | "cze"       |
| Danish                | "dan"       |
| Dutch                 | "dut"       |
| English               | "eng"       |
| Estonian              | "est"       |
| Finnish               | "fin"       |
| French                | "fre"       |
| German                | "ger"       |
| Greek                 | "gre"       |
| Hebrew                | "heb"       |
| Hungarian             | "hun"       |
| Indonesian            | "ind"       |
| Italian               | "ita"       |
| Japanese              | "jpn"       |
| Kazakh                | "kaz"       |
| Latvian               | "lav"       |
| Lithuanian            | "lit"       |
| Norwegian             | "nor"       |
| Persian               | "per"       |
| Polish                | "pol"       |
| Portuguese            | "por"       |
| Romanian              | "rum"       |
| Russian               | "rus"       |
| Slovak                | "slo"       |
| Slovenian             | "slv"       |
| Spanish               | "spa"       |
| Swahili               | "swa"       |
| Swedish               | "swe"       |
| Thai                  | "tha"       |
| Turkish               | "tur"       |
| Ukrainian             | "ukr"       |
| Vietnamese            | "vie"       |

Last modified: 24 Dec 2019
