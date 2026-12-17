# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

The website for the Algol-24 programming language, published at **algol24.com**.
The generator is **written in Algol-24 and compiled by `algc`** — the language
builds its own front door, as the compiler already builds itself.

⚠️ **The domain is `algol24.com`, not `algol.com`.** `algol.com` belongs to Algol
Group, a Finnish industrial trading company trading since 1894, and is not
obtainable. The confusion is easy to make and has already been made once.

## Commands

```sh
./build.sh                 # -> site/
./build.sh --test          # the generator's own test blocks
brand/build.sh             # svg/ -> brand/dist/  (macOS only; needs qlmanage)

vendor/algol24/bootstrap/algc gen/Main.a24            # generate directly
vendor/algol24/bootstrap/algc --test gen/Markdown.a24 # one module's tests

vendor/algol24/vm/build.sh                            # -> vm/algvm (wants libffi)
vendor/algol24/vm/algvm gen/Main.a24                  # the same site, third processor
vendor/algol24/vm/algvm --test gen/Main.a24           # the suite, on the machine
```

There is no per-test filter: the unit is a file. `--test` is transitive over
`uses`, though, so `--test gen/Main.a24` runs `Template`'s tests too and is the
whole suite — which is what CI runs.

Checking the generator still reproduces the design is one command, and its
output should be empty:

```sh
diff <(sed -n '/<header class="bar">/,/<\/script>/p' prototype/index.html) \
     <(sed -n '/<header class="bar">/,/<\/script>/p' site/index.html)
```

Run against `templates/index.html` instead and the only differences should be
the `{{...}}` placeholder lines. Both hold today.

## Architecture

```
templates/index.html      ──┐                 ┌──> site/index.html
templates/doc.html        ──┤                 │
templates/site.css        ──┤                 ├──> site/reference/index.html
templates/masthead.html   ──┤─> gen/Main.a24 ─┤      (vendor/algol24/spec)
templates/boot.html       ──┤                 │
templates/theme.html      ──┘                 ├──> site/opcodes/index.html
                             │                │      (vendor/algol24/vm)
                             │                │
                             │                └──> site/library/index.html
                             │                       (vendor/algol24-library)
                             ├── gen/Template.a24    read and write
                             ├── gen/Markup.a24      StartsWith and Escape
                             │                      (Trim, Replace, Split come
                             │                       from the pinned library)
                             ├── gen/Markdown.a24    the reader, and all three documents
                             └── gen/Highlight.a24   .a24 and console colouring
```

**The last four templates are partials, and there is one copy of each.** All
four pages need the same palette, masthead, pre-paint script and theme switch,
and a second copy of any of them is a second thing to keep in step. `Shared` in
`Main.a24` substitutes them.

⚠️ **`templates/site.css` is the stylesheet and `prototype/index.html` still
carries a literal copy of it**, because the prototype is the design reference
and has to stand alone. The check is that they are identical:

```sh
diff <(sed -n '/<style>/,/<\/style>/p' prototype/index.html | sed '1d;$d') templates/site.css
```

The reference page is built from the **pinned** specification and the **pinned**
scanner, so the rules it states and the keywords it colours both describe the
compiler the rest of the site describes.

`vendor/algol24` is a submodule doing **two jobs at once**: its `bootstrap/`
builds `algc`, and its `spec/ALGOL-24.md` and `vm/REFERENCE.md` are the source
text for the Reference and Opcodes pages. One pinned commit, so the
documentation on the site cannot drift from the compiler that generated it.

⚠️ **There are TWO submodules now, pinned to two different releases.**
`vendor/algol24-library` is at **v0.5.3** where the compiler is at **v0.8.12**,
and that is not drift: the library is a *user* of the language rather than part
of it, with its own repository and its own releases. Its `REFERENCE.md` is the
source of the Library page, on the same terms — the page describes a library
somebody can actually install.

⚠️ **`VERSION` lives in `compiler/Release.a24`, not `compiler/Main.a24`.** It
moved in v0.2.2, when `algvm` learned `--version` and the two binaries had to
read one number. `build.sh` reads it to decide whether a stale `algc` needs
rebuilding; pointed at the old path it answers **empty**, compares unequal to
whatever `algc` reports, and rebuilds the compiler on every single run. Slow
rather than wrong, and silent either way.

⚠️ **THE LIBRARY'S OWN LATEST RELEASE IS NOT ALWAYS THE ONE TO PIN, and v0.7.2
was the first bump where they differed — for exactly one release.** At v0.7.2
the library had tagged **v0.4.1** while both Homebrew formulae still shipped
**v0.4.0**, so the pin was 0.4.0. `spec/spec.sh` holds the compiler, the two
formulae and `windows.yml` to one library pin and reports it, so read **that**
line rather than `git tag` in the library. The hero says *on Homebrew*, so it is
a claim about what `brew install` delivers today and the pin follows the
formulae, not the library's newest tag. What made it an easy call was that
`REFERENCE.md` is **byte-identical** between the two, so the Library page could
not differ either way — check that before deciding, because if the reference
moved the choice would be between a page describing something installable and a
page describing the newest code, and the formulae would still win.

⚠️ ⚠️ **AND IT RESOLVED THE WAY THE RULE SAID IT WOULD: THE FORMULAE CAUGHT UP,
SO THE LATENCY IS ONE RELEASE.** `v0.7.2_1` is a **revision** rather than a
release — nothing in the core changed, and bumping its version would have
claimed a change that repository did not make — and it moves all three library
pins to 0.4.1; `v0.7.3` carries them, as do `v0.7.4` and `v0.7.5`. Waiting was
right and the figure was never
wrong, which is the argument for pinning to what ships rather than to what
exists. Note the revision *is* meaningful to Homebrew, which keys a bottle on
version and revision together.

⚠️ ⚠️ **AND THE LIBRARY PIN IS NOT INDEPENDENTLY SETTABLE — ASKING FOR ONE MOVES
BOTH SUBMODULES.** The library version this site may claim is a property of the
*compiler* release, because the hero says *on Homebrew* and the formulae live in
the compiler repository. Moving `vendor/algol24-library` to v0.4.1 on its own
would have left the pinned compiler's formulae naming 0.4.0 — and **nothing
here would have objected**, because `spec/spec.sh` reads its own submodule's
three files and they agreed with each other; the page would simply have claimed
an install `brew` does not deliver. So on any request to move the library, find
the compiler release that carries it and move both:

```sh
cd vendor/algol24
for t in $(git tag | tail -4); do
    printf '%-8s ' "$t"
    git show $t:packaging/algol24.rb |
        sed -n 's|.*algol24-library/archive/refs/tags/\(v[0-9.]*\)\.tar\.gz.*|\1|p'
done
```

⚠️ **Read `RELEASES.md` first on a bump.** The compiler repository keeps
cumulative release notes now — what changed and why, at the level someone
deciding whether to upgrade needs. It quotes **no counts on purpose**, so the
figures still come from the harnesses, but it is the fastest way to know what a
release actually means for this site. `finished/PLAN-0.2.4.md` there carries
the root cause of every defect that release closed.

⚠️ **Pin to a release tag, because a pin can vanish.** The submodules track
`v0.8.12` and the library's `v0.5.3`. An earlier pin, `01b2778`, was rewritten
out of the compiler repository's history, and from then on `actions/checkout` failed with
`upload-pack: not our ref` before a single build step ran — a green local tree
and a red CI, for a reason that has nothing to do with the site. A tag does not
get garbage-collected; a branch commit can.

⚠️ **The paths under the pin moved, and they move in two files at once.** The
compiler repository was restructured: `build.sh` and `algc` now live under
`bootstrap/`, and `ALGOL-24.md` moved to `spec/`. `build.sh` and `deploy.yml`
each invoke `vendor/algol24/bootstrap/build.sh` and
`vendor/algol24/bootstrap/algc`, so any future bump has to carry both.

⚠️ ⚠️ **AND NOTHING GUARDS A STALE `algvm`, WHICH IS THE SAME TRAP WITH NO
FENCE AROUND IT.** `build.sh` rebuilds `bootstrap/algc` when it disagrees with
the pin; `vm/algvm` is a build product of the submodule too, it is **not**
rebuilt by anything, and every VM harness runs whatever binary is sitting there.
At v0.7.2 that was still the **v0.6.0** machine from the previous bump, and
`./defects.sh` duly reported *4 reproducing, 23 fixed, of 27 checked* and **Not
green yet** — four defects the release had closed, "reproducing" against a
machine from two minors earlier. That is a figure the guarantee band quotes
verbatim, so it was one copy-paste from the page. **Build `vm/algvm` immediately
after moving the pin and check `--version` on both binaries before running any
harness:**

```sh
vendor/algol24/bootstrap/algc --version    # must match the pinned Release.a24
vendor/algol24/vm/algvm --version          # nothing checks this one for you
```

⚠️ **AND `./build/generate` IS A THIRD STALE BINARY, one layer closer in.** It
is the compiled generator, written by `build.sh` and *not* rebuilt by running it
— so editing `gen/*.a24` and then hand-running `./build/generate` for the
three-processor baseline compares a **stale compiled** generator against a fresh
interpreted one. It cost a round here: the baseline said `library v0.4.1` and
both other processors said `v0.4.0`, which reads exactly like a processor
disagreeing. Run `./build.sh` first, then `./build/generate` for the bare tree.

⚠️ **A stale `algc` in the submodule hides a bad pin, and `build.sh` now checks
for it.** The submodule moves; the binary inside it does not, so bumping the pin
leaves the previous compiler in place, `build.sh` finds it and skips the build,
and the site is generated by a compiler that is not the pinned one — passing
locally and failing only in CI, where the clone is fresh. `build.sh` therefore
compares `bootstrap/algc --version` against the `VERSION` constant in the pinned
`compiler/Release.a24` — see the note above about where that constant lives —
and rebuilds when they disagree. This cost a green local run and a red CI once
already.

`prototype/index.html` is the hand-written design reference for the **body** —
the artifact-shaped original, with no `<head>` because the artifact host
supplies one. `templates/index.html` is the same markup wrapped in a real
document: doctype, meta, favicons, Open Graph, and the theme bootstrap script in
its proper place before first paint.

So the two are not byte-comparable, and only the body should be diffed when
checking that the generator still reproduces the design.

Three more things that are only visible by reading several files at once:

- ⚠️ **`.github/workflows/deploy.yml` re-implements `build.sh`; it does not
  call it.** The mkdir, the generate, the asset copy and the placeholder check
  all exist twice. A change to the build has to be made in both, or CI publishes
  something other than what you tested.
- ⚠️ **CI has TWO steps `build.sh` does not**, and they are deliberately
  separate. *Agree with the other two processors* compares the machine and the
  tree-walker against the compiled site; *Run the site from a bytecode image*
  compares the machine against **itself**, loading bytecode from a file rather
  than compiling. A fourth path and not a fourth processor, which is why it did
  not go inside the first step — that step's name was a promise it did not keep
  once already, and widening it to cover an image would repeat the mistake.
  Both are CI-only for one reason: they want `algvm`, which wants `libffi`.
  ⚠️ **What the image step guards is STALENESS**, which the format cannot guard
  itself: an image carries the release that wrote it, so another *build* is
  refused by name, but nothing checks that an image is newer than its source.
  Seen to fail before being trusted — emit an image, change a page constant,
  rebuild, and the `diff -r` reports the status line and exits 1. It also emits
  a **test** image and runs the 124 tests from it, because `--test` changes what
  gets compiled and so needs a file of its own.
  ⚠️ **Nothing published comes from an image.** The artifact is still the
  compiled site and `build.sh` is untouched; the step only asks whether the
  machine answers the same from a file as from source.
  ⚠️ **IT COSTS ABOUT THIRTY SECONDS AND ALMOST ALL OF THAT IS
  `ALG_TEXT_CHECK`**, which this file guessed at four until it was timed.
  An `--emit` is **0.29s** plain and **6.87s** under the check — 24×, against
  the ~18% it costs the interpreter — because writing an image is almost all
  text handling, so the step's two emits are most of its clock. The image run
  is 4.04s and the test image runs in **0.04s**, `--test` leaving every bare
  statement out so no Markdown is read at all. Worth paying: the check is
  what would name a text-length disagreement rather than only report one.
- ⚠️ **The first of those two is *Agree with the other two
  processors*.** It builds `algvm`, runs the 124 tests on it, then regenerates
  the site with the machine **and again with the tree-walking interpreter**,
  and **`diff -r`s each against the compiled site**. Either disagreeing about
  one byte fails the job rather than deploying, because one of the two would
  then be wrong. It is CI-only because it wants `libffi` — `vm/build.sh` has no
  `--ffi` switch, a foreign call being a feature of the language — and the
  local build deliberately needs nothing but a C compiler. Run it by hand on a
  Mac, where the SDK has libffi:

  ⚠️ **That `algvm --test` is rarer than it looks: v0.4.2 found it was running
  nowhere upstream.** The compiler repository's `./test.sh vm/Vm.a24` runs the
  machine's own tests *under the interpreter*, and `vm/conform.sh` runs a corpus
  with no test block in it — so a crash in the machine's own emitter sat there
  for at least three releases. This step has been running a test block through
  the machine the whole time and did not trip it, because the fault wants a
  collection literal whose **last** element calls something and nothing in
  `gen/` writes one. Worth knowing which of the two it is next time: running a
  processor is not the same as running it over the shape that breaks it.

  ```sh
  export ALG_TEXT_CHECK=1
  vendor/algol24/vm/build.sh && vendor/algol24/vm/algvm --test gen/Main.a24
  mv site site-cc && mkdir site && vendor/algol24/vm/algvm gen/Main.a24
  diff -r site-cc site
  rm -rf site && mkdir site && vendor/algol24/bootstrap/algc gen/Main.a24
  diff -r site-cc site && rm -rf site && mv site-cc site
  ```

  And the image step, which wants the same compiled baseline:

  ```sh
  vendor/algol24/vm/algvm --emit gen/Main.a24 --out=gen.a24b
  mv site site-cc && mkdir site && vendor/algol24/vm/algvm gen.a24b
  diff -r site-cc site
  vendor/algol24/vm/algvm --emit --test gen/Main.a24 --out=gen-test.a24b
  vendor/algol24/vm/algvm --test gen-test.a24b
  rm -rf site gen.a24b gen-test.a24b && mv site-cc site
  ```

  ⚠️ **It checked only the machine until v0.2.7, so its name was a promise it
  did not keep.** `D-3` was a wrong answer in the *interpreter* and reached a
  release because nothing here ran that processor; it took a hand-run to find.
  The interpreter costs about 43s locally and is the cheapest insurance
  available against publishing a wrong answer.

  ⚠️ **`ALG_TEXT_CHECK=1` is on for both runs**, at about 18% on the
  interpreter (42.9s to 50.6s here). A byte diff says only that two processors
  disagree; this says why, failing with both the cached length and the
  recomputed one. It is what `D-3` would have tripped.

  ⚠️ The generator writes to `site/` and nowhere else, so the compiled run has
  to be moved aside rather than pointed elsewhere — and the step runs **before**
  the asset copy, so the two trees hold only generated HTML when they are
  compared. ⚠️ **By hand this means running `./build/generate`, NOT
  `./build.sh`.** `build.sh` copies the assets in, so a `diff -r` of its output
  against a bare generator run reports every asset as missing — which reads as
  the processors disagreeing and is nothing of the kind. It cost two rounds in
  one sitting. `vm/build.sh` also defaults to `-std=c11`, so it gets `CFLAGS` from
  outside like the other three.
