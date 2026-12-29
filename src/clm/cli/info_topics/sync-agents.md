# Driving `clm slides sync` as an Agent (CLM {version})

`clm slides sync` is an **agent toolkit, not an autonomous solver**. The
engine owns the *mechanics* — parsing the pair's ≤4 files into one bilingual
document, diffing members against the committed ledger, executing the
mechanical rows, atomic writes, structural verification, ledger bookkeeping —
and **never calls a model**. **You** own the *judgment*: translations,
conflict resolution, and confirming cold members. Every model-shaped task is
framed as a decision item you answer in one JSON document. For the exhaustive
field-by-field reference see `clm info commands` (the `clm slides sync`
section); this topic is the *how*. The shared rules every clm agent toolkit
implements (envelope shape, freshness tokens, validator registry, exit codes)
live in `clm info agent-tasks`.

## The mental model

- The pair's files (both deck halves plus any separated `voiceover_*`
  companions) parse into **one canonical bilingual deck**. Each cell pair is
  a **member** with a stable handle: `id:<slide-id>` for id'd cells,
  `pos:<group>/<kind>/<n>` for id-less shared cells. Handles survive
  replanning — they are values, not positions.
- The **committed per-topic ledger** (`<topic>/.clm/sync-ledger.json`) is the
  only trust store. A member with **no entry is cold** — reported as a framed
  `verify_cold` item, never silently trusted. Commit the ledger with the
  content; a merge conflict in it is a true positive.
- The diff is 3-way per member: each side's current fingerprint vs its own
  recorded base. One side moved → propagate (shared) or translate
  (localized); both moved to the same bytes → record; both moved apart →
  conflict, framed.

## The canonical loop

```bash
clm slides sync report DECK --json      # 1. what is necessary? (read-only)
# 2. build decisions.json answering the framed items (see below)
clm slides sync apply DECK --decisions decisions.json --json   # 3. write, per item
clm slides sync verify DECK             # 4. structural gate (also gates the ledger)
git diff                                # 5. review what landed
```

For a topic directory containing exactly one split pair, pass the same
directory to `report` and `apply`. Read `report_id` from `pairs[0]` in the
directory report. If the directory contains several pairs, `apply` exits 2
and lists the deck paths so you can run it once per pair.

