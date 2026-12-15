# FFX overdrive mode values

The overdrive mode is a one-byte selector in each character/aeon record. For
record index `i`, its offset is `0x5644 + 0x94 * i` from the start of the
game-data payload. The stored byte is the value shown below (it is not a
zero-based position in the FFXED dropdown).

| Value | Hex | FFXED label | Interpretation |
|---:|:---:|---|---|
| 0 | `0x00` | Warrior | Named mode |
| 1 | `0x01` | Comrade | Named mode |
| 2 | `0x02` | Stoic | Named mode |
| 3 | `0x03` | Healer | Named mode |
| 4 | `0x04` | Tactician | Named mode |
| 5 | `0x05` | Victim | Named mode |
| 6 | `0x06` | Dancer | Named mode |
| 7 | `0x07` | Avenger | Named mode |
| 8 | `0x08` | Slayer | Named mode |
| 9 | `0x09` | Hero | Named mode |
| 10 | `0x0A` | Rook | Named mode |
| 11 | `0x0B` | Victor | Named mode |
| 12 | `0x0C` | Coward | Named mode |
| 13 | `0x0D` | Ally | Named mode |
| 14 | `0x0E` | Sufferer | Named mode |
| 15 | `0x0F` | Daredevil | Named mode |
| 16 | `0x10` | Loner | Named mode |
| 17 | `0x11` | `-` | Unlabelled in FFXED; meaning unknown |
| 18 | `0x12` | `-` | Unlabelled in FFXED; meaning unknown |
| 19 | `0x13` | Aeons Only | Named special mode |
| 20 | `0x14` | Boss | Named special mode |
| 21 | `0x15` | `[1]` | Source label is unclear; meaning unknown |
| 22 | `0x16` | `:` | Source label is unclear; meaning unknown |
