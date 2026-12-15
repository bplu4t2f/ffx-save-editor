# FFX equipment codes

Codes are shown in ascending file-offset order. All record offsets are relative to the `0x64F8`-byte game-data payload.

Equipment record `n` begins at `0x44DC + 0x16*n` (22 bytes per record). Its FFXED fields are:

| Record bytes | Field |
|---:|---|
| `+0x00..+0x01` | Name selector (2-byte code) |
| `+0x02` | Slot occupied |
| `+0x03` | Unlabelled control byte |
| `+0x04` | Eligible character index |
| `+0x05` | Type (1 byte) |
| `+0x06` | Character currently equipped on; `0xFF` means not equipped |
| `+0x08` | Damage formula (1 byte) |
| `+0x0B` | Auto-ability capacity (1 byte) |
| `+0x0C..+0x0D` | Appearance (2-byte code) |
| `+0x0E..+0x0F`, `+0x10..+0x11`, `+0x12..+0x13`, `+0x14..+0x15` | Auto-ability slots 1-4 (2-byte codes) |

FFXED passes the high address of a multi-byte field to its byte-array helper, which reads/writes backward. The tables below reverse the source option bytes to show actual ascending file order.

## Equipment name selector

Codes `00 50`-`A9 50` select an entry whose displayed name depends on character. `00 00` is FFXED's final placeholder entry. The aeon equipment list uses generic dash labels.

