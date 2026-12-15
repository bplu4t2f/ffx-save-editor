# Monster Arena capture counts

Offsets are relative to the start of the `0x64F8`-byte game-data payload.

| Field | Offset / size | Meaning |
|---|---:|---|
| Capture counter array | `0x424C`–`0x42B3` (104 bytes) | One byte per counter; counter index `i` is at `0x424C + i` for `0 <= i < 104` |

FFXED's **Capture All Monsters** action iterates from decimal offset `16972`
through `17075`, inclusive, and writes the byte value `10` at every offset.
These decimal offsets are `0x424C` and `0x42B3`, respectively. This shows that
FFXED treats `10` as the all-captured value for each counter.

The HTML editor displays the counters as **Monster 1** through **Monster 104**
in byte order. Each count can be edited from `0` to `10`.

The immediately following byte, `0x42B4`, is outside this loop. FFXED also
references it as part of the **Nemesis Disabled** flag, so it should not be
treated as capture counter 104.