- ⚠️ **THE MACHINE CAN RUN THIS GENERATOR FROM AN IMAGE AS OF v0.5.0, and it
  is worth ABOUT A THIRD OF A SECOND here.** `algvm --emit gen/Main.a24
  --out=gen.a24b` writes the bytecode and `algvm gen.a24b` runs it: 4.47s
  against 4.78s, byte-identical output, verified under `ALG_TEXT_CHECK=1`
  against the compiled site like the other two processors. ⚠️ **The release's
  headline does not apply to this site and the page says so rather than
  quoting it.** Upstream measures a game going from 3.4s to 0.02 because
  almost all of its start-up was compiling; `algvm --time gen/Main.a24` reports
  this generator at scan 7ms, **parse 220**, resolve 5, check 9, emit 10 — about
  251ms of 4.78s, so an image saves 5% and the other four seconds are the
  machine running. The feature is worth the ratio of those two numbers, and a
  figure borrowed from someone else's program would have overstated it 50×.
  - A file is an image by its **first four bytes** (`A24B`), not its name, so
    `.a24b` is a convention and an image called `.txt` runs.
  - An image is **refused by any other build**, and that is what makes it safe
    to publish: an opcode's number is not interface, so the same bytes mean
    different instructions across builds. The release sits at offset 12, so
    patching one answers *This image was written by algvm X and this is algvm
    Y.  Re-emit it.* and exits 2.
    ⚠️ **THE PAGE SHOWS A REAL REFUSAL RATHER THAN A DOCTORED HEADER, and the
    recipe is a `git worktree`.** Check the *previous* tag out beside the
    submodule, build its `algc` and its `algvm` there, emit an image with it,
    and run that under the pinned machine. Re-derive it rather than editing the
    quoted numbers by hand, and delete the worktree afterwards.
    ⚠️ **THERE ARE TWO REFUSALS AND v0.5.7 SWAPPED WHICH ONE THE PAGE SHOWS.**
    The RELEASE check answers whether the bytecode is this machine's; the
    FORMAT version answers whether the wrapper can be read at all. For five
    boundaries the previous release's image tripped the release check and
    differed in **exactly one byte** — the patch digit, no release having added
    an opcode, 34,381 bytes either way: `17 60 61`, `17 61 62`, `17 62 63`,
    `17 63 64`, `17 64 65`. v0.5.7 changed the FORMAT, so a v0.5.5 image
    answered *This image is format 1 and this algvm reads format 2.  Re-emit
    it.* and the comparison was 34,381 bytes against **49,984** with **29,895**
    differing. v0.6.0 went back on the RELEASE check: the format held at 2,
    both images 49,984 bytes, and **two** differed — the minor and patch
    digits, that release having added no opcode.
    ⚠️ ⚠️ **AND v0.7.2 IS THE BOUNDARY THAT FINALLY MAKES THE PAGE'S ARGUMENT,
    because the bytes moved WHOLESALE while the format did not move at all.**
    49,984 bytes against **49,899** and **42,395 of them differ**, from the same
    `gen/` source and the same four documents, with the format version still 2.
    Two opcodes were appended (`OP_MORE`, `OP_ELEMENT`, so 80 to 82) and nothing
    was renumbered — what moved every byte is that `for … in` stopped asking a
    sequence for its `Length`, which changed one construct's length and shifted
    every offset, jump distance and line-table entry after it. So this is the
    worked example of why the check cannot be on the bytes: a format check reads
    the one field that stayed the same. Check which refusal comes back before
    quoting either, and re-derive the byte count with `cmp -l | wc -l` rather
    than carrying it forward.
    ⚠️ ⚠️ **AND v0.7.3 MAKES THE OTHER HALF OF THE ARGUMENT IN THE SAME RELEASE,
    WHICH IS WHY THE PAGE NOW SHOWS BOTH ENDS.** Its image against v0.7.2's is
    49,899 bytes either way and differs in **exactly one byte** — `17 62 63`,
    the patch digit, the same offset as five earlier boundaries — and is refused
    by the same check for the same reason, v0.7.3 having changed the machine and
    not the emitter. Meanwhile the v0.6.0 image re-derives at **42,395**
    differing, unchanged, so the page keeps that block and only its quoted
    release moved. One release, 1 byte and 42,395 bytes, one verdict: the count
    was never the question.
    ⚠️ **AND v0.7.4 AND v0.7.5 ARE ONE BYTE EACH AS WELL, SO THE EMITTER HAS NOT
    MOVED IN THREE RELEASES.** All of v0.7.3's, v0.7.4's and v0.7.5's images of
    this generator are **49,899 bytes**, and each adjacent pair differs in one
    byte at offset 17 — `17 63 64` and `17 64 65`, the patch digit again. Those
    three releases changed the machine's collector twice and where its dispatch
    loop collects once; none of it is in the emitter, and the release check
    refuses each image anyway, which is the point. ⚠️ **Re-derive both ends on a
    bump**: `cmp -l old.a24b new.a24b | wc -l` against the previous tag, and the
    v0.6.0 block for the wholesale end. The 42,395 has now held across three
    bumps and must still be re-derived rather than assumed — it is one `for … in`
    change away from moving.
    ⚠️ **AND v0.8.5 IS ONE BYTE FROM v0.7.5, EIGHT RELEASES APART.** Re-derived
    at v0.8.5: v0.8.4's image differs in one byte (`17 64 65`), v0.7.5's in one
    (the minor digit), and v0.6.0's still in **42,395** — carriers, `Handoff`
    and `carrier var` moved nothing the emitter writes for this generator. ⚠️
    **The image is 49,903 bytes now, not 49,899, and the emitter is not why**:
    every image here is emitted from the CURRENT tree, and library 0.5.0's
    `strings` gained casts (L-7), so the size is a property of the source as
    much as of the release. Compare images emitted from one tree, never a size
    against a size recorded at another bump.
    ⚠️ ⚠️ **AND v0.8.12 IS 40,690 BYTES FROM v0.8.6 AND THE BODIES ARE
    IDENTICAL**: the release string `0.8.12` is one byte longer than `0.8.6`,
    so everything after offset 17 shifts by one. `cmp <(tail -c +19 old)
    <(tail -c +20 new)` is silent. The page says so. Raw `cmp -l` against
    v0.6.0 also counts the shift now (41,746); aligned it is 42,390.
    ⚠️ **AND v0.8.6 HELD ALL THREE**: v0.8.5's image differs in one byte
    (`17 65 66`), v0.7.5's in two (`15 67 70`, `17 65 66` — minor and patch),
    v0.6.0's in **42,395**, and the image is still 49,903 bytes.
  - ⚠️ **`--test` IS A SECOND IMAGE.** `--test` changes what gets compiled, so
    `--emit --test` writes its own file; `gen/Main.a24`'s 124 tests run from
    one, and asking either image for the other mode is refused by name.
  - ⚠️ **Nothing checks an image is newer than its source**, the language
    having no way to ask a file its age. Re-emit as a build step, never by
    hand. Nothing here keeps one: `build.sh` is unchanged and the site is
    still generated from source.
- ⚠️ **`-std=gnu11`, never `-std=c11`, and both files say so.** The runtime
  calls `readlink("/proc/self/exe")` for the program's own path, and glibc's
  `unistd.h` declares `readlink` only when `__STRICT_ANSI__` is unset — which
  `-std=c11` sets. macOS declares it either way, so nothing local can see this.
  It was a *warning* on `ubuntu-24.04` and became an error the day
  `ubuntu-latest` moved to `ubuntu-26.04`, whose gcc treats an implicit
  declaration as the error it has been since gcc 14: v0.1.6 failed CI on a seed
  that had built green four days earlier, with the same call in the same place.
  Three `cc` invocations need the dialect — `build.sh`'s own, `deploy.yml`'s,
  and the compiler's `bootstrap/build.sh`, which still defaults to `c11` and so
  is given `CFLAGS` from outside rather than trusted. The emitted C needs it
  too: `algc --compile` copies `algol.c` into the output directory, so the
  generator's own compile links the same runtime.
  **The durable fix is upstream** — a feature-test macro in the compiler's
  runtime, or `gnu11` as its default — and until then this is a trap for anyone
  building `algc` on Linux, not only for this site.
- **Both builds fail on an unrendered `{{`.** A placeholder added to a template
  with no matching `Replace` in `gen/Main.a24` exits 70 locally and fails the
  job in CI. Page constants live at the top of `Main.a24`; add the substitution
  in the same commit as the template. The grep is `-I` so binaries are skipped —
  `og-image.png` really did contain `{{`.
- ⚠️ **`brand/dist/` is generated and checked in on purpose** — the same
  argument as the compiler checking in `bootstrap/`. `brand/build.sh` needs
  macOS's `qlmanage` and CI is Linux, so the build that consumes the assets must
  not need the tools that made them. Never add it to `.gitignore`; regenerate on
  a Mac and commit the PNGs.

## Three documents, one renderer

⚠️ **The pages are built from three Markdown documents that do not share a
convention, and `gen/Markdown.a24` had to be parameterized for each.** Pointing
the renderer at a new document and hoping is how headings vanish silently.

| | groups | entries | links | rule citations |
| --- | --- | --- | --- | --- |
| `spec/ALGOL-24.md` | `##` chapters | `###` sections | 0 | declares them |
| `vm/REFERENCE.md` | `#` (19) | `##` (85 headings, 82 opcodes) | 0 | 71 of the spec's |
| library `REFERENCE.md` | none | `##` (165) | **855** at 0.4.1 | 4 of the spec's |

- `ContentsOf(Lines, Group, Entry)` takes the levels. `Contents` keeps the
  specification's 2-and-3 for the tests. Read as 2-and-3, the opcode reference
  lists 80 flat mnemonics and **drops all 19 group names without a word**.
- ⚠️ **The last column is what drives `LinkRulesTo`, and the wording used to be
  opaque.** It said *cites 65 it lacks*, meaning: this document cites rules it
  does not itself declare. Only the specification declares its own, so only the
  specification wants same-page anchors — the other two cite the spec and must
  point at `/reference/`.
- `LinkRulesTo(Base)` says where a citation points. Empty for the
  specification, which declares its own rules and wants same-page anchors;
  `/reference/` for the other two, whose citations are checked against
  `RuleTargets` of the **pinned spec**, so a citation of a rule that does not
  exist stays plain text rather than linking to nothing.
- ⚠️ **`vm/reference.sh` verifies 65 of those 68, and the three it cannot see
  are a TWO-LETTER prefix.** Its pattern is
  `grep -ho '\[[A-Z][A-Z][A-Z]-[0-9][0-9][0-9]\]'` — exactly three letters —
  so `[RT-001]`, `[RT-012]` and `[RT-015]` are invisible to the check that
  claims *all defined*. All three do exist in the spec and all three link on
  the built page, so nothing is wrong today; the check is simply narrower than
  it reads. `[A-Z]\{2,3\}-` is the fix, upstream, and it has not been
  reported.
- ⚠️ **`Links` exists because the library reference has 855 of them and the
  other two have zero.** The reader went three releases without Markdown link
  syntax and nothing noticed. It runs *after* `LinkRules` — a rule citation is
  `[EXP-017]` with no parentheses after it, so neither pass can take a bracket
  the other wants.
- ⚠️ `.ref h1:not(:first-of-type)` is what keeps the opcode page's 19 group
  headings from being sized as page titles. The other two documents have one
  h1 each, so the rule does nothing to them.

**`templates/doc.html` is one template for all three pages.** Same chrome, same
contents list, same pre-paint script; only `{{TITLE}}`, `{{DESC}}` and
`{{URL}}` differ. It used to be `templates/reference.html`, back when there was
one document.

## The state of it

The generator builds **four pages**: the home page by placeholder
substitution, and three rendered documents — the language reference from the
pinned `spec/ALGOL-24.md`, the opcode reference from the pinned
`vm/REFERENCE.md`, and the library reference from the pinned library's
`REFERENCE.md` — all three through `gen/Markdown.a24`, coloured by
`gen/Highlight.a24` whose keyword set is read out of the pinned `Scanner.a24`.
The whole chain — `cc` → seed → `algc` → generator → site → Pages — works
today.

The Markdown reader was unblocked by v0.1.2's `Pos` start index,
`ToUpper`/`ToLower` and the directory built-ins. `Trim`, `Replace` and `Split`
come from the pinned library's `strings` now; `gen/Markup.a24` keeps the two it
does not have, `StartsWith` and an `Escape` that is about HTML.

⚠️ **Every figure on the page is derived, and the one that was written down was
wrong.** `RuleCount` in `Main.a24` counts `**[XXX-000]**` openers in the spec —
but **000 is reserved in every namespace** for the format illustration in §1.3
and is never a real rule, so the count was one too high from the start. Nothing
disagreed until v0.1.3 shipped `spec/spec.sh`, which excludes it and is the
authority. The two now agree at **312** — v0.8.0 added `[VAR-019]` for
`carrier var` and `[RT-040]` for `Handoff`; v0.7.0 added `[RT-037]`–`[RT-039]`
for the coroutine built-ins and `[TYP-018]` for the lazy walk, and v0.6.0 added
`[STM-025]` for
`finally` and `[STM-026]` for where a raise reaches, and the page picked both
up with no edit, which is the whole point of deriving it. ⚠️ **A FEATURE
RELEASE IS WHERE A DERIVED FIGURE EARNS ITS KEEP** — the prototype's literal
copy of it still had to be changed by hand, and the design diff is what says
so. **`OpcodeCount` is the second derived
figure** and was added for the same reason: three sources said 78, 80 and 81,
and the entries in the document being rendered are the only count that cannot
drift from the page a reader is looking at.

⚠️ ⚠️ **THE HERO'S TWO VERSION NUMBERS ARE NOT DERIVED EITHER — `Release` AND
`Library` AT THE TOP OF `gen/Main.a24` — AND v0.8.5 DEPLOYED WITHOUT THEM.**
Every pin bump moves both submodules and must move both constants, plus the
prototype's literal copies (the hero, the two `--version` lines in the install
band, the library band's opening). The design diff cannot catch a missed one,
because the prototype carries the same stale number; what catches it is
`grep -o 'class="status">[^<]*<b>[^<]*' site/index.html` against the pins.
`19e9574` went live reading *v0.7.5 · library v0.4.1* above a band about
v0.8.5, and `58aa352` is the fix.

⚠️ **EVERYTHING ELSE ON THE PAGE IS A LITERAL, and this is the whole list.**
Re-measure every one of them on a bump, each from the harness that owns it:

| figure | at v0.8.12 | from |
| --- | --- | --- |
| unit tests | 252 | `./test.sh` in the compiler repo |
| cases in the corpus | 336 | `./conform.sh` — *the language: N passed* |
| machine's own tests | 149 | `./test.sh vm/Vm.a24` (140) **plus `Image.a24`'s own 9** |
| cases on the machine | 336 (331 + 5) | `./vm/conform.sh` — identical **plus** FFI-interpreter |
| image gate | 263 and 73 | `./vm/image.sh` — identical to the compile, refused before emitting |
| defects swept | 28 | `./defects.sh` — *N reproducing, N fixed, of N checked* |
| library units | 12 | the Status table in the library's `CLAUDE.md` |
| library tests | 652 | the Status table's Tests column, summed — **not** `./test.sh`'s lines |
| reference examples | 130 | the same run's `reference:` line |
| generator lines | 2,374 | `wc -l gen/*.a24` |
| Markdown lines read | 35,000 | the three source documents, `wc -l` (34,987) |
| the three timings and two RSS figures | see the table below | one sitting, never mixed |

⚠️ **THE MACHINE'S TEST COUNT IS NOW A SUM TOO, and the old root cannot see the
rest.** v0.5.0 put the image format in `vm/Image.a24`, which only `vm/run.a24`
imports — so `./test.sh vm/Vm.a24` still answers **140** and misses that unit's
own **9**. `./test.sh vm/Image.a24` answers 40, which is NOT 9: 31 of them are
the shared imports already inside the 140, so the two roots cannot be added.
The union is measured with a two-`uses` root, and it is 149:

```sh
printf 'uses Vm;\nuses Image;\n\nbegin\nend\n' > vm/both-roots.tmp.a24
./test.sh vm/both-roots.tmp.a24     # All 149 tests passed.
rm vm/both-roots.tmp.a24
```

⚠️ **AND `./test.sh vm/run.a24` CANNOT RUN AT ALL, which is why there is no one
root to quote.** `run.a24:382` declares `var SourcePath := ParamStr (1);` and
`run.a24:532` declares `var FromImage := IsAnImage (SourcePath);` — both
*declarations*, so a test run evaluates them [TST-003], `ParamStr (1)` is empty
under `--test`, and the run dies as `Load failed: cannot open ''.` at
`vm/Image.a24:602` reporting **no tests**. That is exactly the trap v0.4.2 wrote
into the specification, landing in the driver one release later. Reported
upstream? **No.** The fix is theirs — make the declaration whole on its own —
and nothing here depends on that root.

⚠️ **`./defects.sh` HAS A PAGE LITERAL AND THIS TABLE USED TO OMIT IT.** The
guarantee band quotes its summary line verbatim, and it read *19 fixed, of 19*
until v0.4.2's three defects landed. One of the three is `SPECIFIED` rather than
`FIXED` — a rule that needed saying rather than code that needed changing —
which is why the band's prose names it separately.

⚠️ **AND IT DID NOT MOVE AT v0.5.2, WHICH IS NOT THE SAME AS NOTHING HAVING
HAPPENED.** That release is three reports and five defects, every one of them
fixed — and the sweep still reads *0 reproducing, 22 fixed, of 22 checked*,
because they went into the **corpus** as `conformance/0229` through `0232`
instead. It tracks R-1..R-15, R-19..R-21 and D-1..D-3 and nothing was added to
it. So the corpus figure is where a defect release shows now (290 to 294), and
the page says so rather than leaving two numbers that look unrelated. ⚠️ **Do
not read a still 22 as a release that fixed nothing**, and do not go looking
for a moved number that is not there: read `RELEASES.md`, then `conform.sh`.
v0.5.3 did the same with two more defects, and only ONE of them reached the
corpus — 295 against 294 — because the other is a crash inside the collector
rather than a wrong answer, and a case can only compare output. **So neither
figure is a count of defects fixed**, and the page no longer implies either is.
v0.5.4 is the THIRD release running to leave 22 alone, with four more defects
and four more cases (`0234`–`0237`, 295 to 299), and v0.5.5 the fourth
(`0238`–`0240`, 299 to 302). Four defect releases, fourteen defects, and that
figure did not move once: treat it as a historical list rather than a running
total.

⚠️ **AND THEN IT MOVED, at v0.5.7, to 23** — `prism`'s **P-14**, a located
diagnostic naming an imported unit's file instead of the root's on the
machine. So the sweep has started taking that program's reports after six
releases of not, which is the first entry from it and the reason the guarantee
band's *grown by six* became *seven*. Re-read the sweep's own listing on a
bump rather than only its summary line: the figure moving tells you a report
was added, not which.

⚠️ **AT v0.8.12 IT READS 28** — `VM-1`, `prism`'s call-makes-a-List report
(v0.8.11), so the guarantee band's *grown by eleven* became *twelve*.

⚠️ **AT v0.7.2 IT READS 27 AND PRINTS A LINE IT HAS NEVER PRINTED: *Green:
every reported defect is fixed.*** The four that arrived since came from the
library (L-9 through L-12) and all four are closed, which is what v0.7.2 means
by *the defects annex is empty* — `spec/DEFECTS.md` held four and holds none.
The band quotes both lines now. ⚠️ **The green line is about today and the page
must not read as a claim that the implementation is finished**; the next report
opens the annex again, which is what the file is for, and the band says so in a
sentence of its own.

⚠️ ⚠️ **AND THE ANNEX REOPENED INSIDE THE HOUR, WHICH THE PAGE NOW SAYS — WHILE
THE SWEEP HELD AT 27.** `DEF-42` was filed against the machine's own collector
while v0.7.2 was still being written up, and v0.7.3 closes it, so the annex is
empty again and `./defects.sh` reads *0 reproducing, 27 fixed, of 27 checked*
either side of it. ⚠️ ⚠️ **AND IT HELD AT 27 THROUGH THE WHOLE OF v0.7.4 AND
v0.7.5 AS WELL, INCLUDING THROUGH THE SAME DEFECT BEING CLOSED TWICE.** v0.7.3
closed `DEF-42` on a cause that was not its cause and v0.7.4 closed it on the
right one; the sweep read 27 before, between and after, and the annex reads
*there are none* at both ends. **So three unmoved figures are compatible with a
defect being opened, closed wrongly, re-opened in substance and closed again** —
read `RELEASES.md` and `spec/DEFECTS.md`, never the summary lines alone. The
annex's own list of what hid each of the last five closures is worth reading on
every bump; for `DEF-42` it says *every instrument either hid it or moved it*. **A defect can therefore come and go without touching any
figure this site quotes**, which is a third way for a release to be invisible
here after the corpus and the sweep: `DEF-42` carries **no reproduction in
`defects/`** at all, the only known one being a perturbation of the library's
own `threads.a24` — a file the compiler repository will not fork. `spec/spec.sh`
accepts a *declared* absence and names it in the report, in the shape
`vm/reference.sh` already uses for an opcode whose shape it cannot compare, and
an exemption claimed for an entry that *does* have a reproduction fails; both
directions were seen red. So on a bump read `RELEASES.md` and `spec/DEFECTS.md`
rather than concluding from three unmoved figures that nothing happened.

