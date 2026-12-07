# Types, expressions and data shapes

## Unnatural code means a wrong type

- **C nobody would write = wrong types or layout.** `(&atk->cameraSingleID)[(flags >> 3) & 1]` was a
  `u16 cameraIDs[2]` (FF7, identical code). Test the natural layout (array, union, merged struct),
  present that, and list the other users of the fields that would change.
- **Magic numbers are derived values** (func_00171A88): `n * 0x1310`, `+ 0x607`, `& 0xFFFFFFC0` were
  `ALIGN(0x5C8 + n * sizeof(A) + n * sizeof(B), 64)`. `sizeof` makes the sum unsigned, which gave the
  mask and kept the terms apart. When a cleanup "needs" odd locals, a split shift or literal masks,
  suspect a missing type property (signedness, pointer vs int) first; cleanup isn't done when every
  removal fails, but when it reads like what the programmer typed.

## Dead source code leaves traces

gcc deletes dead paths, but they still shape GCSE, register allocation and loop handling. The C
needs them back. MsDebugFullItem's missing piece was a spare-slot search whose result is overwritten.
Harder case, FF7 `BattleRollStatusHit` (ff7-decomp `1153a48`): two unused differences and a level
if/else that scales them produce no instructions at all, yet the match needs all of them. They were
recovered only from the PC port's disassembly, checked before parking was suggested. A target with no
trace of a statement can still need it: when the registers or schedule stay off with no explanation,
read the PC body line by line for computations whose results go nowhere. FF7's PC build is
unoptimized, so it showed everything. FFX's PC port is optimized MSVC (/O2): it kept MsDebugFullItem's
dead search, a value carried around a loop that also makes calls. Dead straight-line arithmetic like
BattleRollStatusHit's would likely be deleted there (unverified). When PC shows nothing, the traces in
the PS2 asm are all there is: Switch and the other PS2 builds are optimized too.

- **A guard that is always true = a variable with more writes than the target shows.**
  MsDebugFullItem's `bltz` on a slot that is always `i` needed `slot = -1`, `slot = j` on the first
  empty entry, then `slot = i`. Rebuild every write that would make the guard meaningful, even ones
  that leave no instructions.
- **Traces of a deleted path:** a register that holds a constant nobody reads (t6 = 0xFF, the
  empty-slot marker), a second copy of a scaled index, a base rebuilt each pass for no visible reason
  (control-flow.md, short search loops). For each, ask which deleted test would have used it; the
  constant's value often names it.
- **Debug and test routines are adapted from real ones:** expect the general routine's logic followed
  by an override (search for a free slot, then `slot = i`), and redundant work (the top-up and the
  search change nothing in the final inventory). Redundant code that a counterpart (PC first) or a
  sibling routine backs is a candidate; code that only steers the compiler is still a lever
  ("Unnatural code" above).
- **Find the dead path in the counterparts:** PC keeps paths gcc deletes; Switch's clang may drop
  them too. Then transplant the matching part of a sibling routine (MsSaveItemUse's free-slot search),
  adapted to the target's own conventions (the 0xFF sentinel).
- **Layouts may be padded to the hardware on purpose** (user's working hypothesis, 2026-11-26). The
  original authors align to the EE's 64-byte cache line everywhere (`Mem_SetAlignment(0x40)`,
  `ALIGN_64`, `ROUND_UP`/`ROUND_DOWN(x, 64)` in battle/tklib/movie code; DMA needs 16). An unread gap
  ending on a 0x10/0x40 offset, or a struct size rounded to 0x40, may be deliberate padding or an
  aligned sub-buffer, not unknown fields: check the allocation's alignment and the gap's end offset
  before inventing fields.
- **Fields of B addressed off A's base register = one object** (A extended or a parent struct); gcc
  can't produce cross-symbol offsets from separate externs (FF7 func_800A38FC: `lhu 0x220C($s4)` off
  `&g_BattleWork` landed in `g_BattleSceneContext`; the merged struct matched). Check adjacency
  (A + sizeof(A) == B), test the merged struct; a cast of the base is a labelled stopgap, never
  "needed". Fields of one global through `lw -0x80(a1)` off another field's address = one symbol too.