| Code | Index | Tidus | Yuna | Auron | Kimahri | Wakka | Lulu | Rikku |
|:---:|---:|---|---|---|---|---|---|---|
| `00 50` | 0 | Caladbolg | Nirvana | Masamune | Spirit Lance | World Champion | Onion Knight | Godhand |
| `01 50` | 1 | Brotherhood | Staff | Dull Blade | Spear | Official Ball | Moogle | Claw |
| `02 50` | 2 | Taming Sword | Herding Staff | Beastmaster | Taming Spear | Catcher | Trapper Mog | Iron Grip |
| `03 50` | 3 | Crystal Sword | Arc Arcana | Conqueror | Quadforce | Four-on-One | Moomba Quartet | Deus Ex Machina |
| `04 50` | 4 | Excalibur | Abraxas | Heaven's Cloud | Gungnir | Grand Slam | Soul of Mog | Kaiser Knuckles |
| `05 50` | 5 | Ragnarok | Heavenly Axis | Muramasa | Luin | Blowout | Space Soul | Victorix |
| `06 50` | 6 | Balmung | Judgment | Alkaid | Gae Bolg | Rout | Space Master | Unlimited |
| `07 50` | 7 | Save the Queen | Seraphim Rod | Peacemaker | Venus Gospel | Tie Breaker | Space King | Warmonger |
| `08 50` | 8 | Heartbreaker | Rod of Roses | Genji Blade | Highwind | Winning Streak | Space Force | Overload |
| `09 50` | 9 | Lionheart | Nimbus Rod | Dragonkiller | Berserker | Scoring Spree | Space Energy | Override |
| `0A 50` | 10 | Durandal | Wonder Wing | Painkiller | Horn of the Ronso | Triple Score | Comet Cactuar | Golden Arm |
| `0B 50` | 11 | Ascalon | Wing Wand | Divider | Chariot | Double Score | Star Cactuar | Golden Hand |
| `0C 50` | 12 | Ambitious | Wonder Wand | The Nameless | Transmuter | Rookie Star | Lord Cactuar | Ironside |
| `0D 50` | 13 | Hrunting | Laevatein | Ogrekiller | Kain's Lance | Buzzerbeater | Space Power | Battle Freak |
| `0E 50` | 14 | Longsword | Staff | Dull Blade | Spear | Official Ball | Moogle | Claw |
| `0F 50` | 15 | Astral Sword | Astral Rod | Murasame | Astral Spear | Overtime | Magical Cactuar | Infinity |
| `10 50` | 16 | Apocalypse | Chaos Rod | Riot Blade | Chaos Lance | Penalty Master | Chaotic Cait Sith | Tempest Claw |
| `11 50` | 17 | Longsword | Staff | Dull Blade | Spear | Official Ball | Moogle | Claw |
| `12 50` | 18 | Longsword | Staff | Dull Blade | Spear | Official Ball | Moogle | Claw |
| `13 50` | 19 | Master Sword | Power Staff | Master Ogre | Giant Spear | Ace Striker | Space Warrior | Spartan |
| `14 50` | 20 | Runemaster | Shining Staff | Master Djinn | Titan Lance | Ace Wizard | Space Mage | Brunhilde |
| `15 50` | 21 | Warlock | Faerie Staff | Matoya's Blade | Eldritch Lance | Over the Top | Mana Mog | Valkyrie |
| `16 50` | 22 | Arc Sword | Magistral Rod | Inducer | Shamanic Spear | Halftime | Cactuar Wizard | Magical Rave |
| `17 50` | 23 | Gilventure | El Dorado | Gilmonger | Prospector | Free Agent | Space Bandit | Stickyfingers |
| `18 50` | 24 | Tri-Steel | Tri-Rod | Ichimonji | Trident | Tricolor | Moomba Trio | Rising Sun |
| `19 50` | 25 | Helter-Skelter | Wicked Wand | Corruptor | Vicious Lance | Triple Penalty | Abaddon Cait Sith | Typhoon Claw |
| `1A 50` | 26 | Vendetta | Nemesis Rod | Ashura | Dragoon Lance | Turnover | Vengeful Cactuar | Untouchable |
| `1B 50` | 27 | Avenger | Defender | Kotetsu | Rebel Lance | Rematch | Raging Cactuar | Tit-for-Tat |
| `1C 50` | 28 | P-Steel | P-Staff | P-Blade | P-Lance | P-Ball | P-Mog | P-Claw |
| `1D 50` | 29 | M-Steel | M-Staff | M-Blade | M-Lance | M-Ball | M-Mog | M-Claw |
| `1E 50` | 30 | S-Steel | S-Staff | S-Blade | S-Lance | S-Ball | S-Mog | S-Claw |
| `1F 50` | 31 | A-Steel | A-Staff | A-Blade | A-Lance | A-Ball | A-Mog | A-Claw |
| `20 50` | 32 | Prism Steel | Prism Rod | Prism Blade | Prism Spear | Prism Ball | Prism Cactuar | Prism Claw |
| `21 50` | 33 | Mirage Sword | Mirage Rod | Mirage Blade | Mirage Lance | Mirage Ball | Booster Cactuar | Mirage Claw |
| `22 50` | 34 | Lifesaver | Healing Rod | Lifegiver | Healer Spear | Comeback | Medical Mog | Survivor |
| `23 50` | 35 | Sonic Steel | Wind Rod | Sonic Blade | Sonic Lance | Breakaway | Swift Cactuar | Vanguard |
| `24 50` | 36 | Vigilante | Conductor | Sentry | Detector | First Goal | Cactuar Spy | Sonar |
| `25 50` | 37 | Dance Macabre | Punisher | Assassin Blade | Thanatos Lance | Sudden Death | Wicked Cait Sith | Executioner |
| `26 50` | 38 | Largamente | Impasse | Blockade | Net Spear | Timeout | Chronos Cait Sith | Clockwork |
| `27 50` | 39 | Gravestone | Calcite Staff | Stillblade | Rock Buster | Stone Cold | Stone Cait Sith | Colossus |
| `28 50` | 40 | Sidewinder | Bizarre Staff | Venomous Blade | Venom Spike | Violation | Toxic Cait Sith | Manticore Claw |
| `29 50` | 41 | Nightmare | Staff of Thorns | Dozing Blade | Hypnos Spear | Sleeper | Dreamy Cait Sith | Lights Out |
| `2A 50` | 42 | Mage Masher | Reticent Staff | Tacit Blade | Mage Hunter | Muffler | Mute Cait Sith | Mage Masher |
| `2B 50` | 43 | Nightbringer | Darkness Staff | Dark Blade | Darkbringer | Blackout | Dark Cait Sith | Jammer |
| `2C 50` | 44 | Knight Sword | Monk Staff | Ogre Blade | Knight Lance | Power Play | Power Mog | Iron Claw |
| `2D 50` | 45 | Wizard Sword | Mage's Staff | Djinn Blade | Wizard Lance | Virtuoso | Magician Mog | The Ogre |
| `2E 50` | 46 | Double-Edge | Dual Rod | Dual Blade | Twin Lance | Double Header | Moomba Duo | Dual Claw |
| `2F 50` | 47 | Razzmatazz | Ominous Rod | Chaos Blade | Calamity Spear | Double Penalty | Ominous Cait Sith | Hurricane Claw |
| `30 50` | 48 | Deathbringer | Death Wand | Critical Blade | Matador Spear | Rough Play | Fatal Cait Sith | Ninja Claw |
| `31 50` | 49 | Stunning Steel | Entangling Rod | Stunner | Web Lance | Delay of Game | Late Cait Sith | Clock Hand |
| `32 50` | 50 | Basilisk Steel | Break Rod | Gorgon Gaze | Break Lance | T.K.O. | Fossil Cait Sith | Break Knuckles |
| `33 50` | 51 | Poison Steel | Beladonna Wand | Spider's Kiss | Snakehead | Rulebreaker | Noxious Cait Sith | Poison Claw |
| `34 50` | 52 | Lullaby Steel | Lullaby Rod | Peaceful Slumber | Dream Lance | Dream Team | Sleepy Cait Sith | Daydreamer |
| `35 50` | 53 | Muted Steel | Rod of Silence | Soundless Scream | Silent Spear | Noisebreaker | Quiet Cait Sith | Tongue Holder |
| `36 50` | 54 | Twilight Steel | Rod of Darkness | Blurry Moon | Dusk Lance | Blind Pass | Blinding Cait Sith | Eye Poker |
| `37 50` | 55 | Hunter's Sword | Rod of Wisdom | Hunter's Blade | Hunter's Spear | Scout | Cactuar Scope | Hawkeye |
| `38 50` | 56 | Flametongue | Rod of Fire | Fire Blade | Heat Lance | Fire Ball | Fire Moomba | Hot Knuckles |
| `39 50` | 57 | Ice Brand | Rod of Ice | Frost Blade | Ice Lance | Ice Ball | Ice Moomba | Ice Claw |
| `3A 50` | 58 | Lightning Steel | Rod of Lightning | Thunder Blade | Thunder Spear | Thunder Ball | Thunder Moomba | Shocking Fist |
| `3B 50` | 59 | Liquid Steel | Rod of Water | Water Blade | Tidal Spear | Water Ball | Water Moomba | Tidal Knuckles |
| `3C 50` | 60 | Variable Steel | Malleable Staff | Shiranui | Shapeshifter | All-Rounder | Morphing Mog | Flexible Arm |
| `3D 50` | 61 | Force Saber | Force Rod | Basara Blade | Force Lance | Ovation | Moomba Force | Force Knuckles |
| `3E 50` | 62 | Baroque Sword | Ductile Rod | Shimmering Blade | Halberd | Switch Hitter | Variable Mog | Devastator |
| `3F 50` | 63 | Sorcery Sword | Sorcery Rod | Spiritual Blade | Magic Lance | Trickster | Moomba Mage | Magic Knuckles |
| `40 50` | 64 | Soldier's Saber | Full Metal Rod | Knight Blade | Full Metal Spear | Striker | Moomba Warrior | Buster Knuckles |
| `41 50` | 65 | Rune Steel | Rune Rod | Rune Blade | Rune Lance | Rune Ball | Rune Mog | Magic Claw |
| `42 50` | 66 | Enchanted Sword | Enchanted Rod | Magic Blade | Enchanted Lance | Magic Ball | Magical Mog | Magic Glove |
| `43 50` | 67 | Fencing Saber | Rod of Striking | Warblade | Striking Spear | Hyper Ball | Buster Mog | Buster Claw |
| `44 50` | 68 | Warrior's Sword | Rod of Beating | Nodachi | Heavy Spear | Power Ball | Attack Mog | Buster Glove |
| `45 50` | 69 | Slasher | Spiked Rod | Katana | Harpoon | Center Forward | Stinger Mog | Barbed Knuckles |
| `46 50` | 70 | Longsword | Staff | Dull Blade | Spear | Official Ball | Moogle | Claw |
| `47 50` | 71 | Longsword | Staff | Dull Blade | Spear | Official Ball | Moogle | Claw |
| `48 50` | 72 | Longsword | Staff | Dull Blade | Spear | Official Ball | Moogle | Claw |
| `49 50` | 73 | Longsword | Staff | Dull Blade | Spear | Official Ball | Moogle | Claw |
| `4A 50` | 74 | Endless Road | Solomon Ring | Overlord | Pride of the Ronso | Indomitable | Samantha Soul | Dreadnought |
| `4B 50` | 75 | Genji Shield | Arcane Ring | Genji Bracer | Genji Armlet | Super Goalie | Minerva Bangle | Atlas |
| `4C 50` | 76 | Emblem | Mythical Ring | Dragon Lord | Sage's Armlet | High Spirits | Mythical Bangle | Celestial |
| `4D 50` | 77 | Crystal Shield | Sophia Ring | Glutton | Crystal Armlet | Final Four | Draupnir | Invincible |
| `4E 50` | 78 | Aegis Shield | Aegis Ring | Resistant | Aegis Armlet | Great Four | Aegis Bangle | Armada |
| `4F 50` | 79 | Golem Shield | Sheltering Ring | Warder | Adamantite | The Guardian | Precious Bangle | Triumph |
| `50 50` | 80 | Revive Shield | Saviour Ring | Immortal | Orichalcum | Automatic | Imperial Bangle | Intrepid |
| `51 50` | 81 | Rescue Shield | Healing Ring | Healer | Safe Passage | First Aid | Auto Bangle | Goliath |
| `52 50` | 82 | Paladin Shield | Forbidding Ring | Undefeated | Ronso Armlet | Keeper | Black Bangle | Argonaut |
| `53 50` | 83 | Diamond Shield | Diamond Ring | Diamond Bracer | Diamond Armlet | Diamond Armguard | Diamond Bangle | Diamond Targe |
| `54 50` | 84 | Ruby Shield | Ruby Ring | Ruby Bracer | Ruby Armlet | Ruby Armguard | Ruby Bangle | Ruby Targe |
| `55 50` | 85 | Dynasty Shield | Fortitude Ring | Battle Bracer | Enhanced Armlet | Power Ace | Queen's Bangle | Warlord |
| `56 50` | 86 | Magister Shield | Magical Ring | Magical Bracer | Magical Armlet | Magic Ace | Magister Bangle | Dominator |
| `57 50` | 87 | Collector's Shield | Collector Ring | Collector Bracer | Collector Armlet | Best Play | Collector Bangle | Buccaneer |
| `58 50` | 88 | Treasure Shield | Treasure Ring | Treasure Bracer | Treasure Armlet | Great Play | Treasure Bangle | Corsair |
| `59 50` | 89 | Shield of Hope | Ring of Hope | Bracer of Hope | Armlet of Hope | Benchwarmer | Bangle of Hope | Targe of Hope |
| `5A 50` | 90 | Assault Shield | Assault Ring | Assault Bracer | Assault Armlet | Triple Save | Assault Bangle | Assault Targe |
| `5B 50` | 91 | Phantom Shield | Phantom Ring | Phantom Bracer | Phantom Armlet | Element Save | Phantom Bangle | Phantom Targe |
| `5C 50` | 92 | Recovery Shield | Recovery Ring | Recovery Bracer | Recovery Armlet | Recovery Armguard | Recovery Bangle | Recovery Targe |
| `5D 50` | 93 | Spiritual Shield | Spiritual Ring | Spiritual Bracer | Spiritual Armlet | Spiritual Armguard | Spiritual Bangle | Spiritual Targe |
| `5E 50` | 94 | Phoenix Shield | Phoenix Ring | Phoenix Bracer | Phoenix Armlet | Miracle Comeback | Phoenix Bangle | Phoenix Targe |
| `5F 50` | 95 | Curative Shield | Curative Ring | Curative Bracer | Curative Armlet | Top Shape | Curative Bangle | Curative Targe |
| `60 50` | 96 | Rainbow Shield | Rainbow Ring | Rainbow Bracer | Rainbow Armlet | Miracle Save | Rainbow Bangle | Phalanx |
| `61 50` | 97 | Shining Shield | Shining Ring | Shining Bracer | Shining Armlet | Last-Ditch | Shining Bangle | Tercio |
| `62 50` | 98 | Faerie Shield | Faerie Ring | Faerie Bracer | Faerie Armlet | Triple Guard | Faerie Bangle | Talisman |
| `63 50` | 99 | Peaceful Shield | Peaceful Ring | Peaceful Bracer | Peaceful Armlet | Off-Season | Peaceful Bangle | Peaceful Targe |
| `64 50` | 100 | Shaman Shield | Shaman Ring | Shaman Bracer | Shaman Armlet | Shaman Armguard | Shaman Bangle | Shaman Targe |
| `65 50` | 101 | Barrier Shield | Barrier Ring | Barrier Bracer | Barrier Armlet | Hat Trick | Barrier Bangle | Victorious |
| `66 50` | 102 | Star Shield | Star Ring | Star Bracer | Star Armlet | Pep Talk | Star Bangle | Star Targe |
| `67 50` | 103 | Marching Shield | Marching Ring | Marching Bracer | Marching Armlet | Auto Armguard | Marching Bangle | Marching Targe |
| `68 50` | 104 | Moon Shield | Moon Ring | Moon Bracer | Moon Armlet | Danger Armguard | Moon Bangle | Moon Targe |
| `69 50` | 105 | Regen Shield | Regen Ring | Regen Bracer | Regen Armlet | Second Wind | Regen Bangle | Regen Targe |
| `6A 50` | 106 | Haste Shield | Haste Ring | Haste Bracer | Haste Armlet | Fast Break | Haste Bangle | Haste Targe |
| `6B 50` | 107 | Reflect Shield | Reflect Ring | Reflect Bracer | Reflect Armlet | Reflect Armguard | Reflect Bangle | Reflect Targe |
| `6C 50` | 108 | Shell Shield | Shell Ring | Shell Bracer | Shell Armlet | Shell Armguard | Shell Bangle | Shell Targe |
| `6D 50` | 109 | Protect Shield | Protect Ring | Protect Bracer | Protect Armlet | Protect Armguard | Protect Bangle | Protect Targe |
| `6E 50` | 110 | Buckler | Ring | Bracer | Armlet | Armguard | Bangle | Targe |
| `6F 50` | 111 | Platinum Shield | Platinum Ring | Platinum Bracer | Platinum Armlet | Platinum Armguard | Platinum Bangle | Centurion |
| `70 50` | 112 | Sapphire Shield | Sapphire Ring | Sapphire Bracer | Sapphire Armlet | Sapphire Armguard | Sapphire Bangle | Echelon |
| `71 50` | 113 | Knight's Shield | Power Ring | Knight's Bracer | Knight's Armlet | Power Armguard | Power Bangle | Knight's Targe |
| `72 50` | 114 | Wizard Shield | Wizard Ring | Wizard Bracer | Wizard Armlet | Energy Armguard | Wizard Bangle | Wizard Targe |
| `73 50` | 115 | Elemental Shield | Elemental Ring | Elemental Bracer | Elemental Armlet | Elemental Armguard | Elemental Bangle | Elemental Targe |
| `74 50` | 116 | Defending Shield | Defending Ring | Defending Bracer | Defending Armlet | Low Risk | Savior Bangle | Reliant |
| `75 50` | 117 | Crimson Shield | Crimson Ring | Crimson Bracer | Crimson Armlet | Crimson Armguard | Crimson Bangle | Crimson Targe |
| `76 50` | 118 | Snow Shield | Snow Ring | Snow Bracer | Snow Armlet | Snow Armguard | Snow Bangle | Snow Targe |
| `77 50` | 119 | Ochre Shield | Ochre Ring | Ochre Bracer | Ochre Armlet | Ochre Armguard | Ochre Bangle | Ochre Targe |
| `78 50` | 120 | Cerulean Shield | Cerulean Ring | Cerulean Bracer | Cerulean Armlet | Cerulean Armguard | Cerulean Bangle | Cerulean Targe |
| `79 50` | 121 | Medical Shield | Medical Ring | Medical Bracer | Medical Armlet | Medical Armguard | Medical Bangle | Medical Targe |
| `7A 50` | 122 | Lucid Shield | Lucid Ring | Lucid Bracer | Lucid Armlet | Lucid Armguard | Lucid Bangle | Lucid Targe |
| `7B 50` | 123 | Serene Shield | Serene Ring | Serene Bracer | Serene Armlet | Serene Armguard | Serene Bangle | Dauntless |
| `7C 50` | 124 | Light Shield | Light Ring | Light Bracer | Light Armlet | Light Armguard | Light Bangle | Light Targe |
| `7D 50` | 125 | Soul Shield | Soul Ring | Soul Bracer | Soul Armlet | Soul Armguard | Soul Bangle | Soul Targe |
| `7E 50` | 126 | Blessed Shield | Blessed Ring | Blessed Bracer | Blessed Armlet | Blessed Armguard | Blessed Bangle | Blessed Targe |
| `7F 50` | 127 | Soft Shield | Soft Ring | Soft Bracer | Soft Armlet | Soft Armguard | Soft Bangle | Soft Targe |
| `80 50` | 128 | Serum Shield | Serum Ring | Serum Bracer | Serum Armlet | Serum Armguard | Serum Bangle | Serum Targe |
| `81 50` | 129 | Alert Shield | Alert Ring | Alert Bracer | Alert Armlet | Alert Armguard | Alert Bangle | Alert Targe |
| `82 50` | 130 | Echo Shield | Echo Ring | Echo Bracer | Echo Armlet | Echo Armguard | Echo Bangle | Echo Targe |
| `83 50` | 131 | Bright Shield | Bright Ring | Bright Bracer | Bright Armlet | Bright Armguard | Bright Bangle | Bright Targe |
| `84 50` | 132 | Red Shield | Red Ring | Red Bracer | Red Armlet | Red Armguard | Red Bangle | Red Targe |
| `85 50` | 133 | White Shield | White Ring | White Bracer | White Armlet | White Armguard | White Bangle | White Targe |
| `86 50` | 134 | Yellow Shield | Yellow Ring | Yellow Bracer | Yellow Armlet | Yellow Armguard | Yellow Bangle | Yellow Targe |
| `87 50` | 135 | Blue Shield | Blue Ring | Blue Bracer | Blue Armlet | Blue Armguard | Blue Bangle | Blue Targe |
| `88 50` | 136 | NulTide Shield | NulTide Ring | NulTide Bracer | NulTide Armlet | NulTide Armguard | NulTide Bangle | NulTide Targe |
| `89 50` | 137 | NulBlaze Shield | NulBlaze Ring | NulBlaze Bracer | NulBlaze Armlet | NulBlaze Armguard | NulBlaze Bangle | NulBlaze Targe |
| `8A 50` | 138 | NulShock Shield | NulShock Ring | NulShock Bracer | NulShock Armlet | NulShock Armguard | NulShock Bangle | NulShock Targe |
| `8B 50` | 139 | NulFrost Shield | NulFrost Ring | NulFrost Bracer | NulFrost Armlet | NulFrost Armguard | NulFrost Bangle | NulFrost Targe |
| `8C 50` | 140 | Adept's Shield | Adept's Ring | Adept's Bracer | Adept's Armlet | Adept's Armguard | Adept's Bangle | Adept's Targe |
| `8D 50` | 141 | Tetra Shield | Tetra Ring | Tetra Bracer | Tetra Armlet | Tetra Armguard | Tetra Bangle | Tetra Targe |
| `8E 50` | 142 | Mythril Shield | Mythril Ring | Mythril Bracer | Mythril Armlet | Mythril Armguard | Mythril Bangle | Mythril Targe |
| `8F 50` | 143 | Gold Shield | Gold Ring | Gold Bracer | Gold Armlet | Gold Armguard | Gold Bangle | Gold Targe |
| `90 50` | 144 | Emerald Shield | Emerald Ring | Emerald Bracer | Emerald Armlet | Emerald Armguard | Emerald Bangle | Emerald Targe |
| `91 50` | 145 | Soldier's Shield | Soldier's Ring | Soldier's Bracer | Soldier's Armlet | Soldier's Armguard | Vita Bangle | Soldier's Targe |
| `92 50` | 146 | Mage's Shield | Mage's Ring | Mage's Bracer | Mage's Armlet | Mage's Armguard | Mage's Bangle | Mage's Targe |
| `93 50` | 147 | Silver Shield | Silver Ring | Silver Bracer | Silver Armlet | Silver Armguard | Silver Bangle | Silver Targe |
| `94 50` | 148 | Onyx Shield | Onyx Ring | Onyx Bracer | Onyx Armlet | Onyx Armguard | Onyx Bangle | Onyx Targe |
| `95 50` | 149 | Sorcery Shield | Sorcery Ring | Sorcery Bracer | Sorcery Armlet | Sorcery Armguard | Sorcery Bangle | Sorcery Targe |
| `96 50` | 150 | Warrior's Shield | Tough Ring | Warrior's Bracer | Warrior's Armlet | Warrior's Armguard | Tough Bangle | Warrior's Targe |
| `97 50` | 151 | Glorious Shield | Glorious Ring | Glorious Bracer | Glorious Armlet | Glorious Armguard | Glorious Bangle | Glorious Targe |
| `98 50` | 152 | Metal Shield | Metal Ring | Metal Bracer | Metal Armlet | Metal Armguard | Metal Bangle | Metal Targe |
| `99 50` | 153 | Pearl Shield | Pearl Ring | Pearl Bracer | Pearl Armlet | Pearl Armguard | Pearl Bangle | Pearl Targe |
| `9A 50` | 154 | Magic Shield | Magic Ring | Magic Bracer | Magic Armlet | Magic Armguard | Magic Bangle | Magic Targe |
| `9B 50` | 155 | Seeker's Shield | Seeker's Ring | Seeker's Bracer | Seeker's Armlet | Seeker's Armguard | Seeker's Bangle | Seeker's Targe |
| `9C 50` | 156 | Shield | Wide Ring | Guardian Bracer | Guardian Armlet | Guardian Armguard | Guardian Bangle | Guardian Targe |
| `9D 50` | 157 | Buckler | Ring | Bracer | Armlet | Armguard | Bangle | Targe |
| `9E 50` | 158 | Sanctuary | Holy Ring | Solidity | Acropolis | Shutout | Eternity | Impervious |
| `9F 50` | 159 | Buckler | Ring | Bracer | Armlet | Armguard | Bangle | Targe |
| `A0 50` | 160 | Buckler | Ring | Bracer | Armlet | Armguard | Bangle | Targe |
| `A1 50` | 161 | Buckler | Ring | Bracer | Armlet | Armguard | Bangle | Targe |
| `A2 50` | 162 | Buckler | Ring | Bracer | Armlet | Armguard | Bangle | Targe |
| `A3 50` | 163 | Buckler | Ring | Bracer | Armlet | Armguard | Bangle | Targe |
| `A4 50` | 164 | Buckler | Ring | Bracer | Armlet | Armguard | Bangle | Targe |
| `A5 50` | 165 | Buckler | Ring | Bracer | Armlet | Armguard | Bangle | Targe |
| `A6 50` | 166 | Buckler | Ring | Bracer | Armlet | Armguard | Bangle | Targe |
| `A7 50` | 167 | Buckler | Ring | Bracer | Armlet | Armguard | Bangle | Targe |
| `A8 50` | 168 | Buckler | Ring | Bracer | Armlet | Armguard | Bangle | Targe |
| `A9 50` | 169 | Buckler | Ring | Bracer | Armlet | Armguard | Bangle | Targe |
| `00 00` | 170 | - | - | - | - | - | - | - |

