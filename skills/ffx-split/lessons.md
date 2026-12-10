# Lessons from past splits

Each with the split that taught it. Rules that grew out of a lesson live in SKILL.md; this file
keeps the cases.

- **Static `.bss` beats reference edges** (1B8920, 2026-11-26): `D_00662080` used by 0x1B8C30 and
  0x1BBCC0 rejected two khasinski edges inside that span.
- **`.rodata` skip gives a window, not a point** (1B8920): the skip only says the new file's first
  `.rodata` user is after the old file's last; functions in between with no data can go either
  way. Choose by goal and say so.
- **No pad by default** (1B8920/1BC308): an INCLUDE_ASM jump table's `.s` carries its trailing zero
  words, so the C object's `.rodata` already ends 16-aligned. Build without a `pad` first; add one
  only when the build shifts (the 1AF4E8 case: matching the last function drops that padding).
- **Read the checklist before the pilot**, not after (1B8920: four checks were run only after the
  proposal; none changed it, but the order matters when one does).
- **Goal beyond the own-signal end** (1CCAF8): the file's statics stop at 0x1CE9F0, but matched
  `1ACEA8` calls 0x1CEB60–0x1CED10. The end was extended to 0x1CED80 on a continuous Switch run
  (`MsEffectForceFree`, `MsEtEffectInit` … `MsEtEffectFree`), labelled a lead, with the move cost
  stated. khasinski's tu_196 end and the alpha boundary hint 0x1CEC20|0x1CECE0 were both rejected
  because static `.bss` (0x662120, 0x662124) crosses them.
- **Top callee outside the split** (1CCAF8): `func_001CCA48` (24 callers) sits before the chosen
  start window, in a file with no start edge; the effect block next to it was split and the
  `MsStructClear?` file named as the follow-up.
- **swfill/swfunc rows off by one past a short run** (1E0D98): swfunc labelled `func_001E0EB8` (no
  callers, chr-record setter) as `MsMemCheckFree`; the real `Free` is 0x1E0E80 (caller
  `MsBattleAllFree`, callee `Mem_Free`). Settle the last row of a run by callers/callees.
- **An isolated Switch run can carry both edges when no own signal does** (1E0D98): the four
  `MsMemCheck*` functions sit between unrelated blocks on Switch (`MsBtlList*`, port-only text
  functions) and their sizes track PS2's; with a static-`.bss` core and both windows data-less, the
  chosen file = the run, edges labelled as resting on no own signal.
- **A block that moves alone is a file** (1CCA48, 2026-12-01): the data-less `MsStructClear`/
  `MsStructFill`/`MsBattleError` trio sits after command code and before the effect file on PS2,
  but after the effect run's end (`MsDeathSEfadeAll`) and before `MsSetHeadTarget` (PS2 0x1E49B0)
  on Switch: different neighbours on both sides, so an own file. `MsGetEffID` (0x1CCAD8) stays
  glued to `MsEffectEnvInit` in both builds, so the effect file starts there; the earlier note
  called it "unpaired" because swpair had no row, though `functions.tsv` lists it by position.
  The user's "group by name" framing found it; every data check was empty.
- **swfill can name the wrong block** (1CCA48): the rows on 0x1CAC28-0x1CC928 carried effect
  names; that effect run is PS2 0x1CCDF0-0x1CFF60 (swpair `MsEffectStart`/`MsMagicEffectEnd`),
  and khasinski names the range command/target code. Map the Switch neighbour block back to PS2
  before trusting a gap's rows.
- **Switch runs reshape a broad split** (battle core, 2026-12-09): a tentative 27-file split from `.bss` chains
  and khasinski edges had four edges cutting Switch runs (1C0B60, 1CED80, 1DBF28, 1DFB18) and four files with
  Switch jumps plus name changes inside (1C84D8, 1CBB70, 1D9DD0, 1E49B0); swfill names were wrong for three
  groups (`MsLimitType*` is 1E2228, not 1D4798). Run `swruns.py` before choosing tentative edges.
- **A tentative file name is ours: rename it when evidence widens the file** (1ACEA8, 2026-12-09): Switch kept
  `MsSetDebugMagic`/`MsCountryCheckAsia` in the battle-init run, but `_battle_init` didn't fit them; the file
  already held country, debug and getter code, so it became `1ACEA8_battle_main` instead of keeping a
  three-function 1AF888 with no shared data. Judge placement by signals, then fix the name.
