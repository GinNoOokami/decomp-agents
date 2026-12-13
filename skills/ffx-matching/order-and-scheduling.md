# Order and scheduling differences

## First: the order you see is not the source order

- m2c's statement order and the target's store order are scheduler output. Before any RTL or
  aliasing theory, try natural shapes: related assignments grouped, copies in field order, flag
  setters together, siblings' and refs' shapes (func_0011F8F8: the matching source put
  `D_00307C60 = 1` first, fifth in the asm, and the five stamp copies together in field order; an
  "it's aliasing" theory had been built on m2c's order).
- A statement stuck where the asm shows it: try its natural positions (Sg_ScreenshotWrite: `written
  += 0x600` sits in the row loop's header in the asm, at the row's end in the source).
- **Brute force with `vsweep.py orders`/`moves`** before reasoning about allocation (func_00163450: 120 orders,
  one matched (only lsn, size, buff first); func_00165588: 110 single moves of an 11-store block, one
  matched). Cover every statement and report coverage ("N of M orders"); a sweep with the first line
  fixed proves nothing about order (func_0011F8F8: `--from` on line 2 and 4000 of 9! sampled, then
  "not order" was claimed; the fix moved another statement first).
- When several orders match, prefer the PC port's order (func_00163D20, func_00164A70 end stores).
- **Store hint:** the value loaded last goes in v1 and is stored first.
- **Chained assignments** (`a = b = K;`) are normal init code, not quirks: they change which store is a
  constant register's last use, which reorders a block of constant stores (MsBattleExe: two-field `-1`/`0xFF`
  chains and `unk212C = unk2142 = 1` fixed the order; first tagged as quirks, user: not unusual).
  Same constant as `s8 -1` and `u8 0xFF` = one register; target loading 255 separately means a `u8` field.

## Reading order constraints from the asm

- **Global stores: `lui`s come out in reverse source order**; source in call order matched
  (func_002556F8).
- **Under -fno-strict-aliasing a global-table load can't move above a store through a struct
  pointer**, so a table load before a field store in the target was before it in the source. Use it
  to prune order searches. (Not in conflict with the next rule: an indexed table is a varying
  address, not a fixed scalar; inferred.)
- **Struct-field reads through a pointer get hoisted above fixed global stores** (alias.c
  `fixed_scalar_and_varying_struct_p`): `p->f` and `p[1]` count as struct, plain `*p` doesn't. Loads
  staying below such stores = plain derefs (movie_start_debug_resulti; its cursor-copy shape matched
  but is unconfirmed as source style).
- **A store through a call result into a struct field** (`((TaskSlot*)create(...))->args[0] = G;`)
  lets gcc keep global G in a register afterwards; a plain `*(T**)p = G` forces a reload
  (func_00159CC8; struct-member stores treated as not aliasing plain globals, inferred).
- **Byte stores force a global-pointer reload:** through `G->field` gcc reloads G after every `sb`, not
  after `sw`. Group the target's stores by which reload they use: each group is one source run, word
  stores first, its byte store last (func_0015F7E0: 143 -> 44 differing in one step).
- **A flag polled in a wait loop** needs `extern volatile` (func_00255158).
- **A load in a plain (non-likely) branch's delay slot was before the test in the source.** reorg
  (`fill_slots_from_thread`) never moves a trapping insn (a load through a pointer) into a non-annulled
  branch slot from either thread; only the backward scan, which has no trap check, puts it there. Ours
  showing a copy of the branch target's first insn in that slot (a duplicated `slti`), or the load in
  the next `jal`'s slot where the target has `nop`, = our load is still inside the `if`. Calls are
  filled before branches (`fill_simple_delay_slots (1)` then `(0)`). Before trying shapes, check the
  alpha build for a debug print that used the value (MsBtlReadPlayerProcess: `chr->unk4` loaded early
  into a local the alpha prints at the end; the second early load, `chr->model`, has no visible use in
  alpha either and stays a `quirk:`).

## Alias sets and options

- **Field types steer sched1 through alias sets** (func_00162DE0): RTL `(mem/s:SI ... N)` carries the
  set; stores of different types don't conflict, which drops a dependence and changes priorities.
  c-common.c `c_get_alias_set`: signed/unsigned ints share a set, each pointer type has its own,
  union-member and bitfield accesses get set 0. A union field matched; whether the original had it
  is open. When natural orders and sweeps have failed, read the `-dS` ready lists and alias numbers
  before more order guesses.
- **An order difference that survives every natural shape** may be option-controlled: that is how
  `-fno-strict-aliasing` was found (T3; func_00164320 stuck at 190/194 on a callback reload vs
  `read_q_req_no` load; it also explained the "tentative union" in `ReadQEntry.buff`). A flag is a
  whole-build hypothesis: diff every C file with and without it; the user edits the Makefile. Flags
  can differ per library (libmscd vs game code), so retest new files both ways. variant.py hard-codes
  CFLAGS; keep it in sync.

## Scheduler internals

- **sched1 rank order** (haifa-sched.c `rank_for_schedule`): priority, then INSN_REG_WEIGHT (sets
  minus REG_DEAD/UNUSED, lower first, sched1 only), then relation to the last scheduled insn, then
  dependent count, then luid.
