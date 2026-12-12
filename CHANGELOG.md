# Changelog

Version boundaries are the git tags; the date after each version is the tag's creation date. Each
entry is one change and what it settled, kept short on purpose — the commit message holds the full
argument.

## v1.7.7 — 2026-11-27

### Added

- **`MAP.md`, with its measured sizes in their own section.** The next reader gets the shape of the
  repository without rebuilding it from a listing, and the census stays separate from the judgement
  because the two are read for different reasons.

### Changed

- **The artifact tests itself before it is published.** A wheel that builds, passes `twine check` and
  installs can still be missing something it needs at run time.
- **Python 3.9 is gone from the ubuntu matrix cell**, which the runner no longer offers.
- **The security direction is paused where a reader meets the rules first**, with the direction it
  points at recorded rather than left as an abandoned thread.

## v1.7.6 — 2026-10-21

### Fixed

- **The sdist carried the tests and not their fixtures.** An sdist whose suite cannot run is the same
  shape as a wheel that cannot find its own font: it installs, and then fails on the first thing it
  tries to read.

## v1.7.5 — 2026-10-21

The first release that carries the window. What was on PyPI was 1.7.4, from before `--window` existed,
so every fix since then was invisible to anyone installing rather than cloning.

### Added

- **`--window` draws the human reports from two embedded files**, `panel.json` and `font.json` exported
  by Ichiwatashi, each with a checksum compared before anything is drawn. The lines are the ones
  `print_human` prints — captured, not re-formatted — so the window and the terminal cannot disagree
  about what a command said.
- **`--window` states three refusals**: an alternate mode (`--scan`, `--posture`, `--handoff` and the
  rest, each returning before a report exists), `--json`, and `--quiet`. Every one of them would have
  accepted the flag and done nothing with it.
- **The manifest says which DLL the archive needs.** `cmd_build` asked `args.pylib` and then guessed,
  and the guess fell back to a hard-coded `python312.dll` — so a rebuild of a Python 3.14 archive
  requested a DLL that archive does not contain, the bootloader loaded, and Python never started.
- **The safety ceilings travel in the result.** A cap the reader cannot see turns a limited extraction
  into an apparently complete one, because `extract` reports what it wrote; `limits` now carries the
  six caps and whether `--allow-huge` lifted them.
- **A link entry is reported as a path.** Its bytes point somewhere, and the extraction had been writing
  them as an ordinary small file with nothing said.

### Changed

- **The persona reaches every command, and the reason it did not is worth keeping.** `say()` had one
  call site in the whole file while the tables held fourteen lines, so nine lines of prose were written,
  tabulated and unreachable. A probe now checks that property rather than trusting the edits.
- **The claim that the persona never reaches a machine-readable output is checked.** The test runs every
  line the persona can say through the three registers and requires that none appears in a manifest or in
  the library's return value — with a second test pinning that `say` really returns those lines, because
  an absence test that could never have found anything passes for the wrong reason.
- **Body text gets its own ink.** The shared layout gained `content_text`, so this reader asks for it
  first and falls back to the bar's colour for files exported before the role existed.
- **The cross-tool contract asks for entries, not bytes.** A byte-identical `output_sha256` is
  unreachable: marshal encodes the same table of contents as `TYPE_INTERNED` or `SHORT_ASCII` depending
  on interning state, so two correct rebuilds differ.
- **The last two judgement glyphs become words.** A tick and a cross carry a verdict, which the family
  discipline says belongs in a word; nothing asserted them, so the change could be made and measured.

### Fixed

- **The spawn guard.** WinError 6 under load is indistinguishable from a real defect, and the suite
  varied between 4 and 15 failures a run. The first version of the guard cached its probe and produced
  a 14-failure run — the condition is intermittent, so a cached pass is a claim the next moment can
  falsify.
- **A repaired file does not still run, and the release says so.** The proof builds its own onefile
  executable with PyInstaller rather than taking anything from outside, records that the original prints
  its marker, then neutralizes eight modules, rebuilds, and runs the copy.

## v1.7.4 — 2026-10-07

### Fixed

- **Device names are treated as names**, and a bare interpreter is no longer resolved off `PATH`.

## v1.7.3 — 2026-10-07

### Added

- **Decompression is bounded three ways, and the PYZ has a ceiling of its own.** One cap for the whole
  file cannot say which part of a hostile archive was being polite.

