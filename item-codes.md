# FFX two-byte item-code table

Codes are shown in the two-byte order stored in an inventory slot (first byte, then second byte).
For ordinary items, the stored pair is `item ID 0x20`; FFXED stores its `OptionItem` bytes in the opposite order.
The table contains the 250 entries in FFXED's item selector, including special battle/monster actions and the empty-slot sentinel.
Slot offsets are listed separately in [item-slot-table.md](./item-slot-table.md).

| FFXED entry | Stored bytes | FFXED label |
|---:|:---:|---|
| 0 | `00 20` | Potion |
| 1 | `01 20` | Hi-Potion |
| 2 | `02 20` | X-Potion |
| 3 | `03 20` | Mega-Potion |
| 4 | `04 20` | Ether |
| 5 | `05 20` | Turbo Ether |
| 6 | `06 20` | Phoenix Down |
| 7 | `07 20` | Mega Phoenix |
| 8 | `08 20` | Elixir |
| 9 | `09 20` | Megalixir |
| 10 | `0A 20` | Antidote |
| 11 | `0B 20` | Soft |
| 12 | `0C 20` | Eye Drops |
| 13 | `0D 20` | Echo Screen |
| 14 | `0E 20` | Holy Water |
| 15 | `0F 20` | Remedy |
| 16 | `10 20` | Power Distiller |
| 17 | `11 20` | Mana Distiller |
| 18 | `12 20` | Speed Distiller |
| 19 | `13 20` | Ability Distiller |
| 20 | `14 20` | Al Bhed Potion |
| 21 | `15 20` | Healing Water |
| 22 | `16 20` | Tetra Elemental |
| 23 | `17 20` | Antarctic Wind |
| 24 | `18 20` | Arctic Wind |
| 25 | `19 20` | Ice Gem |
| 26 | `1A 20` | Bomb Fragment |
| 27 | `1B 20` | Bomb Core |
| 28 | `1C 20` | Fire Gem |
| 29 | `1D 20` | Electro Marble |
| 30 | `1E 20` | Lightning Marble |
| 31 | `1F 20` | Lightning Gem |
| 32 | `20 20` | Fish Scale |
| 33 | `21 20` | Dragon Scale |
| 34 | `22 20` | Water Gem |
| 35 | `23 20` | Grenade |
| 36 | `24 20` | Frag Grenade |
| 37 | `25 20` | Sleeping Grenade |
| 38 | `26 20` | Dream Powder |
| 39 | `27 20` | Silence Grenade |
| 40 | `28 20` | Smoke Bomb |
| 41 | `29 20` | Shadow Gem |
| 42 | `2A 20` | Shining Gem |
| 43 | `2B 20` | Blessed Gem |
| 44 | `2C 20` | Supreme Gem |
| 45 | `2D 20` | Poison Gem |
| 46 | `2E 20` | Silver Hourglass |
| 47 | `2F 20` | Gold Hourglass |
| 48 | `30 20` | Candle of Life |
| 49 | `31 20` | Petrify Grenade |
| 50 | `32 20` | Farplane Shadow |
| 51 | `33 20` | Farplane Wind |
| 52 | `34 20` | Designer Wallet |
| 53 | `35 20` | Dark Matter |
| 54 | `36 20` | Chocobo Feather |
| 55 | `37 20` | Chocobo Wing |
| 56 | `38 20` | Lunar Curtain |
| 57 | `39 20` | Light Curtain |
| 58 | `3A 20` | Star Curtain |
| 59 | `3B 20` | Healing Spring |
| 60 | `3C 20` | Mana Spring |
| 61 | `3D 20` | Stamina Spring |
| 62 | `3E 20` | Soul Spring |
| 63 | `3F 20` | Purifying Salt |
| 64 | `40 20` | Stamina Tablet |
| 65 | `41 20` | Mana Tablet |
| 66 | `42 20` | Twin Stars |
| 67 | `43 20` | Stamina Tonic |
| 68 | `44 20` | Mana Tonic |
| 69 | `45 20` | Three Stars |
| 70 | `46 20` | Power Sphere |
| 71 | `47 20` | Mana Sphere |
| 72 | `48 20` | Speed Sphere |
| 73 | `49 20` | Ability Sphere |
| 74 | `4A 20` | Fortune Sphere |
| 75 | `4B 20` | Attribute Sphere |
| 76 | `4C 20` | Special Sphere |
| 77 | `4D 20` | Skill Sphere |
| 78 | `4E 20` | Wht Magic Sphere |
| 79 | `4F 20` | Blk Magic Sphere |
| 80 | `50 20` | Master Sphere |
| 81 | `51 20` | Lv. 1 Key Sphere |
| 82 | `52 20` | Lv. 2 Key Sphere |
| 83 | `53 20` | Lv. 3 Key Sphere |
| 84 | `54 20` | Lv. 4 Key Sphere |
| 85 | `55 20` | HP Sphere |
| 86 | `56 20` | MP Sphere |
| 87 | `57 20` | Strength Sphere |
| 88 | `58 20` | Defense Sphere |
| 89 | `59 20` | Magic Sphere |
| 90 | `5A 20` | Magic Def Sphere |
| 91 | `5B 20` | Agility Sphere |
| 92 | `5C 20` | Evasion Sphere |
| 93 | `5D 20` | Accuracy Sphere |
| 94 | `5E 20` | Luck Sphere |
| 95 | `5F 20` | Clear Sphere |
| 96 | `60 20` | Return Sphere |
| 97 | `61 20` | Friend Sphere |
| 98 | `62 20` | Teleport Sphere |
| 99 | `63 20` | Warp Sphere |
| 100 | `64 20` | Map |
| 101 | `65 20` | Rename Card |
| 102 | `66 20` | Musk |
| 103 | `67 20` | Hypello Potion |
| 104 | `68 20` | Shining Thorn |
| 105 | `69 20` | Pendulum |
| 106 | `6A 20` | Amulet |
| 107 | `6B 20` | Door To Tomorrow |
| 108 | `6C 20` | Wings to Discovery |
| 109 | `6D 20` | Gambler's Spirit |
| 110 | `6E 20` | Underdog's Secret |
| 111 | `6F 20` | Winning Formula |
| 112 | `17 31` | Summon |
| 113 | `18 31` | Grand Summon |
| 114 | `94 30` | Chaos Grenade |
| 115 | `AA 30` | Black Hole |
| 116 | `AB 30` | Sunburst |
| 117 | `B3 30` | Super Elixir |
| 118 | `B4 30` | Final Elixir |
| 119 | `B8 30` | Ultra NulAll |
| 120 | `BC 30` | Hyper Mighty G |
| 121 | `BF 30` | Hyper Vitality |
| 122 | `C6 30` | Trio of 9999 |
| 123 | `C8 30` | Miracle Drink |
| 124 | `C9 30` | Hot Spurs |
| 125 | `CA 30` | Eccentrick |
| 126 | `E3 30` | Requiem |
| 127 | `CC 30` | Sonic Wings |
| 128 | `D5 60` | Energy Ray |
| 129 | `D4 60` | Energy Blast |
| 130 | `D0 30` | Meteor Strike |
| 131 | `D7 60` | Hellfire |
| 132 | `D3 30` | Aerospark |
| 133 | `D9 60` | Thor's Hammer |
| 134 | `D6 30` | Heavenly Strike |
| 135 | `DB 60` | Diamond Dust |
| 136 | `D9 30` | Impulse |
| 137 | `DD 60` | Mega Flare |
| 138 | `DC 30` | Pain |
| 139 | `DF 60` | Oblivion |
| 140 | `E1 30` | Wakizashi |
| 141 | `E2 30` | Zanmato |
| 142 | `DE 40` | Cindy Mighty Guard |
| 143 | `E5 30` | Camisade |
| 144 | `E7 30` | Razzia |
| 145 | `E9 30` | Passado |
| 146 | `E6 60` | Delta Attack |
| 147 | `04 40` | Seed Burst |
| 148 | `42 40` | Bomb Self-Destruct |
| 149 | `2A 40` | Ochu Earthquake |
| 150 | `0F 40` | Berserk |
| 151 | `2F 40` | Maelstrom |
| 152 | `14 40` | Thrust Kick |
| 153 | `05 40` | Sand Worm Swallow |
| 154 | `08 40` | Sand Worm Earthquake |
| 155 | `72 60` | Confuse |
| 156 | `15 40` | Water Spurt |
| 157 | `21 40` | Sonic Wave |
| 158 | `12 40` | Rifle |
| 159 | `13 40` | Flamethrower |
| 160 | `87 40` | Wrong! |
| 161 | `29 40` | Electrocute |
| 162 | `09 40` | Splasher Self-Destruct |
| 163 | `3A 40` | Emblem of Fate |
| 164 | `0D 60` | Doze Ball |
| 165 | `0E 60` | Blind Ball |
| 166 | `0F 60` | Mute Ball |
| 167 | `0C 60` | Blitzball Rush |
| 168 | `22 60` | Gatling Gun |
| 169 | `21 60` | Mana Beam |
| 170 | `73 60` | Guided Missiles |
| 171 | `A9 60` | Mortibsorption |
| 172 | `F3 60` | Dispel All |
| 173 | `74 60` | Cross Cleave |
| 174 | `70 60` | Blind |
| 175 | `71 60` | Sleep |
| 176 | `80 60` | Hellbiter |
| 177 | `81 60` | Mind Blast |
| 178 | `82 60` | Mega Death |
| 179 | `C5 60` | Negation |
| 180 | `94 60` | Gravija |
| 181 | `9C 60` | Giga-Graviton |
| 182 | `7A 60` | Osmose |
| 183 | `7B 60` | Curse |
| 184 | `84 60` | Jecht Beam |
| 185 | `C8 60` | Jecht Bomber |
| 186 | `C9 60` | Triumphant Grasp |
| 187 | `86 60` | Ultimate Jecht Shot |
| 188 | `35 60` | Lord Ochu falls asleep. |
| 189 | `2E 60` | Geosgaeno Swallow |
| 190 | `B2 40` | Paean of the Heavens |
| 191 | `B4 40` | Putrid Breath |
| 192 | `B5 40` | Mega Gastric Juice |
| 193 | `B7 40` | Gastric Juice Blast |
| 194 | `B9 40` | Hyper Blaster |
| 195 | `E2 40` | Space-Time Vorpal |
| 196 | `F2 40` | 99999 Needles |
| 197 | `BD 40` | Hades Claws |
| 198 | `EF 40` | Pop Fly |
| 199 | `C2 40` | Fangs of Hell |
| 200 | `C5 40` | Drain Touch |
| 201 | `C6 40` | Poison Touch |
| 202 | `CD 40` | Venemous Stab |
| 203 | `C3 40` | Black Stare |
| 204 | `C4 40` | Shockwave |
| 205 | `D6 40` | Goodnight |
| 206 | `D0 40` | Salvo |
| 207 | `D5 40` | Shinryudan |
| 208 | `F7 40` | Toxic Cloud |
| 209 | `FC 40` | Condemn |
| 210 | `FA 40` | Rainbow |
| 211 | `FB 40` | Convergence |
| 212 | `BF 60` | Slime |
| 213 | `FE 40` | Contamination |
| 214 | `BF 40` | Shining |
| 215 | `F6 40` | Eraser |
| 216 | `D8 40` | Ethereal Cannon |
| 217 | `D9 40` | Ultra Spark |
| 218 | `F4 40` | Armageddon |
| 219 | `17 41` | Dark Shiva Heavenly Strike |
| 220 | `14 41` | Dark Ixion Attack 1 |
| 221 | `15 41` | Dark Ixion Attack 2 |
| 222 | `13 41` | Thundaja |
| 223 | `16 41` | Dark Ixion Aerospark |
| 224 | `1B 41` | Dark Bahamut Impulse |
| 225 | `1C 41` | Dark Anima Attack |
| 226 | `1D 41` | Dark Anima Pain |
| 227 | `09 41` | Dark Yojimbo Wakizashi |
| 228 | `2B 41` | Extra 44 (Dispel Attack) |
| 229 | `01 41` | Dark Cindy Camisade |
| 230 | `27 41` | Dark Sandy Attack |
| 231 | `00 41` | Dark Sandy Razzia |
| 232 | `04 41` | Calamity |
| 233 | `02 41` | Dark Mindy Passado |
| 234 | `06 41` | Dark Cindy Delta Attack |
| 235 | `29 41` | Tera-Graviton |
| 236 | `2A 41` | Penance Mighty Guard |
| 237 | `20 41` | Obliteration |
| 238 | `1F 41` | Immolation |
| 239 | `21 41` | Judgment Day |
| 240 | `77 60` | Biora |
| 241 | `E7 60` | Possess Valefor |
| 242 | `E8 60` | Possess Ifrit |
| 243 | `E9 60` | Possess Ixion |
| 244 | `EA 60` | Possess Shiva |
| 245 | `EB 60` | Possess Bahamut |
| 246 | `ED 60` | Possess Anima |
| 247 | `EC 60` | Possess Yojimbo |
| 248 | `EE 60` | Possess Magus Sisters |
| 249 | `FF 00` | Nothing |

## Lookup notes

- The 112 standard inventory items use pairs `00 20` through `6F 20` (IDs 0-111).
- Other entries are matched by reversing the two bytes of the corresponding FFXED `OptionItem` value.
- `FF 00` is FFXED's `Nothing`/empty-slot sentinel.