⚠️ **`./fixedpoint.sh`'S QUOTED LINE MOVES WITH THE STATE OF THE SEED, and it
moved at v0.5.0.** The guarantee band quotes it verbatim and it read *generation
3 is identical to generation 2* for several releases; at v0.5.0 the same script
answers **generation 2 is identical to generation 1**, because `bootstrap/` is
reseeded and generation 1 already emits what the seed holds. An unseeded change
to the emitter is what needs a third generation — the script's own note says it
*settles by generation 2* normally. So the band's prose must say what the check
MEANS (it compiles itself, compiles itself again, and the two emissions must
match) and the `<pre>` must carry whatever the script printed this sitting.
Neither number is more correct; re-run it on every bump rather than reasoning
about which generation it ought to name.

⚠️ ⚠️ **THE LIBRARY'S 888 WAS NOT A COUNT OF TESTS AT ALL, AND THIS FILE
TOLD FOUR RELEASES OF READERS TO COMPUTE IT.** The old instruction was to sum
`./test.sh`'s per-unit lines — and **each of those lines includes the unit's
imports**, so the shared units were counted again in every importer. Measured at
v0.7.3: `graph` reports 435, which is its own 300 plus `math`'s 69, `file`'s 43,
`dos`'s 14 and `testing`'s 9; `random` reports 95 for 17 of its own; `sound` 92
for 14. Summing the twelve unit lines gives **922** where the library holds
**622** distinct test blocks — 300 of them double-counted. The page said *888
tests across them*, which was 300-odd tests that do not exist.

**So the figure is the Status table's Tests column, summed**, and it is
independently checkable in one line:

```sh
cd vendor/algol24-library
for f in testing reflect math random graph crt sound file strings time threads dos; do
    grep -c "^test '" $f.a24
done | paste -sd+ - | bc        # 622
```

The library's own `CLAUDE.md` states 622 and says the same thing about
`./test.sh`'s lines; this file simply had not read that far. ⚠️ **`harness` and
`harness-example` are still not units** and are still absent from the Status
table — they are two of the fourteen lines `./test.sh` prints, which is why the
library's release notes say *fourteen units* where the table has twelve.

⚠️ **THE MACHINE NOW RUNS THE WHOLE CORPUS, and the careful 316-of-318
sentence is retired rather than updated.** The corpus is `conformance/` (259)
plus `refusals/` (70) plus `defects/`, and **`defects/` holds no cases any
more** — v0.7.2 emptied the annex and v0.7.3 empties it again, so what is left
there is a README and two helper modules. `vm/conform.sh` still walks only the first two directories, and
that is now all of them: 329 against `conform.sh`'s 329. It reports **324
identical to the fixture plus 5 against an `--ffi` interpreter**, and the site's
figure is that sum. ⚠️ **Do not read this as the gate having widened** — the
directory it skips went empty, so the *next* checked-in defect reproduction
makes the two figures differ again and the page's claim has to narrow back.
Count all three directories on every bump. ⚠️ **The total held at 286 across v0.4.1 by coincidence**: one
`defects/` case was promoted to `conformance/0225`, so both directories moved
and neither sum did. Read all three counts, never the total alone.

⚠️ **`OP_COUNT` is a sentinel, which is why the opcode count once had three
answers.** `vm/OpCode.a24` declares 81 `const OP_`; the last ends the set and is
not an instruction, so there are **80**. `vm/REFERENCE.md` used to open by
saying 78 — in the one document whose stated discipline is that it never argues
with `OpCode.a24` — and `./vm/reference.sh` printed `described: 79` on one line
with `variable-width: 1` on the next, so reading only the first is how 79 nearly
reached the page. Both were fixed in v0.2.4 as `D-2`: the count is gone from the
prose entirely and the script opens with *80 entries, 80 opcodes*. `OpcodeCount`
derives it here anyway, which is what found the discrepancy.

The unit tests are what `./test.sh` prints in the compiler repository (*All 247
tests passed*). The machine has its own suite and its own root: `./test.sh
vm/Vm.a24` reports 140, and `algc --test vm/run.a24` is **not** the way to it —
that raises `Reset failed: no file has been assigned.`, because `run.a24` is the
program and expects a file to run.

**Cases is the whole corpus, defects included** — `conformance/` plus
`refusals/` plus the checked-in `defects/`, which is exactly the figure
`./conform.sh` reports as *the language: 286 passed*. Read it off that line
rather than counting two directories and forgetting the third.

⚠️ **`conformance/` and `refusals/` are GENERATED and git-ignored.** They are
extracted from `spec/ALGOL-24.md` by the compiler repository's `./conform.sh`,
which deletes and rewrites both directories every run; each case lives in the
specification under the rule it demonstrates, so a case and its rule are the
same text and cannot drift. `defects/` is the exception and is checked in.

So **counting those directories without extracting first counts the previous
release's corpus** — exactly the stale-`algc` shape, since a fresh `git checkout`
of a new tag does not regenerate an ignored artifact. Bumping to v0.1.3 left
v0.1.2's 241 files in place and the page duly said 241; the real figure is 243.
Run `./conform.sh` in the submodule, then count. For the same reason, `spec.sh`
reporting that a rule *cites a conformance program that does not exist* means
the tree is stale, **not** that the case is missing — do not report it as one.

⚠️ **`ToUpper` and `ToLower` are ASCII only** — `[RT-025]` says so, and `café`
folds to `CAFé`. Anchors derived from a non-Latin heading keep their case.

⚠️ **`Pos` raises when its start is past the end**, rather than answering -1,
and reports an empty part as found at **0** rather than absent. A scan loop that
trusts either one runs forever or dies; `Strings.Replace` guards both.

⚠️ **Two Algol-24 checkouts exist, and this note used to name the wrong one.**
`workspace-copilot/algol24` is the live repository — it is what `vendor/algol24`
pins, what Homebrew packages, and where `spec/`, `packaging/`, `conformance/`
and the releases live. Run every count and check there. `workspace/JPascal` is
the older tree; do not reach for it for anything that ships.

## Publishing

Actions builds and deploys to Pages on every push to `main`; there is nothing to
run by hand and no manual deploy step.

**The custom domain is done and live.** `https://algol24.com/` serves the
generated page, `www` 301s to the apex, and the certificate covers both. Pages
is on `build_type: workflow`, so the domain is held in the repository's Pages
settings and **there is no `CNAME` file in the repo** — `static/` is empty, and
adding one is not a step anybody needs to take.

⚠️ ⚠️ **A FAILED PAGES DEPLOYMENT CANNOT BE RETRIED ON THE SAME COMMIT, AND
BOTH OBVIOUS RETRIES REUSE IT.** `actions/deploy-pages` sends
`pages_build_version` = the commit SHA, and the deployment id it gets back **is**
that SHA — so once Pages has failed a deployment for a commit, every later
attempt for that commit is the same record. Measured on 2026-12-13 at v0.7.2,
on `1869568`:

| attempt | build | deploy |
| --- | --- | --- |
| original push | green, 17m19s | `deployment_queued` ~50s, then *Deployment failed, try again later.* |
| `gh run rerun --failed` | reused | **rejected in 15s** |
| `gh workflow run` (fresh build, new artifact id) | green, 13m58s | **rejected in 15s** |

So neither re-running the deploy job nor dispatching a whole fresh build gets
past it — the second and third attempts did not even reach the queue. The
previous commit had deployed cleanly seventeen minutes earlier, `gh api
repos/…/pages` read healthy (`build_type: workflow`, certificate approved), and
githubstatus reported **Pages operational** with no Pages incident, so this is
not the artifact, the content, the size or an outage. **The way out is a NEW
COMMIT**, which is the one thing that changes `pages_build_version`.

⚠️ **So do not burn three runs at ~15 minutes each the way this did.** Read the
deploy job's log for *Created deployment for ‹sha…* and if a second attempt on
that sha is rejected inside about fifteen seconds, stop retrying and push
something. ⚠️ **And check which JOB failed before diagnosing anything**: `build`
carries every gate this project cares about, and a red `deploy` under a green
`build` means the site that was tested is fine and only publishing is stuck —
the live page keeps serving the previous commit meanwhile.

⚠️ **A PENDING RUN BEING CANCELLED IS CORRECT AND IS NOT THIS.**
`concurrency: group: pages` with `cancel-in-progress: false` protects a run
**in flight**; only one run may sit **pending** in a group, so a newer push
displaces the earlier pending one and it is reported `cancelled`. Three pushes
inside ten minutes is what produces that, and `deploy.yml`'s comment
— *never cancel one in flight* — is accurate as written. Prefer one commit per
change reaching the page: a follow-up push costs a full rebuild and can
displace the run before it.

## Speed, and where it actually goes

⚠️ **A character index into a string holding any non-ASCII character walks from
the start.** Text is measured in characters and stored as UTF-8, so there is a
fast path only while every character is one byte. `spec/ALGOL-24.md` is full of
warning signs and em-dashes, so it never gets that path, and taking twelve
thousand indexes into one 352 KB document is quadratic. `Split` costs **3.40s**
there against **0.11s** on ASCII text of the same size.

⚠️ **Read files with `Template.ReadLines`, not `ReadFile` followed by `Split`.**
The giant string is what costs; reading straight into a list of lines never
builds it. Same twelve thousand lines, **3.40s against 0.006s**.

⚠️ **The generator is compiled, not interpreted** — `build.sh` emits C and runs
`cc` before running it. The order those two facts were found in matters, because
compiling looked worthless at first: while the time sat in the C runtime it
bought **1.25x**, and only once the quadratic term was gone did it start buying
**40x**. Measured end to end on this generator:

| | interpreted | compiled |
| --- | --- | --- |
| `ReadFile` + `Split` | 4.19s | 3.36s |
| `ReadLines` | 0.44s | 0.01s |

Both changes, or neither is worth much. The emitted C goes to `build/`, which is
ignored, and is emitted fresh each run because the directory is built with
`cc *.c` and a renamed module would otherwise leave its old `.c` behind.

⚠️ **The page quotes no checksum of itself, and the first version did.** A
band showed `md5 -q site/index.html` with the digest beneath it — which cannot
be right, because writing the digest into the page changes the page. It shipped
wrong and stayed wrong until v0.2.4. The block shows `diff -r` against a second
tree instead, which is what CI actually does and has no fixed point to chase.

⚠️ `build.sh --test` still runs the tests **interpreted**, so nothing compares
the back ends here. The guard that would catch a divergence is the
prototype-to-site byte comparison, not the test run.

⚠️ **THE SUITE CAN BE RUN AS C, AND v0.5.3 IS THE FIRST RELEASE WHERE THAT
PROVES ANYTHING.** `algc --compile --test` emits the test blocks as C, so the
124 tests can run through the back end that actually publishes the site — a
fourth path, and one nothing here had ever taken:

```sh
mkdir -p /tmp/ct
vendor/algol24/bootstrap/algc --compile --test --out=/tmp/ct gen/Main.a24
cc -std=gnu11 -O2 -o /tmp/ct/t /tmp/ct/*.c && /tmp/ct/t
```

What makes it worth running is the counter v0.5.3 added: a compiled `test`
block used to leave its locals registered as collector roots, and the fix
reports *The test 'X' left N root(s) registered.* always, at one integer
compare per test. ⚠️ **The suite passed at v0.5.2 and passed under
`ALG_POISON=1` too**, measured — poisoning withholds released heap bodies and
this was a dangling pointer into the **stack**, so neither comparing output
nor the usual diagnostic could see it. It reports zero now, at v0.5.3 and at
v0.5.4, so run it on a bump along with the other four. Not in CI, and adding
it would be a fifth way of running the same 124 tests for about a second —
worth considering, not yet decided.

**There are three processors now, and the generator agrees with itself under
all of them.** Measured on this machine at v0.8.12, building all four pages —
time, and peak resident memory against the same run under v0.2.5, before text
became collectable:

| | time | peak RSS | RSS at v0.2.5 |
| --- | --- | --- | --- |
| compiled to C | **0.22s** | **29 MB** (28.1–29.6) | 84 MB |
| bytecode, `algvm gen/Main.a24` | **6.90s** | **41 MB** (40.1–41.9) | 321 MB |
| bytecode, from an image | **6.65s** | 34 MB | |
| bytecode, `--algol-loop` | **9.63s** | 41 MB | |
| tree-walking, `algc gen/Main.a24` | **62.8s** | **34 MB** (32.5–34.6) | 1302 MB |

⚠️ ⚠️ **v0.8.11 TOOK EVERY PEAK DOWN AT ONCE, AND THE TWO-SITTING RULE WAS
WAIVED FOR IT ON PURPOSE.** It collects when the heap has grown by as much as
was live after the last collection (4 MB minimum) instead of on a count, on all
three processors. 45 → 29 compiled, 66 → 41 machine, 60 → 34 image, and the
tree walker **1,103 → 34 MB**. Moved on one sitting because the evidence is an
interleaved A/B rather than a cross-sitting comparison: v0.8.6 and v0.8.12
built side by side read 67 against 40, and their carriers-off builds 66 against
41, three runs each. ⚠️ **So the v0.7.6 floor is GONE, still unexplained** —
the releases between were not bisected. Front end at v0.8.12: scan 8, parse
229, resolve 6, check 10, emit 10 = 263ms, against 250ms saved by an image.
`--collect 100` reads 118.6s / 24.2 MB; `--collect 0` 116 MB. `--algol-loop`
**1.40×** (9.63 against 6.90).

⚠️ ⚠️ **AND THE NEW POLICY BROUGHT AN OLD MACHINE FAULT INTO THE DEFAULT
SCHEDULE.** The coroutine band's ten-thousand-coroutine program
(`Held.Add` of a coroutine made and resumed inside a loop body) answers
`Uncaught: The program faulted.` on the installed v0.8.12 `algvm` from about
70 coroutines. Reduced: a coroutine made and resumed inside a `begin … end`
block, still suspended, then any collection — `algvm --collect 1` faults on

    procedure Body (); begin Yield (1); end
    begin var C := Coroutine (Body); C.Resume (); end
    WriteLn ('ok');

Both dispatch loops; the interpreter and compiled code (with
`ALG_COLLECT_EVERY=1`) run it; v0.7.5 and v0.8.6 fault at `--collect 1` too,
so it is OLD and only its reach is new. Held in a top-level `var` it does not
fault. Found 2026-12-17 re-measuring for this site; **not yet reported
upstream** as of that date — check `spec/DEFECTS.md` before saying otherwise.
The page says so in the coroutine band and no longer quotes 341 MB as current.
⚠️ **`threads` swept at v0.8.12 (library 0.5.3, installed `algvm`):** `--collect`
0, 1000 and 40000 green; **50 fails 1 of 64, three runs of three** — *A Full
Queue Is Refused Rather Than Waited On*, `Refused > 0` false. That test assumes
filling 300 slots is far faster than one carrier draining 50 ms naps, and
collecting every 50 instructions slows the fill, so it is PROBABLY the test's
timing premise and not a fault — unproven. **1 fails 3 of 64**, not yet named
(the run takes over ten minutes). Do not write "green on the machine" for
`threads` without this caveat.


⚠️ ⚠️ **CARRIERS COST THIS GENERATOR 39% ON THE MACHINE AND DOUBLED TWO PEAKS,
AND NO RELEASE NOTE SAYS SO.** Measured at v0.8.6 against worktree builds of
every tag in between, interleaved, three runs each, one sitting (v0.8.5's
sitting read the first five rows within 0.1s of these):

| machine | time | peak |
| --- | --- | --- |
| v0.7.5 | 5.2s | 41 MB |
| v0.7.6 — primitives, switch OFF | 5.1s | **66 MB** |
| v0.7.7 — `ALG_CARRIERS` on in the shipped build | **6.1s** | 67 MB |
| v0.8.0 — 26 `carrier var`s in `vm/Vm.a24` | **6.9s** | 67 MB |
| v0.8.5 | 7.2s | 67 MB |
| v0.8.6 — 35 `carrier var`s | 7.0s | 67 MB |
| v0.8.6 built with `CARRIER_CFLAGS=" "` | **5.0s** | **66 MB** |

At v0.8.12, a second sitting, interleaved, three runs each: v0.7.5 5.05s /
40 MB; v0.8.6 6.83 / 67, off 4.87 / 66; **v0.8.12 6.81 / 40, off 4.84 / 40**
— 41% for carriers, and the memory step gone (see the speed table). Slices
3.4× (0.83 / 2.80) and literals 1.3 / 4.6s, both unchanged from v0.8.6 with
library 0.5.3 under both machines. The befores run from
`vendor/algol24-library` as the working directory, with `words.a24`'s quoted
`uses` pointed there.

⚠️ **THE LAST ROW IS NEW AT v0.8.6 AND IS THE DIRECT PRICE: carriers cost this
generator 39% of its time (7.03 against 5.04) and NONE of its memory.** So the
v0.7.6 memory step is not the carrier switch and not `carrier var` — the
carriers-off build of a release with 35 of them peaks exactly where v0.7.6
does. Something else v0.7.6 changed raised the floor. ⚠️ v0.7.6's first run
read 5.70s and its other two 5.05/5.07 — one outlier, not a step; it is the
first time this table's rows have needed reading per run.