- **Separate `lui`s = separate globals**; `%lo(sym + 4)` stores with no pointer load = a separate
  global splat has no symbol for (`D_0057C700 + 0x4` was not `D_0057C700->field`; add it to
  symbol_addrs).
- **Every `extern` type of an unnamed global is a guess.** Derive shape from strides, offsets and
  access widths (func_002D1EA0 needed `u8 [1][0x1000]`, a stack pointer stepped by 0x1000; holding
  the old declaration fixed had blocked earlier attempts); include declarations among the levers and
  cite the asm evidence, labelled inferred, when proposing one.
- **`lw` from a global before indexing** = a pointer (`s16* p; p[i]`), not an array.
- **One address, two symbols** (T18, func_002D8D50): cse reuses any register holding `&g`, so
  `f(g, &g)` keeps it across calls; a target that rebuilds the address while reusing the `%hi` = a
  zero-length array before a scalar (`static s32 a[0]; static s32 g;`). Fast diagnostic: pass any
  other extern at that address; if that matches, look for the zero-length array. Struct/array
  layouts, declaration order, flags and block shapes were ruled out on the way.

## Masks, signedness and widths

- **`lui 0xffff; ori 0xffc0` / `ori 0xf800` masks are unsigned operands** (`ALIGN_64((u32)p)`,
  `0xFFFFF800`, `~0x7FFU`, or `~0x7FF` on
  a `u32`; T13); a signed value gives `addiu -64` / `li -2048` (func_00159EA8: 77 words off).
- **Signed power-of-two division** shows as shifts/adds/`movn` (T8): `(x > -1 ? x : x + (D-1)) >> k`
  then `<< k` = `(v + D-1) / D * D`; `& ~(D-1)` gives an `and` instead.
- **Signedness shows in compares:** `lb` for `s8`, `lbu` for `u8` on `== 0` tests (fix the header
  type, e.g. ReadQEntry +0x30); plain byte copies
  load `lbu` either way, and `volatile s8` still compiled to `lbu`, so `lbu` alone is not evidence.
  A `(u8)` cast on a test against 0 is folded away; the pointer's own type must be unsigned.
- **Enum compares are unsigned**; `s32` gives the signed `slti` form.
- **A `u8`/`u16` compared with a constant becomes an unsigned compare** (`sltiu`; gcc narrows the
  compare), and a `(s32)` cast doesn't stop it. Target `andi 0xFF` + `slti` = the compares run on an
  `int`: an `s32` parameter masked in the body, or an `s32` copy of the narrow one (MsGetChr).
- **Parameter type from the callers:** a `u8` prototype makes callers convert (`lbu`, or `andi` after
  an `lb`); callers passing `lb`/`lh` values straight = an `int` parameter (MsGetChr: 11 such call
  sites; compiled `get_u8(s8)` → `lbu`, `get_int(s8)` → `lb`). Check callers before picking `u8` vs
  `s32` for a function whose body masks its argument; the body alone can't tell (MsGetMon matches both).
- **A `u16`/`u8` parameter that is only stored to a narrow field adds an `andi`** before the store;
  declare it `s32` even when Switch says 2 bytes (AtelSetEventElemCharIDFromID: `u16` cost one word).
- **`lbu` + `dsrl` of a flag byte = a 1-bit `u32` bitfield** (func_00158FC8); u8/u64 bitfields don't
  give it.
- **A float constant stored via an integer register** (`lui 0x3F80; sw`) = an integer field holding the
  bits; a `float` field goes through `mtc1/swc1` (func_001581E0).

## Expression forms