## Appearance codes

Used by the 2-byte appearance field at record bytes `+0x0C..+0x0D`.

| Code | FFXED label |
|:---:|---|
| `00 00` | Nothing |
| `01 40` | Brotherhood |
| `02 40` | Longsword Red |
| `03 40` | Longsword Runed |
| `04 40` | Longsword Black |
| `05 40` | Longsword Blue |
| `06 40` | Longsword Yellow |
| `07 40` | Caladbolg |
| `0B 40` | Staff Standard |
| `0C 40` | Staff Ball |
| `0D 40` | Staff Orange |
| `0E 40` | Staff Pink |
| `0F 40` | Staff Green |
| `10 40` | Nirvana |
| `15 40` | Katana Standard |
| `16 40` | Katana Curved |
| `17 40` | Katana Hooked |
| `18 40` | Katana Symmetric |
| `19 40` | Masamune |
| `1F 40` | Spear Standard |
| `20 40` | Spear Dual Crescent |
| `21 40` | Spear Halberd |
| `22 40` | Spear Green |
| `23 40` | Spear Red |
| `24 40` | Spirit Lance |
| `29 40` | Ball Standard |
| `2A 40` | Ball Wrapped |
| `2B 40` | Ball Twin Spike |
| `2C 40` | Ball Banded |
| `2D 40` | Ball Spiked |
| `2E 40` | World Champion |
| `33 40` | Doll Moogle |
| `34 40` | Doll Cait Sith |
| `35 40` | Doll Moomba |
| `36 40` | Doll Cactuar |
| `37 40` | Doll PuPu |
| `38 40` | Onion Knight |
| `3D 40` | Claw Standard |
| `3E 40` | Claw Spiked |
| `3F 40` | Claw Blocky |
| `40 40` | Claw Blue |
| `41 40` | Godhand |
| `42 40` | Shield 1 |
| `43 40` | Shield 2 |
| `44 40` | Shield 3 |
| `45 40` | Shield 4 |
| `46 40` | Shield 5 |
| `47 40` | Ring 1 |
| `48 40` | Ring 2 |
| `49 40` | Ring 3 |
| `4A 40` | Ring 4 |
| `4B 40` | Ring 5 |
| `4C 40` | Bracer 1 |
| `4D 40` | Bracer 2 |
| `4E 40` | Bracer 3 |
| `4F 40` | Bracer 4 |
| `50 40` | Armlet 1 |
| `51 40` | Armlet 2 |
| `52 40` | Armlet 3 |
| `53 40` | Armlet 4 |
| `54 40` | Armlet 5 |
| `55 40` | Armguard 1 |
| `56 40` | Armguard 2 |
| `57 40` | Armguard 3 |
| `58 40` | Armguard 4 |
| `59 40` | Armguard 5 |
| `5A 40` | Bangle 1 |
| `5B 40` | Bangle 2 |
| `5C 40` | Bangle 3 |
| `5D 40` | Bangle 4 |
| `5E 40` | Bangle 5 |
| `5F 40` | Targe 1 |
| `60 40` | Targe 2 |
| `61 40` | Targe 3 |
| `62 40` | Targe 4 |
| `64 40` | Flamethrower |
| `65 40` | Rifle |
| `66 40` | Seymour Staff |
| `67 40` | Seymour Armor |
| `17 30` | Yojimbo Dog |
| `74 10` | Dark Yojimbo Dog |
| `1F 30` | Kozuka |
| `08 40` | Buster Sword |
| `67 50` | Samurai Sword |
| `62 50` | Knight Sword |
| `58 50` | Rusty Sword |
| `40 50` | Saw |
| `18 50` | Video Camera |
| `1B 50` | Megaphone |
| `11 50` | Beer Bottle |
| `7F 50` | Celestial Mirror |
| `AC 10` | Jecht Sword |