So **time** is the switch (+20%) and `carrier var` (+14%, where the release
measured ~7% on `Fib (27)`), and **memory** is v0.7.6 with the switch off —
which also took the tree walker from 628 MB to **1,099**, steady to the
megabyte across five runs (v0.7.6's `algc` reads 1098.4, a `CARRIERS=0` build
of v0.8.5's reads 1098.5). v0.7.6's notes measured a program without carriers
for TIME and it really did not move. `--collect` still moves the machine's peak
(v0.8.5: 56 MB at 200,000 and 46 at 20,000, against 31 and 26 on v0.7.5), so
the policy is connected and the floor under it is higher. **Mechanism unknown,
and the page says so rather than offering one.**
⚠️ ⚠️ **AND A MACHINE BUILT WITH `CARRIER_CFLAGS=" "` FAILED THIS GENERATOR AT
v0.8.5, AND IT WAS A DEFECT, NOT AN UNSUPPORTED CONFIGURATION** —
`Uncaught: Subscript target should be an ordinal. at gen/Main.a24:84`, exit 70,
where a trivial program ran. v0.8.6's notes: *a `carrier var` was not a
collector root in a program built **without** `-DALG_CARRIERS`, so what it held
was freed. The released binaries set the flag and never showed it.* `prism`
reported it too, and `carriers.sh` now checks it (*a carrier var is a root
without carriers too*). This file had half-talked itself into calling it
unsupported because `vm/build.sh` says carriers are not a switch on the
machine; **a crash on a large program where a trivial one runs is a defect
until shown otherwise.** The same release also fixed the `[VAR-019]`
*eighteen* this file flagged — by taking the count out of the prose.
⚠️ **The input is 34,796 lines at v0.8.6** (+0.3%), so none of the above is
input. The table below this one is history from before carriers; read the one
above for anything after v0.7.5.

⚠️ ⚠️ **THE MACHINE'S PEAK HALVED AT v0.7.3 AND HAS NOW GIVEN A THIRD OF IT
BACK, AND `--algol-loop` IS WHAT SEPARATES THE TWO CAUSES.** v0.7.3 gave the
**C dispatch loop a collection safe point**, which it had never had: the loop is
written in Algol-24 and the emitter puts a safe point at the top of every loop
body, but `vm/dispatch.c` replaces that body, so the machine collected only
where a handler happened to contain a loop of its own. That took 66 MB to 28.
Then **v0.7.4 moved the safe point off the top of every instruction** into the
nine arms a program can come round through (`OP_LOOP`, `OP_RETURN`, `OP_LONG`
and the six call forms), and **v0.7.5 handed collection over to the machine's own
policy** — `algvm` is itself a compiled Algol-24 program, so the emitter's own
safe points were running a *second* policy underneath it at `ALG_COLLECT_EVERY`'s
default. Three tags, three runs each, one sitting:

| | C loop, peak | C loop, time | `--algol-loop`, peak |
| --- | --- | --- | --- |
| v0.7.3 | 27.1–28.9 | 5.41–5.46s | 27.6–29.1 |
| v0.7.4 | 30.4–33.2 | 5.05–5.09s | 27.5–28.4 |
| v0.7.5 | 37.7–40.2 | 5.04–5.06s | 39.3–41.2 |

⚠️ **READ THE LAST COLUMN FIRST, because it is what makes this two findings and
not one.** v0.7.4's change is in the C loop alone and shows as **time** — 5.43s
to 5.07, a 6.6% gain — with the Algol-24 loop's peak untouched at 28, that
loop's safe point never having been in question. v0.7.5's shows in **both**
loops, because handing collection over turns off the emitter's own tick wherever
it was running. A movement that appears under both loops cannot be the
placement, and a movement that appears under one cannot be the hand-over; there
was no way to tell them apart without the switch.

So the 65 MB this file carried for releases was the absence of a safe point, and
the 28 it carried for one release was a safe point fired more often than anyone
intended to pay for. `Fib (27)` measured that placement at 1.4% and this
generator at 4.5%, and `prism` measured **6%** — which is why it moved. ⚠️ **The
v0.7.3 figure was correct, well isolated, given a mechanism, and confirmed over
three sittings, and it still described only two releases.** Nothing about how it
was measured was wrong. Re-measure the column; do not trust its history.

⚠️ ⚠️ **AND `--collect 0` WAS CONNECTED TO NOTHING, WHICH THIS FILE REPEATED AS
IF IT WERE A FACT ABOUT THE DESIGN.** The note below used to explain that
`--collect 0` "changed nothing, because the machine's own interval lives in the
Algol-24 body the C loop replaces." That explanation was invented to fit the
observation and v0.7.5 says what was actually true: the flag was overridden by
the emitter's own tick, and `vm/run.a24` had claimed otherwise for several
releases. Measured here on the generator — v0.7.3 `--collect 0` reads **28 MB**,
the same as its default and the same as every other setting; v0.7.5 reads
**197 MB**, with `--collect 200000` at 30 against the default's 40. ⚠️ **A knob
whose whole range moves a number by nothing is a knob to distrust rather than a
fact to explain**, and this one was the obvious instrument for asking whether
the collector was involved in a fault — which is exactly what it was reached
for, and exactly where it misled. See `DEF-42` below.

⚠️ **AND THE FIGURE NOBODY WAS WATCHING — WHAT AN IMAGE SAVES — WENT OUT AND
CAME BACK, WHICH IS THE BEST ARGUMENT IN THIS FILE FOR RE-DERIVING RATHER THAN
REASONING.** The claim was that an image saves the compile phases *and nothing
else*. Interleaved in one sitting, source against image: v0.7.2 read **5.26s
against 4.99** — 267ms saved for 254ms of front end, the phases exactly — and
v0.7.3 read **5.50s against 5.04**, which is **455ms saved for 256ms**, nearly
twice. That was correctly measured and correctly explained: the compile's
garbage had started costing something to sweep. v0.7.5 reads **5.09s against
4.84** over nine interleaved pairs, which is **250ms saved for 262ms** of front
end — back to the phases and nothing besides, the sweep having been handed to a
policy that collects a fiftieth as often. **One claim, true then false then true
again across three releases, with a sound reason at every step.** Re-derive the
pair; the explanation is not a substitute for it.

⚠️ **THE RSS CONVENTION IS BYTES ÷ 1048576, and this file did not say so for
five releases.** `/usr/bin/time -l` reports *maximum resident set size* in
bytes on macOS, and reading the same number as MB-of-1e6 shifts every figure
in that column by 5% — enough to invent a regression across a bump, and it
had to be reverse-engineered from v0.5.0's own numbers to re-measure this
table. Divide by 1048576.

⚠️ **Nothing has regressed across these bumps, and the input is why** — it grew
with the releases, from 27,875 lines of Markdown at v0.2.7 to 28,940 at v0.4.0
to 30,321 at v0.4.1, which gave every opcode entry a worked example, to 30,339
at v0.4.2, 30,495 at v0.5.0, 30,689 at v0.5.1, 30,870 at v0.5.2, 30,963 at
v0.5.3, 31,259 at v0.5.4, 31,480 at v0.5.5, 32,065 at v0.5.7, 32,428 at v0.6.0
and **34,323** at v0.7.2 — which was **+5.8%**, the largest jump since v0.4.1,
most of it the library reference gaining `threads` and six entries. So the
interpreted time going 53.4s to 57.0s was +6.7% of time for +5.8% of input and
was not a finding. ⚠️ **v0.7.3, v0.7.4 and v0.7.5 all read 34,323 — not one line across three
releases** — the library's `REFERENCE.md` being byte-identical across 0.4.0 and
0.4.1, and `spec/ALGOL-24.md` and `vm/REFERENCE.md` untouched since v0.7.2. So
every time in the table above has moved twice on **zero** input: 0.21 to 0.22 to
0.23, 5.01 to 5.50 to 5.09, 57.0 to 58.8 to 60.6. ⚠️ **Three releases with no
input change is the cleanest instrument this file has ever had, and it says the
machine's column moved for a reason and the tree-walker's did not** — nothing in
v0.7.4 or v0.7.5 touches `algc` at all, so its 58.8 to 60.6 is session and its
peak's low outlier is session, while the machine's 5.50 to 5.09 is isolated to
one release by the table above. See the safe-point note under the table. Check the input size before chasing a time:
v0.4.1 was +4.8% of input for +2.7% of interpreted time and +3.8% of its peak.
⚠️ **v0.4.2 added eighteen lines and every time above still moved**, by 3–6%,
which is the whole argument for the rule below: at +0.06% of input there is
nothing for a real regression to be made of. v0.5.0 is +0.5% of input and the
times barely moved at all — the machine read 4.41s both releases — while its
peak went 62 MB to 64 and the compiled peak 37 to 38. Read those two as the
session unless something repeats them. v0.5.1 is +0.6% of input and every
time above came out **faster** than v0.5.0's by 2–3%, on a release whose
notes say *nothing else changed* — so the session is the whole of it, which
is the rule two paragraphs down said it would be. ⚠️ **v0.5.2 then went the
OTHER way by the same amount**, every figure 4–6% slower than v0.5.1's on
another +0.6% of input and another release that changed nothing in the
language — 0.18s to 0.19, 4.29 to 4.59, 48.1 to 50.7. Two bumps in a row
where the whole column moved together and nothing in the code did: that is
what session-relative means, and it is why the table is re-measured whole.
v0.5.3 then came back **1–2% the other way** (4.59 to 4.49, 50.7 to 50.0) on
another release that changed nothing in the language, which is the same point
a third time and should settle it: the column is a reading of the machine on
the day, and only a movement that REPEATS across two sittings is a finding.
v0.5.4 went up again, 4.49 to 4.65 and 50.0 to 50.6, and v0.5.5 again to 4.70
and 51.3 — so across five releases that changed nothing in the language the
machine has read 4.29, 4.59, 4.49, 4.65 and 4.70. **That spread is the
instrument, not the program.**

⚠️ **TWO PEAK FIGURES WERE UNDER SUSPICION AND THEY SETTLED OPPOSITE WAYS,
which is the whole value of having had a rule.** Both were left alone when
they first looked stale, with a note to decide on a second sitting:

| sitting | machine peak (mean) | compiled peak (mean) |
| --- | --- | --- |
| v0.5.1 | 65.7 | 38.4 |
| v0.5.2 | 65.9 | ~38 |
| v0.5.3 | 65.5 | 38.5 |
| v0.5.4 | 67.0 | 39.2 |
| v0.5.5 | 64.3 | 39.9 |
| v0.5.7 | **68.4** | **42.7** |
| v0.6.0 | **70.2** | 41.3 |
| v0.7.2 | **64.9** then **64.6** | 42.4 |
| v0.7.3 | **28.2**, **28.6**, **28.5** | 43.0 then 44.8 |
| v0.7.5 | **39.5** (18 runs, 37.7–40.6) | **45.0** (43.8–45.7) |

**The compiled one ROSE and moved to 43 at v0.5.7** — six sittings in one
direction with the last two bands excluding 38 entirely. It read 41.3 at
v0.6.0 and 42.4 at v0.7.2, both inside the band (41.3–43.5 this sitting), so 43
stays — two releases of holding still is what the figure is supposed to do.
⚠️ **At v0.7.3 it was under suspicion again and 43 stayed**: one sitting read
41.3–44.3 (mean 43.0) and a second 43.5–46.7 (mean 44.8), so **one** band
excluded 43 and one did not — one sitting short of a finding, left for the next
bump by the rule below.
⚠️ ⚠️ **AND THE NEXT BUMP DECIDED IT: 43 BECOMES 45.** v0.7.5 reads 43.8–45.7
(mean 45.0), so that is **two consecutive bands excluding 43**, which is the rule
satisfied. Note what the rule bought here: nothing in either release touches the
C back end, there is no mechanism, and the honest reading is that the compiled
peak has been drifting upward for ten sittings (38.4, ~38, 38.5, 39.2, 39.9,
42.7, 41.3, 42.4, 44.8, 45.0) rather than stepping. **A figure can need moving
without anything having happened** — and quoting 43 for a third release would
have been quoting a number no band had contained for two bumps.
⚠️ **The machine's column stops being comparable after v0.7.3**, the collection
policy having changed twice underneath it; read the three-tag table under the
speed table rather than this column for anything after v0.7.2.
⚠️ ⚠️ **AND THE MACHINE'S CAME BACK DOWN, to 65, which is the first time this
rule has moved a figure DOWNWARD.** Two sittings in one bump, deliberately
separated by the tree-walker's runs: 62.6–68.1 (mean 64.9) then 62.5–68.8 (mean
64.6), both bands **excluding 70**. ⚠️ **It also has a MECHANISM, which no
earlier movement here had**: v0.7.0 made the machine's call, value and handler
stacks grow from a small start instead of being allocated at their ceilings, and
the same change reads **36.0 MB to 3.5** on a one-line program, measured here
under the two tags. So this is not the instrument — but note the generator keeps
most of its old peak (70 to 65, not 70 to 37), because a program that recurses
grows those stacks toward the ceilings anyway. ⚠️ **Two sittings were taken
even though the mechanism was known**, and that is the habit to keep: a cause
makes a movement plausible and only the second band makes it a measurement.
⚠️ **AND THE MACHINE'S FINALLY MOVED TOO, to 70, at the second consecutive
sitting whose band excluded 66** — 66.8–69.7 then 69.1–71.5. For five
sittings it genuinely did swing about 66 (65.7, 65.9, 65.5, 67.0, 64.3) and
leaving it alone was right; two sittings later it is plainly a step up, on a
release that added a keyword with real machinery in the machine. ⚠️ **A swing
and a trend look identical in one sitting**, which is why the rule is two —
and the same rule that held 66 for five releases is what moved it on the
sixth. Note also that v0.5.5 ran HOT on time and LOW on the machine's memory
in one sitting, so neither column can be used to sanity-check the other.
Check it with
`wc -l vendor/algol24/spec/ALGOL-24.md vendor/algol24/vm/REFERENCE.md
vendor/algol24-library/REFERENCE.md`.

⚠️ **RE-MEASURE THE WHOLE TABLE OR NONE OF IT, in one sitting.** These numbers
are machine- and session-relative, and comparing a fresh one against an old one
invents regressions. The table read 0.08 / 3.78 / 20.96 at v0.2.3, and at v0.2.5
the compiled figure looked like an 88% regression — until v0.2.3's and v0.2.4's
own binaries were rebuilt and run against the same documents and answered
**0.15s each**. Three binaries agreeing means nothing regressed; the earlier
session's machine was simply faster.

⚠️ **The tree-walker's peak RSS is not reproducible, and the single figure this
table used to carry was a fiction.** Five runs of the same binary over the same
documents in one sitting answered 539, 356, 443, 355 and 539 MB at v0.5.0 — a
factor of 1.5 — while the time held inside 48.6–49.4s. So it is a range.
⚠️ **AND THE SPREAD ITSELF IS SESSION-DEPENDENT, which is the sharper
version of the rule — three sessions, three different shapes.** Five runs at
v0.5.1 answered 546.3, 547.6, 546.5, 547.6 and 546.9 MB: steady to the
megabyte, at the top of v0.5.0's 355–539 band. v0.5.2 came out **bimodal** —
463.5, 550.0, 464.8, 551.0, 549.8 — two clusters about 86 MB apart with no
middle, while the time held inside 50.3–51.1s. v0.5.3 went tight again at
551.3–553.1, landing on the upper of those two clusters, and v0.5.4 read
511.7 once and then 556.7–558.5 four times — one low outlier rather than two
clusters — while v0.5.5 was tight again at 562.4–564.3 and v0.5.7 tight at 575.5–578.1.
v0.6.0 read four inside 584.8–586.7 and **one at 391.4**, the low-outlier shape
v0.5.4 had. v0.7.2 read four inside 617.6–620.5 and **one at 558.5** — the same
low-outlier shape a third time, and the outlier is 167 MB higher than v0.6.0's.
v0.7.3 read 597.6, 608.3, 618.9, 619.3, 620.2 — **no outlier at all and a
fifth shape**, a spread filling the whole band the previous sitting had split.
v0.7.5 read four inside 618.4–622.4 and **one at 487.3** — the low-outlier
shape for the **fourth** time, and the lowest outlier since v0.6.0's.
Eleven sittings, five distributions, and the top of the range has held (547, 552,
558, 563, 577, 586, 620, 620, 622) where the outliers have not — so the TOP of the
range is a trend and the bottom is noise, which is why the table carries both
ends rather than a centre. ⚠️ **The shape is not even stably one of five: the
low-outlier shape has now appeared at v0.5.4, v0.6.0, v0.7.2 and v0.7.5 with
three other shapes interleaved between them**, so it is not a property the
sittings are converging on either. ⚠️ **And v0.7.4 and v0.7.5 touch nothing in
`algc` whatsoever** — the whole of both releases is the machine — so this
sitting is a reading of the instrument with the program held exactly still,
which should retire any remaining temptation to read the distribution as
anything about the program. So a tight band is not evidence
the figure is reproducible, a wide one is not evidence of a change, and the
shape is not even the same kind of thing twice; take five runs every time and
quote what they say.
⚠️ **THE COMPILED PEAK MOVES TOO, and this file called it steady.** Nine runs
at v0.5.1 spanned 36.2–40.0 MB with eight of them inside 38–39, so 38 is a
centre rather than a measurement. The machine's is the steadiest (65.0–66.3)
and is the only one the page quotes; nothing here depended on the
interpreter's. Do not read a movement inside any of those bands as anything.

Two movements since are real, and each is a release doing what it said. v0.2.4's
collector for the tree-walker cost it 18% on a workload that allocates this hard
against the ~9% its notes measured elsewhere — 35.9s to 42.5s. And v0.2.6 made
**text collectable**, which costs the machine 15% here (3.52s to 4.06s, against
the ~13% claimed) and buys the memory column above: a String used to come from
an arena that never freed, so every `Str` and every `+` was permanent.

