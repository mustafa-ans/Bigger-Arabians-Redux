# Bigger Arabians Redux

> A small *Red Dead Redemption 2* mod with a not-so-small backstory: to finish it I had to
> reverse-engineer Rockstar's undocumented binary metadata format and write a validated parser for it.

**What it does:** makes every Arabian horse coat in RDR2 about **11% larger** (model scale `1.025`) —
Arabian-only, size-only, story mode.

**Why it might be worth your time:** three of the seven coat files only existed as *compiled binary*
with no editable form and no working tool to convert them. So most of the work here wasn't editing a
number — it was reverse-engineering Rockstar's **PSO** serialization format and writing a Python
converter, with a differential test to prove it correct. That story is in
[Engineering — the interesting part](#engineering--the-interesting-part).

> ⚠️ Story mode only. Never use mods in Red Dead Online.

---

## Contents
- [What it does](#what-it-does)
- [How it works in 60 seconds](#how-it-works-in-60-seconds)
- [Engineering — the interesting part](#engineering--the-interesting-part)
- [Repository structure](#repository-structure)
- [Requirements](#requirements)
- [Installation](#installation)
- [Verifying it works](#verifying-it-works)
- [Changing the size](#changing-the-size)
- [Compatibility & uninstall](#compatibility--uninstall)
- [How it was built](#how-it-was-built)
- [Credits & license](#credits--license)

## What it does

Sets the model `scale` of every Arabian coat to `1.025` — roughly **+11%** over the vanilla Arabian
(`0.91875`), landing just under a Thoroughbred. Larger and more imposing, still natural — not cartoonish.
Only the size changes; coat, stats, and handling are untouched, and no other breed is affected.

Coats covered (all 7): Black · Grey · Red Chestnut · Red Chestnut PC · Rose Grey Bay · Warped Brindle PC · White.

*(A screenshot of an enlarged Arabian next to a stock horse goes well here.)*

## How it works in 60 seconds

RDR2 is heavily **data-driven**: a horse's size is a single float (`scale`) inside that coat's
metadata file (a `.ymt`). This mod ships edited copies of those files with a larger scale, and
**Lenny's Mod Loader** — a virtual-file-system overlay — serves them in place of the originals when
the game reads them. Nothing in the game's archives is modified; uninstalling is just deleting a folder.

## Engineering — the interesting part

**The wall.** Four of the seven coats were already available as editable XML. The other three
(White, Rose Grey Bay, Red Chestnut PC) existed **only as compiled binary** `.ymt`. No text to edit,
and the usual GUI tool (CodeWalker) doesn't reliably handle RDR2 metadata. The obvious shortcut —
cloning another coat's file — failed loudly: the wild White Arabian rendered as a **grey male**,
because the file encodes the horse's coat *and* gender identity, not just its size.

**So I reverse-engineered the format.** RDR2's `.ymt` uses **PSO** — essentially *Protocol Buffers
with the schema embedded in the file*, stored **big-endian** (network byte order). Layout:

```
PSIN  header  → pointer to the section table
DATA          → the packed struct-instance bytes
PMAP          → an allocation table: each struct instance's hash, data offset, size
PSCH          → the schema: per struct, each field's name-hash (joaat), type, and byte offset
```

The genuinely tricky part was arrays: they don't store elements inline but via a **packed pointer** —
a 32-bit word splitting into `(block_index, offset_within_block)` that you resolve against the PMAP
table. A test file with only one coat hid this (its pointers all happened to be offset 0, so they
looked like trivial indices); a second coat with several packed sub-arrays exposed the real encoding.
*Lesson: a fixture that's too simple can pass a wrong parser.*

**The converter** is a small Python recursive-descent reader: parse `PSCH` → parse `PMAP` → walk the
root struct, emitting XML per field type (scalars, hashes, nested structs, arrays via packed pointers,
enums via lookup tables). Field names came from aligning the decoded field order against one known-good
XML sample — a Rosetta Stone instead of a full hash dictionary.

**The part I'm proudest of — proving it correct without launching the game.** I had the Black coat in
*both* binary and a trusted XML. Since both were "vanilla + a scale tweak," converting the binary had
to reproduce the XML, differing **only** in the scale value. It did — every differing line was an
explainable data difference (down to a single-ULP float-rounding case). That **golden-file /
differential test on ground truth** is what justified trusting the converter on the flagship White
Arabian. A second assertion (the converted White differs from Grey by its own texture/tint hashes)
confirmed it had read the *right* file, not produced a clone.

A full, chapter-by-chapter writeup (engine model → PSO internals → the converter → validation → gotchas)
lives in the companion **RDR2 Modding Knowledge Base**.

## Repository structure

```
Bigger Arabians Redux/
├─ README.md
├─ LICENSE
├─ .gitignore
├─ lml/
│  └─ Bigger Arabians Redux/
│     ├─ install.xml                 # LML manifest: maps each file → the game path it overrides
│     ├─ a_c_horse_arabian_*.ymt     # 7 coat metaped files (XML), scale = 1.025
│     └─ README.txt                  # in-package end-user readme
└─ Bigger Arabians Redux v1.0.zip    # packaged release — extract into the game folder
```

## Requirements

- **Lenny's Mod Loader (LML)** for RDR2. If you already run LML mods you're set; if you're new to RDR2
  modding, the companion knowledge base has a one-time setup guide.

## Installation

1. Extract the zip (or the `lml/` folder) into your **Red Dead Redemption 2** folder — the one with
   `RDR2.exe`. The `lml` folder merges with the one already there. You should end up with:
   `...\Red Dead Redemption 2\lml\Bigger Arabians Redux\`
2. Launch the game. `.ymt` files are read at startup, so **fully restart** — a save reload won't pick it up.

## Verifying it works

Look at any Arabian — your own, a stable Arabian, or the wild White Arabian at Lake Isabella. It should
be visibly taller and longer than a vanilla Arabian, roughly Thoroughbred-sized.

## Changing the size

Every coat file has one line: `<scale value="1.02500000"/>`. Edit the number, save, restart.
Reference points: vanilla Arabian ≈ `0.91875`, Thoroughbred ≈ `1.08125`, Shire (largest) ≈ `1.14750`.

## Compatibility & uninstall

- **Story mode only** — never online (bannable).
- Conflicts with other mods that resize Arabians (e.g. *Bigger Horses*, *Super Ultimate Horse Mod*);
  load this **after** them, or remove their Arabian files.
- **Uninstall:** delete `...\Red Dead Redemption 2\lml\Bigger Arabians Redux\`.

## How it was built

- The four already-editable coats: cleaned (one had a malformed pre-declaration comment) and set to `1.025`.
- The three binary-only coats: converted from their own data with the custom PSO→XML parser described
  above, validated against ground truth, then set to `1.025`.

> Note: the converter itself isn't committed in this repo yet. It's fully described in the knowledge base
> and can be added as a `tools/` script — a nice next step for anyone (including me) wanting to reproduce
> the build end-to-end.

## Credits & license

- Mod by **Mustafa**.
- The `.ymt` files are Rockstar's vanilla RDR2 metadata with **only the `scale` value changed**. They
  are included for the RDR2 modding community per its conventions; they are **not** original content and
  are **not** covered by the license below.
- Original material in this repository (the README, structure, and any tooling) is released under the
  **MIT License** — see [LICENSE](LICENSE).
- *Red Dead Redemption 2* is a trademark of Rockstar Games. This project is an unofficial fan mod, not
  affiliated with or endorsed by Rockstar Games.