Exit codes are load-bearing: `report` 0 clean / 1 work pending / 2 error;
`apply` 0 all-applied / 1 residue / 2 error; `verify` 0 sound / 2 corrupt.
**Stop the loop when `apply` reports `no_progress`** (non-null in `--json`,
`NO PROGRESS: …` on stderr, CLM {version}, #1150): that pass changed no file
and recorded nothing, so re-reporting and re-answering repeats it exactly.
Reconcile the slides it lists under `reconcile` by hand, then report again
(see "Reading the apply result").
A bare `clm slides sync DECK` (no verb) is `report` — it **reads, never
writes**. The default is "tell me what is necessary", not "do it".

## Reading the report

`report --json` emits a schema-5 envelope (`"schema": 5, "engine": "v3"`).
Branch on the stable booleans rather than scanning the lists:

- `is_clean` — nothing to do; **stop**. One non-item state suppresses it:
  a parse-observed `group_order_divergence` (the halves order their common
  groups differently). If `is_clean` is false with zero `items`, read
  `observations` — the text report prints the same line — and reorder one
  half, or answer the order item when one is framed.
- `needs_model` — framed **translation** work exists (`translate_edit` /
  `translate_new`).
- `needs_agent` — judgment beyond translation (conflicts, cold members, a
  normalize refusal).

**Before answering a wall of `translate_edit` rows, check `observations` for
`uniform_drift_side`.** It fires when three or more `translate_edit` rows exist
and *every* one drifted on the **same** language half. Each row names its own
side and offers `keep_twin`, but says nothing about the others, so a report full
of them still reads as N separate members to work through; the observation is
the one line telling you they are N views of a single event. Branch on it in
code — it carries `kind` and `side`, so you need not parse any prose.

**It does not tell you what to answer**, and it is not a default. The engine
sees which side *moved*, never which side is *authoritative*, so both readings
stay open and only you know which applies:

- you edited or reviewed that side and the twin still renders it faithfully →
  answer those `translate_edit` rows `keep_twin`; it records the new baseline
  without re-supplying a body. Note this **banks** the pair: the member reports
  in sync from then on, so an unfaithful twin waved through here is not raised
  again;
- that side is your source of truth and the twin must follow → supply adapted
  bodies for the twin.

`keep_twin` is in the `translate_edit` vocabulary **only** — `verify_cold`,
`verify_translation`, `conflict_*` and `order_decision` all reject it. Members
needing two-sided verification frame `verify_translation` and are counted
separately in the observation's detail, precisely so a blanket sweep does not
pick them up.

### Base diffs on translation rows (`base_ref` / `de_diff` / `en_diff`)

A `verify_translation` row asserts "both halves moved off the recorded base" —
a judgement you can only make by seeing *what* moved. Since schema 5 the
engine recovers that base for you when it can: it walks the deck's recent
git history (capped), finds the newest commit whose bytes match the ledger's
recorded fingerprints, and puts per-side unified diffs on the row:

- **`base_ref`** — the full sha of the commit holding the recovered base
  (`git show <base_ref>` works verbatim);
- **`edit_committed`** (CLM {version}, #1191) — `true` when the edit since
  the base is already in a commit (the bundle as committed at `HEAD` no
  longer holds the base), `false` when it exists only in the working tree.
  It tells an old, committed-but-never-synced edit from the one you are
  making now. Do not compare `base_ref` with `HEAD` yourself: a later commit
  that did not touch the deck moves `HEAD` without committing the edit.
  Present exactly when `base_ref` is;
- **`de_diff` / `en_diff`** — unified hunks from the base cell to the current
  cell. **Read these instead of comparing the full `de`/`en` cells by eye.**
  An empty string means that side is byte-identical to its base (the unmoved
  side of a `translate_edit`, which carries the same fields).

The fields are **optional**: a base that was never committed (`record` runs
pre-commit), a history rewritten away, or a repo without git yields rows
without them — then fall back to the full cells as before. The recovery is
exact up to the `slide_id` attribute — the equivalence the ledger's own
fingerprints define: both sides must match, and the match is key-aware (an
id-keyed row only matches the member carrying its own id), so a present
`base_ref` is the recorded state, never a nearest guess or another member's
lookalike bytes. The text report prints the same hunks under each item.

**Before working a wall of `verify_translation` rows, check `observations`
for `verify_translation_batch`.** It fires when three or more such rows all
diverge from the *same* recovered base — one editing session, most likely. If
the hunks repeat one pattern (a rename, renumbering, a formatting sweep),
judge the pattern once. It never changes what you answer: every row still
takes its own explicit answer (`{"choice": "confirm"}`, or a `body` with its
`side`); there is no batch answer, at any count.

Each item row carries `key` (the member handle), `outcome`, `action`,
`direction` (`de_to_en` / `en_to_de` / `both` / `none`), `detail`, the full
current cell bytes for both sides under **`de` and `en`** (those exact key
names — so you never re-read files to act), and an **`answers` list naming
exactly the decision shapes `apply --decisions` accepts** for that item.
`answers` is present on every item. Branch on **`resolution`**, not on the
emptiness of that list:

| `resolution` | meaning | what you do |
|---|---|---|
| `mechanical` | `apply` executes it; `answers` is `[]` | nothing — review with `git diff` |
| `decision` | answerable; `answers` names the shapes | put one in the decision document |
| `manual` | framed but **unanswerable**; `answers` is `[]` | read `detail`, repair the files, re-report |

An empty `answers` used to mean both the first and the third case, and this
topic documented only the first — its own example filter script therefore
misclassified every blocked item. `resolution` is the schema-4 discriminator.

An entry of `answers` is a **value**, not a field name. How each one goes into
a decision row (#1188):

| entry of `answers` | decision row |
|---|---|
| `body` | `{"key": K, "body": "<cell text without its # %% line>"}`, plus `"side": "de"\|"en"` on `verify_cold` / `verify_translation` |
| `replace` | `{"key": K, "replace": [["old", "new"], …]}`, plus `side` where `body` needs it |
| any other (`confirm`, `keep_twin`, `de`, `en`, `remove`, `keep`, `mark_twin`, `treat_as_new`, …) | `{"key": K, "choice": "<the entry>"}` |
| a candidate handle or `removed` on a sequence-core `identify` row | `{"key": K, "choice": "<the entry>", "side": "<the row's side>"}` |

`"action": "<the item's action>"` may be added to any row (see below).

Each item also carries **`templates`** (CLM {version}, #1189): one decision
row per entry of `answers`, in the same order, with the field that answer
needs — `choice` for a word (`confirm`, `de`, `keep_twin`, …), `body` for
text, plus `side` where the row cannot tell which half the text is for
(`verify_cold`, `verify_translation`). A sequence-core `identify` row's
templates carry its `side` already filled in, because that row is asked once
per half (CLM {version}, #1266). Each names the item's `action`, so it
is self-checking. Copy one into `decisions` and replace the placeholders:
`body` holds `<the cell text, without its '# %%' line>` and `side` holds
`de|en`, which is not a valid value, so a template sent unfilled is refused.

```json
"answers": ["confirm", "body", "replace"],
"templates": [
  {"key": "id:intro", "action": "verify_translation", "choice": "confirm"},
  {"key": "id:intro", "action": "verify_translation",
   "body": "<the cell text, without its '# %%' line>", "side": "de|en"},
  {"key": "id:intro", "action": "verify_translation",
   "replace": [["<old text, matching exactly once>", "<new text>"]], "side": "de|en"}
]
```

The `de`/`en` excerpts are the full cell bytes **including** the `# %%` header
line; **`de_body`/`en_body`** are the same cells without it — which is exactly
what a `body` answer must contain, so you can feed an excerpt straight back
(trailing blank lines are ignored at the write boundary). For a single-line
j2 macro member (`id:title`, the deck's `{{ header_de(...) }}` /
`{{ header_en(...) }}` line) `de_body`/`en_body` carry that macro line itself
(CLM {version}+, issue #993 — they were empty before, since the line is the
cell's only line): feed it back edited as the `body`, or the bare title text
(see "Exception — single-line j2 macro members" below). A report whose
**questions** are all `verify_cold` also carries a top-level `hint` — that is
the seeding case; use `record`, not a confirm-all document (see "Cold
members"). Mechanical `record_neutral` rows sit beside them and do not suppress
it, so test the items that have `answers`, not every item.

### Naming the row you are answering (`action`)

A decision row may carry the item's **`action`**:

```json
{"key": "id:intro", "action": "translate_edit", "body": "…"}
```

Normally you can omit it — one member frames one row. Two things it buys:

- **A member that frames two rows** can have both answered in one document;
  without the discriminator the second row is a `duplicate key` error.
- **Self-checking answers.** A row naming an action the member does not
  currently frame is *reported* (`rejected`, with both actions named) instead
  of silently landing on whatever row the member does frame.

### The freshness token (`report_id`) — copy it into your answers

Every pair payload carries three identity fields:

- **`report_id`** — a token over the bundle bytes **plus** this deck's ledger
  section. Put it at the top level of your decision document
  (`{"schema": 5, "report_id": "…", "decisions": [...]}`). `apply` recomputes
  it and, on a mismatch, refuses the **whole document**: exit 2, nothing
  written, and a message naming both values. That is deliberate — if the deck
  moved since the report, every answer in the document is suspect, not just
  the one that no longer matches.
- **`deck_key`** / **`ledger`** — the deck's trust identity. Two CLI spellings
  (`slides_x.de.py` and its `voiceover_x.de.py` companion) are **one** deck
  with **one** ledger section; the companion form now says so on stderr. Two
  passes over "different" paths are two passes over the same deck.

A document with no `report_id` is **refused** (exit 2, nothing written) — as
is one announcing `"schema": 3`. Schema 3's one-release grace ended with CLM
{version}; the refusal message names the field and where to copy it from.

**Your own `apply` invalidates the token** — it records into the ledger, which
is half of the token's input. That is deliberate: one report, one apply, then
re-report. If you are applying a report in stages (`--member` at a time), take
a fresh report between passes rather than reusing the document; the second
pass is answering a deck that has already moved.

**Mechanical actions** (no decision needed — `apply` executes them):
`propagate_shared_edit`, `copy_new_shared`, `mirror_remove`, `mirror_tags`,
`mirror_order`, `mirror_pool_move` (a shared cell moved into another slide
group on one half, #1142), `mirror_layout`, the `record_*`
acknowledgements, and the fork/unify/id-stamp transitions. Trust them; review with `git diff`. One
exception to "apply executes them" (CLM {version}, #1051): a mechanical row
whose handle — or the twin it moves or removes — also carries a framed row
that the same pass leaves unanswered or rejects is **deferred**, its reason
naming that framed handle (`depends on the framed … row …, which is pending
this pass`). It is half of an unresolved question: answer the framed row
(or reconcile it by hand), re-report, and the mechanical row re-derives.

`mirror_remove` fires only when the recorded baseline's two halves agreed. If
the baseline itself carried a byte divergence, a one-sided removal frames
`remove_vs_edit` instead (answers: `remove` to mirror the deletion, `keep` to
retain the survivor and re-add it on the removed side) — the survivor sitting
on its own fingerprint says nothing about what the removed side held, so the
removal needs your judgement, not a mirror. It also frames when the removed
side holds an **unpaired cell that could be the same member renamed or
stripped of its id and edited** (Y7): a one-sided hand rename+edit otherwise
executes `copy_new_shared` + `mirror_remove` mechanically, and a decision-free
apply deletes the twin's untouched cell and banks the loss — the next diff is
clean. If it was a genuine rename, rename the twin identically (`clm slides
rename-id` renames on both halves and migrates the ledger in one step) and
re-run report. The copy side frames too: a new id'd cell appearing while an
**id-keyed** base cell's half is unaccounted for gets the same `stamp_vs_new`
frame a positional pool gap produces.

Preamble propagation carries the same guard: a one-sided preamble edit on a
baseline whose recorded preamble fingerprints already differed — or whose
twin preamble was empty at base — frames `pending_divergence` on the
`pos:~preamble/<part>/0` handle instead of copying the moved side verbatim
over the twin. Answer `de` or `en` to propagate that side's preamble and
record the alignment.

`stamp_twin_id` fires only when the pairing is **ledger-known**: the recorded
entry the member resolved to (its own id entry, or a positional entry matched
at migration) agrees with the stamped side's twin — by content fingerprint,
or by pre-fork fingerprint (content modulo exactly the `lang` attribute) for
the fork shape. An id'd cell whose id-less twin was paired purely by position
— never recorded — frames a single `verify_translation` row and every other
row for the member is suppressed that pass: a wrong stamp is permanent
identity corruption, so no mechanical row (not `record_fork`, not
`mirror_tags`, not an order mirror) may execute or bank against a pool-order
guess. Judge the pairing (the report's excerpts show both halves); `confirm`
banks it and the *next* report stamps mechanically, with the member's other
aspects re-derived then. One exception: if the tag sets diverge cross-side,
`confirm` is refused while they do — the gate co-frames a `conflict_tags`
row for exactly this case; answer it (`de`/`en`) and `confirm` in the same
document (the mirror lands first), or align the tag lines by hand. If the
pairing is wrong, fix the files (reorder or hand-add the `slide_id`) before
recording.

`record_neutral` is the one you will see most on a **never-recorded deck**, and
it writes no file bytes at all — only the ledger entry. It fires for a member
with no ledger entry whose two halves the engine can compare *directly*: both
sides present, declared language-neutral (no `lang=`), of kind `code` or `j2`,
and agreeing on every field the differ compares. There is no translation
divergence to verify there, so it is recorded instead of asked about — roughly
**45% of a cold deck's items**. Prose (`markdown`) is deliberately excluded even
when byte-identical: the engine cannot tell a genuinely neutral cell from German
prose duplicated onto the EN side, so those stay `verify_cold` for you to judge.

**Framed actions** (answer them): `translate_edit` / `translate_new` (produce
the target-language body — or answer `translate_edit` with `keep_twin` when
your edit did not change what the twin should say), `verify_translation` (both
sides moved off base — `confirm` banks them as they are, or supply a `body`
plus the `side` it replaces when your review found one of them wrong; the
side is required here because *both* moved, so the engine cannot infer which
one you corrected), `conflict_shared` / `remove_vs_edit`
/ `unify_choose_body` / `order_decision` / `conflict_preamble` (choose a side),
`conflict_tags` (the twins' tag sets diverged with no attributable direction —
answer `de` or `en`; mirrors **only the chosen side's tag set** onto the twin,
bodies untouched — see "Tag parity" below),
`verify_cold` (confirm the member is in sync — or, on an **id-keyed** member,
supply a `body` + `side` to overwrite a stale twin in the same pass; a cold
member present on **one half only** carries no answers at all — `confirm`
asserts both halves agree — so it comes back `resolution: manual` with the
repair in its `detail`),
`stamp_vs_new` (a new id'd cell appeared while a positional cell of the same
pool vanished on that side — or while an **id-keyed** base cell's twin half is
unaccounted there, the one-sided rename+edit shape — answer `treat_as_new`
when the id'd cell really is new; see "Replacing a positional cell" below), `remove_vs_split` (a
removal whose vanished cell is byte-identical — or body-identical, when
only header attrs/tags changed — to an un-ledgered one-sided
cell of another group — either a suspected **group split**: an id-keyed
slide inserted before a run of un-id'd positional cells moved them into its
group on one half, so the "removals" the other half would mirror are really
the same untouched cells under a new anchor — mirror the inserted slide on
the twin (e.g. answer its `translate_new`), then re-report; or a genuine
deletion that merely coincides with a duplicate cell elsewhere — answer
`remove` to execute it), `broken_owner` (a voiceover/notes companion cell
whose `for_slide` matches no slide anchor — its owning slide was removed or
renamed by hand; if it was *renamed*, re-point the narration first —
`clm slides rename-id DECK OLD NEW` rewrites the dangling references when the
deck already carries `NEW` (repoint mode, #990) and migrates whatever the
ledger still keys on `OLD`, or hand-fix the `for_slide` — and re-report; if it was *removed*, answer
`remove` to prune the orphaned narration from every present half, or
restore the slide and re-report. Do not answer `remove` for a renamed
owner: that deletes narration the rename meant to keep. A framed
`broken_owner` suppresses the member's other rows for the pass, and until
it is resolved the write gate refuses to record the pair. A slide *rename*
the differ can see in the same pass never frames this: it emits the
mechanical `retarget_owner`, which rewrites the companion's `for_slide` to
follow the rename — narration is never a removal decision when its slide
still exists, #650), `ambiguous_alignment` (genuinely ambiguous residue
— rival id stamps, both sides adding different content into one pool, or a
pending-twin pool slot whose lone new cell on the pending side is not a
claimable landed twin (Y8 — see "Pending-twin pool claims" below); carries
**no** answers: reconcile by editing, minting ids, then re-report),
`pool_pairing_shifted` (an in-flight class transition — a fork, unify, or
id-stamp — took a cell out of this positional pool, so the remaining
slots' cross-side pairings are order guesses; every pool row that is not
provably at base on both sides is suspended for the pass. Carries **no**
answers: resolve the transition the detail names (answer its framed row,
or complete/revert it in the files), then re-report — untouched slots
re-derive mechanically and nothing is banked meanwhile, #826),
`pool_placement_divergence` (the halves place a positional cell on
different sides of an id-keyed sibling. An id-keyed member present on both
halves is a *sync point*: positional cells pair and align only inside the
spans between sync points, so a pairing that straddles one — a cell moved
across an id'd sibling on one half only, say — is never executed against.
The detail names both placements; answer **`de`** or **`en`** to adopt that
half's placement — the engine moves the *other* half's cell next to it,
bytes untouched — or mint a `slide_id` on the cell and re-report. Like the
cross-group placement answer, landing it banks nothing: the slot re-derives
from the settled placement on the next report. While it is framed, the
pool's ledger entries are frozen and any mechanical `mirror_order` in the
same slide group defers (one order authority per group), #906),
`fork_pending_twin` (a shared cell is becoming a localized pair: one side
carries a `lang=` attribute and its twin does not — answer `mark_twin` and the
engine writes the twin's attribute; see "Forking a shared cell" below), and
the normalize-refusal deck item (run `clm slides normalize`, then re-report).

### Pending-twin pool claims (Y8)

When a pool cell's twin was still pending at base and the missing side
gains exactly one new cell, the engine claims it as the landed twin only
with **content affinity** to the recorded cell — a body-similarity
heuristic (ratio ≥ 0.9 over bodies of ≥ 10 stripped characters, budgeted
per report), so a *near-identical boilerplate* cell can still read as the
twin (its frame goes to review, never silent) and a *tiny* genuinely-
landed twin reads as unrelated (align the cells by hand). The claim also
binds only at the slot's **own pool position**: a body-similar or even
byte-identical cell at a *different* position frames `ambiguous_alignment`
with a "landed at a different pool position" reading (claiming it there
would mis-pair the pool's recording) — mint a `slide_id` on it, or remove
it, and re-report; the pending twin then copies mechanically. A slide
**renamed** in the same pass reads as cross-position to that gate, so the
frame names the rename instead: no action needed — the candidate's own row
is held back for the pass and the claim binds once the rename is recorded.
Without affinity the cell is treated as a genuine add, not the twin (same
mint-or-remove reconciliation). The cell's own row is suppressed for the
pass when pool ordinals make it share a framed slot's handle, or held
back while a slide rename is in flight (it renders the slot's handle
under the new anchor) — the frame names whose handle; at another ordinal
it frames separately. When the lone cell was instead claimed as *another*
pending slot's landed twin, the frame says so — resolve that slot first.

### Parse refusals: read the code, not the header

A refusal blocks the **whole deck** and frames zero items, so its code is the
only routing information you get. One report enumerates **every** offending
cell across all refusal classes at once (since CLM {version}, #892 — the
id-less anchor and id-less localized classes used to surface one class per
repair round), with a single exception: a `duplicate_id` poisons the pairing
itself, so while one is present the id-less classes cannot be judged and are
not listed — fix the duplicates first, then the next report enumerates the
rest. Only the id-less codes (`idless_anchor`, `idless_localized`,
`idless_narrative`) are repaired by `clm slides normalize --stamp-ids` — and
the refusal header names that command only when at least one such reason is
present. That command now works on exactly these decks: when the pair is not
text-unifiable (the historical dead end — the new one-sided cells that need
stamping were what broke the unify walk, so report and stamp-ids pointed at
each other, #892), stamping runs from the doc-lens pairing instead since
CLM {version}. The others carry their own `hint:` line:

| Code | What it means | Fix |
|---|---|---|
| `duplicate_id` | one `slide_id` names two cells on one side | `clm slides rename-id DECK OLD NEW` |
| `legacy_title_companion` | pre-#242 `slide_id="title"` with no `for_slide` | give the cell `for_slide="title"` and its own `slide_id` |

**A one-sided `slide` tag is not a refusal** (CLM {version}, #653). Slide-hood
is presentation, so anchor-hood is a property of the *pair*: when the halves
disagree, the boundary opens no group on either side, the cell pairs by id
like any other, and you get an `anchor_shape_divergence` **observation** plus
the mechanical `mirror_tags` row that copies the shape onto the twin. Nothing
to answer — `apply` executes it.

### Forking a shared cell (two passes, both in-engine)

A shared cell becomes a localized pair in **two** steps, and doing both in one
edit silently drops the member's ledger history (the fork identity-carry needs
one side still at its recorded baseline):

1. Add `lang="<your side>"` (and, for an id-less shared cell, a `slide_id`)
   to the cell on the half you are editing. Report frames
   `fork_pending_twin` with the twin attached — the twin is found at its
   positional slot by byte-equal body, so a fork of one cell among
   byte-identical boilerplate siblings still finds the right one (since CLM
   {version}, #900). Answer **`mark_twin`**. The engine writes the twin's
   `lang=` attribute and, when the twin is still id-less, the id you minted —
   nothing else. (Marking the twin by hand is what "never hand-edit the other
   language" forbids, and it used to be the only route.) If you edited the
   twin's body in the same pass, no byte proof pairs the two cells: the frame
   comes one-sided and answerless — revert the twin edit or complete the fork
   by hand, then re-report.
2. Re-report. The pair is now localized and its bodies are identical, so the
   member frames `translate_edit`; answer it with the adapted body.

Do **not** stamp the id, add `lang=`, and rewrite the body in one pass: the
differ can no longer prove the two cells are the same member, and the fork
records as a fresh pair.

### A deleted half of a localized cell — `remove_localized_side`

When one half of a localized member is gone (its cell deleted, or its `lang`
attribute stripped and the cell edited), the report frames
`remove_localized_side` with `side` naming the half that is gone. It takes:

- `{"choice": "remove"}` — the removal was meant: the surviving half is
  removed too, and the member leaves the ledger;
- `{"body": "…"}` — the removal was an accident: the gone half is
  recreated from the surviving cell's header (its `lang` swapped) with your
  text, in the mirrored position.

A unify (making the cell shared) is not an answer here: make both halves
the same shared cell in the files and re-report. On the sequence core the
row takes `remove` only.

### What sync compares: the title macro vs `# %%` header attributes

Two different things live at the top of a cell, and sync treats them
differently (#1188):

- The deck's **title macro** (the `j2` line `{{ header_de("…") }}` /
  `{{ header_en("…") }}`) is a **member**, `id:title`. Its text is compared
  and asked like any localized cell (`translate_edit`, `verify_translation`,
  `verify_cold`), and its answers are `body` / `replace` against the macro
  line.
- The **attributes on a `# %%` line** are not text. `slide_id`, `tags` and
  the owner reference `for_slide` are merged between the halves (id stamps,
  tag rows, owner rows), and `lang` marks a cell as localized. Every other
  attribute, **`vo_anchor` among them**, is not synced by the default engine
  (#1180): a `vo_anchor` changed on one half is not mirrored, and a body
  answer keeps the target cell's own header line. Change such an attribute
  on both halves yourself. (The sequence core merges `vo_anchor` like
  `for_slide`, except that an `fp:` anchor stays per half.)

## Tag parity (tags are language-independent)

Cell tags mirror across the twins — a tag set is never per-language. The
differ checks this as its own aspect, orthogonal to the body rows (the same
way layout and owner changes get their own rows):

- **One side's tags moved off base** → mechanical `mirror_tags`, even when
  the bodies drifted too: a one-sided tag edit that coincides with body drift
  co-frames a `mirror_tags` row *next to* the framed body row on the same
  key. `apply` mirrors the tag set in the pass that lands your answer to
  the body row; while that row is unanswered (or its answer is rejected) the
  mirror defers with it (#1051) and both re-frame next report.
- **Both sides' tags moved apart, or the ledger itself carries a cross-side
  tag divergence** (e.g. banked by a pre-fix confirm) → framed
  `conflict_tags`. Answer `de` or `en`; the chosen side's **tag set only** is
  mirrored onto the twin — bodies are untouched.
- **Sequencing**: a framed `conflict_tags` suppresses **every other row** on
  that member for the pass — the framed body row *and* the layout/owner rows
  alike (two framed rows on one key cannot both be answered, and a framed
  `conflict_owner` shares `conflict_tags`' exact `de`/`en` vocabulary — one
  decision would silently execute both mirrors). The report shows the tag
  conflict first. Answer it, then **re-run `report`** — the suppressed rows
  re-frame once the tags are reconciled. Convergence is two passes, and the
  report is never silent in between.
- **Recording deferral**: a landed `conflict_tags` records **nothing** by
  design (its resolution mutates one tag line; the member re-frames and
  records on the next pass) — and it also defers the ledger recording of
  every *other* row that landed on the same key in that pass, so the
  suppressed body drift is never banked alongside it. A deferred
  **record-only** row reports status `deferred` (nothing was banked; it
  re-frames next report); a deferred **file-mutating** row keeps status
  `applied` with the reason suffix
  `(recording deferred: unresolved sibling item on this member)` — the file
  write stays, the ledger baseline does not move. Consequence: answering a
  divergent-tags *fork*'s `conflict_tags` lands the tag mirror immediately,
  but the co-emitted `record_fork` reports `deferred` and the fork banks on
  the **next** pass.
- **Confirm guard**: `confirm` — on `verify_translation` *and* `verify_cold`
  — and `keep_twin` on `translate_edit` are **rejected while the member's
  current DE/EN tag sets differ**; the rejection reason names both tag sets.
  Answer the tag item (or align the tag lines by hand), then re-report. A
  `confirm`/`keep_twin` answered in the same document as a co-framed
  mechanical `mirror_tags` still lands in one pass — the mirror executes
  first and the guard sees the reconciled state.
- **Confirm shared-divergence guard** (CLM {version}, Y9): `confirm` is
  likewise **rejected when the member is shared (neither side carries
  `lang`) and its sides diverge byte-wise** — a shared member records as
  byte-identical twins, so confirming diverged bytes would bank the
  divergence as verified (the shape the structural `record` gate refuses;
  the confirm path never consulted it — a separated voiceover companion
  could be blessed this way). The report never advertises `confirm` for
  that shape (the standing no-dead-answers rule), and never advertises
  `body` when no usable body answer exists (tag order, `for_slide`,
  `vo_anchor`, trailing separator counts, or both bodies are
  empty/whitespace-only — a body answer rewrites only validated body
  content, so it would reject, loop, or no-op the frame): a genuinely
  body-diverged id-keyed member with a non-empty source keeps the `body`
  answer (name the stale `side`); everything else renders `resolution: manual` —
  hand-align (or mint a `slide_id`) and re-report, and the item's detail
  names that repair. Localized pairs may diverge (that is what
  translation is), and `j2` header members are exempt (the
  `header_de`/`header_en` macros legitimately differ per half).

## Order parity (order is language-independent, like tags)

The twins must order their id'd cells and their slide groups identically;
the differ checks this **cross-side on the current state**, whether or not
the ledger carries recorded order trust — a cold or confirm-seeded deck is
not order-blind:

- **Recorded order trust exists and one side moved** → mechanical
  `mirror_order` (directed). Trust it.
- **No recorded order covers the divergence** (a cold deck, a
  confirm-seeded ledger, a same-pass rename+edit of a slide) → framed
  `order_decision` naming both sequences. Answer `de` or `en` to adopt that
  side's order, or reorder one half by hand and re-report.
- **A single cell sitting under different slides per half** with no
  recorded placement (typically a cold member) → framed `order_decision`
  keyed on the **member** (`id:<slide-id>`), not on a scope. Answer
  `de`/`en` to adopt that side's placement — `apply` re-homes the twin
  cell under the chosen side's group. The member's `verify_cold` row is
  suppressed for that pass (two framed rows on one key cannot both be
  answered — the `conflict_tags` precedent), and the placement answer
  **banks nothing**: the member re-frames for verification on the next
  report. On an order-blind ledger this member-keyed row can co-frame with
  a body row on the same key; answer one — the other re-frames next pass.
- **Order trust seeds itself through the loop**: any `apply` pass that
  resolves every item banks order trust for the scopes whose sides agree —
  after your first fully-clean apply, later one-sided moves frame as
  directed mechanical mirrors instead of decisions. (A full `sync record`
  seeds order trust wholesale, as before.)
- **One order authority per slide group** (CLM {version}, #885, #1137):
  while an order question (`order_decision`, `pool_placement_divergence`) is
  framed in a slide group — answered or not — that group's mechanical
  `mirror_order` rows **defer** (status `deferred`, reason naming the framed
  handle) instead of co-executing: the mirrors were derived from the contested
  pre-answer bracketing, and running them beside an order answer once rewrote
  the very side the answer said to preserve. Deferred mirrors re-derive from
  the settled order on the next report — answer the order question,
  re-report, and they execute or vanish. A question in another group does not
  hold a mirror back. The rule stays **deck-wide** for any pass with an order
  row that can reach another group (a `~groups` row, a companion scope, an `id:` cross-group
  move, `mirror_pool_move`) or a group with a cell outside its own anchor's
  bracket. The same rule turns a `translate_new` anchor mint that the
  order-parity write guard refuses into a **deferral naming the open
  order question** (its `body` answer is consumed; re-answer it after
  the order settles — the deferral's reason says so). Check the apply
  envelope's top-level **`left_undone`** list (rejected / deferred /
  failed rows) whenever `wrote` is true and the exit code is 1: it names
  the answered or mechanical work that did not land, so partial passes
  are never silent. (Rows a `--member` filter skipped report as
  `skipped` in `items[]` instead.)

## The decision document

One JSON document answers any subset of framed items. The top level always
carries the `report_id` copied from the report envelope — a document without
it is refused (exit 2, nothing written). A decision row takes exactly these
fields: `key`, `action`, one of `choice`, `body` or `replace`, and `side`.
`side` beside a `choice` is meaningful only on a sequence-core `identify`
row; on any other row that one row is rejected (CLM {version}, #1266; before,
the parser refused the whole document). Any other field (a
typo such as `sied` beside a valid answer) refuses the whole document with
exit 2, naming the row and the field (CLM {version}, #1189); it used to be
ignored, so the typo was invisible:

```json
{
  "schema": 5,
  "report_id": "<the report envelope's report_id, verbatim>",
  "decisions": [
    {"key": "id:intro-motivation", "body": "# The translated EN body…"},
    {"key": "id:setup-venv", "choice": "confirm"},
    {"key": "pos:main/code/3", "choice": "de"}
  ]
}
```

- `body` — the produced text for translate/verify items. **Format:** the cell
  body *without* its `# %%` delimiter line, but *with* the jupytext `# `
  comment prefixes on each line (a markdown cell is prefixed comment lines; a
  code cell is bare source). A body carrying a delimiter line is rejected. For
  a localized markdown slide whose source (DE) reads

  ```
  # %% [markdown] lang="de" slide_id="intro-motivation"
  #
  # # Motivation
  ```

  the `translate_new` answer that mints the EN twin is
  `{"key": "id:intro-motivation", "body": "#\n# # Motivation (EN)"}` — note the
  leading `#\n`, matching the source's comment lines, and no `# %%` line. Bodies
  are validated through the accept-gates: a body smuggling a cell delimiter,
  touching the wrong cell kind, or answering a stale handle is **rejected
  individually with a reason** while every valid answer still lands. Nothing
  already applied is lost.

  A markdown body that *omits* the leading blank `#` line is accepted and
  **normalized at write** (CLM {version}): apply inserts the canonical
  blank comment line the validator expects, so a body opening directly
  with `# ## Title` no longer produces `markdown cell body does not start
  with a blank comment line` warnings right after a clean apply. The
  delimiter rule is unchanged — bodies must still exclude the `# %%` line
  (the report's `de`/`en` excerpts *include* it, so strip the first line
  when reusing them).

  `choice` and `body` are **mutually exclusive** per decision: a `body`
  alone already selects the body answer — never add `choice: "body"`
  alongside it (rejected with `give exactly one of 'choice' or 'body'`).

  **Exception — single-line j2 macro members** (e.g. `id:title`, the deck's
  header macro): the cell is one j2 line, so the `body` answer is either the
  full replacement line (`# {{ header_de("Neuer Titel") }}` — the row's
  `de_body`/`en_body` show the current one, #993) or the bare replacement
  text (`Neuer Titel`), which is spliced into the existing macro's quoted
  argument. The line is replaced in place; multi-line bodies and `# %%`
  lines are rejected. On a two-sided `verify_translation` header row the
  `body` names its `side` like any other member; the row banks in the same
  apply (a header apply that stayed framed on the next report in clm ≤1.28
  was the deck-wide structural gate of #992, fixed in 1.29).
- `replace` — a `body` given as edits (CLM {version}, #1171), for the
  common case of a small change to an existing twin:
  `{"key": "id:x", "replace": [["old", "new"], ...]}`. The pairs apply in
  order to the target cell's current text — exactly the report's
  `de_body`/`en_body` for that half, trailing blank lines removed, `# `
  prefixes included, never the `# %%` line (for `id:title`, the macro
  line). Each `old` must match **exactly once** in the text the previous
  pair left (overlapping matches count; `old` may span lines). Offered where
  `body` is: on `translate_edit` it edits the twin and takes no `side`; on
  an id-keyed two-sided `verify_translation` / `verify_cold` it needs `side`.
  Not on `conflict_shared`, `unify_choose_body`, `translate_new` or
  `remove_localized_side` (no single cell to edit). A pair that matches 0 or
  2+ times (`replace pair #1: 0 matches in the de body of id:x`), or edits
  that change nothing (answer `keep_twin`), reject the whole row and write
  none of it; other rows still land (on the sequence core an unusable answer
  leaves its question open, so the deck is held). Shape errors (not a
  non-empty list of `[old, new]` string pairs, an empty `old`, `old == new`,
  `replace` beside `choice` or `body`) refuse the document (exit 2). The
  result goes through every `body` guard (a `# %%` in `new` is rejected). A
  `replace` on a member that frames nothing is `rejected` — a correction of
  an unchanged half is `body` + `side`. One row still answers one handle:
  there is no "apply these pairs everywhere".
- `choice` — one of the item's `answers` (e.g. `confirm`, `de`, `en`,
  `keep_twin`). For a `translate_edit` whose edit left the twin a faithful
  rendering, `{"key": …, "choice": "keep_twin"}` records the new baseline and
  keeps the existing twin verbatim — no need to re-supply an unchanged body.
  On a `conflict_tags` item, `de`/`en` names the side whose **tag set** wins —
  only the tag line is mirrored; bodies stay untouched.
- `side` — `"de"` or `"en"`, **only** alongside a `body` (or `replace`), where the row
  cannot tell which half you corrected: a two-sided `verify_cold` or
  `verify_translation` item, or a member that frames no question at all.
  `{"key": "id:intro", "body": "# frische Übersetzung", "side": "de"}`
  replaces the DE cell and records the fixed pair — cold recovery in one
  pass. Every other action derives its target side itself, so a `side`
  there is rejected.

  **The German-only fix** (CLM {version}, #1182): to correct one half of an
  id'd localized member whose pair is unchanged (no item frames it), answer
  `body` + `side` on its handle. `apply` writes that half and records the
  member — no hand edit, report and `keep_twin` round. Answering asserts the
  other half is still a faithful rendering. The results list it as a
  `rewrite_side` row (`applied`, `decision: body`). The body goes through the
  same guards as any `body` answer (no `# %%` lines; a j2 macro such as
  `id:title` takes its macro line). Without `side` the answer is
  `rejected` naming `side`; on a shared cell, a handle with no id
  (`pos:`/`seq:`), or a one-sided member it is `rejected` with the reason.
  A body the named cell already reads as is `already_applied`.

Feed it to `apply` (`-` reads stdin):

```bash
clm slides sync apply DECK --decisions decisions.json --json
clm slides sync apply DECK --decisions - --json < decisions.json
```

`--member KEY` restricts a pass to named handles; `--dry-run` validates every
answer, runs the pre-write structural verify described next, and writes
nothing — so a dry run shows what a real pass would withhold from the write
(not which landed rows its post-write gate keeps out of the ledger).

**`apply` never writes a structural violation the pair did not already
have** (CLM {version}, #1051): the structural verify runs over the projected
result *before* the write. A violation your pass would introduce on a slide
— an `id-asymmetry`, a `duplicate-id`, an orphaned companion cell — keeps
that slide group's changes out of the files: its rows report `deferred`
with the reason `withheld: this pass's changes would make the structural
verify fail on this member's slide (…)` and are listed in
`verify_withheld`, while every other slide's changes are written and
recorded. A new `unify` failure is scoped to the slides of the cells it
points at the same way, and only if it persists without their changes does
it withhold everything. An introduced violation that names no slide
(`order-parity`, an unprojectable companion layout) means **nothing is
written** — every row reports `deferred … fail deck-wide (…)`. Read the
named violation, fix or answer what it points at, re-report: the withheld
rows re-frame (or re-derive) unchanged. A pair that passed `sync verify`
before `apply` still passes it after.

A violation the pair **already** carried (say an `id-asymmetry` from a
hand-removed slide whose removal is still a pending question) does not hold
writes back — the pass did not cause it, and a fix that takes two passes
(remove a narrated slide, then answer its orphaned narration's
`broken_owner`) must be able to take the first. It still gates the ledger
per slide (#992), checked once more on the written files: that slide
group's landed rows keep their writes (review with `git diff`) but not
their recording, stay `applied` with the suffix `(recording deferred: the
structural verify failed on this member's slide — see verify_violations)`,
and are listed in `verify_withheld`; every other landed member records in
the same pass. One that names no slide (`unify` from a shared cell you have
not reconciled yet, `order-parity` while an order question is open)
withholds every recording, as before, with one exception (CLM {version},
#1137): when the only such finding is an `order-parity` divergence accounted
for by the mirrors this pass deferred under the one-authority rule, a `body`
you answered on an id'd cell still records, so it does not come back as
`verify_cold`. Everything else stays withheld. A landed row on
a member that still carries an unresolved sibling item (pending, rejected,
failed — or an answered `conflict_tags`, which re-frames by design) keeps its
file mutation, but its ledger recording is **deferred**: the entry stays at
its old baseline and the member re-frames on the next report (see "Tag
parity" for the statuses this produces).

### Reading the apply result (`--json`)

The envelope (keys verbatim — do not guess `applied`/`results`/`outcome`,
they do not exist):

```json
{
  "schema": 5, "engine": "v3",
  "dry_run": false,
  "error": null,
  "wrote": true, "written": ["…/slides_x.en.py"],
  "counts": {"applied": 4, "recorded": 2, "deferred": 0, "pending": 1,
             "already_applied": 0, "rejected": 1, "failed": 0, "skipped": 0},
  "items": [
    {"key": "id:intro", "action": "translate_edit",
     "status": "applied", "reason": ""},
    {"key": "id:setup", "action": "verify_cold",
     "status": "rejected", "reason": "…why…"}
  ],
  "exit_code": 1,
  "deck_key": "slides_x", "ledger": "…/.clm/sync-ledger.json",
  "ledger_recorded": true,
  "verify_violations": [],
  "verify_withheld": [],
  "no_progress": null
}
```

**Always check `counts.rejected` (and each rejected item's `reason`) before
moving on** — rejections are also echoed to stderr (in `--json` mode they are
printed *before* the payload, so a merged stream still ends in valid JSON).
`already_applied` is **not** a rejection: the member frames nothing now, so
the state your answer asks for already holds — a sibling pass, an earlier
apply, or the other CLI spelling of this deck got there first. It does not
block exit 0. A `body` answer is `already_applied` only when the cell it
names already reads as that body; any other `body` on a member that frames
nothing is the German-only fix above, or `rejected` (#1182). Only a handle
naming **no member of this deck** is `rejected` as stale. `pending` = framed items
you did not answer (exit 1, not an error). `deferred` = a record-only row
whose ledger write was deferred because the member still carries an
unresolved sibling item — nothing was banked; it re-frames on the next
report. (A *file-mutating* row in the same situation stays `applied`, with
the reason suffix `(recording deferred: unresolved sibling item on this
member)`.) A `deferred` row whose reason starts `depends on the framed …`
is a mechanical row waiting on that framed row; one whose reason starts
`withheld:` was held out of the files by the pre-write verify (#1051).
`verify_violations` non-empty means the structural verify found something:
what the pre-write verify withheld changes over, then what the written pair
still carries. Read `verify_withheld` for what that cost: a handle whose row
reason starts `withheld:` was **not written**; any other was written (a
record-only row: simply not recorded) but not trusted (reason suffix `(recording deferred: the structural verify failed on
this member's slide — see verify_violations)` when a fault the pair already
had is on their slide, `… failed deck-wide …` when it names no slide). Every
landed handle **not** in `verify_withheld` banked — do not re-answer those;
answer the framed rows on the faulted slide (or fix the deck-wide fault,
then `record`) and re-report. `ledger_recorded` only says whether the ledger
file was saved with at least one new record; it is `false` both for a
deck-wide fault and for a pass whose landed rows all sat on a faulted
slide.

**`no_progress`** (CLM {version}, #1150) is non-null when the verify held
rows back, the pass changed **no file and no ledger baseline**, and no
answerable row is still pending (answer those first: one may be what the
slide waits for; `manual` rows don't count). Nothing
on the held slides was written or recorded, so the next report frames the
same rows, and the same answers repeat this pass exactly: answering again
is a loop that never ends. Typical causes are the engine's own mechanical
rows tripping the verify (an insertion read as an edit of the cells after
it, a cell promoted to a subslide anchor read as a new cell), every
available answer tripping it, or a violation the pair already carries
that no row in the pass fixes. It carries:

```json
"no_progress": {
  "slides": [{"slide": "string-streams",
              "unwritten": ["pos:string-streams/code/4"],
              "unrecorded": []},
             {"slide": "streams-recap", "unwritten": [],
              "unrecorded": ["id:vo-streams-everywhere"]}],
  "reconcile": ["string-streams"],
  "deck_wide": false,
  "answered": [],
  "advice": "this pass changed no file and recorded nothing, …"
}
```

`reconcile` names the slides to fix **by hand**: those whose changes the
verify keeps out of the files or, when every change could be written,
those the pair already fails the verify on. The other listed slides wait
on them and clear once they are fixed. `deck_wide: true` means nothing
could be written at all. `answered` lists the held rows you answered: a
different answer to one of them can get the slide through, typically a
side choice that discards one half's content, so change it **only** if
your answer was not what the author wants. When `answered` is empty, no
answer can help. Read `verify_violations` for what is wrong, make
the two halves of each named slide agree (shared cells byte-identical, the
same id'd cells on both halves), then `report` again. Do not reach for a
whole-deck `record` to get past it: that also banks every pending
translation on the other slides without review.

One violation
kind worth knowing by name: `order-parity` (the halves order their common
id'd cells differently — a group swap or a one-sided cell move). It is only
a warning in `sync verify` output, but it **blocks** `record` and `apply`'s
ledger save: reorder one half so the twins mirror (`clm validate` names the
diverging sequences too), then re-run.

The same divergence has a write-path guard: minting a slide's missing twin
(`copy_new_shared` / `translate_new` on a slide or subslide cell) **fails
that one item** when the computed insert position would separate the slide
from its group's existing cells on the other half — the reason reads
"cannot mint the … twin … the halves' group order diverges". This is not a
whole-pass abort: all other items still land. The remedy is the same as for
`order-parity` — reorder one half so the twins mirror, then re-apply.

## Cold members and `record`

A brand-new checkout, a never-synced deck, or a deck whose ledger entries
predate a fingerprint-function bump reports **two-sided** members (both halves
present) as `verify_cold` — the engine will not silently trust a pair it has
never recorded.

The exception is the member it does not have to trust: two-sided, declared
language-neutral, of kind `code` or `j2`, and the same bytes on both halves.
That is `record_neutral` — mechanical, answerless, and roughly **45% of a cold
deck**. It writes no file bytes, only the ledger entry. Prose stays a question
even when byte-identical, because a neutral cell and untranslated German look
the same to the tool. Two ways to converge on what remains:

- **Per item**: answer `{"key": …, "choice": "confirm"}` in a decision
  document after you have checked the pair is genuinely in sync. `confirm`
  banks **both sides as-is** — it makes no freshness guarantee, so read both
  bodies first — and it is **rejected while the twins' tag sets diverge**
  (tags are language-independent): align the tag lines, or answer the framed
  tag item, then re-report. If the twin is **stale** (e.g. the source was
  edited while the ledger was cold), do not `confirm`: on an **id-keyed**
  member, answer with a `body` + `side` naming the stale twin
  (`{"key": "id:x", "body": "…", "side": "de"}`) to overwrite it in the same
  pass. A *positional* cold member has no
  addressable id and takes only `confirm` (mint a `slide_id` first if its twin
  is stale). Pool-scoped coherence applies to `pos:` handles: confirm the whole
  `(group, kind)` pool's cold items in one document (a lone positional confirm
  is rejected).
- **Wholesale**: `clm slides sync record DECK|DIR` after a verified pass —
  bless/accept collapsed into one verb, gated on the structural verify, with
  `--provenance agent` (or `semantic:<model>` when a model attested the
  translation quality).

**`record`'s gate reads the voiceover companions (CLM {version}).** It runs the
structural checks over the same companion-inlined projection `verify` uses, so a
divergence that lives only in a separated `voiceover_*` companion — a
byte-diverged **shared** narration cell, a one-sided id'd narrative member, a
duplicated companion id, or a companion cell whose `for_slide` matches no slide
— **refuses the record** (exit 1, `refused` in the JSON, nothing written)
instead of banking it as verified. Before this, `verify` failed on such a pair
while `record` blessed it, and the banked "verified" divergence is what let a
later mirror or propagation overwrite content that existed on one side only.

What to do when `record` refuses: read the reason, fix the narration (usually
`report` already frames the same member as translation work — answer it and
`apply`), then record. `--allow-diverged-companion` is the escape hatch for a
divergence you have judged to be a deliberate pending state; it drops **only**
the companion-introduced violations (a corrupt deck half still refuses) and logs
each one at WARNING. Do not reach for it to silence a message you have not read.
`clm slides sync apply` takes the same flag for its post-write ledger save.

(`clm harvest accept --record` is deliberately **not** subject to this gate: a
harvest write lands narration on one language side, and recording that one-sided
member is what frames the twin as `translate_new` — see `clm info
harvest-agents`.)

**Rule of thumb: when every question in a report is `verify_cold` (the report
says so in a `hint`), use `record`, not a confirm-all decision document.**
Mechanical rows alongside them do not change that — `apply` executes those and
`record` supersedes them. They assert
the same trust; `record` is one command instead of a scripted
report→build-JSON→apply pipeline. Reserve per-item `confirm` for the mixed
case where cold items sit next to real work.

## Cold-starting a twin (`clm slides translate task` / `accept`)

When an author writes a deck in **one language only** (there is no twin to
sync — the whole *other half* is missing), the sync verbs deliberately refuse
to help: that cold start belongs to the `clm slides translate` toolkit (#961).
It speaks the same contract as sync — envelope, freshness tokens, validator
registry, exit codes (see `clm info agent-tasks`) — and no verb on its main
path calls a model or needs an API key:

```bash
clm slides translate DECK.de.py --json        # report: counts + pointer (exit 1 = cold start)
clm slides translate task DECK.de.py > task.json     # frame the whole deck (+ companion)
# …translate the framed cells; echo the fingerprints; cover EXACTLY the framed rows…
clm slides translate accept DECK.de.py --answer answer.json --json
git diff                                            # review the new half
```

The task document lists every cell of the source half: `translated` and
`header` rows carry the exact source body and their prompt role (prose /
identifier-preserving code / the bare-phrase title rules — the same prompts
the embedded model used, in `prompts`); `copied` and `import` rows are the
engine-executed verbatim plan, answer nothing for them. The voiceover
companion, when present and its target absent, is framed beside the deck under
`companion.cells` and answered in `companion_translations`. The glossary that
resolves for the target language is folded into the prompts and carried in the
payload.

The answer echoes `source_fingerprint` (and `companion_fingerprint`), the
direction, and one `{"index", "body"}` row per framed translatable cell — full
coverage, no extras; bodies are the cell content **without** the `# %%`
delimiter line (the title row is a single bare phrase). `accept` re-checks the
fingerprints against the live files, refuses anything stale wholesale, then
writes through the ordinary bootstrap engine: twin and companion, EN-authority
shared ids minted on **both** halves, and the pair recorded in the committed
sync ledger — so the next `clm slides sync report` is clean, and the whole
half never frames as cold members. `--force` re-bootstraps over a twin that
appeared after framing; `--dry-run` validates without writing.

The in-process OpenRouter translation survives behind
`clm slides translate autopilot DECK` for the agent-less human (key-gated);
agents and CI use `task`/`accept`.

## Polishing speaker notes (`clm slides polish task` / `accept`)

When a deck carries rough speaker notes (`tags=["notes"]` cells) that need
cleanup — filler words removed, grammar fixed, technical terms preserved —
the polish toolkit frames the whole judgment, level by level (#962). It
speaks the same contract as sync — envelope, freshness tokens, validator
registry, exit codes (see `clm info agent-tasks`) — and no verb on its main
path calls a model or needs an API key:

```bash
clm slides polish DECK.de.py --lang de --json   # report: counts + pointer (exit 1 = notes pending)
clm slides polish task DECK.de.py --lang de --polish-level standard > task.json
# …apply the level prompt to each framed slide's notes; echo the fingerprints; cover EXACTLY the rows…
clm slides polish accept DECK.de.py --polish-level standard --answer answer.json
git diff                                         # review the polished notes
```

The task document lists one row per notes-carrying slide (narrowed by
`--slides-range`): the slide's stable handle (`id:<slide_id>` when its
slide-start cell has one, else `pos:<index>`), the current `notes`, and the
slide's content in **both language sides** for context — `slide_context`
from the deck itself and `twin_context` from the split twin when one exists
(the split halves' terminology keeps the polished notes consistent). The
level prompt (`light` / `standard` / `heavy` / `rewrite`; `verbatim` is the
no-edit passthrough) is embedded verbatim in the `instructions` — the same
prompt files the embedded model used.

The answer echoes `lang`, `polish_level`, `source_fingerprint` (and
`twin_fingerprint` when a twin was framed) and carries one
`{"handle", "body"}` row per framed slide — full coverage, no extras; the
body is plain text, one thought per line, never a cell delimiter line.
The writer keeps the deck layout (since #1162): an indented line continues
the bullet above it, an indented `- ` line is that bullet's child (one
level), and every bullet is wrapped to the deck style (80 columns, hanging
indent) -- so echoing a cell's existing wrapped, nested notes rewrites it
byte-identically.
`accept` reads `--lang` / `--polish-level` from that echo (an explicit
contradicting flag is a rejection), re-checks the fingerprints against the
live files, refuses
anything stale wholesale, then writes through the ordinary narrative
writer atomically — byte-identical to what `autopilot` writes. The sync
ledger is deliberately untouched: polishing one side of a recorded pair
leaves the ledger baseline alone, so the next `clm slides sync report`
frames the twin's notes for their own update.

The in-process LLM cleanup survives behind
`clm slides polish autopilot DECK --lang de` for the agent-less human
(key-gated on `$OPENAI_API_KEY`; the `verbatim` level needs no key); agents
and CI use `task`/`accept`.

## Judging voiceover coverage (`clm slides coverage report` / `accept`)

When a deck's voiceover should provably cover every bullet on its slides,
the coverage toolkit frames the whole judgment (#963) — the same contract
(envelope, freshness tokens, validator registry, exit codes — see `clm
info agent-tasks`), with the **LLM cache as the trust store**: banked
verdicts live in the same `(slide_hash, voiceover_hash, prompt_version,
lang)` rows the embedded Ollama judge wrote. No verb on the report/accept
path calls a model or imports the Ollama client:

```bash
clm slides coverage DECK.de.py --json        # report: pending pairs + cached verdicts (exit 1 = work pending)
clm slides coverage report DECK.de.py --json > report.json
# …for every item with status "pending": judge its bullets against its voiceover…
clm slides coverage accept DECK.de.py --answer answer.json
clm slides coverage report DECK.de.py --json # now: cached verdicts + findings
```

The report lists one item per (slide, lang) pair with bullets: `pending`
pairs carry the bullets, the voiceover, and the `slide_hash` /
`voiceover_hash` freshness tokens; `cached` pairs carry their banked
verdict (not re-answerable — same content, same verdict); `no-voiceover`
pairs surface as findings immediately. The judge's system prompt is
embedded verbatim in `instructions`, so an agent judges with the exact
same rules the embedded model used. A directory PATH frames every deck
under it in one document.

The answer echoes `prompt_version` and carries one `pairs` row per
pending item: the pair's hash keys, one `{text, covered, reason}` bullet
row per bullet **verbatim and in order**, and a `verdict` consistent
with them. `accept` re-derives the live pairs, refuses anything stale
(edited slide or voiceover → changed hashes → no longer the pending set)
wholesale, banks the verdicts, and re-emits the findings.

The in-process Ollama judge survives behind `clm slides coverage
autopilot DECK` for the agent-less human (cache-only fallback when the
daemon is unreachable); agents and CI use `report`/`accept`.

**Refused `slide_id`s** (`clm slides assign-ids`): the refusal worklist
(`assign-ids run PATH --report-only --report-refusals --context --json`)
is the framing, and `assign-ids accept PATH --answers answers.json` lands
agent-proposed titles — one `{file, line, title, body}` row per refused
cell, `body` echoed verbatim from the worklist as the freshness token.
Accept slugs the titles through the engine's own slugifier, resolves
collisions against both halves of a split pair, and stamps atomically;
a family whose halves would receive different id sets is rejected
(answer both cells of a refused pair with the same title). The former
`--llm-suggest` Ollama path is gone.

`clm slides split` and `clm slides translate` record freshly-created pairs
automatically, so a normal authoring flow starts warm.

**Renaming a `slide_id` is a common way to fall cold — do not do it by hand.**
The ledger keys trust by `id:<slide_id>`. The engine performs exactly two key
migrations, and neither is ever *inferred*: `pos: → id:` (an id-less cell
gaining an id, at record time) and `id: → id:` (only through
`clm slides rename-id`, which also cascades a renamed group anchor into its
members' `pos:` keys and order scopes). A hand `id: → id:`
rename therefore reads as a cold add on the new id (and a `record_remove` on the
old one), so a cell you *renamed and edited* in one go reports `verify_cold` —
whose `confirm` would bank the existing, now-stale twin. Use
`clm slides rename-id DECK OLD NEW`: it rewrites the id (and every `for_slide`
owner reference and `vo_anchor` token) on both halves *and in their separated
voiceover companions* (#990 — an id that lives only in a companion cell renames
the same way) and **migrates** the ledger baseline key (carrying the recorded
fingerprints, never re-hashing an edited cell). A pure rename then
reports clean; a rename you did alongside an edit reports `translate_edit`
against the carried baseline — so the stale twin is never silently confirmed.

## Adding a slide in one language (the twin does not exist yet)

Author a new cell on one half only — a new markdown slide (with a fresh
`slide_id`) or a new **id-keyed** shared code cell — and `report` frames it so
the engine grows the missing twin; you never hand-author both halves:

- A new **localized** cell (or a per-language header) → `translate_new`. Answer
  with the target-language `body`; `apply` inserts the twin and mints the
  shared `slide_id` on it.
- A new **shared** id-keyed cell → `copy_new_shared` (mechanical). `apply`
  copies it verbatim to the twin — no answer needed.

This works because the `slide_id` lets `apply` place the twin unambiguously. A
new **un-id'd positional** cell (a `# %%` code cell with no `slide_id`) inserted
among existing cells is instead reported `verify_cold`: its ordinal aliases a
*different* cell on the other half, so the engine cannot mirror it mechanically.
Run **`clm slides normalize --stamp-ids`** — since CLM {version} (#892) it
stamps one-sided cells like this from the doc-lens pairing, so a
non-unifiable pair no longer soft-refuses back at you — or add a `slide_id`
by hand, then re-`report`: the cell then frames `translate_new` /
`copy_new_shared` and the twin is created for you. (The stamper only mints
a one-sided shared cell whose **group anchor exists on both halves** — in a
one-sided group there is no aliasing and no id is needed; the item's
`detail` names the remedy that actually applies.)

## Replacing a positional cell with id-keyed cells — `stamp_vs_new`

Replacing an un-id'd positional cell with one or more new `slide_id`-keyed
cells on ONE half (e.g. a display-only `df.drop_duplicates()` cell replaced by
an assign-back + check pair) frames every affected row `stamp_vs_new`: the
engine cannot tell whether the positional cell was *removed* (and the id'd
cells are genuinely new) or *stamped with an id and edited* — mechanically
copying could duplicate it, mechanically removing could delete real content.
The answer vocabulary is `treat_as_new`:

- On the new id'd cell's row (`id:…`), `{"choice": "treat_as_new"}` copies it
  verbatim to the twin — the normal `copy_new_shared` path it would have taken
  without the suspicion.
- On the vanished positional cell's row (`pos:…`), `{"choice": "treat_as_new"}`
  mirrors the removal onto the surviving half. This row only appears while the
  survivor is untouched; if it was *also* edited (removal would lose the
  edit), the row frames `remove_vs_edit` instead — answer `remove` (delete the
  edited survivor) or `keep` (re-add it on the other half), with the stamp
  suspicion repeated in the row's detail.

Answer all the affected rows in one document and the whole replacement lands in
one `apply` pass. Partial answers are safe: while any row of a pool is still
unanswered, the pool's ledger entries stay frozen, so the remaining rows keep
their framing on the next `report` (already-landed slots re-frame as
mechanical records). If the cell really was stamped-and-edited (the same cell,
now carrying an id), do NOT answer `treat_as_new` — stamp the twin cell with
the same `slide_id` by hand (the halves then pair id-keyed) and re-`report`.

## Preview: the sequence core (`CLM_SYNC_CORE=sequence`)

A replacement for the engine's structural half is in its trial period. It is
**off by default**; everything above describes the default engine. With
`CLM_SYNC_CORE=sequence` set, `report` and `apply` run the new core, and so
does the MCP tool `slides_sync_report` (one pair entry, schema 6). `record`
and `verify` are unchanged. Only use it when the maintainer has
asked you to. What differs for an agent:

- **Envelope**: `schema: 6`, `engine: "sequence"`, always with a `pairs`
  list (even for one deck). Each pair has `items` (questions), `changes`
  (what `apply` does on its own) and its own `report_id`.
- **Handles**: `id:<sid>` (`id:title` for the title macro), `seq:<n>` (the
  n-th cell of the recorded sequence, for an un-id'd recorded cell),
  `new:<lang>:<file>:<n>` (the n-th cell of that file on that half, for a cell
  the record does not know), `preamble:<file>`, and `order`. `seq:` and `new:`
  handles mean nothing against another report: copy the pair's `report_id`
  into the document, as always.
- **Questions and answers**:

  | action | answers |
  |---|---|
  | `translate_new`, `fork` | `body` (the twin's text, in the `body` field) |
  | `translate_edit` | `body` (with the text), `replace` (edits of the twin), `keep_twin` |
  | `verify_translation`, `verify_cold` | `confirm` |
  | `conflict_shared`, `conflict_tags`, `conflict_part`, `conflict_owner`, `conflict_preamble`, `order_decision` | `de`, `en` |
  | `conflict_copies` | `de`, `en`, `distinct` (each half edited a different one of several identical cells) |
  | `remove_vs_edit` | `remove`, `keep` |
  | `remove_localized_side` | `remove` |
  | `unify` | `accept` |
  | `identify` | one of the candidate `new:` handles it lists, or `removed` |

  The German-only fix (`body` + `side` on an id'd localized cell no question
  asks about, #1182) works here too: its row reads `rewrite_side` with
  `answer: "body"`.

  `identify` asks which cell on one half is the recorded cell `seq:<n>`
  (`side` names the half). It comes up when that half edited several un-id'd
  cells of one kind and the other half changed them too. The report lists
  every `identify` question at once; answer them all in one document, and
  give each answer the row's `"side"` (its templates already carry it): the
  same handle is often asked on both halves, and a row only takes the answer
  for its own half. Two answers for one handle on the same side are a
  duplicate (exit 2).
  `broken_owner` and `pending_divergence` are `manual` rows: edit the files.
- **Some questions only appear after others are answered** (what the core
  asks after `identify` rests on its answer). `apply --dry-run --decisions
  FILE --json` lists the questions still open given your answers (each row
  carries its `answer`, `null` while open). Add answers for those to the same
  document (its `report_id` stays valid while nothing is written) and run it
  again; `apply` without `--dry-run` does the same and writes once nothing
  is open.
- **Apply settles the whole deck or nothing.** With every question answered,
  it writes both halves and records the deck (exit 0). With any question
  open it writes nothing (exit 1). A `rejected` answer (listed under
  `rejected`, echoed to stderr) also exits 1, even when the rest of the pass
  was written (CLM {version}, #1182). A decision document must announce
  `"schema": 6` or no schema; schema 4/5 documents are refused, and the
  default engine refuses schema 6. `--member` and `report --since` are not
  available.
- **Exit 2 with "a defect of the sequence core"** means the new core produced
  halves that are not in sync and wrote nothing. Report it to the
  maintainer, then unset `CLM_SYNC_CORE` and sync with the default engine.

## The forensic window — `report --since`

`clm slides sync report DECK --since "2 days ago"` (or `--since REF`) diffs
against the bundle **at that git ref** instead of the ledger — "what changed
in this window", reported with the same actions. It is a *view*: the ledger
is neither consulted nor written, and `apply` always uses the ledger. Use it
to scope a review; use the normal loop to reconcile.

## Verifying — `clm slides sync verify DECK|DIR`

The deterministic structural gate (no model, no ledger): the pair unifies
back into one bilingual source, `de_id == en_id` symmetry holds, no
`(slide_id, role)` key is duplicated; warns (never fails) on an id'd cell
dropped vs git `HEAD` and on a cross-side **tag-parity** mismatch (twin cells
whose tag sets differ — the state `report` frames as a tag row). Run it after
every write batch and freely in CI. A green verify means the edit did not
*corrupt* the deck — translation quality stays your judgment.

## Asymmetric voiceover/notes companions are alerted, not guessed

A separated companion edited on one language only surfaces as a framed
translate item; a deck mixing inline and separated narration (or
inconsistently across languages) is **refused** with a normalize hint
(`clm voiceover inline` / `extract`). An orphaned companion cell is refused
rather than dropped.

A **one-sided (DE-only) separated voiceover companion** — the state left by
`clm harvest accept` when the EN twin is deferred, i.e. the deck twin
(`slides_x.en.py`) already exists but `voiceover/voiceover_x.en.py` does not —
is framed `translate_new` (`direction: de_to_en`, answer with the EN `body`).
Answering `apply` with that `body` **creates the missing EN companion file**
and writes the cell (minting the shared `slide_id`/`for_slide`, same as harvest
mints cells); the EN deck stays untouched — narration remains in the companion.
No hand-authoring of `voiceover_x.en.py` is needed: the documented harvest →
sync handoff closes through the ordinary loop.

## Non-shell agents — the MCP tool

`slides_sync_report` (MCP) returns the same schema-5 pair payload as
`report --json`, including the `answers` vocabulary per framed item and the
`base_ref`/`de_diff`/`en_diff` fields on recovered translation rows.
Writing decisions currently requires the CLI `apply --decisions`.

## Working patterns for agents

Patterns proven in real sessions (the sessions that used them had zero
rejected decisions; the sessions that improvised did not):

- **Generate the decision document with a script, from the report JSON** —
  never by hand-escaping JSON in a shell string. The report items carry
  everything you need:

  ```python
  import json, subprocess
  rep = json.loads(subprocess.run(
      ["clm", "slides", "sync", "report", DECK, "--json"],
      capture_output=True, text=True).stdout)
  decisions = []
  for it in rep["items"]:
      if not it["answers"]:            # [] = mechanical, apply handles it
          continue
      # your judgment per item: a translated body, confirm, keep_twin, de/en …
      decisions.append({"key": it["key"], "choice": "confirm"})
  print(json.dumps({
      "schema": rep["schema"],
      "report_id": rep["report_id"],   # required — apply refuses without it
      "decisions": decisions,
  }))
  ```

- **Feed decisions via stdin** (`apply DECK --decisions - --json`) — it
  sidesteps every temp-file/path/quoting problem (Windows `/tmp`, unset
  env vars, MSYS path mangling all produced real failures).
- **Answer by `answers`, never blanket-confirm**: a `translate_edit` offers
  `body`/`keep_twin` — a `confirm` on it is rejected. Branch on each item's
  `answers` list.
- **Always `--dry-run` first** on a nontrivial decision document; it
  validates every answer and runs the pre-write structural verify over the
  projected files without writing, so it shows what a real pass would
  withhold. It cannot run the post-write gate, which decides what the
  ledger records, so a clean dry run is not a promise that every landed row
  will record.
- **Many `translate_new` bodies at once** (e.g. a whole deck authored in one
  language): answering each in JSON works but is heavy. The sanctioned bulk
  alternative is `clm slides translate task DECK.en.py` — frame the whole-deck
  cold start, answer it in one document, `accept` writes the missing half
  wholesale (it records the ledger), then review and reconcile the drifts
  through the normal loop (`keep_twin` for cells your review left unchanged).
- **Parallel sweeps**: `report --json` writes to stdout — in a fan-out,
  capture each deck's output under a deck-derived filename (generic names
  like `report1.json` collided and mixed decks up in real runs), and verify
  `de_path` in the payload matches the deck you asked about.
- **Exit codes are states, not failures**: `report` exits 1 whenever work is
  pending — a read-only command doing its job. Treat only 2 as an error.

## Quick reference

```bash
clm slides sync DECK                          # = report (read-only)
clm slides sync report DIR --json             # sweep a course tree
clm slides sync report DECK --since HEAD~5    # forensic window view
clm slides sync apply DECK --decisions - --json
clm slides sync apply DECK --member id:intro --dry-run
clm slides sync verify DIR
clm slides sync record DECK --provenance agent
```

## Revising your repository guidelines (for a course-repo agent)

If your course repository's agent instructions still reference the pre-cutover
toolkit — `task` / `accept` verbs, `--baseline` / `--use-watermark` /
`--cache-dir` / `--ledger` flags, `sync autopilot`, `sync diagnose`,
`sync baseline bless`, or `clm slides watermark` — update them: the verbs are
now exactly `report` / `apply` / `verify` / `record`, decisions travel in one
JSON document, and the committed ledger replaced every baseline mechanism.
See `clm info migration` for the mapping.

## Principles

1. **Read before you write.** `report --json` first; bare `sync DECK` is
   read-only by design.
2. **Answer items, don't edit around the engine.** A decision document keeps
   identity, validation, atomic writes, and ledger bookkeeping on the engine.
3. **Never bypass a refusal.** A normalize refusal or verify failure names
   the real problem; renaming ids or hand-patching to silence it buries a
   divergence.
4. **Record only verified states.** `record` and confirmed decisions are
   trust assertions — run `verify` (and your own reading) first.
5. **Commit the ledger with the content.** It is the baseline; losing it
   costs a re-confirmation sweep, not correctness.
