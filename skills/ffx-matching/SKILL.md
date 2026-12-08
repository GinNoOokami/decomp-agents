---
name: ffx-matching
description: Matching FFX (PS2) functions byte-for-byte in ~/dev/ffx with ee-gcc 2.9. Working agreement, procedure, and verified codegen lessons indexed by symptom. Use when matching, giving matching hints, reviewing a translated function, deciding types, struct layouts or global declarations from asm, or stuck on a register, order, layout or size difference. Cleanup of matched code (names, comments, constants, declaration placement) is the ffx-cleanup skill.
---

# FFX matching

Toolchain: ee-gcc 2.9-991111 (gcc 2.95.2 based, haifa scheduler), `-O2 -G0` (strict aliasing on; `src/lib` adds `-fno-strict-aliasing`, Makefile `NO_STRICT_ALIASING_DIRS`);
two assemblers chosen per source folder (Makefile `DTLS_DIRS`: dtls13010 for those, 991111-01 for the
rest). gcc pass sources:
`~/dev/ffx-analysis/gcc/gcc-2.95.2-ps2linux-3a/gcc/`. Tool locations: `~/dev/DecompNotes/FFX/Tools.md`.
Problems the user hits repeatedly are in `~/dev/DecompNotes/FFX/Troubleshooting.md` (cited here as T<n>).

## Working agreement (always applies)

- **The user does the matching.** Hints are changes to *their* WIP, not a finished function. Work
  out a full match privately in scratch, starting from their current file, then hand over every
  change it needed at once, each as before/after against their code with the asm reason (a type, a
  branch shape, a load order). Never paste the matched function unless asked for a full match.
- **Verify before hinting.** Compile the hint in scratch first, or prove it from the asm, accounting
  for delay slots. Label anything untested "Untested guess:". Hints taken from a scratch match must be
  applied literally to the user's *current* file and confirmed; quote the exact form when form matters
  (func_00159EA8: "keep the result in a local" lost the chained `G = tmp = call()` the match needed).
  A *shape* hint (loop form, extra pointer, statement structure) needs a scratch match of that
  shape; a behaviour fact proven from the asm doesn't (func_001B8920: a structure hint from an
  unmatched 87% version, which the user rightly called a rule break).
  An expression simplified for explanation is "for reading only" unless compiled (an explained
  `x & ~mask` got used as code and cost a `nor`). When several variants tie, report the simplest one,
  closest to the user's code.
- **Unverified claims are labelled and offered, one by one.** Anything not compiled or proven from the
  asm (an equivalence like "memcpy and a struct copy give the same code", a parameter's meaning, a
  name taken from a counterpart) is said as unverified, with an offer to check that one claim. Never
  state it as fact and never check claims from filtered output (MsSetSaveStartGame, 2026-12-07: a
  grep-filtered compile hid the differing tail; "&count" came from a Switch local, not our header).
- **"Can it match with X?" gets yes or no first.** "Yes" only with a compiled MATCH of a form that
  uses X alone, nothing outside it (no extra literal, cast or local); quote that form. A match that
  needs something beyond X is "no form found yet", then the closest X-only score and the form that
  does match. Never "no, impossible" without a pass-rule proof (MsSetSavePlyJoined, 2026-12-03: "yes"
  for an enum-only setter whose match needed a literal `<< 4`; `(joined & 1) * FLAG` was found after).
- **"Matches" = full build, sha1 OK**, in the scratch repo (`scratch.py --make`). variant.py MATCH
  checks named relocations by address, but not section-relative ones (string literals, jump tables)
  or unresolved names (its summary says how many), and it never sees .rodata/.data layout.