`--algol-loop` turns off the hand-written C dispatch loop v0.2.5 introduced, so
the pair above measures it: **1.47×** here at v0.8.6 (10.28s against 6.97; 1.46× at v0.8.5; it was **1.51×** at v0.7.5, against the 1.51× v0.2.5
claims). Worth keeping as an independent check of someone else's headline
figure — and note it moves whenever the C loop gains or loses work. It read
1.62× at v0.7.2, fell to **1.49** at v0.7.3 because that release put a safe
point in the C loop and none in the Algol-24 one, which already had it, and came
back to **1.51** at v0.7.5 because v0.7.4 took most of that safe point out again.
⚠️ **So a FALLING ratio here is the C loop getting slower, not the interpreter
getting quicker**, and the same was true at v0.2.6 where the new write barrier
fell in the loop. ⚠️ **The ratio returning to its old value does not mean the
loop returned to its old state** — three releases of collector work sit between
1.51 and 1.51, and the peak column is where they show.

Byte-identical output from the compiled back end and the machine, and the tests
pass under `algvm --test` as well. Worth re-running on a pin bump, because this
is a far better exercise of a processor than any single corpus case: 2,374 lines
of Algol-24 reading 30,000 lines of Markdown. `--collect 100` — collecting every
hundred instructions — also produces identical output, which is the collector
check worth having.

⚠️ ⚠️ **AND UNTIL v0.7.5 THAT CHECK WAS NOT COLLECTING EVERY HUNDRED
INSTRUCTIONS AT ALL, WHICH IS WHY IT USED TO BE FREE.** `--collect` was
overridden by the emitter's own tick inside `algvm`, so every setting ran at the
same interval and `--collect 100` cost the same five seconds as a plain run. The
strictest-looking check here was the cheapest, and that should have been the
tell. Measured at v0.7.5 on this generator, alone and `ALG_TEXT_CHECK=1`:

| `--collect` | time | peak RSS |
| --- | --- | --- |
| 100 | **145.07s** | **24.1 MB** |
| 1000 | 19.6s | |
| 10000 | 6.55s | |
| 100000 | 5.23s | |
| 2000000 (the default) | 5.09s | 40 MB |
| 0 (off) | 4.85s | **197 MB** |

**It still passes and it is still worth running** — identical output, and the
lowest peak anything here produces, which is what collecting constantly ought to
look like. At v0.8.5 it read **143.8s and 25.0 MB**, and at v0.8.6 **152.0s and 22.9 MB**, still identical output; `--collect 0` reads 206 MB. ⚠️ **Budget two and a half minutes for it and do not read a quick one
as a pass**: if `--collect 100` comes back in five seconds, the flag is being
ignored, which is the state this project shipped in for five releases.

⚠️ **The tree-walker was the odd one out at v0.2.6, by two characters, and
v0.2.7 was the fix.** It truncated one line of 27,875 — `D-3` in
`DEFECTS-FOUND.md`, reported from here and now closed. The cause was a cache
remembering a string's **character** count keyed on **where its bytes were**,
which v0.2.6 broke by giving text a heap that recycles: a 41-byte ASCII line
landed on a freed 41-byte block that had held 39 characters, and was told 39.
**It cannot show in text that is entirely ASCII**, which is why every gate
upstream passed and a half-megabyte render of mixed text found it.

`ALG_TEXT_CHECK=1` is the v0.2.7 diagnostic for this, and worth a run on a pin
bump: it recomputes every cached length where the cache answers it and fails
naming both. All three processors pass it over the full build.

**CI compares the interpreter too, as of v0.2.7** — the machine *and* the
tree-walker, each against the compiled site, both under `ALG_TEXT_CHECK=1`.
That is the gap D-3 went through, closed.

## Two traps this project has already hit

⚠️ **`uses` brings a unit's names in unqualified, and a constant loses to an
imported function.** `Main.a24` had `const Source` while `Highlight` has a
`Source` function; the interpreter only *warned* about the clash, and the C back
end emitted a reference to the function where the constant belonged and would
not compile. It is now `Repo`. A name declared here has to be one no imported
unit uses — and `--test` will not catch it, because the interpreter runs.

⚠️ **The bands alternate tint, so inserting one flips every band below it.**
`.band.tint` is the only difference between the two, and the page reads as stripes
only while they alternate. v0.1.5's extension-functions band went in above the
guarantee and the three bands under it — guarantee, name, provenance — each had
to swap, and v0.4.1's platforms band went in second and flipped **all ten**
below it. The check that would catch getting it wrong is your eyes; nothing in
the build looks at it — so verify it by pairing the two greps:

```sh
paste <(grep -o 'class="band tint"\|class="band"' templates/index.html) \
      <(grep -o '<p class="eyebrow">[^<]*' templates/index.html | sed 's/.*>//')
```

There are **fourteen** bands, in this order, starting tinted and alternating:
Install, The platforms, The build, The language, The capability, The extension,
The reflection, The concurrency, **The carriers**, The machine, The library, The
guarantee, The name, Provenance. ⚠️ **v0.7.2's band went in at position 8 and
flipped all five below it, and v0.8.5's went in at position 9 and flipped the
same five back** — machine, library, guarantee, name, provenance — which is the
fourth time a band has been inserted above the bottom of the page. Paste the two
greps above and read the pairs before committing; the design diff cannot see a
tint.

⚠️ **The nav holds six links and only two of them are bands** — Install and
Tour. So the reflection band, the platforms band, **the coroutines band** and
now **the carriers band** are reachable by anchor (`/#reflection`, `/#platforms`,
`/#coroutines`, `/#carriers` — the coroutines id stayed when the eyebrow became
*The concurrency* at v0.7.3, as it has for four other bands; the concurrency band
links `#carriers` in its own prose) and from
the prose around them, but not from the bar; the reflection band took a direct
question to find.

⚠️ ⚠️ **ADDING THEM IS NOT "TWO LINES IN `templates/masthead.html`", WHICH IS
WHAT THIS FILE SAID UNTIL IT WAS MEASURED.** `header.bar` is capped at **74ch**
so the wordmark aligns with `.wrap`'s content column, which leaves **491px**
between the wordmark and the theme toggle — and only **371px** at the 620px
breakpoint where the nav appears at all. The six links use **361px** at 14px
with an 18px gap. Measured against SF Pro at the real 17px body size:

| | nav width | against the 491px |
| --- | --- | --- |
| the six, as they are | 361px | 130px spare |
| plus one | 441px | 50px spare |
| plus two | 516px | over by 25px |
| plus three | 602px | **over by 111px** |
| all nine at 12px, 10px gap | 483px | 8px spare |

**So one more link fits and three do not, at any size that is not cramped.** The
only size that clears it is 12px with a 10px gap, by 8px — thinner than the
difference between font stacks, so it would overflow on a host without SF Pro.
Making room needs one of three things, each a design change rather than a
two-line one: widen the bar above a breakpoint and lose the alignment with the
content column; let the nav wrap, about 19px taller on all four pages; or add
fewer links. ⚠️ **Offered on 2026-12-13, authorized, and then DECLINED once
the cost was measured** — *leave it the way it was for now*. Do not re-offer it
as a cheap change, and do not raise it again without one of those three remedies
attached and priced.

⚠️ **And the premise is weaker than it reads**: Machine, Library, Guarantee,
Name and Provenance are not in the bar either, so the bar was never a table of
contents and three unlinked bands is not a gap in one.

⚠️ **`extension` is not a keyword, and the home page's code block leaves it
uncolored on purpose.** `Scanner.a24` says so in as many words: `unit`, `test`,
`on` and `extension` are deliberately absent, being identifiers recognized by
position. The reference page colors from that scanner and so leaves it plain, and
the hand-written block matches it rather than the eye. Coloring it would make the
two pages disagree about the language.

⚠️ **A closed `<details>` hides its children in a way CSS cannot override.**
`display: block` on the contents does not bring them back, so a table of
contents cannot be collapsed by default and opened by a media query. The
reference ships it **open** and closes it by script below 1180px, which also
means the no-script failure shows the whole list rather than none of it.

## Writing Algol-24 here

Beyond the language reference, what bites when writing the generator:

- Semicolons **terminate**; the one before `end` is required.
- `Exit`, not `return`. Arguments are comma-separated and individually typed.
- ⚠️ **A `Buffer` REACHES A FILE AS OF v0.5.0, and before it bytes could be
  held and never stored** — `[RT-036]`. `B.Load (Name)` makes the file's bytes
  the buffer's and `B.Save (Name)` the reverse, **whole-file both ways**,
  because a buffer holds all of a file or none of it: there is no position, no
  record size and no partial read, and a program wanting those has `TextFile`
  for text and the FFI for anything else. `B.GetText (At, Length)` cuts a span
  out as a String and is the inverse `Append` never had — it answers a zero
  byte where `Buffer.Text` refuses the whole buffer.
  ⚠️ **There is no `PutText` and none is needed**: `Append` already takes a
  String's bytes, and a fixed-width field is written by reserving the
  characters and writing through them — `var At := Out.Length; Out.Append
  ('....'); Out.PutInt (At, N);`. ⚠️ **`Append` takes a value's TEXT, not its
  bytes**, so `Char (200)` appends the two bytes of its UTF-8 and one
  arbitrary byte cannot be appended at all. The generator uses none of this —
  it writes text through `gen/Template.a24` — so this is here for the page's
  sake and for the next thing that needs bytes.
- ⚠️ **FOUR BYTES ARE `PutSingle`/`GetSingle` AS OF v0.5.1, AND `Single` IS
  NOT A TYPE** — `[RT-022]`, `[TYP-014]`, `[FUN-014]`. IEEE binary32 is the
  format at the boundary with C and nothing else will do there, a GPU vertex,
  a GL uniform and an SDL 3 coordinate each being four bytes. `GetSingle` is
  exact, every binary32 being a Double; `PutSingle` is **the one place in the
  language that rounds**, to nearest with ties to even, so
  `PutSingle (0, 0.1)` reads back `0.10000000149011612`.
  ⚠️ **`var S : Single` IS REFUSED, and that is the feature.**
  `'Single' may be written only in an external declaration.` — `TypeOf`
  answers `Double`, nothing rounds because a type was written, and
  `X is Single` is not a question the language answers. `[VAR-018]` has the
  reason: on a variable the word would read as a precision and hold a Double.
  A foreign parameter or result may be declared `Single` and is then a C
  `float` — `function Ldexpf (X : Single, E : Integer) : Single; external
  'ldexpf';` answers 4.0 for `(0.5, 3)` under `algvm`, which has FFI where
  the vendored `algc` has none.
  ⚠️ **Overflow refuses where underflow does not**: a finite Double past
  binary32's largest finite is `Double 1.0E39 is too large to use here.`,
  the sentence a too-large Integer already gets, while underflow becomes zero
  and `Infinity` and `NaN` pass through.
  ⚠️ **THE 17× ON THE PAGE IS `prism`'S AND STAYS ATTRIBUTED**, because this
  generator writes no floats at all — 1052 ns a value hand-assembled against
  62, measured by a voxel engine over SDL 3 and OpenGL ES. What IS measurable
  here is the half that makes it credible: compiled, `PutSingle` is 41 ns
  against `PutDouble`'s 37 and `PutInt`'s 26 over 2M calls, five runs inside
  40.5–43.5, so the width costs nothing and the 17× was all hand-assembly.
  Upstream reads the two as equal (62 against 63) on its own machine; the
  ratio is the claim, not either number.
- ⚠️ **v0.5.2 CHANGED NOTHING IN THE LANGUAGE AND FIXED FIVE DEFECTS, every
  one of them a PRODUCT of two ordinary features.** Nothing in `gen/` writes
  any of the four shapes, so nothing here was exposed — but they are worth
  knowing, because each is a pair no case had been written to cross:
  two units each declaring a `private` subprogram of one name (the C back end
  emitted one signature table and referenced it from both, so the emitted C
  would not compile); an overloaded name holding a foreign candidate (the set
  was rebuilt per declaration and each rebuild discarded the last, so an
  *ordinary* call failed `No matching signature for Size.` compiled and
  answered **nil** on the machine, where the interpreter was right); a
  `for … in` variable unboxed in a frame that declares a nested subprogram
  (`Undefined property 'Held'` the moment the loop BODY mentioned it, the
  condition and step reading the slot directly); and two test blocks each
  declaring a nested subprogram of one name (`redefinition of 'f_read'`).
  ⚠️ **Three of the five were wrong ANSWERS**, which is what made it a
  release. `conformance/0229`–`0232`.
  ⚠️ **VERIFY A DEFECT RELEASE BY RUNNING ITS CASES UNDER THE PREVIOUS TAG**,
  which is the same `git worktree` the image refusal needs: build the old
  `algc` and `algvm` there, run `conformance/0229`–`0232` both ways, and the
  before/after is a fact rather than a reading of the notes. All five were
  confirmed that way before anything went on the page.
- ⚠️ **A NESTED SUBPROGRAM COULD NOT CALL ITSELF UNTIL v0.5.3**, in the
  machine and in compiled C both — `Undefined variable 'Down'.` where the
  tree walker ran it. A top-level subprogram recurses because a global is
  bound before any body runs; a nested one is a **local**, and both emitters
  bound that local after compiling its body, so the name was in no capture
  list. `[DCL-007]` already had the answer — a free name in a body is
  resolved when the body runs — so no rule changed. Closed with it: a sibling
  declared above, a sibling declared **below**, two levels deep, and mutual
  recursion. ⚠️ **A nested subprogram inside a BLOCK or an `if` arm is still
  not hoisted**, so it can call itself and not a later sibling; only a
  declaration made directly in a body is covered. Nothing in `gen/` nests a
  subprogram at all, so nothing here was exposed.
  ⚠️ **AND A COMPILED `test` BLOCK LEFT ITS LOCALS REGISTERED AS COLLECTOR
  ROOTS** — four locals, four roots, per passing test, after the frame was
  gone. A crash inside the collector arbitrarily later and only when the
  heap's timing lines up, which is why it is the one defect of the last three
  releases that **no conformance case can hold**: a case compares output. See
  the compiled-suite note under *Speed* for what now checks it here.
  ⚠️ **THE TREE WALKER WAS RIGHT BOTH TIMES**, v0.5.2 and v0.5.3, which is
  worth remembering before assuming the slow processor is the doubtful one.
- ⚠️ **v0.5.4 IS FOUR MORE AND NO PROCESSOR WAS RELIABLY RIGHT, which retires
  the note above rather than extending it.** Three of the four were one
  mistake about a NAME answered at the wrong scope, and the fourth was a
  false warning. Nothing in `gen/` is exposed to any of them — no field here
  shares a name with an import, nothing holds a subprogram in a field — but
  the spread of *which* processor was wrong is the thing to carry forward:
  - **A field named after an imported subprogram, class or enumeration member
    lost to it**, interpreted and on the machine. `[CLS-019]`'s step 3 is a
    visible **variable** and a subprogram is none, so a field outranks all
    three. **The compiled back end was the only one right**, by accident of
    keeping two tables where the other two kept one.
    ⚠️ **THE WRITE DID THE DAMAGE AND IT LANDED IN ANOTHER FILE** —
    constructing one instance overwrote the exporting unit's own function, so
    the failure is reported at a line in a file the program never touched.
    Verified before and after here: `hello! / nil / Uncaught: Can only call
    functions and classes. at modules/Signage.a24:30` at v0.5.3 against
    `hello! / hello / 7` at v0.5.4. From **inside** the class nothing looks
    wrong, because the constructor's write and the method's read agree with
    each other; it shows only from outside, as a field that is forever nil.
  - **A field holding a subprogram could not be CALLED compiled**, in three
    spellings at once, where the interpreter and the machine both ran it —
    `Undefined variable 'OnClick'.` A handler kept in a field is how a widget
    is written, so this is the one of the four most likely to be met.
  - **A `const` in a unit reached only through others refused an assignment
    three files away, in ALL THREE.** `uses` is not transitive, so such a
    constant is exported to nobody — yet one table answered for the whole
    program. Only the WRITE: every processor read the field correctly.
  - **The arity warning was measuring the wrong declaration** on every
    processor, warning about a correct program. A name the program declares
    as a type is left alone now — giving up a warning costs nothing and a
    false one costs trust in the rest, which is the reasoning worth copying.
  `conformance/0234`–`0237`, and the same `git worktree` recipe confirmed
  every one of them before and after.
- ⚠️ **v0.5.5 IS THREE MORE AND WHAT THEY SHARE IS A *BODY*** — a method, a
  test block, a loop body at a program's top level. Each is a place
  declarations live and each had something treating it as less than one.
  Nothing in `gen/` is exposed: it nests no subprogram and declares nothing
  inside a top-level block.
  - **A subprogram declared in a scope at the TOP LEVEL could not capture that
    scope.** Collecting closures in a loop and calling them afterwards is the
    ordinary reason to write one. The tree walker ran it from the start; the
    machine answered `Undefined variable 'Named'.` and the C back end refused
    by name — `Reading 'Named' from a nested function is not supported by the
    C back end yet.` A top-level `var` is a GLOBAL, so there is nothing to
    capture there, and only a block, a loop body or an `if` arm has locals at
    all: the decision belongs to the scope and not to the program.
    ⚠️ **ONE SPELLING WORKED AND THE DIFFERENCE WAS THE PARSE, NOT THE LOOP.**
    A counted `for` is a block wrapping a loop, to scope its variable, so that
    form compiled while a plain `while`, a `for … in`, an `if` arm and a `try`
    were refused. Worth knowing before concluding a feature works from one
    example of it. Auditing turned up a **labelled** loop failing the same way
    inside an ordinary procedure, which no report had mentioned.
  - **Two methods could not each declare a nested subprogram of one name**, the
    C back end qualifying such a name by its enclosing *procedure* rather than
    its enclosing *method*: `redefinition of 'f_heard'`. Same mistake v0.5.2
    fixed for two test blocks, one body along — and it reached ACROSS UNITS as
    a linkage question, because a nested subprogram had external linkage in a
    unit. It cannot be named from outside its body, so it is `static` now.
  - ⚠️ **AND ONE WAS WRONG ON ALL THREE PROCESSORS, BECAUSE IT WAS IN THE
    FRONT END THEY SHARE.** A method calling a subprogram another unit cannot
    see was refused as `Expected Integer, found String.` — a CORRECT program
    refused. Every processor *resolved* the call right; the checker typed it
    against a declaration that never takes it. **The three-processor comparison
    cannot reach this class at all** — Scanner, Parser, Resolver and
    TypeChecker are one front end, so a fault there makes all three agree on
    the wrong answer, exactly as v0.2.4's constructor-type defect did. That is
    what the corpus is for, and why its figure moves on a release where no
    processor ever argued with another.
  `conformance/0238`–`0240`, all three confirmed before and after in a
  worktree.