- **PRE-inserted loop decrements** (func_0011F2B8, parked): gcse turns a latch's `i--` into
  `reg = i - 1` at the end of the header block (`daddu v1,t0` pattern); it kills `i` (weight 0) and
  jumps ahead of a same-priority `x += c`. Source order inside the header can't change this; read
  the `.gcse` PRE lines and the weights first.
- **sched1 won't hoist an insn above a call** only if its dest crosses no call
  (`REG_N_CALLS_CROSSED == 0`).
- **Which loop constant gets hoisted = statement order** (func_002D1EA0, loop.c `move_movables`):
  movables go in insn order while `threshold*savings*lifetime >= insn_count`, threshold -3 per move.
  The last one moved has the shortest range and wins the last saved register; the rest are
  rematerialised in the loop. Target keeping an earlier constant (0x10000) in s8 and a later one
  (0x1000) in the loop = something took the last slot first (storing `entry`, a `%hi/%lo` address,
  before `stackSize`). Read the "moved to / not desirable" lines in `.loop`, then permute that one
  group (720 orders, ~3 min). Same function: repeated `arr[i].f` with a 0x30 struct kept the `*48`
  constant from moving, so a `ThreadParam*` local was required (81 vs 72 insns in every matching
  order).
- **Sibling functions seem to need different shapes:** find the one form that fits both before
  calling them different. MsGetRamChrCommand / func_001B9320 (same `arr[n / 16]`, `1 << (n & 0xF)`
  bitset): the setter needs an index local (`/ 16` written in both `if` arms is emitted twice, no
  hoisting out of the arms); the getter broke with `i = n / 16;` *before* `bit = ...` (straight-line
  block, statement order decides scheduler ties: 12 words reordered) but matches with it *after*,
  which the setter also accepts. Leave-one-out on line order, not only on locals.

## Conditional moves (movn/movz) in loops

- **When the select becomes a cmove decides hoisting** (MsSetRamChrWeaponList, 2026-12-01). jump.c
  converts `x = a; if (c) x = b` into `movn`/`movz` only when the `x = b` arm is ONE insn right after
  the branch. Early conversion (first jump / after-cse jump) leaves `base + K` as a one-set temp that
  loop.c hoists (`.loop`: "Insn N ... moved"); target recomputing both arm adds every pass = the
  select was still a branch at loop time and converted in cse2's jump. Arms that stay multi-insn
  until after gcse/loop do this: `win[chr].field` (index multiply in each arm) instead of a hoisted
  `rec->field`. Read jump.c ~870 (cmove) and ~453 (if/else -> `x = b; if x = a`) before guessing.
- **Arm order of a late cmove:** the conversion emits the default (`x = a`) first, then the other
  arm's temp + cmove; sched1 keeps it (equal priority/weight). Target with the temp add BEFORE the
  default = two conversions of the same select: the permuter's duplicated statement matched, the
  natural form was a `static inline` helper returning the ternary
  (`return type == 0 ? win[chr].unk158 : win[chr].unk2E8;`; the `!= 0` order and if/return forms
  did not).
- **Barrier or duplicate needed around a select = try a `static inline` helper there** (two cases).
  MsSetRamChrWeaponList: duplicated select (permuter) -> inline returning the ternary.
  func_002D2890: `__asm__("" : "+r"(trigger))` before the release test (also khasinski's PAL match)
  -> the per-group step as an inline with by-value `curr`/`prev` masked in place; the helper boundary
  was visible in the PC port (`FUN_00889980`, 6 args), see types-and-shapes.md "Copy-then-mask".
  The inline's parameter copies and return value are what the fake barrier stood for (cse/jump.c's
  `reg_set_last` can't see through them the same way). Look for the helper in PC first; where it
  isn't there (this battle case), the helper's split is a lead, not evidence.
- **A global read once before a storing loop** = the source had it in a register (local, parameter,
  inline-worker parameter): global loads carry alias set 0 here (`(mem (symbol_ref ...)) 0`), so a
  read inside the loop is re-read every pass. The only matching forms used a local copy or a
  worker taking the array; the natural shape is still open (user doesn't accept the copy).

## Loop pointers: which address gets stepped

- **Indexed vs pointer list store is decided by the list start** (MsGetSaveWeaponList vs
  MsSetRamChrWeaponList). Target building the store pointer as `&global` + offset and returning a
  separate `%hi/%lo(global+off)` = `global.list[count++] = ...` (loop.c reduces the index; 87% as
  `*p++`). Target stepping the register a select produced = `*list++` (90.5% as `list[n++]`).
- **The stepped register sits at the field that won loop.c's giv merge** (func_001C0020 /
  MsGetSaveWeaponAmount). `combine_givs` sorts by total benefit, then giv number; a shared
  `base + i*22` (CSE reuses the first field's address in the inner block, or an element-pointer local)
  collects every access and wins -> register at +0. Target at +3 with `-1(a1)` / `0(a1)` = the +3
  access had its own address computation. `.loop` "Sorted combine statistics" shows the ranking. When
  the reduced register comes from a conditionally executed access, the biv can't be eliminated
  (counter kept, `bgez` count-down); a shared always-executed base gives the end-pointer compare.
  Natural shape still open there (quirk); a pointer local for one access + index for the other matched.
