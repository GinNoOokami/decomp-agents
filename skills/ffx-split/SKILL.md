---
name: ffx-split
description: Splitting FFX (PS2) code into translation units in ~/dev/ffx - choosing what to split, finding file edges (reference projects, .rodata alignment, static .bss, shared literals, saved boundary signals, Switch order, other builds), deciding provisional edges, writing and scratch-building the yaml/C change, recording the evidence, and measuring how much is split or matched. Use when asked to split a range or system into files, find or check a file boundary/edge, propose yaml segments, judge a reference project's TU edge, or report split/match progress.
---

# FFX split

A split gives a range of the main ELF its own C file (`INCLUDE_ASM` stubs until matched) and, where
the evidence allows, its own `.rodata`. Edges are hypotheses: the yaml makes them cheap to move
while the functions are still asm, and matched C at a wrong edge has to move files. So say how
strong each edge is, and prefer edges that serve the goal over edges that are merely clean.

Main tool: `scripts/splitscan.py` (`targets`, `funcs`, `skips`, `bss`, `khasinski`; see `queries.md`).
Reference files: `queries.md` (what each subcommand answers, extra queries),
`applying.md` (yaml patterns, splat behaviour, scratch build, after the split).
Tools: `~/dev/ffx-analysis/scripts/` (index `~/dev/DecompNotes/FFX/Tools.md`); run them as
`python3 scripts/X.py` (they aren't executable). Edge facts and
past splits: `~/dev/DecompNotes/FFX/FileBoundaries.md`; system ranges: `FFX/SystemSplit.md`.

## Working agreement

- **Propose before editing the user's tree.** Show the edges with their evidence and the yaml
  change; apply only on "apply"/"go ahead" (re-read the yaml first; check `git status` and
  `pgrep -a make`; back up the yaml to scratch).
- **Every proposed change is built first** in the scratch repo (`applying.md`); never hand over an
  untested yaml.
- **The target comes from the goal**, not from the cleanest edge: files holding functions matched C
  already calls (prototypes in `include/extern.h` and the area headers such as `game/battle.h`),
  or tables/functions the user wants in C. Start from that cluster; widen only as far as the
  evidence forces.
- **Rank candidate blocks, not single callees.** Group the targets (`splitscan.py targets`, from the
  split files' asm, not prototype counts) into blocks: a static-`.bss` chain, or a run between
  `.rodata` skips. Rank by distinct matched-C callers, then distinct callers, then call sites, and
  say which measure decided. Init/free hubs (`MsBattleMemInit`, `MsBattleAllFree`, `MsBattleFree`,
  0x1AD180, 0x1ADE50; the tool stars them) call one init/free per subsystem: a block whose only
  matched-C callers are hubs is weakly goal-backed. Prefer a block whose edges our own signals can
  place; drop early a block whose window is all data-less functions. A neighbouring split's chosen
  point (a point inside a window, not an exact cut) is not an own-signal edge. Before stopping on
  "no own-signal edge", run the cheap checks 7 and 8 on the top 1–2 blocks so the report has no
  "not run" rows; then stop and report (1DBA28: three candidates, three different
  winners by measure; ~15 calls went on exploring the two that lost). If the top callee sits in a
  block with no own-signal edge, say so up front, split the best-evidenced neighbouring block, and
  name the top callee's file as the follow-up (its edge is then bounded by the new split).
- **Pilot first, report the yield.** One region, cheapest checks, then decide whether more is worth
  it. No new framework for what a sqlite query or grep does.
- **Edges are leads until matched C confirms the file**; reference projects corroborate, never
  replace, our evidence. In notes: observation, then inference, labelled.

## Procedure

1. **Target, notes, ranking:** run `splitscan.py targets LO HI PREFIX`, then `notescheck.py` on
   its top callees before grouping or any edge work (SystemSplit.md may already describe a block),
   then post the ranking table as a progress update. Quote what the notes have and keep "already noted" apart from "new". Run it again on
   every address or name the final report adds (the proposal template has a row for it). Direct
   hits only, per address: `notescheck.py ADDR | awk '/inside a range/{exit} {print}'`.
2. **Reference projects** (leads):
   - khasinski `tu_map.tsv` (`splitscan.py khasinski ADDR` converts its PAL rows to ours). Note its confidence column; its edges are statistical.
   - Rozelette's yaml/src (`ref/rozelette-ffx/SLPS_250.88.yaml`), Sony sources in `ref/globe`.
3. **Switch order:** for a whole range, `swruns.py LO HI` first: runs that stay in order on Switch, with a
   mark where a run crosses one of our edges (= likely one file; a jump inside a file is weaker). Then loop `swfunc.py ADDR` over the candidate edge addresses (one line each:
   Switch name, alpha strings); then `swrun.py FUNC --anchor SwitchName -n 12` only with FUNC's
   own Switch name as the anchor (a neighbour's name aligns the wrong pair, 1CCAF8). Switch
   name runs in `builds/switch/out/functions.tsv` (grep a prefix). When `swfill.py` has no anchors
   ("nothing to fill"), anchor `swrun` on a `// Switch X?` lead from the area header (1DBA28:
   `--anchor MsMenuReadText`; swfill's far rows there were wrong). Order shows which functions sit
   together; plain adjacency can't place an edge (the port moves blocks, e.g. the `MsBtlRead*`
   block sits between `MsGetDamage*` and `MsGetRom*` on Switch). A moved block can: compare the
   block's neighbours on both sides in both builds (Switch neighbours' PS2 addresses via
   `swfunc.py --sw NAME`). Different neighbours on both sides = the block moved alone (own file);
   a function that moves with a block belongs to it (1CCA48: the trio vs `MsGetEffID`).
   Never describe or name a group from `swfill` edge rows: group contents come from `swruns.py` runs, pairs
   and matched C, and a name already in `symbol_addrs.txt` elsewhere rules a row out (`taken:ADDR` flag;
   2026-12-09: 24 rows over 1AF888-1B3250 named functions matched in 1B8920/1BC308).
   `swfill.py` far from its anchors (`edgeN` with big N) is unreliable, and between anchors where
   Switch moved a block it names the wrong block outright (1CCA48: "Effect" names on command code);
   check a run's names against the Switch neighbour block's PS2 addresses. No swpair row is not
   "unpaired": read `functions.tsv` around the anchor by position (stubs are the 0x9Axxxxx copies,
   not every 16-byte row). Rows drift where PS2 and Switch order a pair differently (1B3FC8:
   PS2 has the free worker 0x1B4218 before `MsBtlChrFreeAll` 0x1B4350, Switch after it); when sizes
   stop tracking, settle the pair by callers (`swfunc.py --callers` vs `symuse.py`) before
   trusting a row. When the window's functions use no data at all, say so up front: checks 2-4
   and 8 can only say "no signal", so run the block test first and mark those rows skipped.
4. **Edge signals** — the checklist below, cheapest first.
5. **Decide:** each edge = the narrowest window the signals allow, then a chosen point inside it
   with its reason (goal, Switch order, reference edge). Inside the window, take the narrowest
   edge that covers the goal functions, plus callers a worker needs to become `static`: an edge
   too narrow costs a yaml change and appended `INCLUDE_ASM`s later, one too wide means moving
   matched C. Say which edges rest on our own signals
   and which only on a reference project.
6. **Build in scratch, propose, apply** (`applying.md`). The proposal shows the checklist with
   each check marked ran / no signal / skipped.
7. **Flags:** a new file inherits its folder's flags (Makefile `DTLS_DIRS`,
   `NO_STRICT_ALIASING_DIRS`), which are assumptions until its first matched function passes the
   `ffx-matching` flag check; say so in the proposal.
8. **Record** the evidence in FileBoundaries.md (a short section per split: a 1–2 line contents
   summary, window, signals, rejected reference edges, open ends; commit + push), and report progress with
   `python3 scripts/layout.py count LO HI` (functions, bytes, in C files, matched, matched %).

## Edge checklist

Each gives a datapoint; the cut rests on the ones that hold. Facts behind each test (probes,
calibration) are in FileBoundaries.md "Signals and how far they hold".

| # | Check | How | Reads as |
|---|---|---|---|
| 1 | Saved signals | `combine.py cuts LO HI`, `combine.py files LO HI`; `dataorder.py gaps LO HI` | exact cut / joined run; discount one-pair `.data` joins into big shared blocks (`btl`, `EventSave` fields). `combine.py` has no static-`.bss` input: its joined runs can be shorter than check 3's (1CCAF8) |
| 2 | `.rodata` alignment | `splitscan.py skips LO HI` at each block start | a string at a 16-aligned address that skips a free 8-aligned slot after the previous item = new object. Jump tables are `.align 4` (16) inside one object too: padding after a table, and a skip into a table (its own alignment), are no signal (`splitscan.py skips` marks them). No signal either when the next free 8-aligned slot is itself 16-aligned. No skip ≠ join: an object of only strings/doubles is 8-aligned, so contiguity at 8 says nothing (0x56F3E8→0x56F3F8) |
| 3 | Static `.bss` | `splitscan.py bss LO HI` near the edge | in the low block 0x57C780–0x6A2C90, two functions using one item = same file (ee-gcc puts only uninitialized statics there; `= 0` goes to `.data`, plain globals to COMMON). Also: where the previous/next file's items' users stop. One file's low `.bss` right before the next split file's only means the files between have no statics, not that the two files are adjacent |
| 4 | Shared literals | same `.rodata` address used by two functions | same file (gcc 2.9 merges identical literals per TU only); two copies of one string = different files |
| 5 | Date getters | AlphaBuild.md list | which side of the edge, by the alignment test |
| 6 | Call direction | `calldir.py gaps LO HI`; callers per function (`symuse.py FUNC`) | leads only; callers only inside the file suggests `static` |
| 7 | Other builds | `xmap.py lookup ADDR` at both sides | a function missing in an older build, or alpha-only code International dropped, often sits at a file end; a delta step inside a run is an insertion, not an edge. `swfunc.py`'s "Alpha (boundary X\|Y)" line is an alpha file-edge hint: weak, and static `.bss` crossing it overrides it (0x1CEC20\|0x1CECE0, 1CCAF8) |
| 8 | Per-object `.data` blocks | `.data` users per block (`symuse.py ADDR --size --range`) | gcc emits one `.data` block per object: far-apart blocks used by neighbouring functions = separate files (TK layer, 2026-11-10); high `.bss` blocks with no outside users are weak alone |

Per-function targets for checks 2–4: `splitscan.py funcs LO HI`.

## Lessons

Past splits' lessons, each with the split that taught it: `lessons.md`. Add new ones there.