- **Cast or conversion around a call result moves the store address before the call** (T11,
  expr.c `expand_assignment`: a bare call RHS is evaluated first, a cast is not a bare call): the
  global's `%hi` sits in a saved register after the `jal`; `rtl.py --diff` shows it before the call in
  the cse pass. func_00162CC8: `D_00595AEC = (Unk00595AEC*)func_0011D370(...)`. Implicit conversions
  count: func_00159668 matched as plain `D_0030D07C = func_00173A98(); if (D_0030D07C & 0x01000000)
  ...` once the getter returned
  `u32` into the `s32` global (a one-use inline helper had matched by accident). A chained
  `G = tmp = call()` that "needs" the temp is the same cause: func_00159EA8 matched plain once
  `D_0058F9DC` was `u8*` instead of `void*`. Read the types, don't keep the temp.
- **Reassociation:** gcc reassociates `x + C - w / 2`; separate `x += C; x -= w / 2;` keeps the order.
  `x -= t - C` becomes `(x + C') - t` and cse folds `x + C'` into a known base (func_00171AB0,
  fold-const.c `split_tree`); target `addiu t,-C; subu x,t` needs `t -= C; x -= t;` or a separate
  variable.
- **`addu` operand order follows the source** (func_00254E08: `index = state->unk20 + id` matched,
  `id += state->unk20` and `id + state->unk20` didn't).
- **Copy-then-mask vs masked initializer** (func_002D2890): `u16 cur = curr; cur &= mask;` (or a
  by-value parameter masked in place) kept a later `andi 0xffff`; `u16 cur = mask & curr;` let combine
  drop it (11/37 words; another agent's full-build match, mechanism not traced). When a zero-extend
  disappears because gcc "knows" a value is narrow, narrow in place or move it into an inline's
  parameter before reaching for barriers; 30+ earlier variants all narrowed in the initializer. (General rule for barriers around selects: order-and-scheduling.md "Conditional moves".)
- **Packed variable-length records:** read the count before moving the pointer (`n = p->count;
  p += 5; p += n*2` or `entries = p->entries; p = (Group*)&entries[n]`); one-expression steps
  (`p += 5 + p[0]*2`, `&p->entries[p->count]`) were 2 words off (MsBtlListGroup). Struct vs byte
  types gave identical code.
- **Struct size rounds up to its alignment; read the alignment from a struct copy** (MsAddSaveWeapon):
  `s32` members in a 0x16-byte record made it 0x18 (wrong array stride everywhere). A struct copy using
  `ldl/ldr` + `lwl/lwr` with a plain `lh` at the end = alignment 2: no 4-byte members, padding
  instead (`u8 pad8[0x14 - 0x08]`); one 16-bit member keeps the 2.
- **Constant-size `memcpy` is inlined** (T4): a `(src|dst) & 7` test, then `ld/sd` and `ldl/ldr` loops;
  m2c shows unknown `ldl` and invents s64 arguments from a5-a7. Write `memcpy(dst, src, CONST)`.
- **Assert strings name locals** (`"q_cnt != READ_Q_CNT"` gave the loop index `q_cnt`).
- **Direct `arr[i].field` vs a pointer local** (T14): indexing a global folds a word field's offset
  into the base, giving each field its own address register; several copies of one address = direct
  indexing in the source.
- **`%lo(sym + off)` vs `%lo(sym)` + big offsets: address-of vs field access** (save_ram, 2026-12-01;
  RTL of MsGetSaveWeaponAmount variants). With the global used directly, `&g.arr[i]` (or `g.arr`
  decaying) expands to `(high (const (plus g 0x449C)))`: the member offset folds into the relocation
  and fields come as small offsets off that pointer (MsGetSaveWeaponList: `%lo(save_ram + 0x449C)`,
  `lbu 2/3(t1)`). A field read/write by name (`g.arr[i].f`, `g.gil`) keeps plain `%lo(g)` and puts
  member + field offset in the load/store (`lbu 0x449F(reg)`; MsPayGIL `lw 0x3D48($3)`, no loop).
  Loops also hoist plain `&g` (MsBattleEncountExe `lw 15636(s3)`). So a plain base alone is no sign of a
  pointer local; only a plain base under an address-of needs one (`SaveData* save = &save_ram;`), since
  casts, `static const` pointers and byte-array aliases all fold.
- **Folded `%lo(g + off)` on a read-modify-write of one field = a sub-struct starting at `off`**,
  reached through a local pointer (`SaveMenu* menu = &save_ram.menu;`), the way
  `SavePlayer* player = &save_ram.player[i]` matched MsGetSaveChrWeaponModel (config setter
  func_001BD0F8, 2026-12-02). Not a pointer to the int itself (user: unnatural), not a macro or
  cast. A plain nested field by name still keeps `%lo(g)`; only the pointer folds, and only when
  the sub-struct starts exactly at `off` (0x3D00/0x1EC starts missed). Find the block's start and size
  from whole-block copies (`ldl/sdl` runs at `off`) and pointer getters returning `&g + off` (Switch
  MsGetSaveMenu = save + 0x3D0C, 0x1C bytes copied from the `conf` record).
- **`lui 0xffff` + `ori 0xfffX` mask where `addiu -N` would do = the mask was an unsigned constant before
  RTL** (config setters, 2026-12-02, `rtl.py --diff`). Front-end constants of unsigned type stay
  `(const_int 4294967293)`, out of `addiu` range, so `lui/ori`; RTL-folded ones are canonical `-3`, so
  `addiu`. Sources that work: an unsigned hex literal/define (`0xFFFFFFF7` is `unsigned int` in C), passed
  even through a `static inline` helper's `u32` parameter (clear/set pair matched); or `(u32)w & ~(1 << 1)`
  written in the caller/macro text. Fail: `~(1 << bit)`/`~flag` computed inside an inline helper (folded at
  RTL inlining), an `s32` parameter (converts to -3 at the call site), a `u32 mask` local. Only masks
  0xFFFF8000+ can tell: 0xFFFEFFFF (bit 16) takes `lui/ori` either way, so test helpers on a low bit.
- **Relocation form tells address-of from field read on a global struct array** (MsGetSaveWeaponAmount
  investigation, 2026-12-01; RTL read then, not re-verified since): `&save_ram.weapon[i]` folds the field
  offset into the relocation (`%lo(save_ram + 0x449C)`), a `save_ram.weapon[i].f` read keeps `%lo(save_ram)`
  and puts the offset in the load, and loops hoist the plain `&save_ram`. So a target with plain
  `%lo(sym)` + offset loads was written as field reads, not through a pointer taken with `&`. Forms that
  all fold the same way: `(SaveData*)` byte alias, static const pointer, `(u32)` cast; an inline getter is
  ruled out (build-and-asm.md). Untested: a macro that declares and assigns the pointer.
- **A struct's trailing array reached through a separate local** (MsGetExcelDataNum, `BattleDataTable`
  `entries[0]` at +8): matched only with its own `entries` local; one-statement forms
  (`table->entries[i].f`) fold the +8 into the access. Watch for the same pattern on other
  header-plus-entries tables; a shared macro is a candidate (user).

## Floating point

- **`fptodp`/`dpcmp`/`dpdiv`/`dpsub`/`dptoli`/`dptofp` calls = `double` literals** (func_001AE4F8): the
  EE has no double FPU, so `x > 10.0`, `x / 10.0`, `x != 0.0` on an `f32` compile to soft-float
  calls; write the literal without `f`. m2c shows them as raw calls with `0x8048 << 0x2F` (10.0's
  upper bits). Only literals that stay in FPU registers (`lui 0x4380` + `mtc1` = 256.0f) are `f32`.
- **`andi aN,aN,MASK` on an argument register = the parameter is masked in place** (`x &= MASK;`).
  A local, an initializer, or a by-value bitfield parameter all put the masked value in a new
  register (MsGetRamChrAbility: 5 initializer forms and two bitfield types, all 8 words off). Only
  an assignment to the parameter (statement or a side-effect macro) gives the target. Full test
  list: DecompNotes FFX/BattleData.md "Packed battle ids".
