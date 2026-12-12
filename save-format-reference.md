# Final Fantasy X HD save format notes

Offsets below are byte offsets from the start of the `0x64F8`-byte game-data
payload. The PC file begins with this payload; its extra trailing bytes are not
part of the checksum.

## Containers and checksum

| Format recognized by FFXED | File size | Payload notes |
|---|---:|---|
| Raw PS2 save | `0x64F8` (25,848) | Payload only |
| PC | `0x6900` (26,880) | Payload plus `0x408` (1,032) trailing bytes |
| Switch | `0x6900` (26,880) | Recognized by size; do not assume PC wrapper handling |
| PS Vita `.bin` | `0x68F8` (26,872) | FFXED reads the payload starting at file offset 8 |
| PSU | `0xFC00` (64,512) | Container |
| PS2 virtual memory card | `0x840000` (8,650,752) | Container; FFXED searches for an embedded save |

PC and Switch share a recognized file size; size alone does not distinguish
their container behavior.

- CRC range: `[0x40, 0x64F8)`; the first `0x40` bytes are excluded.
- CRC: MSB-first CCITT-style, polynomial `0x1021`, initial value `0xFFFF`,
  final XOR `0xFFFF`; table entry `0xFF` is forced to zero.
- While calculating, treat bytes `0x64F4` and `0x64F5` as zero.
- Store the result little-endian at both `0x001A` and `0x64F4`.
- FFXED sets byte `0x4000` to `0xFE` before saving.

## Useful game-data offsets

Multi-byte integers are little-endian. Unless noted, widths are bytes.

| Offset | Width | Meaning |
|---:|---:|---|
| `0x00F8` | 1 | Spawn point |
| `0x00FA` | 2 | Room number |
| `0x00FC` | 4 | Game time, seconds |
| `0x06C` + `4 * character` | 4 | Affection for the first seven characters |
| `0xC2C` | 2 | Storyline progress |
| `0xC60` | 4 | Gil donated to O'aka (IEEE-754 float) |
| `0x3D54` | 4 | Battles fought |
| `0x3D88` | 4 | Gil |
| `0x3DEC` | 4 | Tidus overdrive count |
| `0x3DE4` | 1 | Yojimbo compatibility |
| `0x3DE8` | 1 | Yojimbo compatibility mode; stored values 0, 1, and 2 display as modes 1, 2, and 3 in FFXED |
| `0x043C` | 2 | FFXED labels this "Total Struck Towards" in the Lightning Bolt Dodging panel; exact meaning is unclear |
| `0x043E` | 2 | Total lightning dodges |
| `0x0440` | 2 | Consecutive lightning dodges |

### Characters and aeons

FFXED selects among 18 records in this order: Tidus, Yuna, Auron, Kimahri,
Wakka, Lulu, Rikku, Seymour, Valefor, Ifrit, Ixion, Shiva, Bahamut, Anima,
Yojimbo, Cindy, Sandy, Mindy. For record index `i`, the character panel adds
`0x94 * i` to these offsets:

| Base offset | Width | Meaning |
|---:|---:|---|
| `0x5610` | 4 | Base HP |
| `0x5614` | 4 | Base MP |
| `0x5618`–`0x561F` | 1 each | Strength, Defense, Magic, Magic Defense, Agility, Luck, Evasion, Accuracy |
| `0x5624` | 4 | Ability points |
| `0x5628` | 4 | Current HP |
| `0x562C` | 4 | Current MP |
| `0x5643` | 1 | Poison damage percentage |
| `0x5644` | 1 | Overdrive mode |
| `0x5645` | 1 | Overdrive gauge |
| `0x5638` | 1 | Activation state |
| `0x5647` | 1 | Sphere level |
| `0x564A`–`0x5655` | 12 | Character ability bitset (mapping below) |
| `0x5660` | 4 | Enemies defeated |

Character names are 19-byte fields at `0x638C + 0x14 * i`.
The numeric overdrive-mode selector mapping is documented in
[overdrive-modes.md](./overdrive-modes.md).