### Changed

- **The persona is rebuilt on a recorded source**, and the prompt that produced it is recorded with it.

## v1.7.2 — 2026-10-06

### Added

- **Bytes appended after the archive become a fact the tool states**, rather than a difference nobody
  mentions.

## v1.7.1 — 2026-10-06

### Added

- **`neutralize` is defined as an action**, its record is versioned, and the claim that the rest of the
  file is untouched is proven rather than asserted.
- **The two hard requirements are written down**: security-software grade, and no softening of the adult
  register. Which beat of the mechanism is hers is recorded too, along with the fact that execution
  belongs to neither tool.
- **The checklist is restructured around capability parity with Torikago**, and the method contrast is
  recorded with no-filtering stated as a property rather than a todo.

### Fixed

- **The fixtures no longer depend on a drive CI does not have**, and child output is decoded as UTF-8
  because the boundary notice is not ASCII.

## v1.7.0 — 2026-10-06

### Added

- **The voice is connected to the commands**, and wiring it exposed two defects that had been invisible
  while the prose was only tabulated.

### Changed

- **`SECURITY.md` points at the boundary notice**, and at what `--posture` is asserted not to do.

## v1.6.2 — 2026-10-06

### Changed

- **The boundary notice and the persona are documented**, so the two are readable before a result
  arrives rather than reconstructed from one.

## v1.6.1 — 2026-10-06

### Added

- **A boundary notice travels with every result.** Its first draft contained a false line, which is why
  the notice is now the thing most carefully worded in the tool.

## v1.6.0 — 2026-10-05

### Added

- **`neutralize`: a defanged variant**, with the boundary around calling it anything more. What it does
  is two bytes at offset zero; what it does not do is understand, remove or repair anything inside.

## v1.5.1 — 2026-10-05

### Added

- **The fourth path: extraction**, for samples that will not dissolve.

### Fixed

- **The voice no longer crashes on a non-UTF-8 console.**

## v1.5.0 — 2026-10-05

### Added

- **The adult register, off by default and in its own document.** A register kept in the same file as the
  default one is a register that leaks.

## v1.4.0 — 2026-10-05

### Added

- **Nanodesu has a voice, and a documented boundary around it.** The source is written in English and
  carries no paths, which is recorded with the reason rather than left to be inferred from the diff.
- **What decompilation actually does on a modern build is recorded**, so the limit is a measured fact
  rather than a caution.

## v1.3.2 — 2026-10-05

### Fixed

- **Every type code PyInstaller defines is accepted**, and the format matrix is written down.

## v1.3.1 — 2026-10-05

### Changed

- **Publishing runs from CI on a tag**: PyPI by OIDC, the executable to the release. The PyPI job is
  idempotent, because a job that cannot be re-run is a job nobody re-runs.
- **The version is read from the package metadata**, with the source constant as a fallback.
- **The sibling link points at Torikago**, which is what that tool is called now.

## v1.3.0 — 2026-10-05

### Added

- **A library API, so a caller gets data instead of prose.** A tool whose only output is a report cannot
  be used by another program without parsing English.

## v1.2.1 — 2026-10-05

### Changed

- **The 1.2.0 fixes are published through the signed release pipeline**, and the signing is done with the
  organization alone — with the reason that is the honest form recorded beside it.

## v1.2.0 — 2026-10-05

### Fixed

- **The same safety boundary is closed in `pyz`**, the parser is bounded, and recompression stops
  happening quietly. A silent recompress is an output the caller cannot account for.

## v1.1.0 — 2026-10-03

A security release for the confinement fix.

### Security

- **Extraction is confined to the output directory**, and the CI is hardened around it.

### Added

- **A quick start written for someone who has never seen this tool**, and the build switches documented.
- **`.pyc` output is unified**: `pyz` writes valid files by default.

### Changed

- **Author voice is neutralised in prose and comments**, and the repository links point at the renamed
  repository.

## v1.0.1 — 2026-10-03

### Added

- **A test suite and CI**, which is what turned the next version into a security release rather than a
  quiet fix.

### Fixed

- **Two robustness fixes** found by writing the suite.

## v1.0.0 — 2026-09-30

### Added

- **Unpack and repack PyInstaller onefile executables.** The first release: enough to see what is inside
  a sample and to put it back together.