- ⚠️ **v0.5.6 AND v0.5.7 ARE TEN MORE DEFECTS AND THE LANGUAGE'S ONE CHANGE IS
  A WARNING.** Nothing in `gen/` is exposed to any of them. Both releases came
  from `prism`; `conformance/0241`–`0249` are the cases, and all of the ones
  below were confirmed before and after against a v0.5.5 worktree.
  - ⚠️ **A NESTED SUBPROGRAM READ *AND WROTE* THE ENCLOSING FRAME'S VARIABLE
    WHEREVER THE TWO SHARED A NAME, compiled.** Measured: a three-line program
    answers `Inner sees 4 / Outer sees the outer width` interpreted and on the
    machine, and `Inner sees the outer width / Outer sees 99` compiled at
    v0.5.5 — **two wrong answers, nothing reported either way**. A capture is
    the FURTHEST binding such a subprogram has, not the nearest `[FUN-009]`.
    The worst shape in this whole series, and the reason to be on v0.5.7.
  - **A field named after a UNIT the file imports** could be neither read nor
    called — `Undefined name 'Length' in unit 'Bells'.` on two processors.
    `[CLS-019]` again, a fourth kind of name after a subprogram, a class and
    an enumeration member. The ranking was already inconsistent, which is what
    settled it: a local of the name won and a file-scope `var` won.
  - **A deduced type did not cross a `uses`.** `const Pi := 3.14…` has no
    written type, so an expression of Doubles was *untyped* three files away
    and `var X : Double := …` refused it `[VAR-003]` — refused on EVERY
    processor, the shared front end a second release running. Assigning the
    same expression to an inferred local was accepted, which is how a program
    carries this for months without meeting it.
  - **A bare call now reaches a member before a built-in**, where a read
    already reached a field. So a class may declare and call a method named
    `Length`. Three processors gave three answers, and at the built-in's own
    argument count the disagreement was SILENT.
  - **v0.5.6's one defect**: the pre-pass gathering a unit's declarations
    claimed every NESTED subprogram as though it were top-level, so a test
    block's nested `Changed` took the name and a method lost its own call —
    `Undefined variable 'Changed'` compiled, where both other processors ran
    it. ⚠️ **The test block was incidental**: an ordinary subprogram does it
    identically, and the report named a test only because that is where it was
    met.
  ⚠️ **SHIFTS STOPPED BEING A MULTIPLICATION A BIT, and it is worth
  measuring.** `V >> 47` built two to the forty-seventh by multiplying,
  forty-seven times, each step asking whether its operand overloads `*`.
  Measured here compiled over 2M iterations: a `<< 17` and `>> 13` pair goes
  from **161 ns to 27**, six times quicker, with the accumulator identical
  either way. The generator shifts nowhere so this changes nothing here;
  `prism`'s own world build went 10.9s to 7.1 and that figure stays theirs.
  ⚠️ **`[ERR-010]` HAS A SIXTH WARNING and `spec.sh` counts them**, so the
  upstream figure is 6 now. It reports the silent half of `[MOD-017]`: where a
  top-level subprogram is visible, a bare call inside a class reaches it rather
  than the class's own member of that name, **even at the same argument
  count**. Verified here — two files, `[WARN] diary.a24:13: 'Jot' is a member
  of Diary, so the visible subprogram of that name is called instead.` and the
  program prints what it always did. ⚠️ **Nothing in `gen/` raises it**,
  checked by building: a `uses` added here could start it, and the build does
  not fail on a warning.
- ⚠️ **COROUTINES ARE v0.7.0, THEY ADD NO KEYWORD, AND THE MINOR MOVED FOR THE
  *WALK* RATHER THAN FOR THEM** — `Coroutine`, `Yield`, `Close`
  [RT-037]–[RT-039] are three built-ins that only add names, where
  `for … in` gaining a meaning [TYP-018] is a change to what an existing
  program could mean. `LEX-010` is still **45** words, checked. This is
  **level 1 of three**: the scheduler is `algol24-library`'s `threads`, and
  carriers are priced at +15% and not built. Nothing in `gen/` makes a
  coroutine, so nothing here was exposed; what follows was verified by running
  it under the pinned machine, with v0.6.0 built in a worktree for the before.
  - **The stack is the feature.** A `Yield` several frames below the `Resume`,
    in procedures that know nothing about coroutines, resumes inside the frame
    that gave way with every intermediate local intact — measured three frames
    deep, locals 16/13/11 coming back correct on the second `Resume`. That is
    what a generator cannot do.
  - `C.Resume ()` answers **whether it gave way**, not whether it finished;
    `C.Current` is the last `Yield`'s value; `C.Done` says the body has ended.
  - ⚠️ **`Close` runs every `finally` and matches NO handler**, catch-all
    included — verified: a body whose `try` carries both a bare `except` and a
    `finally` runs the cleanup and never the arm. It answers whether it closed
    one, so a second `Close` is `false` and closing a finished one is safe. A
    cleanup may still raise, and that replaces the close [STM-025].
  - ⚠️ **THE LAZY WALK NEEDS *BOTH* `Next` AND `Current`, and a real class is
    why.** A class with `Next` alone is still
    `Can only iterate a collection or a String.` — verified — so this turns an
    error into a walk and changes no working program. Keying on `Next` alone
    would have made the library's `Directory` silently iterable, handing the
    loop a String where it wants a Boolean. `Elements` wins where a class
    declares both.
  - ⚠️ **`Coroutine (Body)` IS AN UNTYPED EXPRESSION, so a declared
    `Coroutine` variable cannot be written.**
    `var C : Coroutine := Coroutine (Body);` is
    `Expected Coroutine, found an untyped expression.`, while `var C := …` and
    `var C : Any := …` both work and `C is Coroutine` is true in each. A class
    holding one declares the field `Any`. That is [VAL-001]'s cost on every
    untyped answer, and the library hit it first. A *return* type may be
    written — `function Evens () : Coroutine;` compiles and runs.
  - `5 is Coroutine` is **false** rather than an error and `Yield ()` outside a
    coroutine answers **false**; only the constructor refuses in a build with
    no stack switch, and that refusal is catchable.
  - ⚠️ **A coroutine collected while suspended does NOT run its cleanups** —
    nothing of a program's may run inside a collection. `Close` is what runs
    them. And Windows commits a coroutine's stack where POSIX leaves it lazy,
    so how many may be held is bounded there and not here.
  - **Measured here, not quoted**: a one-line program **36.0 MB at v0.6.0
    against 3.5 at v0.7.5** — both figures reproducing to the decimal across
    three sittings now; ten thousand suspended coroutines **342 MB** at v0.7.5,
    344 at v0.7.3 and 350 at v0.7.2 (upstream reads 339 on its own machine); and
    the new `for … in` cursor at four million passes over a List, **4.42s against
    3.77s** interleaved, which is 1.17× against the 1.15× upstream claims — it
    read 1.14× at v0.7.3, so re-derive it rather than quoting either. ⚠️ **AT v0.8.5: one line
    reads 36.0 / 3.6 / 4.1 MB on v0.6.0 / v0.7.5 / v0.8.5, ten thousand
    coroutines 341 MB, and the walk 4.51s (v0.6.0) / 3.80s (v0.7.5) /
    **5.12s (v0.8.5)** — the walk's gain survives and the machine's carrier cost
    buries it, so the page now quotes all three tags.** ⚠️ **AT v0.8.6: 36.0 /
    3.6 / 4.3 MB, 341 MB, and the walk 4.84s (v0.6.0) / 3.81s (v0.7.5) / 5.16s
    (v0.8.6)** — v0.7.5's walk held to the hundredth across two sittings while
    v0.6.0's moved 4.51 to 4.84, so the ratio read 1.19× then 1.27×. Quote it
    with its sitting, as the page now does. The programs are
    re-creatable in four lines each: `WriteLn` once; 10,000 `Coroutine (Body)`
    each resumed once and held; 4,000 passes of `for var X in L` over a
    1,000-element List. The walk one reproduced v0.7.5's 3.77–3.80 exactly. ⚠️ **Every one
    of these wants re-deriving rather than carrying forward**, the 10k figure
    having moved 6 MB on a release that touched neither coroutines nor the loop.
- ⚠️ **v0.6.1 LOCATED THE RESOLVER, AND THE REASON NOTHING CAUGHT IT IS THE
  BEST FINDING OF THESE FOUR RELEASES.** A resolution error printed its message
  alone for every refusal since the pass was written, where a parse error
  located above it and a runtime error below it [ERR-005]. Verified before and
  after: v0.6.0 answers `Uncaught: Can't leave a 'finally' by 'Exit'.` and
  v0.7.2 adds the file, the line and a caret. ⚠️ **FOUR CASES IN THE CORPUS
  WERE EMPTY PROGRAMS** — one byte each, expecting a clean exit, all four
  resolution errors, so they printed no diagnostic and there was nothing to
  compare. **A case that cannot fail reads exactly like one that passes.** The
  specification stated the right answer twenty lines from fixtures that
  contradicted it, both halves machine-readable, and no script read both — so
  *copy the output rather than retyping it* prevents a typo and is worthless
  for checking a claim, and nothing in that advice says which you are doing.
- ⚠️ **v0.7.1: AN `except` ARM'S VARIABLE BELONGS TO ITS ARM, and the damage
  was a TYPE.** The tree walker bound it in the enclosing scope — the processor
  a program is developed on, and the one `./test.sh` uses. Verified:
  `on Count : String` over an `Integer` accumulator reads `Count = boom1` at
  v0.7.0 and `Count = 1` at v0.7.2, with nothing raised and nothing warned.
  [STM-017] and [STM-023] had the answer already: two handlers for one *type*
  are refused and two for one *name* are not, so an enclosing binding would
  make a legal program one name declared three times in one scope. v0.7.1 also
  gives a coroutine as much stack as the main execution (it had an eighth), and
  makes a stack that runs out **say so** instead of taking the program's
  buffered output with it.
- ⚠️ **v0.7.2 EMPTIED THE DEFECTS ANNEX, and the one to know is `Val`.** It
  delegated *what is a number* to C's `strtod`, so five forms disagreed with
  [RT-009]. Verified across the two tags: `Val ('0x1F')` 31.0 → **31**,
  `Val ('1_000')` refused → **1000**, `Val ('5.')` 5.0 → **refused**. ⚠️ **Only
  the acceptance moved** — a Double still goes to `strtod`, because a correctly
  rounded decimal-to-binary conversion is a hard numerical problem C already
  solves and an Algol-24 rewrite read `1.0E300` back as
  `1.0000000000000002E300`. The other three were a deduced type being invisible
  above its own declaration, a class declared in a body not being the local it
  is, and a boxed local never being reclaimed. Nothing in `gen/` is exposed to
  any of them.
- ⚠️ ⚠️ **v0.7.3 IS ONE FIX, IT IS STILL THE BEST ARGUMENT HERE FOR COMPARING
  TWO IMPLEMENTATIONS OF ONE THING, AND IT CLOSED `DEF-42` ON THE WRONG CAUSE.**
  Read this entry with v0.7.4's below it: what follows is a real absence in a
  real place that really did move this site's memory figures, and it was **not
  what the report was about**. The absence: the **C dispatch loop
  had no collection safe point at all**. The machine's loop is a loop in compiled
  Algol-24 and the emitter puts a safe point at the top of its body, but
  `vm/dispatch.c` replaces that body — so collections fired only where a
  handler happened to contain a loop of its own, which is nowhere near the
  top-of-instruction boundary `Vm.a24` documents as the one place every live
  guest value is reachable. The symptom was a guest `List` reading **empty**
  while a program still held it, which is what stopped the library's scheduler.
  Nothing in `gen/` was exposed, and the three-processor comparison cannot reach
  this class either: it is one processor disagreeing with *itself* under a
  switch.
  - ⚠️ **WHAT FOUND IT WAS A QUESTION AND NOT AN INSTRUMENT**, which is the part
    to carry forward. It moved under observation — an `fprintf` in the release
    path changed which test failed — and resisted reduction, since cutting
    anything out changed the allocation schedule and the schedule was the
    trigger. `--collect 0` changed nothing, while
    `ALG_COLLECT_EVERY` did control it. ⚠️ **THE EXPLANATION THIS FILE GAVE FOR
    THAT WAS INVENTED TO FIT IT AND WAS WRONG** — it said the machine's own
    interval lives in the Algol-24 body the C loop replaces. The truth, which
    v0.7.5 states and this file has now measured, is that `--collect` was simply
    **overridden**: `algvm` is a compiled Algol-24 program and the emitter's own
    tick collected underneath the machine's stated policy, so every `--collect`
    setting read the same number. A flag that cannot move a figure is not
    evidence about the collector, and treating it as evidence is what cost the
    wrong conclusion. The question that settled *which loop* in one line was
    **which of the two dispatch loops fails?** — `--algol-loop` passed and the C
    loop did not. ⚠️ **But note that this answered a narrower question than
    anyone took it for**: it located a missing safe point, not the defect.
  - ⚠️ **`vm/dispatch.sh` now fails if the generated loop has no safe point**,
    seen red by removing it from the generator. That catches the regression and
    not the class: `vm/conform.sh` runs the corpus under the C loop alone, so
    the only thing that has ever compared the two loops is this defect. **Run
    `--algol-loop` over the generator on a bump** — it is thirty seconds and it
    is the only comparison of the two there is here.
  - Measured here rather than quoted: the safe point costs **4.5%** of time on
    this generator against the 1.4% the release measured on `Fib (27)`, and
    takes the machine's peak from 66 MB to 28 — both figures since overtaken,
    see the speed table.
- ⚠️ ⚠️ **v0.7.4 IS WHERE `DEF-42` IS ACTUALLY FIXED, AND THE SHAPE IS THE MOST
  USEFUL THING IN THESE SEVEN RELEASES: A RAW POINTER COMPARED AFTER ITS OBJECT
  WAS REUSED.** `closing_co` is an `ObjCoroutine *` compared by **identity**, and
  `alg_coroutine_close` saves and restores it around the resume — so a cleanup
  that *raises* during a close jumps past the restore and leaves it naming a
  coroutine that is over. Harmless until that body is handed out again: the next
  coroutine allocated at that address answers `closing_co == co`, and its first
  `Yield` reports `A coroutine cannot yield while closing.` about a close that
  finished before it existed. `obj_release` forgets the pointer now. ⚠️ **ANY
  CACHE KEYED ON AN ADDRESS MUST BE DROPPED WHEN THE BLOCK IS RELEASED** — which
  is exactly `D-3`, reported from this repository, one layer down: a cache of a
  string's character count keyed on where its bytes were. **The same rule, twice,
  three years of releases apart**, and the page now says so in the guarantee band.
  - ⚠️ **MARKING WAS COMPLETE THE WHOLE TIME AND EVERY SIGN SAID OTHERWISE.**
    Collecting at every safe point failed while never collecting passed, which
    reads as *the rate is innocent, reachability is at fault* — and both
    sessions working on it concluded reachability. What settled it was a checker
    that asks, after marking and before sweeping, whether any live container
    still names an unmarked object; across sequences, cells and instances it
    answered **complete** on the failing run. ⚠️ **`ALG_POISON=1` hides this one
    perfectly**, and for a reason worth keeping: poisoning withholds a released
    *body*, and nothing here ever reads the body — the address is only ever
    compared with another address. That is the second time poisoning has missed a
    defect on this page for a reason of its own (the first was a dangling pointer
    into the **stack**), so **`ALG_POISON` passing is not evidence of anything**.
  - ⚠️ ⚠️ **A DEFECT WHOSE SYMPTOM MOVES WITH THE SCHEDULE CANNOT BE CLOSED BY A
    GREEN RUN AT ONE SCHEDULE**, which is the rule to carry and the one this site
    broke. v0.7.3 was closed on a green default; the library swept `--collect`
    and found the fault intact. It is confirmed fixed across intervals 0, 1, 50,
    300, 1000, 5000, 10000, 40000 and the default, with repetition. **Measured
    here too** — see the sweep table under the virtual-threads entry below.
  - **Every built-in call stopped allocating twenty-two heap cells.**
    `CallBuiltin`'s `Coroutine` arm declared a nested procedure capturing one
    local, and boxing is decided per **frame** and conservatively [FUN-009], so
    the whole frame boxed on every call of every built-in. ⚠️ **ANY NESTED
    SUBPROGRAM IN A HOT MACHINE FUNCTION DOES THIS** — the emitter cannot know
    which locals a nested body reads without a free-variable analysis, so it
    boxes them all: right where the frame is cold, bad in the dispatch path.
  - **The safe point moved off the top of every instruction** into the nine arms
    that can come round again — `OP_LOOP`, `OP_RETURN`, `OP_LONG` and the six
    call forms, `OP_JUMP` only going forward. 1.4% on `Fib (27)` was 4.5% here
    and **6%** on `prism`. ⚠️ **That placement could not ship until the pointer
    was fixed**: with the fault live, the sparser placement moved the shipped
    default *into* a failing band — green on one consumer's workload and red on
    another's, from one change. **While a reachability fault is open, every
    change to when collections happen is a lottery over which programs break.**