## Auto-ability codes

Used in the four 2-byte auto-ability fields at record bytes `+0x0E..+0x0F`, `+0x10..+0x11`, `+0x12..+0x13`, and `+0x14..+0x15`.

| Code | FFXED label |
|:---:|---|
| `FF 00` | Empty |
| `7B 80` | Aeon Immunities |
| `07 80` | Alchemy |
| `56 80` | Auto-Haste |
| `09 80` | Auto-Med |
| `0A 80` | Auto-Phoenix |
| `08 80` | Auto-Potion |
| `55 80` | Auto-Protect |
| `58 80` | Auto-Reflect |
| `57 80` | Auto-Regen |
| `54 80` | Auto-Shell |
| `51 80` | Beserk Ward |
| `50 80` | Beserkproof |
| `19 80` | Break Damage Limit |
| `17 80` | Break HP Limit |
| `18 80` | Break MP Limit |
| `7A 80` | Capture |
| `4F 80` | Confuse Ward |
| `4E 80` | Confuseproof |
| `03 80` | Counterattack |
| `53 80` | Curse Ward |
| `52 80` | Curseproof |
| `49 80` | Dark Ward |
| `48 80` | Darkproof |
| `46 80` | Darkstrike |
| `47 80` | Darktouch |
| `31 80` | Death Ward |
| `30 80` | Deathproof |
| `2E 80` | Deathstrike |
| `2F 80` | Deathtouch |
| `6A 80` | Defense +3% |
| `6B 80` | Defense +5% |
| `6C 80` | Defense +10% |
| `6D 80` | Defense +20% |
| `7F 80` | Distill Ability |
| `7D 80` | Distill Mana |
| `7C 80` | Distill Power |
| `7E 80` | Distill Speed |
| `12 80` | Double AP |
| `0E 80` | Double Overdrive |
| `04 80` | Evade & Counter |
| `21 80` | Fire Eater |
| `1F 80` | Fire Ward |
| `20 80` | Fireproof |
| `1E 80` | Firestrike |
| `01 80` | First Strike |
| `1A 80` | Gillionaire |
| `0C 80` | Half MP Cost |
| `72 80` | HP +5% |
| `73 80` | HP +10% |
| `74 80` | HP +20% |
| `75 80` | HP +30% |
| `1B 80` | HP Stroll |
| `25 80` | Ice Eater |
| `23 80` | Ice Ward |
| `24 80` | Iceproof |
| `22 80` | Icestrike |
| `02 80` | Initiative |
| `29 80` | Lightning Eater |
| `27 80` | Lightning Ward |
| `28 80` | Lightningproof |
| `26 80` | Lightningstrike |
| `66 80` | Magic +3% |
| `67 80` | Magic +5% |
| `68 80` | Magic +10% |
| `69 80` | Magic +20% |
| `06 80` | Magic Booster |
| `05 80` | Magic Counter |
| `6E 80` | Magic Def +3% |
| `6F 80` | Magic Def +5% |
| `70 80` | Magic Def +10% |
| `71 80` | Magic Def +20% |
| `16 80` | Master Thief |
| `76 80` | MP +5% |
| `77 80` | MP +10% |
| `78 80` | MP +20% |
| `79 80` | MP +30% |
| `1C 80` | MP Stroll |
| `14 80` | No AP |
| `1D 80` | No Encounters |
| `0D 80` | One MP Cost |
| `11 80` | Overdrive → AP |
| `15 80` | Pickpocket |
| `0B 80` | Piercing |
| `3D 80` | Poison Ward |
| `3C 80` | Poisonproof |
| `3A 80` | Poisonstrike |
| `3B 80` | Poisontouch |
| `80 80` | Ribbon |
| `00 80` | Sensor |
| `45 80` | Silence Ward |
| `44 80` | Silenceproof |
| `42 80` | Silencestrike |
| `43 80` | Silencetouch |
| `41 80` | Sleep Ward |
| `40 80` | Sleepproof |
| `3E 80` | Sleepstrike |
| `3F 80` | Sleeptouch |
| `4D 80` | Slow Ward |
| `4C 80` | Slowproof |
| `4A 80` | Slowstrike |
| `4B 80` | Slowtouch |
| `5B 80` | SOS Haste |
| `61 80` | SOS NulBlaze |
| `5F 80` | SOS NulFrost |
| `60 80` | SOS NulShock |
| `5E 80` | SOS NulTide |
| `10 80` | SOS Overdrive |
| `5A 80` | SOS Protect |
| `5D 80` | SOS Reflect |
| `5C 80` | SOS Regen |
| `59 80` | SOS Shell |
| `39 80` | Stone Ward |
| `38 80` | Stoneproof |
| `36 80` | Stonestrike |
| `37 80` | Stonetouch |
| `62 80` | Strength +3% |
| `63 80` | Strength +5% |
| `64 80` | Strength +10% |
| `65 80` | Strength +20% |
| `13 80` | Triple AP |
| `0F 80` | Triple Overdrive |
| `2D 80` | Water Eater |
| `2B 80` | Water Ward |
| `2C 80` | Waterproof |
| `2A 80` | Waterstrike |
| `35 80` | Zombie Ward |
| `34 80` | Zombieproof |
| `32 80` | Zombiestrike |
| `33 80` | Zombietouch |
| `00 00` | Nothing |