- **Hint requests** ("tips", "suggestions", "hints"): snapshot the user's file and headers *at
  this request* (a copy from an earlier turn is stale: they edit between messages; func_001B92B0:
  hints against an old copy told them to make changes they had already made); do the procedure's first two steps, match it
  in scratch (full build), then list **all** remaining changes against their WIP in one reply, plus
  any warnings the match still has. Build the list from `variant.py SRC FUNC -e e.py --diff NAME`
  (the match as a diff against their current file and headers), not from prose. Rebuild the
  edits file at every request from the matched definition plus each needed header/other-file
  edit, checked against the user's files as they are now: drop an edit only after confirming its
  target text already says the new thing, never by guessing what it was for (MsSetSaveParam,
  2026-12-08: a stale handover was reused three times, and a dropped tuple turned out to be another
  function's field rename, giving a fake build failure). No drip-feeding one hint per turn (user, 2026-11-28: "Stop drip
  feeding the hints... you used to do a full match, then provide all hints in context against my
  WIP"). If no match is found, say so and give every verified change plus where it's still stuck.
- **Two phases.** While the user is turning m2c into C, review behaviour and control flow only;
  register, stack-slot and block-placement differences wait until they say they are matching. Say
  which kind of check was run (logic read, scratch compile, full build).
  A MATCH on code that still reads padding (`pad212E[0x19]`), raw offsets or m2c casts is not a
  finished function: name the missing field/type first and retest with it (func_001BD1C8: the
  `u8` pad hid that the getter's `lb` makes the field `s8`, which changed which toggle form matches).
- **"Did I fix X?" reviews** diff the whole function in scratch and report every other structural
  difference too; never call an m2c artifact (an extra guard, a leftover tail) harmless without
  compiling it.
- **Notes before findings:** when a function, global or field comes up, first run
  `python3 ~/dev/ffx-analysis/scripts/notescheck.py` on its address and name. Do it again before
  reporting a name, meaning, Switch pairing or other finding. Say what's already noted and what's new.
- **Hands off the user's work.** Never edit the function they are working on; work on scratch copies.
  Exceptions only when asked: parking (stuck.md) and "apply X" (re-read their file first). A full
  match they ask for ("match it for me") is delivered for the user to apply (the function plus any
  config edits, in the agent's usual copy format); the tree is edited only on "apply".
- **No fake matches.** A `goto`, an empty `do {} while (0)`, a local holding a constant, permuter
  oddities: diagnostics that say "the structure differs here", never progress. This holds even when
  such a version matches: the one or two matched functions with gotos (func_001632B8) only mean the
  natural shape hasn't been found; there is no hard evidence the original used gotos, so keep looking
  for the natural shape. Status for such a match: "goto match, natural shape not found, N structured
  shapes ruled out". Hard evidence would be a pass-rule proof from the gcc source that no structured
  construct gives the target's RTL, each candidate shape failing for a stated reason. C nobody would
  write means wrong types or layout (see types-and-shapes.md).
- **"Unmatched" claims come from the source:** grep INCLUDE_ASM vs C before calling a function open.
  An unnamed "this function" is the one in the user's git diff.
- **Report progress as structure:** what target detail is now explained, what is ruled out, whether
  the shape is plausible source. Score alone is not progress (stuck.md).
- **"What's left" lists come from a diff** of the user's function against the verified copy,
  leave-one-out tested, never from recall.

## Procedure

1. **Start.** (`nextfunc.py lib/<tu>` picks a target when none is given.) Copy the user's current
   file to scratch and work from their version, reporting results as changes against it. Copy the
   target `asm/jp_intl/nonmatchings/<unit>/<func>.s` to scratch now: splat only writes `.s` for
   INCLUDE_ASM functions, so it vanishes on the next re-split (yaml or symbol_addrs change,
   `make distclean`). Before applying a scratch result, `cmp` the tree file against the copy's base;
   if the user edited it meanwhile, re-apply onto their current file.
   **Flags are per file, never assumed** (Toolchain.md lists what each file is known to use). Run
   the flag check below before any shape-hunting when (a) the function is the first in its file to
   be matched, or (b) a simple function stays off after two or three natural variants.
2. **Gather counterparts before guessing:** Switch (`swfunc.py FUNC`; with a stale or missing row, the
   full list in `builds/switch/out/functions.tsv` + `swfunc.py --sw`, never `swx2/shared.tsv`), PC
   (`builds/pc/out/`), `ref/globe` Sony sources, matched siblings in the TU.
   PC keeps helper boundaries that Switch inlines: an inline's real signature comes from PC. Find a
   PC body through a known PC caller's callees (TkScanControler's counterpart calls 0x889940 twice).
   When a run of neighbours all show wrong swfill rows, pair the whole run once with
   `swrun.py FUNC -n 10` (1BC308 item getters, 2026-12-03: five separate lookups).
   Always do the Switch lookup (it is also the naming evidence). Switch (clang) fixes behaviour,
   never the gcc source shape: before the second round of shape variants, also find the PC
   counterpart (its address, or how it was searched and not found). Only a first-compile match skips
   it. MsDebugFullItem was parked without opening PC; PC `FUN_007849d0` had the spare-slot search
   the match needed (the second parked function later matched from PC).
   **Other decomps' C (khasinski, Rozelette) only when struggling** (user, 2026-11-28: hints and
   reviews come from the asm, Switch and PC, not from someone's matched body). "Struggling" = a
   near-match stuck after the flag check and a sweep, or stuck.md. Then `khfunc.py FUNC --pull`
   (their body, when it became C, their flags vs ours): a ref body close to ours that matches there
   while ours doesn't = a build difference (flags, assembler, types), so run the flag check before
   more shape-hunting (func_001B8920: their plain `for` loop was ours; ~30 variants and a `-fno-gcse`
   detour before anyone looked). Their types and levers stay leads. Say when a hint used a ref body.
   Parking still needs every source covered (stuck.md).
3. **Look up the symptom** in the index below and in Troubleshooting.md's index.
4. **Compile only through the tools:** `variant.py FILE FUNC -f snippet.c` (`--repo` when headers
   change). Check Tools.md before writing any script; extend a tool rather than add a one-off.
   `scratch.py` syncs the user's WIP as is; a replacement definition plus config edits go in one
   call (`--fn F.c --func F -e e.py --src … --make`: the definition first, then the edits).
5. **Near-match:** `vsweep.py SRC FUNC pack` on *every* new best version (levers interact), then
   `variant.py --proto` for prototype tests, `rtl.py --diff A.c B.c` for "why does B fix it",
   `rtl.py --priority` for register choices.
6. **After two or three failed hand-written variants on one detail** (tool sweeps like `pack` and
   `orders` are a cheap one-shot and don't count), stop guessing: trace the pass in
   the RTL dumps and gcc source, work out which source shapes satisfy it, test only those. Reading one
   pass is cheaper than many builds and answers *why* (func_00163950 / func_00255158: ~15 variants
   over a session, 83-90%, none natural, gcc source never opened).
   Loop-shape gaps (hoisted or per-pass bases, stepped vs indexed addresses, peeled first tests): read
   the `.loop` dump's `Loop ... ignored` / `phony` / `giv ...` lines first (MsDebugFullItem: the
   deciding "multiple entry points" line came after ~5 rounds of loop variants; control-flow.md).
   A trace shows what gcc does to a given shape, not which shape went in. When a target detail
   stays unexplained after the trace, go back to the counterparts and siblings before more forms
   (MsDebugFullItem: the trace was right, but the source lacked a dead spare-slot search that PC had).
7. **Stubborn:** stuck.md (cover every idea source, tried tables, parking).
8. **After a match:** full build (never while the user is building: `pgrep make` first). Once the
   match is in the tree (not for one that exists only in scratch): offer `tidy_externs.py`; rename
   only matched functions, with the user picking the name; log the harder/easier/same rating
   against a recent non-twin match in `~/dev/ffx-analysis/data/nextfunc_ratings.tsv`.

## Flag check

Compile the current best version under each option that differs between files in this project:
`variant.py SRC FUNC --flags=-fno-strict-aliasing --flags=-fstrict-aliasing --flags=-G8` (strict
aliasing: game default on, `src/lib` off; `-G` per file: Toolchain.md), then `--asm dtls` / `--asm 01`
for the assembler. A natural version that matches only
under a non-default setting is a per-file finding: check the file's other matched functions and the
whole repo both ways, record it in Toolchain.md, then change the Makefile's per-folder lists.
Options no file uses yet (`-fno-gcse`, `-fno-schedule-insns`...) are diagnostics: they show which
pass differs, and a match that needs one is a lever until other files give the same evidence
(func_001B8920: a `-fno-gcse` match with extra locals hid the real cause, strict aliasing).

## Symptom index

| Symptom | File |
|---|---|
| Register swap, wrong saved register, extra spill/stack slot, frame size | regalloc.md |
| Same instructions in a different order; load/store order; hoisting; movn/movz selects in loops | order-and-scheduling.md |
| Exits, tail calls, switch dispatch, loop shape, branch layout, merged/duplicated tails | control-flow.md |
| Masks, signedness, bitfields, casts, reassociation, struct/array shapes, globals | types-and-shapes.md |
| Always-true guard, register holding an unread constant, unexplained copies (dead source code) | types-and-shapes.md |
| m2c output that misleads (arguments, callee params, inlined copies) | m2c-traps.md |
| Link/size errors, .rodata/.bss ownership, delay slot only, assembler, inline asm | build-and-asm.md |
| How to compile, compare, probe and trust tool results | tools-and-verification.md |
| Stuck for several rounds; parking | stuck.md |

Function names in these files are evidence (where the lesson was verified); some may have been
renamed since, so grep `symbol_addrs.txt` by address too.