#### Character ability bits

The ability bitset is 12 bytes (96 bits) per character. For character record
index `i` and bit index `b`, the byte address is
`0x564A + 0x94*i + floor(b/8)` and the bit within that byte is `b % 8`
(LSB-first). Each cell below lists its bit numbers explicitly.

| Byte offset (record 0) | Bits 0–3 | Bits 4–7 |
|---:|---|---|
| `0x564A` | 0 Attack; 1 Item; 2 Switch; 3 Escape | 4 Weapon; 5 Armor; 6 Delay Attack; 7 Delay Buster |
| `0x564B` | 0 Sleep Attack; 1 Silence Attack; 2 Dark Attack; 3 Zombie Attack | 4 Sleep Buster; 5 Silence Buster; 6 Dark Buster; 7 Triple Foul |
| `0x564C` | 0 Power Break; 1 Magic Break; 2 Armor Break; 3 Mental Break | 4 Mug; 5 Quick Hit; 6 Steal; 7 Use |
| `0x564D` | 0 Flee; 1 Pray; 2 Cheer; 3 Aim | 4 Focus; 5 Reflex; 6 Luck; 7 Jinx |
| `0x564E` | 0 Lancet; 1 Defend; 2 Guard; 3 Sentinel | 4 Spare Change; 5 Threaten; 6 Provoke; 7 Entrust |
| `0x564F` | 0 Copycat; 1 Doublecast; 2 Bribe; 3 Cure | 4 Cura; 5 Curaga; 6 NulFrost; 7 NulBlaze |
| `0x5650` | 0 NulShock; 1 NulTide; 2 Scan; 3 Esuna | 4 Life; 5 Full-Life; 6 Haste; 7 Hastega |
| `0x5651` | 0 Slow; 1 Slowga; 2 Shell; 3 Protect | 4 Reflect; 5 Dispel; 6 Regen; 7 Holy |
| `0x5652` | 0 Auto-Life; 1 Blizzard; 2 Fire; 3 Thunder | 4 Water; 5 Fira; 6 Blizzara; 7 Thundara |
| `0x5653` | 0 Watera; 1 Firaga; 2 Blizzaga; 3 Thundaga | 4 Waterga; 5 Bio; 6 Demi; 7 Death |
| `0x5654` | 0 Drain; 1 Osmose; 2 Flare; 3 Ultima | 4 Shield; 5 Boost; 6 Dismiss; 7 Unlabelled in FFXED |
| `0x5655` | 0 Pilfer Gil; 1 Full Break; 2 Extract Power; 3 Extract Mana | 4 Extract Speed; 5 Extract Ability; 6 Nab Gil; 7 Quick Pockets |

### Inventory and equipment

- **Item inventory:** 112 slots. The two-byte item code for slot `n` is at
  `0x3F0C + 2*n`; its quantity is at `0x410C + n`.
- **Monster Arena capture counters:** FFXED's bulk action operates on 104
  bytes from `0x424C` through `0x42B3`; see
  [monster-arena-capture-counts.md](./monster-arena-capture-counts.md).
- **Key items:** possession flags and paired Al Bhed Primer flags are documented
  in [key-item-flags.md](./key-item-flags.md).
- **Equipment:** 200 records, each `0x16` (22) bytes, beginning at `0x44DC`.
  FFXED's UI orders equipped items, inventory items, then special aeon
  equipment; do not assume the UI slot number is the record index.
- Within an equipment record: `+0..+1` name code (2 bytes), `+2` occupied flag
  (bit 0), `+4` character, `+5` weapon/armor type, `+6` equipped-on character,
  `+8` damage formula, `+9` attack power, `+0A` critical-hit percentage,
  `+0B` ability capacity, appearance at `+0C..+0D`, and four auto-ability
  codes at `+0E..+0F`, `+10..+11`, `+12..+13`, and `+14..+15`.
- **Sphere grid:** node data begins at `0x222C`, with two bytes per node.
  The seven character position values are two bytes each at `0x312C` through
  `0x3138`.