- ⚠️ ⚠️ **v0.7.5 HANDS COLLECTION OVER TO THE MACHINE'S OWN POLICY, AND THE
  FINDING IS THAT A KNOB WAS CONNECTED TO NOTHING FOR SEVERAL RELEASES.**
  `algvm` states a policy — `--collect N`, every N instructions, 2,000,000 by
  default — and ran a **second** one underneath it, because the machine is
  itself a compiled Algol-24 program whose emitted safe points fired at
  `ALG_COLLECT_EVERY`'s default of 100,000 loop iterations. Four fifths of its
  collections came from the knob that was not its own. `alg_own_collection` hands
  it over, and `vm/run.a24` calls it where the policy is already stated; an
  explicit `ALG_COLLECT_EVERY` still overrides and restores the old profile.
  - ⚠️ **`--collect 0` TURNS COLLECTION OFF NOW, WHICH `vm/run.a24` HAD CLAIMED
    FOR SEVERAL RELEASES AND DID NOT DO.** Measured here on the generator:
    v0.7.3 reads **28 MB** at `--collect 0`, the same as its default and the same
    as every other setting; v0.7.5 reads **197 MB**, with `--collect 200000` at
    **30** against the default's 40. **The whole range of that knob used to move
    the number by nothing.** It is the obvious instrument for asking whether the
    collector is involved in a fault at all — it was reached for during the
    `DEF-42` hunt and it answered a question about a different collector.
  - ⚠️ **SO: `--collect` IS NOW TRUSTWORTHY AND `ALG_COLLECT_EVERY` IS THE ONE TO
    LEAVE ALONE.** The note further up about reaching for `ALG_COLLECT_EVERY`
    when the suspect is the collector of the processor you are *running* still
    holds for a compiled program; for `algvm` specifically, `--collect` is now
    the knob that means what it says.
  - ⚠️ **WHAT THE KNOB BUYS DEPENDS ON THE WORKLOAD and this generator is the
    favourable case**, because it discards its ASTs and its strings, so
    collecting more often reclaims more. A program whose peak is **live** data
    does not answer the knob at all — `prism` reads 319 MB at 2,000,000 and 358
    at 500,000, flat-to-noisy while the time climbs 19%. An instruction count
    cannot control a heap whose size is what the program is holding.
  - ⚠️ **AND THE HAND-OVER IS SAID AT THE RUN AND NOT AT START-UP**, because the
    two drivers covered different work: the loop tick is what collects while a
    program is being **compiled**, where the machine's instruction interval does
    not apply at all. Handing over earlier would have traded one regression for
    another.
- ⚠️ **VIRTUAL THREADS ARE LEVEL 2 AND THEY ARE BUILT — the site under-reported
  this for a release and the user is who caught it.** `algol24-library`'s
  `threads` shipped in the library's 0.4.0, pinned alongside v0.7.2, and the
  coroutines band still read *this is level 1 of three* with the scheduler
  described as a thing the library would have. It had it. ⚠️ **So on a bump,
  read the LIBRARY's release notes too** — a level of the language's own
  roadmap can land in the library, where nothing in this repository's figures
  moves to announce it: the only trace here was the `threads` tile and six
  reference entries.
  - The surface is Free Pascal's `TThread` named as this language names things:
    a `Thread` to subclass with `Execute`, plus `Start`, `Finished`,
    `Terminate`/`Terminated`, `WaitFor`, `Synchronize` and `Queue`; and
    `Spawn`, `Sleep`, `RunThreads`, `CriticalSection` and a manual-reset `Gate`
    around it. **1,926 lines of Algol-24 reaching one foreign function** — a
    nap, the only thing on the surface the language cannot express.
  - ⚠️ **Nothing runs at `Start` or `Spawn`.** There is no thread of the
    operating system's, so a started thread sits in a queue until something
    turns the carrier. `RunThreads (Deadline)` is the carrier and `Deadline` is
    an **absolute `clock ()` value**, not a duration — a deadline already past
    gives each runnable thread exactly one turn, which is the form to use in a
    test. Verified here: three `Spawn`ed bodies writing a mark and sleeping zero
    print `abcabcabc`, and a `Sleep` three frames deep gives way the same way.
  - ⚠️ **`Terminate` is a request and not a kill**, and the way out is the
    interesting part: a body that never polls `Terminated` gets one more turn
    from `WaitFor` and is then **closed**, so every `finally` between its
    `Yield` and its body runs and a `CriticalSection` it holds is released.
    Verified both shapes. That makes the unit a worked example of v0.6.0 and
    v0.7.0 composing, which is what the page now shows. **Do the tidying without
    waiting after noticing `Terminated`** — a cleanup that gives way is a
    cleanup that gets cut off.
  - ⚠️ **A thread's failure surfaces ONLY at `WaitFor`.** One thread raising must
    not stop the others, so the value is recorded on the thread (`Failed`,
    `Failure`) rather than allowed to escape `RunThreads`, and `WaitFor` re-raises
    it unwrapped. Verified: one thread raises, the other finishes, and the raise
    arrives at `WaitFor`.
  - ⚠️ **A bare `Yield ()` inside a coroutine a `for … in` walks is an iteration
    of that loop**, carrying `nil`. So a thread body is not a generator and must
    not be walked as one. And `graph.Delay` and `crt.Delay` still block in C
    where a scheduler cannot see them — `Sleep` is the one to reach for inside
    a thread.
  - ⚠️ **Running the library's own suite needs the machine and the local shims.**
    The vendored `algc` has no FFI, so `threads` cannot run under it at all:
    `PATH=.../vendor/algol24/vm:$PATH ALGOL24_PROCESSOR=algvm ./test.sh` after
    the library's own `./build.sh`, or its H-5 stamp guard refuses the run.
  - ⚠️ ⚠️ **AND THE BEST FACT ON THE WHOLE PAGE CAME OUT OF CHECKING A CLAIM THAT
    WAS ALREADY TRUE.** The page said *green on all three now* at v0.7.2 and the
    library's own `CLAUDE.md` said `threads` **is still not claimed on three
    processors**, so one of them had to be re-measured. Both were right. Measured
    here, ten runs each:

    | | on the v0.7.2 machine | on the v0.7.3 machine |
    | --- | --- | --- |
    | library 0.4.0's `threads.a24`, 33 tests | **10 of 10** | — |
    | library 0.4.1's `threads.a24`, 34 tests | **0 of 10** | **10 of 10** |

    One test more and nothing else turns the suite from always green to always
    red, and **neither file is wrong**: `DEF-42` meant the machine's collector
    could take a list the unit still held, and which of them it took came down to
    where the allocations fell. So the v0.7.2 claim was green **by luck** and
    nothing anywhere would have said so. ⚠️ **A passing suite is evidence about a
    schedule as much as about a program**, which is the one lesson here worth
    more than the release it came from — and the reason to re-measure a claim
    that two sources agree on only if you have not read both.

    ⚠️ ⚠️ **AND THEN THIS FILE AND THE PAGE BOTH MADE THAT EXACT MISTAKE ONE
    RELEASE LATER, WHICH IS WHY THE LESSON NEEDED WRITING TWICE.** The right-hand
    column above is **10 of 10 at one schedule** — the default the machine ships
    with. `DEF-42` was still open at v0.7.3; only the cause named for it was
    closed. Swept across `--collect` settings, three runs apiece, measured here:

    | `--collect` | 0 | 1 | 50 | 1000 | 40000 |
    | --- | --- | --- | --- | --- | --- |
    | v0.7.3's machine | 3/3 | **0/3** | **0/3** | **0/3** | 3/3 |
    | v0.7.4's machine | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 |
    | v0.7.5's machine | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 |

    ⚠️ **Note which two settings were green at v0.7.3 and why neither counted.**
    40000 is near the shipped default, which is the band the fault happened to
    sit clear of. And `--collect 0` was the flag that did nothing at all until
    v0.7.5 — so the one setting that looks like *collection off* was in fact
    the default a second time. **Two green readings, one of them from an
    instrument that was not connected.** ⚠️ **SO: ON ANY CLAIM THAT A SUITE IS
    GREEN ON THE MACHINE, SWEEP `--collect` BEFORE WRITING IT DOWN.** One line,
    and it is the difference between this claim and the last two versions of it:
    `for n in 0 1 50 1000 40000; do algvm --collect $n --test threads.a24; done`.
- ⚠️ ⚠️ **CARRIERS ARE LEVEL 3, BUILT ACROSS v0.7.6–v0.8.5 AND LIBRARY 0.5.0,
  MADE TO SURVIVE A REAL WORKLOAD IN v0.8.6 AND LIBRARY 0.5.2, AND THEY HAVE A
  BAND OF THEIR OWN (`#carriers`, *The carriers*).** The
  concurrency band was split at v0.8.5 rather than grown, because level 3's
  faults look nothing like a coroutine's — they are races, and the instrument
  that finds them is ThreadSanitizer rather than a repeated run. What is where:
  - **The core accepts a carrier and the library makes one.**
    `alg_carrier_enter` takes no thread, it registers the caller; creating an OS
    thread is a shim's job. v0.7.6 is the primitives (enter, leave, blocking,
    interlocked add/read/swap) and **ran no guest code at all**; v0.7.7 turned
    `ALG_CARRIERS` on in the shipped binaries — v0.7.6's installed `algc` handed
    out roster slots while every carrier shared one record, *found by the
    installed binary and by none of fourteen gates*.
  - **v0.8.0 moved the minor twice over**: `Handoff (Work)` [RT-040] parks a
    callable and answers a never-0 Integer handle from a table that is a
    collector root; `carrier var X` [VAR-019] is a per-carrier copy of a
    top-level variable. ⚠️ **`carrier` is NOT a keyword** — context-sensitive,
    like `extension`, so `LEX-010` is still 45 and the page leaves it uncolored.
    ⚠️ **An initializer runs on one carrier**: every other carrier's copy is nil.
  - ⚠️ **THE MACHINE KEEPS THIRTY-SEVEN `carrier var`s AT v0.8.12** (`ForeignGiven`
    and `CarrierCells` added since v0.8.6; thirty-five at v0.8.6) —
    `grep -c '^carrier var' vm/Vm.a24`; 26 at v0.8.5. The nine added are
    `Wide` (the long-operand prefix, so a body past 256 constants misread
    operands across carriers), `PENDING_VALUE`/`PENDING_SET` (a raise in
    flight), `SITE_FILE`/`SITE_LINE`/`SITE_SET`, `OUT_OF_ROOM` (an overflow flag
    nothing cleared, so every later job lost its `except` arms), `Tick` and
    `CLOSE_ANSWERED`. This site said at v0.8.5 that `[VAR-019]` read
    *eighteen* where the code had 26; v0.8.6 took the count out of the prose
    (*keeps its registers in them*), which is the durable fix — a count in prose
    is a hostage. **Re-grep on every bump; the page quotes it twice** (the
    carriers band and the image paragraph in the machine band).
  - **The public surface is the library's `Offload (Body) : Job`**, an
    `extension`, plus `Job.Finished`/`WaitFor`/`Failure` and
    `CarriersAvailable ()`. The tree walker answers False **by decision** and
    runs the body on the caller, so a program is correct on all three; the
    answer is settled by running a do-nothing body on a real carrier.
  - ⚠️ ⚠️ **LIBRARY 0.5.0'S `CriticalSection` DID NOT EXCLUDE TWO CARRIERS, and
    0.5.2 is the fix** (0.5.1 fixed it and added a latch that an overflowing
    body never gave back; 0.5.2 fixed that). Re-derived here on the v0.8.6
    machine with only the library changed — a library worktree at v0.5.0, its
    `./build.sh` run for the shims, and the probe reaching it by a quoted
    `uses` path from another directory: four `Offload`ed jobs, 20,000
    additions each inside one shared section, read **20,014 / 20,002 / 20,005
    of 80,000** on 0.5.0 and 80,000 three times on 0.5.2. And an offloaded
    infinite recursion: 0.5.0 `WaitFor (5000)` False after 5.15s, `Finished`
    False, `Failure` nil; 0.5.2 True after 0.17s, `Failure` *The body ran out
    of stack.* ⚠️ `Job.Finished` and `Job.Failure` are **methods** — without
    `()` they print `<fn Finished>`, which reads like an answer.
  - ⚠️ **VIRTUAL THREADS DO NOT RUN ON CARRIERS YET.** `Spawn` and `Thread` stay
    on one; the wiring and per-thread-refusable migration are what level 3
    still owes, per the library's `NOTES-THREADS.md`. Do not let the page imply
    `Thread` reaches a second core.
  - ⚠️ **Only integers cross carriers**: a read-modify-write on a guest global
    lost one update in twelve, so the library's queue holds handles in C and a
    job writes only what it owns. `graph`, `crt`, `sound` and `random` must not
    be offloaded; `Spawn`/`Synchronize`/`Queue` inside an offloaded body
    *appear to work* and corrupt the scheduler.
  - **The page's short-circuit block is re-derivable and was derived here.**
    Two `Offload`ed jobs, fifty million rounds of `Left < 10 and 1 < 10` each,
    one with Left 100 and one with 5, compiled with `-DALG_CARRIERS` against
    the bundled `libthreadsffi.so`: **v0.8.4 answered 304, 1209 and 1253 wrong;
    v0.8.5 answered 0, 0, 0.** The before needs v0.8.4's own `algc --compile`
    from a worktree, since `--compile` copies its own `algol.c`. ⚠️ **It needs a
    DIFFERENT left operand on each carrier** — both writing `false` into the
    shared slot cannot make anything wrong, which is why the obvious probe reads
    0 on the broken release.
  - **Run every carrier claim under the installed formulae**, which is what
    v0.8.5's notes did and what the page says it did: `algvm` and a compiled
    program with `-DALG_FFI -DALG_CARRIERS -lffi -lm -lpthread` and the
    bundled shim copied beside the binary. ⚠️ **Never leave a copy of
    `threads.a24` or a `lib*ffi.so` in a scratch directory** — `uses` and
    [FUN-017] both look beside the file first, and the library has bitten
    itself with that three times. The page's current figures are the installed
    formulae; its befores are earlier tags built in worktrees, and it says so.
  - ⚠️ ⚠️ **A BEFORE-PROBE AGAINST AN OLDER LIBRARY PICKS UP THE INSTALLED SHIM
    UNLESS YOU RUN IT FROM THE OLD LIBRARY'S DIRECTORY.** A quoted `uses` path
    reaches the old `threads.a24`, but the **shim** search is [FUN-017]'s —
    beside the binary, `lib`/`../share/algol24/lib` beside it, then the working
    directory — so the installed `algvm` silently loads 0.5.2's
    `libthreadsffi.so` under 0.5.0's unit, and a worktree `algvm` finds none at
    all and exits 70 at once, which the timing script read as a **0.14s** run.
    `cd` into the library worktree (after its `./build.sh`) before running.
    Both cost a round at v0.8.6. Re-derived that way:
    - **slices**, interleaved five times: v0.8.5 **1.31s vs 2.78 serial
      (2.1×)**, v0.8.6 **0.84s vs 2.83 (3.4×)**. The release priced only the
      String-literal lock and this loop has none, so some other per-carrier
      move is paying; not isolated, and the page says so. ⚠️ The timing
      script's own slices pair read 1.29/3.47 in a disturbed window — serial
      was 2.85 both before and after, so it was discarded, not quoted.
    - **literals** (`/lit/words.a24` in the session scratchpad: four jobs, a
      million `Length ('carrier')` each): v0.8.5 **3.40–3.64s vs 4.60 serial**,
      v0.8.6 **1.29–1.67s vs 4.59–4.65**. The release's own table is
      `prism`'s and the page attributes it.
- ⚠️ **`finally` IS A KEYWORD AS OF v0.6.0, which is why the minor moved** —
  `[STM-025]`, and the first keyword taken since the bitwise operators.
  `LEX-010` is 45 words now. A `try` may carry one with or without handlers,
  and its statements run **once, whenever control leaves**: off the end of the
  body or of the handler that ran, an `Exit`, a `break`, a `continue`, a
  `goto` out of it, and a raise — after the handler that caught it, or before
  it travels on where none did. Verified here on all three ways out, and the
  one rule to carry is that **a raise inside the cleanup REPLACES whatever was
  leaving**.
  ⚠️ **LEAVING A `finally` BY A JUMP IS REFUSED** — `Can't leave a 'finally'
  by 'Exit'.`, and the same for `break`, `continue` and a `goto` out of its
  scope. Java permits a `return` there and silently discards the exception in
  flight; this refuses it, as C# does. A `break` belonging to a loop written
  INSIDE the cleanup is ordinary and stays legal.
  ⚠️ **NOTHING IN `gen/` DECLARES A `finally`**, checked before the bump — a
  new keyword refuses a program using it as a name, and the release notes say
  six codebases were swept including this one. Grep `gen/ templates/
  prototype/` on any release that takes a keyword rather than trusting that.
  ⚠️ **AND THE PAGE COLOURS IT**, which is correct and worth knowing why: the
  hand-written block must match the pinned `Scanner.a24`, and `finally` really
  is in there now — unlike `extension`, which the block leaves plain for the
  same reason. Checked both ways: `class="kw">finally<` appears on the home
  page and on the reference page, which colours from the scanner.
- ⚠️ **v0.6.0 ALSO CARRIED TWO DEFECTS OUT, both on the machine alone**, and
  one of them is the worst shape in the series. Verified against a v0.5.7
  worktree; `conformance/0250`–`0254` are the cases, with `refusals/0202`
  and `0203` for the two things the keyword refuses.
  - **A `for … in` variable is the PASS's own**, which the other two
    processors always did: three closures made in a loop body answered
    `123` interpreted and compiled against **`333`** on the machine. So no
    program had one meaning here to change — a divergence rather than a
    redefinition. `[DCL-008]` said the variable "belongs to the loop, in both
    forms", which is **scope** where this is **lifetime**, and now says which
    is which. ⚠️ **The counted `for` keeps ONE variable for the whole loop**,
    and only a subprogram declared in the body can tell the two apart.
  - ⚠️ **A RAISE FROM A MEMBER THE PROCESSOR CALLED ON THE PROGRAM'S BEHALF
    DID NOT STOP WHAT IT INTERRUPTED** — `[STM-026]` is new, the chapter on
    exceptions never having said where a raise *reaches*. Measured: an
    overloaded operator raising inside a `try` printed `caught: …` and the
    right answer and then **died at the program's last statement** with
    `Index -1 out of range 0..4095.` reported **at the `try`**, seventeen
    lines and a completed handler earlier. Depending on what follows the
    handler the other shape is worse: the protected statements RESUME and a
    variable takes the answer to an unrelated call, exit status 0. Both other
    processors were always right for a structural reason — they unwind a host
    stack through the call where the machine keeps its own frames. ⚠️ **Found
    by writing the probe for `finally`, not by a report**, which is the
    argument for probing a feature's neighbours when it lands.
