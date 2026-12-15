# FFX key-item flags

FFXED stores these as possession flags, not as ordinary two-byte inventory codes. Offsets are relative to the start of the `0x64F8`-byte game-data payload. Bit numbers are LSB-first (`bit 0` is the least-significant bit).

## Flags exposed by FFXED

| Key item / entry | Flag byte and bit | Notes |
|---|---|---|
| Cloudy Mirror | `0x44CC` bit 2 | FFXED toggle mode 6 also updates progression flags. |
| Celestial Mirror | `0x44CC` bit 3; `0x0C78` bit 0 | All listed flags must be set for FFXED to show it as owned; toggling writes both. FFXED toggle mode 7 also updates progression flags. |
| Withered Bouquet | `0x44CC` bit 0; `0x03AC` bit 0 | All listed flags must be set for FFXED to show it as owned; toggling writes both. |
| Flint | `0x44CC` bit 1; `0x03AD` bit 0 | All listed flags must be set for FFXED to show it as owned; toggling writes both. |
| Summoner's Soul | `0x44CF` bit 6 |  |
| Aeon's Soul | `0x44CF` bit 7 |  |
| Jecht's Sphere | `0x44D0` bit 0 |  |
| Rusty Sword | `0x44D0` bit 1 | FFXED toggle mode 3 also updates progression flags. |
| Tidus Crest | `0x44D0` bit 3 |  |
| Tidus Sigil | `0x44D0` bit 4 |  |
| Yuna Crest | `0x44D0` bit 5 |  |
| Yuna Sigil | `0x44D0` bit 6 |  |
| Auron Crest | `0x44D0` bit 7 |  |
| Auron Sigil | `0x44D1` bit 0 |  |
| Kimahri Crest | `0x44D1` bit 2 |  |
| Kimahri Sigil | `0x44D1` bit 3 |  |
| Wakka Crest | `0x44D1` bit 4 |  |
| Wakka Sigil | `0x44D1` bit 5 |  |
| Lulu Crest | `0x44D1` bit 6 |  |
| Lulu Sigil | `0x44D1` bit 7 |  |
| Rikku Crest | `0x44D2` bit 0 |  |
| Rikku Sigil | `0x44D2` bit 1 |  |
| Blossom Crown | `0x44D2` bit 2 |  |
| Flower Scepter | `0x44D2` bit 3 |  |
| Mark of Conquest | `0x44D1` bit 1 |  |
| Unlabelled flag | `0x44D0` bit 2 | FFXED shows this checkbox as "-"; meaning unknown. |

## Al Bhed Primer pairs

Primer I-XXVI each have two flags: a primary bit in the key-item bank and a paired bit beginning at `0x3D50`. FFXED treats the pair as one checkbox (logical AND), and setting a primer sets both bits.

| Primer | Primary flag | Paired flag |
|---|---|---|
| I | `0x44CC` bit 4 | `0x3D50` bit 0 |
| II | `0x44CC` bit 5 | `0x3D50` bit 1 |
| III | `0x44CC` bit 6 | `0x3D50` bit 2 |
| IV | `0x44CC` bit 7 | `0x3D50` bit 3 |
| V | `0x44CD` bit 0 | `0x3D50` bit 4 |
| VI | `0x44CD` bit 1 | `0x3D50` bit 5 |
| VII | `0x44CD` bit 2 | `0x3D50` bit 6 |
| VIII | `0x44CD` bit 3 | `0x3D50` bit 7 |
| IX | `0x44CD` bit 4 | `0x3D51` bit 0 |
| X | `0x44CD` bit 5 | `0x3D51` bit 1 |
| XI | `0x44CD` bit 6 | `0x3D51` bit 2 |
| XII | `0x44CD` bit 7 | `0x3D51` bit 3 |
| XIII | `0x44CE` bit 0 | `0x3D51` bit 4 |
| XIV | `0x44CE` bit 1 | `0x3D51` bit 5 |
| XV | `0x44CE` bit 2 | `0x3D51` bit 6 |
| XVI | `0x44CE` bit 3 | `0x3D51` bit 7 |
| XVII | `0x44CE` bit 4 | `0x3D52` bit 0 |
| XVIII | `0x44CE` bit 5 | `0x3D52` bit 1 |
| XIX | `0x44CE` bit 6 | `0x3D52` bit 2 |
| XX | `0x44CE` bit 7 | `0x3D52` bit 3 |
| XXI | `0x44CF` bit 0 | `0x3D52` bit 4 |
| XXII | `0x44CF` bit 1 | `0x3D52` bit 5 |
| XXIII | `0x44CF` bit 2 | `0x3D52` bit 6 |
| XXIV | `0x44CF` bit 3 | `0x3D52` bit 7 |
| XXV | `0x44CF` bit 4 | `0x3D53` bit 0 |
| XXVI | `0x44CF` bit 5 | `0x3D53` bit 1 |

## Notes

- The main key-item bit bank begins at `0x44CC` (decimal 17612). FFXED converts its bit index to byte address as `base + floor(index / 8)`, with bit number `index % 8`.
- `Celestial Mirror`, `Withered Bouquet`, and `Flint` also require a second bit at the address listed above.
- The UI includes an unlabeled bit at `0x44D0` bit 2; its meaning is not identified in the source.
- FFXED uses special progression-flag updates when toggling Cloudy Mirror, Celestial Mirror, and Rusty Sword; the table lists their possession bits, not every side effect.
