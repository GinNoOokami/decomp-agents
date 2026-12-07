# Stubborn matches and parking

## Judge by structure, not score

- A variant that fixes its target region but lowers the total is kept; say what it trades against.
  Never drop a lever for scoring worse alone: levers interact (Sg_ScreenshotWrite's second fix scored
  21 words alone and was needed).
- A better score on an implausible path (gotos, steering) is a dead end near the exit, not progress
  (ReadQEntryRead: 163 -> 112 differing words, on gotos neither of us thought original).
- MsSetSaveCommand (2026-12-04): the shared-store shape reached 7 words but needed three levers no
  sibling had (`SaveData*` local, `bits += index`, ternary); the per-branch sibling shape scored 47 and
  was the match (plus a block-scoped `bit`). Read the listing of a structurally plausible low scorer
  before dropping it; a rising score paid for with oddities is the dead end.
- Measurements beat mechanisms: when struct %, frame size or spills disagree with a theory, the theory
  needs checking and the version is a diagnostic (func_0015B490: a version called "structurally
  closer" was 175 vs 95 differing, struct 88.9 vs 94.6, wrong frame).

## Cover every idea source before parking

No fixed order; all else equal, cheaper first. **Never recommend or offer parking until every source
below has been exhausted** (user, 2026-12-06), up to and including the PC disassembly. A source that
truly can't be used (no counterpart found after a stated search, no ref body) is recorded as such; "not
looked at" is never a reason to park.

- PC and Switch counterparts, both, always. Switch is clang and never settles the gcc source shape. PC
  keeps helper boundaries the Switch build inlines (func_002D2890 matched from PC's 6-argument helper
  after 30+ variants never opened it) and source shapes (MsDebugFullItem: PC `FUN_007849d0`'s
  spare-slot search was the match; it was parked without PC). Read the PC decompile *and* the raw
  disassembly (`objdump`, pc-port memory recipe) when Ghidra's output is ambiguous.
- The ref repos and matched siblings. A sibling that shares the target's leftovers (a slot set to -1,
  a `>= 0` guard) is used for its parts: transplant the part that explains them and compile it, never
  drop it by inspection for other differences (MsDebugFullItem: MsSaveItemUse was ruled out as "not a
  literal copy" while its free-slot search was the missing piece; types-and-shapes.md, dead source code).
- These lesson files and Troubleshooting.md.
- gcc source and RTL traces, each turned into concrete source shapes and tested
  (Sg_ScreenshotWrite: a trace and a permuter hint were never turned into the obvious test).
- The stuck statement's natural positions and the declarations of globals involved.
- Compiler flags per file (SKILL.md "Flag check"): run early, not here; listed so parking never
  skips it.
- Permuter hints, last.

## Tried tables

- Every tried table gets a "held constant" line: the axes every row shares (where a value is
  narrowed, locals vs parameters, statement placement). Two parked functions in a row had a missing
  axis.
- Results from invented signatures or shapes are "N invented shapes tried, not ruled out" unless a
  counterpart backs the shape.
- A diagnostic that matches with an empty asm barrier leads to ordinary C that hides the same value
  from gcc (an in-place `x &= m`, a reassigned by-value parameter, an inline's parameter copy). Test
  those before parking.
- Sweeps state their coverage; a partial sweep never proves "not order" or "structural".

## Cost and parking

- Give the next concrete step with a rough cost (cheap probe vs RTL deep dive). Being stuck means
  switching to the source, never recommending INCLUDE_ASM. Don't recommend stopping on your own when
  the next step is concrete and cheap (an FF7 "I'd stop here" at 116/115 insns matched minutes
  later). Parking is listed as an option only once every idea source above is exhausted; before
  that, the next uncovered source *is* the next step. The user decides, and parks things themselves
  when the budget says so.
- **Parking.** "Park it" from the user is permission to edit their file; no further go-ahead needed.
  The user decides; don't argue against it. Steps: (1) in the report and the note, a **Sources**
  block with one line per idea source above (PC, Switch, refs, siblings, lesson files, gcc/RTL,
  flags, permuter), each "checked: <what/where>", "not found: <how searched>" or "skipped: <whose
  call>"; no source may be missing (001BCCF8's note had no PC line at all). `nmnote.py` writes the
  block and lists unfilled lines; it must list none before parking; (2) wrap the user's *current* C (re-read it
  first) in
  `#ifndef NON_MATCHING` / `INCLUDE_ASM` / `#else` / C / `#endif`, comment starting with the substance
  (words off + cause); add a prototype above if same-TU C callers need one; (3) write
  `FFX/nonmatchings/<ADDR>.md` + README row with status `open` (via `nmnote.py --facts`; tried variants
  via `variant.py --log`) including the uncovered sources, commit and push the notes; (4) full build. Best-version C only in the note
  folder, never target `.s`.
- Parked items stay parked; don't re-propose them.

## Quirks: matched, but the natural shape is unknown

- **A match that needs an odd construct** (a local copying a global's address, mixed pointer/index
  access, an unexplained helper split) is committed with a `// quirk: <what is odd>, unexplained but
  needed for match` comment on the line, no nonmatchings entry (user, 2026-12-01: tracking without an
  entry per oddity). List them with `git grep -n "quirk:" src`. When a later match explains one,
  revisit every quirk with the same pattern. Cases: MsSetRamChrWeaponList (`win = btl_ply_win`),
  func_001C0020 (save-struct pointer local; `unk3` read by index, `unk2` through the element pointer;
  an inline `func_001BE200` getter gives the same code but moves the getter: ruled out).
- Fakes stay out: a `goto`, an asm barrier, a duplicated statement are not quirks (see SKILL.md
  "No fake matches"); a quirk is plain C that matches but reads unnaturally.