- ⚠️ **A COLLECTION LITERAL WHOSE LAST ELEMENT CALLS SOMETHING WAS UNSAFE
  UNTIL v0.4.2**, in every compiled Algol-24 program — `['head', N, Spin ()]`,
  a List and a Map alike. The literal is emitted as a chain of calls and every
  element but the last is evaluated into a held temporary; the last is evaluated
  *while the collection already exists* and rooted nowhere, so a call there
  reaches a safe point, the sweep takes the collection, and the append writes
  into a released object. The symptom is a segfault with nothing printed, or the
  block handed to another owner and the program quietly reading somebody else's
  values. Nothing in `gen/` writes that shape, so nothing here was exposed —
  but this is the reason to be on v0.4.2 rather than v0.4.1, and it is a wrong
  answer rather than a slowdown, with no diagnostic before it.
  ⚠️ **`--collect` is the GUEST machine's interval and will not reproduce this.**
  `algvm` is itself a compiled Algol-24 program, so its own safe points answer
  to `ALG_COLLECT_EVERY`; upstream ruled the collector out because `--collect 0`
  crashed identically, and `ALG_POISON=1` named the fault on the first run.
  Reach for `ALG_COLLECT_EVERY` and `ALG_POISON` when the suspect is the
  collector of the processor you are *running*, not of the program it runs.
- ⚠️ **`--test` EVALUATES THE DECLARATIONS AND NOT THE STATEMENTS BETWEEN THEM**
  — `[TST-003]`, said plainly there as of v0.4.2, and all three processors
  agree. So a declaration whose initializer depends on a statement above it
  takes a value no run of the program can produce: a list filled by four `Add`
  statements is empty under `--test`, and the declaration below it divides by
  its length. Neither half of the rule can go — a test body reaches the
  declarations around it, and running the statements would run the program.
  Make each declaration whole on its own, one literal rather than a declaration
  and the statements that finish it. v0.4.2 also gives `algc --test` a file and
  line on an uncaught error, which it had been dropping where every other mode
  reports it.
- ⚠️ **OPERANDS EVALUATE LEFT TO RIGHT, and compiled C did not until v0.4.1.**
  The back end emitted an operation's operands as a function's arguments and C
  leaves that order unspecified, so clang went left to right and gcc went right
  to left: an expression with two side effects in it answered differently
  depending on which C compiler had built `algc`. The interpreter and the
  machine always went left to right, so the language does, and every operand
  but the last now goes through a comma expression. `conformance/0076`, `0175`
  and `0222`. Nothing in `gen/` has two side effects in one expression, so
  nothing here needed migrating — but it is the one v0.4.1 change that can move
  a *working* program's answer.
- ⚠️ **`GetDir` separates with `/` on EVERY host as of v0.4.1**, Windows
  included, so it answers `C:/work/here`. `GetDir () + '/' + Name` therefore
  builds one path in one spelling; `[RT-026]` says so now.
- `Length` and `IsEmpty` are properties on collections, but `Length(s)` is a
  builtin call on a String.
- String indices are **0-based**. `Pos` returns `-1` when not found.
- ⚠️ **`Entries (Path)` lists a directory** — `[RT-026]`, new in v0.4.0, and the
  fifth directory built-in. Names only, never paths, without `.` or `..`, in the
  filesystem's order, which is neither sorted nor stable between runs. Sort it
  before putting anything derived from it on a page, or the build stops being
  reproducible. The library's `file` unit has had an `Entries` since 0.1.6 with
  the same surface, and a `uses file` reaches that one; the generator uses
  neither.
- **Reflection is six built-ins and a type value** — `[RT-031]` to `[RT-035]`,
  new in v0.3.1. `Fields`, `TypeOf`, `Member`, `Invoke`, `New`, `SetMember`, and
  `T.Name`/`T.Parent`/`T.Fields`/`T.Methods`/`T.Properties`/`T.Accepts (X)`. No
  new syntax, no metaclasses, and nothing alters a class at run time. The
  generator uses none of it — the page describes it, which is a different thing,
  and the band's example is **run** before it goes on the page.
  ⚠️ A computed name reaches a `private` member; that is `[DCL-011]` and
  deliberate.
- A one-character literal is a `Char`, never a `String` — **but it now
  EQUALS the one-character String of the same text** `[VAL-010]`, as of
  v0.3.0, and membership follows `[VAL-013]`. The types stay distinct:
  `'a' is String` is still false, a Char still widens to a String and never
  the reverse, and nothing converts. ⚠️ **This is the first release that
  changes what an existing program means** — a comparison that was false is
  now true — which is why the minor version moved.

  Before it, writing a type annotation silently changed an answer:
  `var F : String := 'x';` then `F = 'x'` was **false**, where without the
  annotation both sides are Chars and it was true. Two `Str (…)` wrappers in
  this generator's own tests existed for that and are gone; a third, around a
  concatenation, was redundant either way. Any remaining `Str (…)` on a
  comparison is now noise rather than a fix.

  ⚠️ **The one shape that could break is a collection deliberately holding
  both a Char and a one-character String as distinct keys.** Those are one key
  now. Nothing here does it, and the upstream sweep found it in none of seven
  codebases.
- ⚠️ **`/` is real division and always answers a `Double`** — `7 / 2` is 3.5 and
  even `4 / 2` is `2.0`. `div` and `mod` are the Integer pair, they refuse a
  `Double` rather than truncating it, and they are the only operators that raise
  on a zero divisor (`7 / 0` is `Infinity`). There is no `Mod` built-in any more.
  This changed in v0.1.3, still the only release that alters what a *working*
  program means. The generator divides nowhere, so nothing here needed
  migrating — but anything written from memory of the old rule will be wrong.
- ⚠️ **Declaring a built-in's name takes over only the argument counts you
  declare** — `[RT-027]`, new in v0.1.4. The built-in keeps every other count,
  so a `WriteLn (A, B, C)` of your own leaves `WriteLn ('x')` still reaching
  standard output, and the mismatch shows up at run time rather than at the
  declaration. `System.Length` and friends always reach the built-in whatever
  has been declared. Two methods of one signature in a class are now refused
  outright rather than silently running the first.
- ⚠️ **An `extension` is visible only where it is imported** — `[MOD-015]`, new
  in v0.1.5. A top-level subprogram marked `extension` may also be called as a
  method on its first parameter, which must have a written type; the permission
  is found among the extensions the *compiling file* imports, and `uses` is not
  transitive, so a unit reaching `Strings` for itself does not hand `S.Trim ()`
  to its own importers. A member of the name always wins, with a `[WARN]` naming
  the class that took it. Nothing in `gen/` declares one; the library's
  `strings` is all extensions, and this generator calls them prefix-style.
- ⚠️ **`and` is not `&`, and the compiler now says so** — `[EXP-023]`/`[EXP-024]`,
  new in v0.1.6. `&`, `|`, `^`, `~`, `<<` and `>>` combine the bits of Integers
  and evaluate both sides; `and`, `or` and `not` test truthiness, yield an
  *operand* and short-circuit. Writing one where the other was meant raises a
  `[WARN]` rather than quietly doing the other thing. Every Integer is two's
  complement extended infinitely to the left, so `~0` is -1, `-1 & 5` is 5 and
  `1 << 70` grows; a `Double` is refused rather than reinterpreted. `>>` floors
  where `div` truncates, so they disagree on a negative value: `-7 >> 1` is -4
  and `-7 div 2` is -3.
- **`Str` takes a precision** — `[RT-028]`, new in v0.1.6. `Str (X, Decimals)`
  renders a Double with exactly that many places and never in exponent form, and
  `Str (X, Width, Decimals)` right-aligns it. Correctly rounded from the value,
  so `Str (2.675, 2)` is `2.67`; ties go to even. It takes a Double only — an
  Integer is refused, because one arity would otherwise mean a precision for one
  type and a width for another.
- Build strings with a `Buffer`, never `+` in a loop — a page is tens of
  kilobytes and concatenation is the cliff `Buffer` exists to answer.
- ⚠️ **Never use a `Set` for membership. Use a `Map` with dummy values.** Under
  `algc` a `Set` is not hash-backed — it is the same `ObjSeq` as a `List`, and
  `Add` is a linear `Contains` before an append, so **building one is
  quadratic**. Measured at N=32000: `Set` 1.80s, `List` + `Contains` 1.81s
  (identical, because `Set.Add` *is* that), `Map` 0.15s. A `Map` is the only
  genuinely hashed membership structure in the language.

  ⚠️ This is not an interpreted-versus-compiled split. `algc`'s interpreter is
  itself C running on the same runtime, so **both of `algc`'s modes are
  quadratic**; the fast one is JPascal. Recorded as `D5` by the tester.
- ⚠️ Collection iteration is **insertion order** for `Map` and `Set`, verified
  on all four paths and stable across runs, so a page built by walking one is
  deterministic. But insertion order means *most recent* insertion: `Remove`
  followed by re-`Add` moves the element to the **end**. `ALGOL-24.md` §5 claims
  order is unspecified and is wrong — §7 is correct.
- `uses` is not transitive; every file declares its own dependencies.
- ⚠️ **A SHIM is searched in the working directory as of v0.4.1, LAST rather
  than second** — `[FUN-017]`. A unit has always been found there `[MOD-002]`
  and its `.so` was not, so a library developed in place resolved its `uses`
  and failed its first foreign call. Last of the places tried rather than
  second is deliberate: second would change which file an existing program
  opens, last can only turn a failure into a success. ⚠️ **And `[FUN-014]` is
  now the one rule in the specification that can be satisfied or not by how a
  *correct* program is BUILT** — a symbol compiled into the program is
  reachable by name only if the link exported it (`-rdynamic` on ELF,
  `--export-all-symbols` on PE, nothing on Mach-O). There is no runtime answer:
  `dlopen(NULL, RTLD_GLOBAL)` succeeds and `dlsym` still misses. Neither
  touches this site, whose generator calls into no C.
- ⚠️ **A quoted `uses` IS A PATH** — `[MOD-001]`. A bare identifier names a
  file of that name with `.a24` appended; a quoted string is a path, resolved
  **beside the importing file first**, then the working directory, then an
  installed library. So `uses '../vendor/algol24-library/strings';` from `gen/`
  reaches the pinned submodule, and `gen/Markup.a24` and the three callers all
  do exactly that. **The extension is still appended**, so the path is written
  without one: `'.../strings'`, never `'.../strings.a24'` — which answers
  `no .../strings.a24.a24`.
- ⚠️ **`uses` does not read `ALGOL24_LIB`.** For a *bare* name the search path
  is the program's own directory, the working directory, `<binary>/lib` and
  `<binary>/../share/algol24/lib`. `ALGOL24_LIB` belongs to the *library* and
  names where `graph` finds its glyph files. This is why the library is reached
  by path here and not by name — not, as this file briefly claimed, because it
  could not be reached at all.
- ⚠️ **`ReadFile`, `ReadLines` and `WriteFile` are OURS, in
  `gen/Template.a24`** — not built-ins. File I/O in the language is the
  `TextFile` resource; those three wrap it. A program that calls them without
  `uses Template` fails with `Undefined variable 'ReadFile'`.
- ⚠️ **TWO UNITS WHOSE NAMES DIFFER ONLY IN CASE ARE REFUSED** — in all three
  processors, as of v0.2.4. A unit name is an identifier and identifiers fold
  `[SRC-011]`, so `Strings` and `strings` are one name; the refusal names both
  files. This was `D-1`, reported from here and fixed there: before v0.2.4 the
  interpreter was correct, `algvm` lost the second unit, and `algc --compile`
  named each emitted C file after its unit so `strings.c` overwrote
  `Strings.c`. `gen/Markup.a24` is the rename that got round it and stays,
  because a unit named for what it does beats one named for a collision. A
  case-insensitive filesystem still cannot hold both files in one directory,
  and `cp` resolves that by silently clobbering one with the other.
- ⚠️ **The vendored `algc` has no foreign calls.** `bootstrap/build.sh` builds
  without `--ffi` on purpose, so a library unit reaching SDL runs under `algvm`
  and not under the compiler the site builds with — `Foreign calls are not
  available in this build`. The library's `.so` shims are gitignored build
  products and are absent from a fresh submodule clone until its `build.sh`
  runs.
- ⚠️ **A LOOP BODY OF MORE THAN ONE STATEMENT NEEDS `begin` … `end`, and a
  program has NO outer `begin`/`end` at all.** `while C do S1; S2; end` is
  `Expect expression!` pointing at the `end` — a message that names neither
  the loop nor the real fault, and which moves to a LATER line than the
  mistake, so it reads as a problem with whatever follows. `while C do begin
  … end` is the form, with **no** semicolon after that `end`, and top-level
  statements sit bare in the file: wrapping a program in `begin … end` fails
  the same way. `conformance/0054` is the model. Cost two rounds here.
- There is no range form in a `for`: `for var I in 1 .. 20 do` is
  `Expect 'do' after 'for ... in' clause.` Walk a collection, or use `while`.
- The output directory must already exist. `build.sh` mkdirs first.
- `ReadFile` joins lines with `#10` between them and never after the last, so
  `WriteFile` closes with `WriteLn`, not `Write`, to put the file's final
  newline back. A project whose compiler reproduces itself byte for byte does
  not lose a byte here either.

## Design

`brand/BRAND.md` is authoritative for color and the logo. Two points that are
easy to get wrong:

- ⚠️ **Orange is never body text on white** — `#F5901E` is 2.36:1 there. Light
  theme leads with the blue `#1264C7`; dark theme leads with the orange, which
  is 7.57:1 on the ink navy. The theme toggle shows both stars and lights
  whichever leads.
- ⚠️ **Inline the logo SVG; never `<img src>` it.** An `<img>`-referenced SVG is
  a separate document that cannot see `data-theme`, so it would follow the
  operating system instead of the site's toggle.

Theme CSS is token-level: `:root` carries the complete light palette,
`@media (prefers-color-scheme: dark)` guarded as `:root:not([data-theme="light"])`
redefines the tokens, and `:root[data-theme="dark"]` redefines them again so the
toggle wins in both directions. Never declare a color only inside a media or
`[data-theme]` block.

## Positioning

Algol-24 is **not** a successor to ALGOL 60 and must never be described as one.
The name is for the lineage running through Pascal. **The 24 is a vintage, not a
version** — there will be no Algol-26. The implementation descends from Bob
Nystrom's Lox, which deserves visible credit.

⚠️ **Never "Pascal-flavored".** The compiler repository's own `CLAUDE.md`
forbids the phrase: it sells the language as a derivative of an old thing, when
the old-looking surface is the deliberate part and the capability behind it is
the point. Pascal may be named as the lineage of the *syntax*, never as the
language's identity. The register is **retro-modern** — classic Pascal syntax
over unbounded integers, full Unicode, gradual types, closures, extension
functions, bitwise operators and a foreign function interface. The site said
"Pascal-flavoured" in four places, including both meta descriptions, until
v0.1.1.

⚠️ **American spelling throughout**, matching the compiler repository, which
settled it in the commit *"Retro-modern, not Pascal-flavored — and American
spelling throughout."* This site was written in British spelling and was swept.

⚠️ **"Stable, not closed" — never "closed".** The site said the language was
"deliberately closed" and "opened once, and once only" from v0.1.5 until v0.1.6
made both false in one release, with three changes. The compiler repository
settled the wording in *"v0.1.6, and the language is stable rather than
closed"*: it changes **only on measured demand from a project using it, and the
measurement goes in the proposal**. Write the rule, not a count of exceptions to
it — a count is a hostage to the next release.

⚠️ **BOTH FORMULAE CARRY THE LIBRARY AS OF v0.5.0, which the install band now
says.** Before it `brew install algol24` — the compiler — installed a language
with nothing to write programs against: `uses graph;` resolved nowhere, because
the library shipped only with `algol24-vm`. The two are pinned to the same
release now and either alone is a working setup, so the band's *install it when
you want C out of the language* is a reason rather than a caveat. Do not write
that the compiler formula lacks the library.

⚠️ **`pre-1.0` is off the page, and *alpha* is spent.** Both meant one thing:
a library written in Algol-24 rather than bolted into the runtime. It shipped as
`algol24-library` v0.1.0, so the hero reads `v0.6.0 · library v0.3.1 · on
Homebrew` and the library band says in as many words that this is what alpha
meant. Do not reintroduce a hedge for something that has arrived.

⚠️ **THREE PLATFORMS IS NOW A CLAIM ABOUT RUNS, and before v0.4.1 the page was
over-claiming.** The install band said *two formulae, three platforms* while the
Linux build of the machine did not finish at all and Windows mangled every
non-ASCII path handed to the runtime — neither of which any gate here could see,
because the corpus asks on **one platform at a time**. v0.4.1 and the library's
0.3.0/0.3.1 closed both, and `#platforms` is the band that says what a second
host actually asked. So the claim stands, and it stands on sessions on real
machines rather than on the harnesses: do not strengthen it into *supported*,
and do not quote a platform matrix the project does not keep.

Do not call it a toy language. State the engineering plainly and without
adjectives, and do not manufacture an adoption story it does not have yet.

⚠️ **The site states no performance multiple for the machine**, and the reason
it does not is that the figure keeps moving. The compiler repository publishes
6.9× the tree-walker for `Fib (27)`; measured here it was 4.9× at v0.2.3 and
v0.2.4, **9.5×** at v0.2.5 once the C dispatch loop landed, and **8.6×** at
v0.2.6 once a collectable String cost the machine its write barrier. Three
different right answers in four releases. The page uses the figures it measured
about **itself** — the three-processor table above — and `DEFECTS-FOUND.md`
keeps the `Fib` series, every row of it measured in one sitting.