## One-byte selectors

| Field | Value | FFXED label |
|---|:---:|---|
| Type (`+0x05`) | `00` | Weapon |
| Type (`+0x05`) | `01` | Armor |
| Damage formula (`+0x08`) | `01` | Normal |
| Damage formula (`+0x08`) | `02` | Ignore Defense |
| Damage formula (`+0x08`) | `11` | Celestial High HP |
| Damage formula (`+0x08`) | `12` | Celestial High MP |
| Damage formula (`+0x08`) | `13` | Celestial Low HP |
| Damage formula (`+0x08`) | `05` | Target Current HP |
| Damage formula (`+0x08`) | `08` | Target Max HP |
| Damage formula (`+0x08`) | `0C` | Target Current MP |
| Damage formula (`+0x08`) | `0A` | Target Max MP |
| Damage formula (`+0x08`) | `03` | Magic Formula |
| Damage formula (`+0x08`) | `04` | Ignore Magic Defense |
| Damage formula (`+0x08`) | `0F` | Special Magic |
| Damage formula (`+0x08`) | `07` | Healing Formula |
| Damage formula (`+0x08`) | `10` | User Max HP |
| Damage formula (`+0x08`) | `06` | Multiples of 50 |
| Damage formula (`+0x08`) | `17` | Multiples of 9999 |
| Damage formula (`+0x08`) | `16` | Target Enemies Killed |
| Damage formula (`+0x08`) | `0B` | Target Tick Speed |
| Damage formula (`+0x08`) | `0D` | Target Tick Counter |
| Damage formula (`+0x08`) | `0E` | Ignore Defense (NR) |
| Damage formula (`+0x08`) | `14` | Special Magic (NR) |
| Damage formula (`+0x08`) | `09` | Multiples of 50 (R) |
| Damage formula (`+0x08`) | `00` | No Damage |
| Capacity (`+0x0B`) | `00` | 0 |
| Capacity (`+0x0B`) | `01` | 1 |
| Capacity (`+0x0B`) | `02` | 2 |
| Capacity (`+0x0B`) | `03` | 3 |
| Capacity (`+0x0B`) | `04` | 4 |

## Notes

- These are the option values exposed by FFXED; they are not a complete official specification of every possible game value.
- Equipment selector values are reversed from FFXED `OptionItem` byte arrays for the save-file order shown here. Inventory item codes have their own lookup rule; see [item-codes.md](./item-codes.md).
