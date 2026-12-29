# CLM {version} — CLI Command Reference

## Global Options

```
clm [OPTIONS] COMMAND [ARGS]...
```

| Option | Description |
|--------|-------------|
| `--version` | Show version and exit |
| `--cache-db-path PATH` | Path to cache database (default: `clm_cache.db`). Env: `CLM_CACHE_DB_PATH`. |
| `--jobs-db-path PATH` | Path to job queue database (default: `clm_jobs.db`). The jobs DB is ephemeral (it only needs to outlive a single `clm` run), so it may be placed on a RAM disk to spare the SSD — e.g. `CLM_JOBS_DB_PATH=Z:\clm_jobs.db`. Direct worker mode only; a host RAM-disk path is not visible inside Docker workers. Env: `CLM_JOBS_DB_PATH`. (CLM {version}+) |
| `--telemetry-db-path PATH` | Path to the execution-telemetry database recording per-deck kernel crash/flake history across builds (default: `clm_telemetry.db` next to the cache database). Deliberately a separate file: clearing the cache never erases the flake history. Env: `CLM_TELEMETRY_DB_PATH`. (CLM {version}+) |

## Commands

The CLI is organised into a small top-level surface (the everyday verbs:
`build`, `validate`, `run`, ...) plus domain groups: `slides` (deck-level
authoring tools), `course` (course/spec structure: decks, targets, topics,
includes, readiness gate), `query` (read-only introspection for scripting),
`export` (rendered course documents), `calendar`
(cohort viewing calendars), `voiceover` (the written-narration text layer:
companion extract/inline), `harvest` (recover narration from recorded
videos), and the infrastructure groups
(`db`, `docker`, `git`, `jobs`, `workers`, `zip`, ...). The reference below
uses the canonical (group-qualified) names. Older flat names were removed
in CLM 1.8 and the remaining single-command groups (`topic`, `spec`,
`authoring`) were merged into `course`/`slides` after 1.11 — see
`clm info migration` for the full rename tables.

A command name typed in the wrong group gets a hint (CLM {version}+): `clm
course outline` and `clm outline` both fail with `No such command
'outline'.` followed by `Did you mean: clm export outline` — every group
holding a command of that name is listed, and near misses (`clm outlne`)
are matched too. Follow the suggested path; don't invent an alias.

### The narration toolchain at a glance

Slide narration (voiceover/notes text) has a lifecycle, and each stage has
exactly one owning command. If you are touching narration, start here:

| You want to … | Command |
|---|---|
| Recover narration from a recorded video onto the current deck | `clm harvest report → task → accept`, then the twin side lands through `clm slides sync` |
| Create the missing other-language half of a deck — and its companion — from scratch | `clm slides translate report → task → accept` (or `translate autopilot` with an API key) |
| Clean up rough speaker notes already on a deck | `clm slides polish report → task → accept` (or `polish autopilot` with an API key) |
| Reconcile an existing split pair — deck halves **and** `voiceover_*` companions alike | `clm slides sync report → apply → verify → record` (companions are members of the same table and ledger) |
| Move narration between a deck and a `voiceover_*` companion file | `clm voiceover extract / inline / inline-notes` (layout plumbing, no judgment) |
| Check that each slide's bullets are actually narrated | `clm slides coverage report → accept` (or `coverage autopilot` with a local Ollama) |
| Repair mismatched voiceover/notes `slide_id`s across a pair | `clm slides reconcile-vo-ids` |
| See which decks lack a language entirely (course-wide) | `clm slides language-coverage` (renamed from `coverage-report`, #963) |

The judgment-bearing entries (`harvest`, `slides sync`, `slides translate`,
`slides polish`, `slides coverage`) are agent toolkits: read by default,
framed tasks, load-bearing exit codes — see `clm info agent-tasks` for the
shared contract and the per-toolkit topics (`clm info sync-agents`, `clm
info harvest-agents`) for the loops. The rest are mechanical.

### `clm build`

Build a course from a spec file.

```
clm build [OPTIONS] SPEC_FILE
```

Key options:

| Option | Description |
|--------|-------------|
| `-d, --data-dir DIR` | Source data directory |
| `-o, --output-dir DIR` | Override where build output is written. For specs with `<output-targets>`, each target is re-rooted to `<DIR>/<target.name>/` (same layout `--snapshot` produces and what the regular spec-driven build writes). For specs without output-targets, DIR becomes a single collapsed output tree. |
| `--snapshot DIR` | Capture build output to DIR as a verification baseline. Identical layout to `--output-dir DIR` plus three safety guards: DIR must not exist or be empty, mutually exclusive with `--output-dir` and `--verify-against`, and prints a confirmation line after the build. See "Snapshot / verify" below. |
| `--verify-against DIR` | Build, then byte-compare the output tree against the snapshot at DIR. Exits non-zero on any diff. `.html` is skipped by default (kernel-execution noise). See "Snapshot / verify" below. |
| `--include-html` | With `--verify-against`: include `.html` files using hex-address normalization. |
| `--strict-verify` | With `--verify-against`: byte-compare every file, no normalization or skipping. |
| `-w, --watch` | Watch for changes and auto-rebuild. Requires the `[watch]` extra (since CLM {version}). |
| `--watch-mode [fast\|normal]` | `fast` = notebooks only; `normal` = all formats |
| `--ignore-cache` | Reprocess all files (still updates cache) |
| `--clear-cache` | Clear cache before building |
| `--explain-rebuilds` | Log **why** each deck missed the build cache and is being rebuilt: `no cache entry`, `content hash changed` (source text or a dependency differs, with the cached vs. current hash), or `no cache entry for this output target` (new kind/format/language). Off by default so a normal build pays nothing — the reason probe runs only on a miss when this is set. Per-deck reasons go to the log file always, and to the console under `-O verbose`; the build summary also gains an aggregated **Rebuild reasons** breakdown (count per reason, most frequent first — also under `rebuild_reasons` in `-O json`). Also settable via `CLM_EXPLAIN_REBUILDS={1,true,yes,0,false,no}`. Use `clm cache explain FILE --spec SPEC` for a full per-artifact, per-cache-layer breakdown of a single deck (CLM {version}). |
| `--clean` | Wipe each output root and regenerate from scratch (legacy flow; preserves nested `.git/`). Use for emergency recovery from a corrupted output tree. The default no longer wipes — see "Git-friendly output writes" below. |
| `--no-sweep` | Disable the post-build stray-file sweep. Useful when iterating on a single section and you don't want orphans from other sections deleted. |
| `--allow-unowned-output` | Let `--clean` and the post-build sweep delete inside an output root CLM cannot prove it owns (see "Output-root ownership" below). Without it, such a root is refused and nothing under it is deleted. |
| `--incremental` | Keep directories, only write newly processed files (skip cached ones). Implies `--no-sweep`. |
| `--only-sections TEXT` | Comma-separated selector tokens; rebuild only those sections and leave unselected section output untouched. May be given multiple times; all occurrences accumulate. Dir-group processing is skipped in this mode. See "Iterating on a single section" below. |
| `--workers [direct\|docker]` | Worker execution mode. Without `--diagram-mode`, this also decides where diagrams render: `--workers direct` renders them locally, with no Docker check and no warning. |
| `--diagram-mode [auto\|docker\|direct]` | Where PlantUML/Draw.io diagrams render, independent of notebooks (CLM {version}, #1143). `auto` (the default) uses Docker when the daemon is reachable and the converter image is present locally, and otherwise the local tool with a warning naming the reason; `auto` never pulls an image. `docker` and `direct` are strict (a strict `docker` build lets Docker pull a missing image). Also settable via `CLM_WORKER_MANAGEMENT__DIAGRAM_MODE` or `[worker_management] diagram_mode`. See "Where diagrams render" below. |
| `--notebook-workers N` | Number of notebook workers (default: `worker_management.default_worker_count`, which is 1). Notebook jobs — including the Recording/Speaker HTML renders that warm the executed-notebook cache — run serially per worker, so on a large course this is the single biggest wall-clock lever: the #711 investigation measured one rebuild of the AZAV ML course at 12.5 min with 8 workers against more than 29 min (unfinished) with 1. A build of more than 50 course files warns when only one notebook worker is configured. Each worker runs its own kernel; the count is clamped to the machine's CPU/RAM and `max_workers_cap`. |
| `--plantuml-workers N` | Number of PlantUML workers |
| `--drawio-workers N` | Number of Draw.io workers |
| `--max-workers N` | Hard cap on effective worker count per type. Applied on top of automatic CPU/RAM-derived caps. Also settable via the `CLM_MAX_WORKERS` environment variable. Use to keep an oversized spec file (e.g. an 18-worker course override) from saturating a small dev laptop. |
| `--notebook-image TEXT` | Docker image for notebook workers. Full name, or a bare tag that expands against the service's default repo (`lite` → `docker.io/mhoelzl/clm-notebook-processor:lite`). See "Image-override caveats" below |
| `--plantuml-image TEXT` | Docker image for PlantUML workers; same bare-tag shorthand, per service (CLM {version}, #690). See "Image-override caveats" below |
| `--drawio-image TEXT` | Docker image for Draw.io workers; same bare-tag shorthand, per service (CLM {version}, #690). See "Image-override caveats" below |
| `-O, --output-mode [default\|verbose\|quiet\|json]` | Progress output mode. `json` prints one JSON document (the build envelope, see "JSON output and `--report`" below) on stdout instead of the progress display. |
| `--report FILE` | Write the JSON build envelope to `FILE` when the build ends — **whatever the output mode** — so an agent can read a build a human ran with live progress (CLM {version}+, issue #968). Also written for a spec parse/validation failure, a timeout, an abort, and an exception that escapes before any summary. Parent directories are created; stdout and exit codes are unchanged. With `--watch` the file is written once, when the watch session ends, and reflects the initial build. See "JSON output and `--report`" below. |
| `-L, --language [de\|en]` | Generate only one language |
| `--speaker-only` | Generate only the private outputs — `trainer` and `recording`, plus `recording-code-along` where a target opts into it. Skips public outputs (`code-along`, `completed`, `partial`). |
| `--no-html` | Skip HTML generation for every topic, as if each carried `html="no"` in the spec. HTML is the only output format whose generation executes notebooks, so a `--no-html` build needs no Jupyter kernel — intended for the code-export compile CI and other kernel-free environments (CLM {version}). |
| `--no-diagrams` | Skip DrawIO and PlantUML processing entirely: diagram sources are excluded from the build, so no conversion jobs are scheduled and no plantuml/drawio workers are started. Rendered images committed next to the sources (`slides/**/img/`) still ship as ordinary image files. Intended for machines without the diagram binaries, e.g. the code-export compile CI (CLM {version}). |
| `-T, --targets TEXT` | Comma-separated target names from spec |
| `--image-mode [duplicated\|shared]` | Image storage strategy |
| `--image-format [png\|svg]` | Image output format |
| `--inline-images` | Embed images as base64 in notebooks |
| `--http-replay [replay\|once\|new-episodes\|refresh\|disabled]` | HTTP replay record mode for topics with `http-replay="yes"` in the spec. `replay` requires a cassette (strict, CI default); `once` records on first run, replays thereafter (strict on new requests); `new-episodes` replays recorded requests and records any new ones (local default); `refresh` re-records every run; `disabled` bypasses replay. Defaults to `replay` when `CI=true`, else `new-episodes`. Also settable via `CLM_HTTP_REPLAY_MODE`. |
| `--fail-on-error / --no-fail-on-error` | Exit with non-zero status when the build summary reports any cell/notebook error **or a dropped companion voiceover** (a `for_slide` with no matching `slide_id`, since CLM {version}). Defaults to **on** in every `--http-replay` mode (since CLM {version}, issue #1139; previously only under `replay`); `--no-fail-on-error` opts out. Override via `CLM_FAIL_ON_ERROR={1,true,yes,0,false,no}`. Watch mode never exits on errors. See "Exit codes" below. |
| `--fail-on-missing-xref / --no-fail-on-missing-xref` | Exit with non-zero status when a `clm:` cross-reference points at a topic not included in the build (issue #17). Defaults to **on** under `--http-replay=replay` (incl. CI) and **off** under all other replay modes (a missing target is then a warning and the link is dropped). Override via `CLM_FAIL_ON_MISSING_XREF={1,true,yes,0,false,no}`. See `clm info spec-files` → "Cross-references". |
| `--provenance-manifest / --no-provenance-manifest` | Write a `.clm-manifest.<spec>.json` provenance index into each output root, mapping every output file to its source commit and owning section/topic (issue #208 — needed by the per-topic solution-release workflow). **On by default since CLM {version}**; `clm git` excludes it from every distributed repo. Pass `--no-provenance-manifest` to skip it. Always suppressed under `--snapshot` / `--verify-against` (it embeds a timestamp + commit, so it must not enter a byte-reproducibility baseline). |
| `--log-level [DEBUG\|INFO\|WARNING\|ERROR\|CRITICAL]` | What gets *captured*, for the host and (via the effective level) the workers. Defaults to `INFO`; overrides `[logging] log_level` / `CLM_LOGGING__LOG_LEVEL`. This is **not** the console threshold — see "Where the log goes" below. |
| `--verbose-logging` | Echo log messages to the console at `--log-level`. Off by default: the console shows warnings and errors only. |

**Where the log goes (CLM {version}).** The console shows **warnings and
errors only**; everything at `--log-level` and below goes to a rotating log
file (`clm.log`, 10 MB × 3 backups) in the platform log directory —
`%LOCALAPPDATA%\clm\Logs` on Windows, `~/Library/Logs/clm` on macOS,
`~/.local/state/clm/log` on Linux — or under `CLM_LOG_DIR` when that is set.
Pass `--verbose-logging` to echo everything to the console as well.

A stricter `--log-level` still applies to the console: `--log-level=ERROR`
without `--verbose-logging` shows errors only, not warnings. A *more
permissive* one does not — that is what `--verbose-logging` is for.

Before this, `clm build` printed every third-party `DEBUG` record on every
run (`docker.utils.config`, `urllib3.connectionpool`), and `--log-level`
could not suppress them: it sets the level of the `clm` logger, and those
records are not filtered there.

**Image-override caveats.** Since CLM {version} the build caches key on the
effective worker image for all three worker types (#744): switching images
re-renders cached notebooks *and* diagrams without `--ignore-cache`. Two
residual caveats: a **mutable tag** (`:latest`) re-pulled to a new image
does not change the key — pin versioned tags/digests for exact
invalidation; and worker *reuse* is image-blind — a still-running worker
pool from an earlier build keeps its old image, so stop lingering workers
first when switching images.

**Where diagrams render (CLM {version}, #1143).** The Docker converter image
and a local draw.io/PlantUML produce different PNGs for the same source
(tool version, fonts, margins), and those PNGs are written into the source tree
(`img-generated/`). So by default diagrams render in Docker when they can,
while notebooks stay Direct:

| Situation under `auto` | Diagrams render | Warning |
|---|---|---|
| Daemon reachable, image present | Docker | none |
| Daemon reachable, image missing | local tool | yes, with the `docker pull` command |
| Daemon unreachable, or `[docker]` extra missing | local tool | yes, naming the reason |
| Course or output directory is a drive root | local tool | yes, naming the directory |
| Course has no diagrams of that type (except under `--watch`, where one may appear), or `--no-diagrams` | no Docker contact at all | none |
| Every diagram of that type replays from the cache | no container is started, and no local render | none |

Effective mode per diagram type, highest precedence first: `--diagram-mode
direct|docker`; `[worker_management.<type>] execution_mode`; `--diagram-mode
auto`; `--workers`; `[worker_management] diagram_mode` or its env var;
`default_execution_mode = "docker"` (strict); then `auto`. With
`auto_start = false`, `auto` never selects Docker: externally started workers
keep the mode they were started in. The mode is part of the diagram cache key,
so the first build after a mode change re-renders. `auto` decides before the
build starts: a container that then fails to start (a course on a path Docker
cannot mount, a remote `DOCKER_HOST`) is a build error that names `--diagram-mode
direct`, not a fallback. Reproducibility across machines also needs the same
image: the default is the mutable `:latest` tag, and the cache key follows the
tag rather than its content, so pin a versioned tag with `--drawio-image` /
`--plantuml-image` when that matters.

**Reading errors: replayed vs executed (CLM {version}, #860).** Stored
errors/warnings are replayed on cache hits (deliberately — a cached-broken
deck must stay red instead of silently going green), and since CLM
{version} a replayed failure is *labeled*: the live stream shows
`✗ [User Error, cached]` with a provenance line ("this file was NOT
executed in this build"), quiet mode prefixes `ERROR (cached):`, the
summary splits the count (`11 errors (0 from this run's execution, 11
replayed from cache)`), and the JSON report carries per-error/per-warning
`from_cache` plus `error_count_from_execution` / `error_count_from_cache`.
**A `cached` label means the failure was NOT reproduced by this build** —
it persists for its content hash even after the environment is fixed (the
kernel env is not part of the cache key). To re-execute: rebuild with
`--ignore-cache`, or inspect the stored entry with `clm cache explain
<file>`. When a finding is both replayed and freshly reproduced in one
build, it counts as fresh — `0 from this run's execution` is trustworthy.

Examples:

```bash
clm build course.xml
clm build course.xml -w --watch-mode fast
clm build course.xml --workers docker -T students,solutions
clm build course.xml --clear-cache -L en
clm build course.xml --only-sections w03
clm build course.xml --only-sections w03,w04 -w
clm build course.xml --only-sections "Week 03"
```

#### Jinja `{% include %}` in slide source

Before a notebook is converted, its source is expanded as a Jinja
template (this is what makes the `# {{ header(…) }}` title macro work).
Two loaders back `{% include %}`, searched in this order:

1. The bundled per-language template directory inside the `clm` package
   (`src/clm/workers/notebook/templates_<prog_lang>/`) — the source of
   `macros.j2` and friends.
2. The notebook's own **topic siblings** — any non-image file sitting
   next to the slide file in its topic directory (since CLM {version}).

So a deck can render a sibling file verbatim, e.g. show a C++ header
that lives beside it:

````text
// ```cpp
// {% include "add.h" %}
// ```
````

Resolution notes:

- The include target is the sibling's path **relative to the topic
  directory** (forward slashes), matching how the file is shipped to
  the worker — the same set of files an `<include>` splices in are
  also includable this way.
- The bundled package directory is searched **first**, so a sibling can
  never shadow a bundled template: a sibling named `macros.j2` is
  ignored in favor of the shipped macros. Siblings only supply names the
  package does not already provide.
- Binary siblings (anything that is not valid UTF-8) are skipped — they
  cannot be Jinja templates.
- An include with no matching bundled template and no matching sibling
  still fails the build with `TemplateNotFound`, as before.

#### Iterating on a single section

`--only-sections` is a dev-time iteration flag for large courses. It
rebuilds only the selected sections and leaves every other section's
output directory untouched — much faster than a full clean-and-rebuild
on a 20+ week course.

Selector syntax (comma-separated tokens):

- **Bare tokens** try in order: exact `id` match → 1-based index →
  case-insensitive substring match on either the German or English
  section name. First strategy that yields ≥1 match wins.
- **Prefixed tokens** force one strategy: `id:w03`, `idx:3`,
  `name:"Woche 03"`.
- Section indices are 1-based and count **all** sections in declared
  order, including disabled ones — toggling `enabled="false"` does not
  renumber the sections that follow.
- The flag is **repeatable**: `--only-sections w03 --only-sections w04`
  selects both sections, exactly like `--only-sections w03,w04`
  (CLM {version}+; earlier versions silently kept only the last
  occurrence).

Selector errors:

- Empty token or whitespace-only value → error, not silent full build.
- Zero matches → error with a listing of all available sections.
- Ambiguous bare substring (e.g. `"Introduction"` matching two sections)
  → error; disambiguate with a prefixed form.
- A mixed list containing disabled sections → skip each disabled
  section with a warning and build the rest.
- A selection that matches *only* disabled sections → error.

What `--only-sections` does **not** do:

- It does **not** run dir-group processing. Dir-groups produce the
  final shipping state of a course; run a full build when you need
  them.
- It does **not** detect section renames. If you rename a section,
  `--only-sections <new-name>` will warn that the old output directory
  is missing — run a full build once to clean up the stale name.
- It does **not** modify other sections' output directories, the
  top-level course files (README, `pyproject.toml`, etc.), or any git
  metadata.

#### Output-write deduplication and conflict warnings

`clm build` records every output write to a per-build registry keyed
by absolute output path. Two write semantics surface in the build
summary:

- **Identical-content re-writes are deduplicated.** When multiple
  topics produce the same output path with byte-identical content
  (common for `<include>`-shared files and the C# course's repeated
  `NUnitTestRunner.cs`), only the first write touches disk. The
  others are counted as dedups and surfaced as
  `N duplicate output writes deduplicated` in the human summary and
  `output_dedup_count: N` in the JSON summary.
- **Differing-content writes to the same output path are flagged.**
  The build proceeds (last writer wins, preserving previous
  behavior) and emits one warning per conflicting output path
  (category `output_path_conflict`, severity `medium`) naming the
  first and last writers. The JSON summary records each conflict
  under the `output_conflicts` key as
  `{output_path, first_writer, last_writer, first_hash, last_hash,
  conflict_count}`.

Image paths under an `img/` segment are owned by the existing
`ImageRegistry` collision channel (category `image_collision`) and
are skipped by the output-write registry — no double-warning.

Tunable via the `CLM_OUTPUT_DEDUP_HASH_LIMIT_MB` environment
variable (default 50 MB; see `docs/user-guide/configuration.md` →
Performance). Files larger than the limit skip hashing and are
reported as a single `output_large_file_collision_count` summary
value rather than per-event warnings.

#### Git-friendly output writes

Starting in CLM {version}, `clm build` no longer wipes the output
tree at the start of every build. Two mechanisms keep the tree
correct without invalidating git's stat-cache:

- **Hash-aware writes.** Before writing a file, the build checks
  whether the destination already holds byte-identical content. If
  so, the write is skipped — mtime/inode are preserved, and a
  subsequent `git status` over the output tree stays sub-second.
- **Post-build stray-file sweep.** Anything under a build-owned
  root that the build did not write (e.g. orphans from a renamed
  section, a removed topic) is deleted in a sweep after all stages
  complete. The sweep only spares nested `.git/` directories;
  hand-placed auxiliary files (`.gitignore`, `README.md`, editor
  caches) under an output root are treated as stray and removed.

The sweep is skipped automatically under:

- `--clean` — already regenerates the whole tree.
- `--only-sections` — has its own narrower cleanup scope.
- `--watch` — event-driven rebuilds only populate the changed file.
- `--incremental` — incremental users explicitly trust the on-disk
  state, so a sweep would delete files cache replay decided not to
  re-emit.
- After errors whose missing writes cannot be enumerated — a fatal
  abort, a timed-out build, or errors that name no output (course
  loading, cross-reference validation, image-name collisions). The
  registry is incomplete in unknown places, so sweeping could remove
  files from prior successful builds. The build prints an explicit
  "Stale output files were NOT swept..." note in this case, so leftover
  files from previous builds (e.g. notebooks of moved or removed topics)
  are expected and not a clm bug; rerun the build after fixing the
  errors to remove them.

Since CLM {version}, **per-job failures no longer disable the sweep**
(#923). When every recorded error is a failed (or orphaned) job — each
names the output it did not write — the sweep still runs, scoped around
those jobs: the directory holding each failed output is left untouched,
**together with everything below it** (a job may write companion files
beside its output, so the missing writes are not knowable file by file).
Every other stale file is removed as usual — including a failed deck's
previous copy at an *old* location after a move, which regenerates once
the deck builds again — so one failing notebook after a spec restructure
no longer leaves the previous revision's decks duplicated across the
tree. The startup notice says what was kept. A root CLM cannot prove it
owns (see "Output-root ownership") that merely contains such a protected
directory is neither swept nor refused: it stays unowned until a build
sweeps it in full.

`--no-sweep` opts out manually (useful when iterating on a single
section and you don't want orphans from other sections deleted).

If you need the legacy wipe-and-rebuild flow — emergency recovery
from a corrupted output tree, or a script that depends on a clean
build — use `--clean`. Nested `.git/` directories are preserved
across the wipe.

#### Output-root ownership

Several specs may build into the same output-target root — each writes
its own `.clm-manifest.<spec>.json` there, and the sweep and `--clean` only
ever touch the spec's own `<project-slug>-<lang>` course directories. Two
specs may **not** share a course directory: when another spec's manifest
already claims one this build would write, the build stops before writing
anything and names the directory and the other spec. Give the specs
different `<project-slug>`s or `<output-target><path>`s; if the other spec
no longer builds there (renamed or retired), delete its manifest file.
`--allow-unowned-output` does not override this.

Both destructive operations — the sweep and the `--clean` wipe — delete
files CLM did not write, so since {version} they first check that the
output root is CLM's. A root qualifies when it

- was **empty, or did not exist, when the build started**, or
- carries a **provenance manifest** (`.clm-manifest.<spec>.json` of this
  or another spec sharing the root, or a pre-{version} `.clm-manifest.json`)
  from an earlier
  `clm build` (written by default; `--no-provenance-manifest` skips it),
- or — for the sweep only — contains nothing the build did not write,
  in which case there is nothing to delete anyway.

Otherwise the operation is refused: `--clean` fails the build before
deleting anything; the sweep leaves that root untouched and reports it on
stderr. Both name the directory and the remedy.

A refused root also gets **no provenance manifest** — the manifest is the
evidence, so writing it would let the next build delete what this one
declined to touch. Re-running the build therefore refuses again: move the
files out of the way (or empty the directory), point
`<output-target><path>` at a directory CLM owns, or — if the tree really is
CLM's — pass `--allow-unowned-output` once. That run deletes the
unaccounted-for files and writes the manifest, so the tree is marked from
then on. (Combined with `--no-sweep` or `--incremental` it only marks the
tree — there is no sweep to delete anything — so the leftovers go on the
*next* build's sweep instead.) The flag is deliberately its own rather than an extra meaning for
`--clean`, which is the dangerous operation being gated.

#### Split-source build routing

Slide files in split format — `<basename>.de.<ext>` and
`<basename>.en.<ext>`, produced by `clm slides split` — route directly
through the per-language pipeline: a `.de.<ext>` file is built only
for `lang=de` and a `.en.<ext>` file only for `lang=en`. No unify
step, no temporary file. Build output is byte-identical to building
the bilingual companion (same per-cell `lang` filter, same output
paths, same section index — split companions are treated as one
logical slot when numbering notebooks within a section).

The build detects three other shapes per slide family
(`slides_foo.<ext>`, `slides_foo.de.<ext>`, `slides_foo.en.<ext>` all share
a *family*) and the routing rule is:

- **Bilingual only** (`slides_foo.<ext>`, no companions) — fed to both
  DE and EN pipelines exactly as before.
- **Split pair** (`.de.<ext>` + `.en.<ext>`, no bilingual) — each file
  routes to its own per-language pipeline.
- **Dual-format conflict** (bilingual *and* at least one split
  companion present) — build refuses before any worker runs with
  category `split_slide_dual_format`. Resolve by running
  `clm slides unify` to merge or deleting the bilingual companion.
- **Half-pair** (only one of `.de.<ext>` / `.en.<ext>`) — build refuses
  before any worker runs with category `split_slide_half_pair`.
  Add the missing companion.

`clm validate <topic_dir>` (and `clm validate <course-spec>`)
additionally diffs the shared (no-`lang`) cells between a detected
split pair and emits a `pairing` error finding for any divergence —
the failure mode that silently produces different DE and EN output
for what was meant to be language-neutral material.

The sibling `header_de` / `header_en` macros (the split prerequisite)
ship in every language template — `templates_python` and the
cpp/csharp/java/typescript templates — so split decks work across all
supported prog_langs.

#### Snapshot / verify

`--snapshot` and `--verify-against` implement byte-level migration
verification. Use them when you need to confirm that an applied
change produced exactly the same build output as a pre-change
baseline.

Capture a baseline:

```bash
clm build course.xml --snapshot baseline/ --ignore-cache
```

Apply the migration (slide_id rollout, language-split conversion,
mechanical normalize, etc.), then verify:

```bash
clm build course.xml --output-dir out/ --verify-against baseline/ --ignore-cache
```

`--verify-against` exits non-zero if any non-skipped file differs.

**Specs with `<output-targets>`** (e.g. `shared`/`trainer`/`speaker`):
both `--snapshot DIR` and `--output-dir DIR` write each target to
`<DIR>/<target.name>/...` — a spec with `shared`, `trainer`, and
`speaker` targets lays down `<DIR>/shared/...`, `<DIR>/trainer/...`,
`<DIR>/speaker/...`. `--verify-against DIR` then compares each
target's actual `output_root` against the matching `<DIR>/<name>/`
subtree and surfaces diffs prefixed with the target name (e.g.
`trainer/de/a.py`). The verify build picks up the layout
automatically — whether you pass `--output-dir DIR` or rely on the
spec's declared target paths, `--verify-against` walks per-target.
Specs without `<output-targets>` (minimal specs) keep the
single-tree behavior: `--snapshot DIR`, `--output-dir DIR`, and
`--verify-against DIR` all operate on `<DIR>` as one flat tree.

**HTML is skipped by default** because rendered HTML uses live kernel
execution, and any slide whose code path is non-deterministic
(`random.choice(...)`, `print(some_object)` for a class without
`__repr__`, error-and-print stream interleaving) produces different
HTML each run. The `.ipynb`, `.py`, `.png`, and other artifacts are
byte-deterministic post-CLM 1.5; verifying those is what most
migrations actually need.

Two opt-in modes raise the strictness:

- `--include-html` re-enables HTML comparison but normalizes hex
  memory addresses (`<__main__.Foo at 0x2733c2b8ad0>` →
  `<__main__.Foo at 0xADDR>`). Other content diffs still surface.
- `--strict-verify` compares every file raw, with no normalization
  and no skipping. Implies `--include-html`. Useful for
  reproducibility audits where any cross-run variance is suspect.

`--ignore-cache` is recommended on both sides: a stale cache can mask
the very diffs the verify is meant to detect. The cache requires
complete HTTP-cassette coverage for sections that make LLM calls.

#### JSON output and `--report`

`clm build -O json` prints one JSON document — the **build envelope** — on
stdout when the build ends, and `clm build --report FILE` (CLM {version}+,
issue #968) writes the same envelope to `FILE` in *every* output mode, so the
human keeps the live progress display and an agent (or a CI step) reads the
structured result afterwards. Both are produced by the same code path; the
file adds `provenance_manifests`, `spec_file` and `report_written_at`, and it
is the more complete of the two: it is written *after* the worker pool has
stopped, so orphaned jobs found at teardown (`status: "timed_out"`) reach the
file, while stdout — already printed with the summary — cannot be amended.
Diagnostics stay on stderr, and the exit code is exactly what the build
earned (see "Exit codes" below) — including when the report itself could not
be written (reported on stderr, never raised). With `--watch`, the file is
written once when the watch session ends and reflects the initial build only.

```json
{
  "status": "failed",
  "course_name": "Python Basics", "total_files": 42,
  "output_dirs": ["python-basics-de", "python-basics-en"],
  "stages": [{"name": "Notebooks", "stage_num": 1, "total_stages": 3,
              "num_jobs": 40, "num_cached": 30, "completed": 40, "total": 40,
              "cached_completed": 30}],
  "duration_seconds": 71.4, "start_time": "…", "end_time": "…",
  "files_processed": 42, "files_succeeded": 41, "files_failed": 1,
  "errors": [{"error_type": "user", "category": "notebook_execution",
              "severity": "error", "file_path": "slides/…/slides_010.py",
              "message": "NameError: name 'x' is not defined",
              "actionable_guidance": "…", "job_id": 17, "correlation_id": "…",
              "details": {"cell_number": 4, "…": "…"},
              "occurrence_count": 2, "from_cache": false}],
  "warnings": [{"category": "…", "message": "…", "severity": "warning",
                "file_path": "…", "occurrence_count": 1, "from_cache": false}],
  "error_count": 1, "warning_count": 0,
  "error_count_from_execution": 1, "error_count_from_cache": 0,
  "aborted": false, "timed_out": false,
  "flaky_files": [], "rebuild_reasons": {},
  "output_dedup_count": 0, "output_large_file_collision_count": 0,
  "output_conflicts": [],
  "log_directory": "…/clm/Logs", "worker_log_directory": "…/clm/Logs/workers",
  "provenance_manifests": ["…/output/shared/.clm-manifest.course.json"],
  "spec_file": "…/course-specs/python.xml",
  "report_written_at": "2026-09-25T14:03:11+00:00"
}
```

`status` is one of:

| `status` | Meaning |
|---|---|
| `success` | Build finished; no errors |
| `failed` | Build finished with errors (`errors[]`; the exit code depends on `--fail-on-error`) |
| `fatal` | Build finished with at least one fatal error |
| `timed_out` | The job-stall detector / completion cap fired or the worker pool left orphaned jobs (issues #143/#617): the output tree is incomplete; exit 1 regardless of `--fail-on-error` (`timed_out: true`) |
| `aborted` | Stage processing raised (`aborted: true`, one `build_aborted` error) — or, in the report file only, an exception escaped before any summary existed |
| `interrupted` | Report file only: the build was interrupted (Ctrl-C / SIGTERM). Mid-stage the interrupt is also the recorded `build_aborted` error (`aborted: true`); during startup or teardown it is the only entry. A second Ctrl-C exits at once and is recorded as `aborted` with the exit code |
| `validation_failed` | The spec parsed but failed validation: `errors[]` carries one `spec_validation` entry per finding, `spec_file` the path; no build ran |
| `error` | The spec could not be parsed (`error_type: "spec_parsing"`) or `--only-sections` named no section (`error_type: "section_selection"`): `file` and `message`; no build ran |

`error_count_from_execution` / `error_count_from_cache` split the errors by
provenance (issue #860): a cached error was *replayed*, not re-executed —
each entry also carries `from_cache`. `flaky_files` lists decks that passed
only after a retry (issue #330); `rebuild_reasons` is filled under
`--explain-rebuilds`; `provenance_manifests` names the `.clm-manifest.<spec>.json`
files the build wrote (empty when the manifest was suppressed or the build
was not a whole-course build). `clm kernel-triage` consumes the same envelope
from its `-O json` subprocess.

#### Exit codes

`clm build` exits non-zero when the build summary reports any cell or
notebook error, **by default in every `--http-replay` mode** (since CLM
{version}, issue #1139; earlier versions failed by default only under
`--http-replay=replay`). A build that reports errors — for example a
missing Jupyter kernel failing every cell — has written a wrong output
tree, so a script or agent checking `$?` must see the failure. Transient
cell failures are retried and reported as `flaky_files`, not errors, so a
clean local build still exits 0.

| Condition | Exit code |
|---|---|
| Build completed cleanly | `0` |
| `--verify-against` diff (existing behavior, unchanged) | `1` |
| Cell/notebook errors (default, any replay mode) | `1` |
| Cell/notebook errors with `--no-fail-on-error` or `CLM_FAIL_ON_ERROR=0` (any mode) | `0` |
| Dropped companion voiceover (unmatched `for_slide`) — same policy as cell errors | `1` by default, `0` with `--no-fail-on-error` |
| Image filename collisions | non-zero `SystemExit` (existing, unchanged) |
| Second `SIGTERM` while shutting down | `1` (existing, unchanged) |

Precedence for the exit-on-error policy:

1. Explicit `--fail-on-error` or `--no-fail-on-error` on the CLI.
2. `CLM_FAIL_ON_ERROR={1,true,yes,0,false,no}` environment variable.
3. Default: **on** in every replay mode (`replay`, `once`,
   `new-episodes`, `refresh`, `disabled`).

If a CI job or local script needs the legacy exit-0-with-errors
behavior, pass `--no-fail-on-error` or set `CLM_FAIL_ON_ERROR=0`.

Watch mode does **not** exit on cell errors — `clm build --watch`
keeps looping; only one-shot builds drive exit-code policy.

The check fires **before** `--verify-against` comparison, so CI logs
show the cell error as the cause rather than a downstream verification
diff. If both a cell error and a verify diff are present, the cell
error wins.

Since CLM {version}, **dropped companion voiceover** is treated the same
way. When a separated-voiceover companion (`voiceover_*.<ext>`) has a
`for_slide` that matches no `slide_id` in the slide it accompanies, that
narration is dropped from the built output — usually because a `slide_id`
was renamed out from under the companion. The build now reports each drop
as a `voiceover`-category error in the summary (it used to be a bare log
line), so it surfaces in the report and, under `--fail-on-error`, fails the
build. Fix the `for_slide` / `slide_id` mismatch (`clm voiceover inline`
then re-extract, or `clm slides sync`), or pass `--no-fail-on-error` to
tolerate it. `clm validate`'s #162 detectives catch the underlying
divergence earlier (pre-commit), before it reaches a build.

Because a slide is processed once per output target and language, a single
dropped narration would otherwise be reported several times. Since CLM
{version} the build prints each unique error (and warning) **once** in the
live stream and collapses the duplicates in the final summary into one entry
with a `(N times)` suffix; JSON output carries the same multiplicity as an
`occurrence_count` field per error/warning.

#### Kernel execution telemetry and the flake list (CLM {version}+)

Notebook execution retries up to 6 times with a fresh kernel per attempt.
Since CLM {version} every non-clean execution is recorded persistently in
the execution-telemetry database (`--telemetry-db-path`, default
`clm_telemetry.db` next to the cache db): the attempt count, the failure
type per attempt (`cell_execution_error`, `dead_kernel`,
`startup_timeout`, `cell_timeout`, `other`), the failing cell index, and a
classification — `flaky` (passed on a retry), `deterministic` (every
attempt failed identically at the same cell), or `mixed`. Decks that
passed **only after a retry** additionally appear in the build summary as
a "Flaky decks" list (JSON output: `flaky_files`), so kernel flakiness is
observable instead of being silently absorbed by the retry loop. Clean
first-attempt passes are not recorded. See `clm kernel-triage` for acting
on this history.

#### C++ code export (`format="code"`, `prog_lang="cpp"`)

For C++ decks the `code` output format is not a jupytext concatenation (that
would put statements and mid-file `#include`s at namespace scope) but a
**compilable per-deck translation unit** laid out as study material
(since CLM {version}, issue #928; the compile-gate form dates from #333):

- `#include` lines are hoisted to the top and deduplicated.
- **One section function per slide**: a new function opens at every cell
  tagged `slide` or `subslide` (code cells included). Its name is `slide_`
  plus the cell's `section_name="…"` attribute if present, else its
  `slide_id` (`brace-initialization` → `void slide_brace_initialization()`),
  else the section number (`slide_03`). The prefix tells the functions that
  stand for slides apart from the deck's own; `section_name` is the fix for
  a code-derived `slide_id` that reads badly, without touching the id.
  Cells before the first opener form a leading section. Each function
  starts with a banner
  (`std::cout << "== Brace initialization ==\n";`) taken from the section's
  first markdown heading, and a generated `main()` calls the functions in
  order — unless the deck defines its own `main()`.
- **Markdown cells become `//` comment blocks** at their source position:
  above the function while the section has produced no statement yet, inside
  the body afterwards. HTML in a markdown cell is approximated as Markdown
  (`<img>` → `![alt](src)`, `<b>`/`<tt>`/`<li>`/`<br>`, tables, `<div>`
  wrappers dropped; code spans untouched). The deck's `header` /
  `header_de` / `header_en` macro renders as a plain `# Title` line plus
  the author for this format, not as the HTML title slide the notebook
  and HTML outputs get.
- Definitions (functions, classes, templates, concepts, aliases, namespaces,
  `using` directives, other preprocessor lines) go to namespace scope in source
  order. **Statements and variable definitions stay local** to their section
  function. A variable that a *later* section or a namespace-scope definition
  references is **promoted to namespace scope automatically** (the emitter
  scans identifiers; a false positive only costs locality, a miss fails the
  compile gate). A `constinit` variable is always promoted — it needs static
  storage duration. Tag a code cell **`global`** to force it to namespace scope.
- **Bare display expressions** (`i1` on its own line, relying on the
  kernel's auto-display) become `CLM_DISPLAY(i1);`, which prints
  `i1 = 10`; the expression text is the label. A type's own `operator<<`
  is used when it exists. Otherwise standard containers print as `{1, 2, 3}`
  (maps as `{k: v}`), pairs and tuples as `(a, b)`, an optional as its value or
  `nullopt`, and a scoped enum as its underlying value, recursively. Anything
  else prints `<unprintable value>`. The macro comes from the vendored support
  header `clm/display.hpp` (`#include <clm/display.hpp>` at the top of the
  deck), which the generated CMake project copies into `include/` and puts
  on the include path, so students never see the template code behind it.
- **Code-along and partial outputs** are a compilable skeleton: a blanked
  (non-`keep`) cell leaves one TODO marker where its code would have gone —
  `// TODO: define <names>` when the cell defined functions, types or
  variables (at namespace scope for definitions and promoted variables, in
  the section body for statements), `// TODO: <section heading>` otherwise.
  A `keep` cell that uses a name the student has yet to type — defined by
  an earlier blanked cell, by a `completed`/`alt` solution cell the view
  drops, or by another such commented-out cell — is emitted **commented
  out** behind `// depends on code you'll type above — uncomment after`,
  so the skeleton compiles as shipped. Operator overloads are tracked
  through their operand types (every later cell touching the type is
  commented out). Section names and variable promotion are identical to
  the completed output, so the two files line up side by side.
- **A deck with workshops or `global` cells is a file set** (since CLM
  {version}, #928 phase 3), written next to each other in the deck's
  output directory and named after the deck output `<deck>.cpp`:
  - `<deck>.hpp` — `#pragma once`, the deck's hoisted includes (the
    banner's `<iostream>` and `clm/display.hpp` included) and the
    lecture part's **`global`-tagged cells**, in source order; `<deck>.cpp`
    and every workshop file `#include` it. This is how a workshop file
    sees a lecture definition: tag the cell `global`. Definitions that
    are not tagged stay in `<deck>.cpp` next to their narrative.
  - `<deck>_workshop_N.cpp` — one per **workshop block**: a run of
    back-to-back workshop ranges (`workshop-task-1`, `workshop-task-2`…
    sub-slides or mini-workshops that follow each other without an
    `end-workshop` closer or lecture cells in between count as one
    workshop; `N` is the block's 1-based position in the deck). The file
    holds the block's cells under the same section rules — every task
    stays its own section function — and its own generated `main()`
    unless the block defines one. A `global` cell *inside* a workshop
    stays at namespace scope of the workshop file, never in the header.
    The workshop file is the code-along/partial skeleton for that
    workshop; the lecture file is complete in partial output.
  - Workshop boundaries also open sections, so no section function
    straddles two files. Variable promotion looks only at later sections
    of the *same* file — a workshop cannot see a lecture-file variable,
    so promotion cannot help it (tag the cell `global`).
  - A deck with neither workshops nor `global` cells stays a single
    `<deck>.cpp` with its includes at the top.

Every code-output directory also gets generated CMake projects (C++20, or
the course's `<prog-lang standard="23">` since CLM {version} — the same
setting that selects the notebook kernel; see `clm info spec-files`):
a `CMakeLists.txt` at the kind root that adds one subdirectory per module,
and a standalone `CMakeLists.txt` in every module directory with **one
executable target per deck and per workshop file**
(`s01_03_functions`, `s01_03_functions_workshop_1`). Open the kind root as
a CMake project in VS Code, CLion or Visual Studio for the whole course, or
a single module directory on its own (since CLM {version}; before, one
flat project listed every deck). A deck whose code legitimately cannot
compile outside the kernel carries the header marker `// clm: no-compile`
and becomes an `EXCLUDE_FROM_ALL` target, its workshop targets included.
`clm build --no-html` builds the code export without any Jupyter kernel.
An `--only-sections` build regenerates the selected sections' module
projects and the kind-root project, which keeps adding every other
section's module directory that holds a `CMakeLists.txt`; the other
modules' files are left alone. Before CLM {version}, the section cleanup
deleted the selected modules' `CMakeLists.txt` and nothing recreated them,
so the course project no longer configured. The CMake files are written
after every finished build, and skipped only for `--snapshot` /
`--verify-against`.
The header and workshop files are part of the build's output set: they
are listed in the provenance manifest, kept by the stray-file sweep,
cached and replayed together with `<deck>.cpp`.

### `clm kernel-triage` (CLM {version}+)

Re-test kernel-crash workarounds and known-flaky decks against the current
kernel — run it after every kernel/worker-image bump (e.g. xeus-cpp /
CppInterOp upgrades).

```
clm kernel-triage SPEC_FILE [OPTIONS]
```

Collects two candidate sets:

1. **Workarounds** — every topic the spec marks `evaluate="no"` (decks
   disabled because of deterministic kernel crashes).
2. **Known-flaky decks** — every deck with a flake or crash recorded in
   the execution-telemetry database within the lookback window.

It then re-executes them via a real `clm build` subprocess against a
generated triage spec (non-target topics removed, `evaluate="no"` stripped
from the targets, `<output-targets>` dropped) using throwaway output,
cache, and jobs databases — so each deck executes exactly once per
language and no production cache or output tree is touched — while
telemetry is recorded to the real telemetry database. The report states,
per deck, whether the `evaluate="no"` workaround **can be lifted** (passed
cleanly), must be kept (still failing or flaky), and whether known-flaky
decks are still flaky.

| Option | Description |
|--------|-------------|
| `--data-dir PATH` | Course data directory (default: inferred from the spec) |
| `--report-only` | Only list candidates and their telemetry history; execute nothing |
| `--since-days N` | Lookback window for known-flaky decks (default: 90) |
| `--workers {direct,docker}` | Worker mode for the triage build |
| `--notebook-workers N` | Notebook worker count for the triage build |
| `--max-workers N` | Hard cap on effective worker count per type |
| `--notebook-image IMAGE` | Docker image for notebook workers (the kernel under test) |
| `--build-timeout SECONDS` | Timeout for the triage build subprocess (default: 3600) |
| `--keep-build-dir` | Keep the throwaway build directory for inspection |
| `--json` | Output as JSON |

```bash
# After bumping the xeus-cpp worker image:
clm kernel-triage cpp-course.xml --workers docker --notebook-image full

# Just inspect the recorded crash/flake history:
clm kernel-triage cpp-course.xml --report-only
```

### `clm course targets`

List output targets defined in a course spec file.

```
clm course targets SPEC_FILE
```

When a spec declares no `<output-targets>`, this shows the **default
shared/trainer/speaker structure** that `clm build` would write (see
`clm info spec-files`), not a "no targets" placeholder. The `--format=json`
output flags each entry with `"is_default": true` in that case.

### `clm run` (CLM {version}+)

Run a named task sequence declared in the spec's `<tasks>` block (see
`clm info spec-files`). Tasks automate course-specific routines — e.g. a
`pre-release` task that regenerates calendar/outline exports and then builds,
so nothing is forgotten when promoting materials.

```
clm run TASK SPEC_FILE [ARGS]... [OPTIONS]   # run a task
clm run SPEC_FILE                            # list the spec's tasks
```

Extra arguments after the spec file are exposed to the task's steps as
`{args}` (all of them, one argv token each) and `{1}`, `{2}`, …
(individually) — see `clm info spec-files`. A task whose steps reference
these placeholders fails fast when invoked without the corresponding
arguments; arguments a task never references are likewise an error.

| Option | Description |
|--------|-------------|
| `--dry-run` | Print the fully resolved commands without executing anything. |
| `--list` | List the spec's tasks instead of running one (same as omitting TASK). |

Behavior:

- All steps are resolved and validated (placeholders, command existence)
  **before** the first one runs — a typo in step 3 fails fast, not after a
  long build in step 1.
- Each step is echoed as `[i/N] clm <command>` and runs as a subprocess with
  the same Python interpreter and environment as the parent `clm`, inheriting
  the current working directory.
- The first failing step aborts the task; its exit code becomes clm's exit
  code.

```bash
# Iterate while authoring...
clm build course.xml --watch

# ...then run the whole pre-release sequence in one shot:
clm run pre-release course.xml

# Preview what would run:
clm run pre-release course.xml --dry-run

# A task whose steps use {args} / {1}, {2}, ... takes its arguments
# after the spec file:
clm run release-week course.xml "name:Week 09"
```

### `clm export`

Group for the **course-document exports** — commands that turn a course spec
into a document: `outline`, `schedule`, `agenda`, `summary`, `context`, and `agent-guide`.
(The first three replace the former flat `clm outline` / `clm schedule` /
`clm summarize` top-level commands, which were removed.) `agent-guide` is the
odd one out — it documents *CLM itself* for agents rather than a course's
content, and does not share the option vocabulary below.

`outline`, `schedule`, `summary`, and `context` share a common option
vocabulary:

| Option | Description |
|--------|-------------|
| `-L, --language [de\|en]` | Language of the generated document (defaults differ per command). |
| `-o, --output FILE` | Write to FILE (mutually exclusive with `-d`). |
| `-d, --output-dir DIR` | Write to DIR with auto-generated filenames (mutually exclusive with `-o`). |
| `--include-optional` | Include modules marked `optional="true"` (on a `<section>` or `<subsection>`). Off by default. |
| `--include-disabled[=marked\|merge]` | Include sections/subsections marked `enabled="false"`. Off by default (excluded). A bare `--include-disabled` (or `=marked`) tags them `(disabled)` — disabled whole sections are listed after the enabled ones in `outline`/`summary`. `=merge` folds them into the normal course flow, in declared order, with no marker. |

`optional="true"` and `enabled="false"` are **presentation-only** for these
commands — they never change the build, only what appears in the document. An
element that is both optional and disabled needs **both** flags to appear.

Because `--include-disabled` takes an optional value, give the value with `=`
(e.g. `--include-disabled=merge`) and keep `SPEC_FILE` first — a bare
`--include-disabled` placed immediately before the spec path would be parsed as
its value. In the structured outputs (`outline --format json`, `schedule
--format csv`) the disabled state stays recorded (`"disabled": true` /
`disabled` column) even under `=merge`; merge only changes the human-readable
placement and marker.

Split-language decks (`slides_x.de.py` + `slides_x.en.py`) are filtered to the
requested `-L` language across all three commands, so a split pair contributes a
single entry — the same per-language routing the build applies.

#### `clm export outline`

Generate a Markdown (or JSON) outline of a course. Markdown is section
headings + topic/deck titles (titles only). `--format json` additionally gives
each topic a `directory` and a `slides` list of `{file, title}` — the
**section → source-`.py`-deck mapping**, annotated with titles, so you never
have to parse the spec XML to learn which files back a section. (`clm course
decks <spec> --json` returns the same mapping as a flat, build-resolution-
accurate `topics` array.)

```
clm export outline [OPTIONS] SPEC_FILE
```

| Option | Description |
|--------|-------------|
| `-o/-d/-L/--include-optional/--include-disabled` | Shared options (see `clm export` above; `-L` defaults to `en` for stdout/`-o`, both languages for `-d`). |
| `--format [markdown\|json]` | Output format (default: markdown). |
| `--sections-only` | Emit only section headings, omitting per-topic/slide entries within each section. |
| `--weekdays [never\|always]` | Show the `<subsection>` weekday/name groupings as bold labels (Markdown only). `never` (default): flatten every section's decks into plain bullets, so weeks read uniformly whether or not they declare subsections. `always`: group decks under their weekday/name label in every week (including disabled weeks under `--include-disabled`). |

A section may use the optional `<subsection>` layer (see `clm info spec-files`)
to group its decks under a weekday or label (`<section>` = week,
`<subsection>` = day). By default (`--weekdays never`) the outline ignores that
grouping and lists every deck as a flat bullet, so a section reads the same
whether or not it declares subsections. Pass `--weekdays always` to render each
subsection as an indented group instead: a bold weekday/label bullet with the
subsection's decks nested beneath it, after any bare (unscheduled) topics.
Hiding an optional/disabled subsection always hides its topics (they are not
demoted to bare bullets), regardless of `--weekdays`. `--include-disabled`
surfaces disabled subsections (and disabled sections) with a `(disabled)`
marker, reading their decks from disk and appending disabled whole sections
after the enabled ones; `--include-disabled=merge` instead interleaves them in
declared order with no marker. The JSON format always adds a `subsections`
array to each section that uses them (alongside the flat `topics` list) — it
carries the grouping as structured data and is unaffected by `--weekdays`.

Examples:

```bash
clm export outline course.xml
clm export outline course.xml -L de
clm export outline course.xml -d ./docs
clm export outline course.xml --format json
clm export outline course.xml --weekdays always           # group decks by weekday/label
clm export outline course.xml --include-optional
clm export outline course.xml --include-disabled          # roadmap weeks, tagged + appended
clm export outline course.xml --include-disabled=merge     # roadmap weeks folded into the flow
clm export outline course.xml --sections-only
```

#### `clm export schedule`

Export a **day-of-week deck listing** for certification (e.g. AZAV requires a
listing of which weekday each video/slide deck is presented, per week). The
listing is built from the spec's optional `<subsection weekday="...">` layer
(`<section>` = week, `<subsection>` = day; see `clm info spec-files`) resolved
against the decks discovered on disk.

```
clm export schedule [OPTIONS] SPEC_FILE
```

| Option | Description |
|--------|-------------|
| `-L, --language`, `--lang [de\|en]` | Language for deck titles/labels (default: `de`). Titles come from the matching-language `header`/`header_de`/`header_en` macro. |
| `-f, --format [md\|csv]` | Output format (default: `md`). |
| `-o, --output FILE` / `-d, --output-dir DIR` | Write to FILE / to a directory (filename `<course>-schedule-<lang>.<ext>`). |
| `--no-topic` | Omit the Topic column, leaving just day and video/slides — the columns a certification authority needs (applies to both `md` and `csv`). |
| `--include-optional` | Include modules marked `optional="true"` (on a `<section>` or `<subsection>`). |
| `--include-disabled[=marked\|merge]` | Surface disabled subsections/sections (read from disk). Bare/`=marked`: tagged `(disabled)`. `=merge`: no tag (weeks already appear in declared order). The CSV gains a trailing `disabled` column whenever disabled content is included (truthful even under `=merge`). |
| `--data-dir DIR` | Course data directory (contains `slides/`). Default: inferred from the spec location. |

Each listing is **single-language** — run once per language to produce both.
Deck order within a (week, day) is topic document order, then `slides_NNN_`
order within each topic, matching the build.

- **`--format md`** (default): one Markdown table per week, columns
  weekday / video (deck title) / topic (the Topic column is dropped with
  `--no-topic`). The weekday label appears on the first deck row of each day.
  Days are fixed-length by definition, so there are no durations/minutes. Empty
  days render a placeholder row. A subsection that spans several days
  (`weekday="mon,tue"`) renders a single joined label.
- **`--format csv`**: one row per deck, with header
  `week,week_title,weekday,video_title,topic,deck_file` (`topic` dropped with
  `--no-topic`; a trailing `disabled` column is added with `--include-disabled`).
  A multi-day subsection joins its tokens in the `weekday` cell (`mon,tue`,
  quoted by the CSV writer).

Only enabled subsections are listed by default; optional ones require
`--include-optional` and disabled ones `--include-disabled`. An excluded
optional `<section>` keeps its declared week number (so omitting an optional
Week 3 leaves Weeks 1, 2, 4, … rather than renumbering). Bare topics that sit
under no subsection do not appear in the listing (`clm validate` reports them as
an info finding).

Examples:

```bash
clm export schedule course.xml                  # German Markdown to stdout
clm export schedule course.xml -L en            # English listing
clm export schedule course.xml -f csv           # CSV (one row per deck)
clm export schedule course.xml --no-topic       # Day + video/slides only (cert authority)
clm export schedule course.xml --include-optional   # Add optional modules
clm export schedule course.xml --include-disabled   # Show disabled days, tagged
clm export schedule course.xml --include-disabled=merge   # Show disabled days, no tag
clm export schedule course.xml -o schedule.md   # Write to a file
clm export schedule course.xml -d ./docs        # Write into a directory
```

#### `clm export agenda` (CLM {version}+)

Export the **certification agenda with teaching units** (e.g. AZAV: per day a
table `Tag | Thema | Inhalte | Form | UE`, a weekly subtitle and outcome, plus
an overview of the weeks). Built from the spec's agenda layer — `<section>`
weeks with an optional `<agenda>`, `<subsection>` days and `<block units=…
form=…>` time blocks, with `<agenda-targets unit-minutes=…>` on the course;
see `clm info spec-files`. Pure spec data: no topic is resolved on disk, so
it renders planning specs whose material does not exist yet.

```
clm export agenda [OPTIONS] SPEC_FILE
```

| Option | Description |
|--------|-------------|
| `-L, --language`, `--lang [de\|en]` | Language of the agenda (default: `de`). |
| `-f, --format [md\|csv]` | Output format (default: `md`). |
| `-o, --output FILE` / `-d, --output-dir DIR` | Write to FILE / to a directory (filename `<course>-agenda-<lang>.<ext>`). |
| `--include-optional` | Include modules marked `optional="true"` (on a `<section>` or `<subsection>`). |

Agenda weeks are the sections with an `<agenda>` or at least one `<block>`;
disabled content is never listed. A week takes the number its section name
starts with (`Woche 05: …` → 5), else its 1-based position among the agenda
weeks, so skipping a week does not renumber the rest. Days are
numbered 1… within each week (a multi-day subsection takes several numbers,
`1–2`).

- **`--format md`** (default): a header with the total and the unit length;
  an overview table `Woche | Thema | UE` (`Week | Title | Units`) with a
  total row — the title drops a leading `Woche NN:`/`Week NN:` from the
  section name; then per week a heading `<section name> (N UE)`, the
  `<agenda>` subtitle in italics, a table `Tag | Thema | Inhalte | Form | UE`
  (`Day | Block | Contents | Form | Units`) with one row per block and a
  week-total row, and `**Ergebnis:**`/`**Outcome:**` with the outcome. `form`
  is localized (Theorie / Praxis / Theorie/Praxis; Theory / Practice /
  Theory/Practice); `status="planned"`/`"adapt"` blocks carry a marker
  (*(geplant)*, *(anzupassen)*; *(planned)*, *(to adapt)*); a block without
  `units` shows `—`; a day without blocks renders a `—` row with 0 units.
- **`--format csv`**: one row per block, header
  `week,week_title,day,weekday,block,contents,form,units,status,standalone,pace,topics`.
  `form`/`status`/`pace` hold the spec tokens (not localized), `standalone` is
  `true`/`false`, `topics` the block's topic ids separated by spaces.

Word/`.docx` output with a template is not available yet.

Examples:

```bash
clm export agenda course.xml                 # German Markdown to stdout
clm export agenda course.xml -L en           # English agenda
clm export agenda course.xml -f csv          # CSV, one row per block
clm export agenda course.xml -o agenda.md    # Write to a file
clm export agenda course.xml -d ./docs       # Write into a directory
```

### `clm calendar`

Work with a cohort's viewing calendar: validate it, show today's status, or
push it to Google Calendar (see `clm calendar generate` for the file format).

#### `clm calendar generate`

*New in {version}.* Project the course **schedule onto a cohort's real calendar
dates**. Where `export schedule` is course-relative ("Week 3, Tuesday"), a
*calendar* maps the same ordered day-buckets onto actual dates for one cohort,
absorbing that cohort's holidays, delayed start, breaks, and catch-up. The
trainer maintains only a small hand-edited `release/<channel>.calendar.toml`
(see **Cohort calendar file** below); the dates are computed.

```
clm calendar generate [OPTIONS] SPEC_FILE
```

| Option | Description |
|--------|-------------|
| `--channel NAME` | Cohort channel; resolves the calendar file beside the channel's ledger in `<release-channels>`: the first existing of `<channel>.calendar.toml`, `<cohort>.calendar.toml` (the ledger stem minus the stream prefix and `-<lang>` suffix, e.g. `materials-ml-2026-10-de.txt` → `ml-2026-10`), and the channel name minus `-<lang>`; the error lists every path tried. The cohort stem itself (`--channel ml-2026-10`) is accepted too (CLM {version}+, issue #1205). See `clm info calendar`. |
| `--calendar PATH` | Explicit calendar TOML (overrides `--channel`). |
| `-L, --language`, `--lang [de\|en]` | Language for deck titles and weekday labels (default: `de`). |
| `-f, --format [md\|csv\|ics]` | Output format (default: `md`). `ics` is the subscribable student feed. |
| `-o, --output FILE` / `-d, --output-dir DIR` | Write to FILE / to a directory (filename `<course>-calendar-<channel-or-lang>.<ext>`). |
| `--data-dir DIR` | Course data directory. Default: inferred from the spec location. |

- **`md`** — a date-ordered `Date | Content` table; multi-date spans show a date
  range and `insert` days show their label in italics.
- **`csv`** — one row per deck:
  `date,end_date,weekday,kind,label,video_title,topic,deck_file` (`insert` rows
  carry an empty deck triple).
- **`ics`** — one all-day `VEVENT` per assignment, spans using the exclusive-end
  `DTEND` convention, with **stable per-assignment UIDs** so re-exporting an
  updated calendar *updates* events in a subscribed client rather than
  duplicating them.

Projection **errors** (over-full segment, unknown pin/split ref, end overflow)
are printed to stderr and abort the export with a non-zero exit; fix the
calendar (or run `clm calendar check`) first. Warnings (free dates, stray
inserts) are printed but do not block.

```bash
clm calendar generate course.xml --channel jan            # German Markdown
clm calendar generate course.xml --channel jan -f ics     # student .ics feed
clm calendar generate course.xml --calendar c.toml -L en -f csv
clm calendar generate course.xml --channel jan -o jan.ics -f ics
```

##### Cohort calendar file (`release/<channel>.calendar.toml`)

A small, hand-edited TOML file holding only the *deltas* from the ideal plan.
Lives beside the channel's release ledger; it is **not** part of the spec. One
file per cohort, shared by the cohort's streams and language channels (e.g.
`release/ml-2026-10.calendar.toml` for `materials|solutions/2026-10-de|en`).

```toml
start = 2026-03-02              # first teaching date (required)
end   = 2026-06-30              # last allowable teaching date (optional; checked)
pattern = ["mon", "tue", "wed"] # teaching weekdays; default = weekdays the spec uses

holidays = [
  2026-04-06,                                            # a single day
  {from = 2026-05-18, to = 2026-05-29, label = "Break"}, # an inclusive interval
]

# Ordered perturbations of the default 1-bucket-per-teaching-date mapping.
[[adjustments]]
merge = 2026-06-09   # collapse `count` buckets onto one date (catch up)
count = 2

[[adjustments]]
pin  = "control_flow"  # anchor the bucket containing this topic/deck id to a date
date = 2026-04-09

[[adjustments]]
insert = 2026-03-30    # a teaching date with no new video
label  = "Review & Q&A"

[[adjustments]]
split = "long_topic"   # spread a bucket across several dates (slow down)
dates = [2026-03-25, 2026-03-26]
```

A holiday removes a teaching date, so every later bucket slides one date
later automatically. `pin`/`split` reference a bucket by a **stable topic/deck
id** it contains (anchoring the whole day, not the single deck). Pins *segment*
the timeline; when more buckets fall between two pins than there are teaching
dates, the engine never guesses — `clm calendar check` reports the exact
deficit and you resolve it with an explicit `merge`.

#### `clm calendar check`

**Date-free validation** of a calendar against the course schedule. Reports
errors — unknown/ambiguous pin/split refs, over-full segments (with the exact
"merge ≥ N buckets" deficit), content overflowing `end` — and warnings (free
teaching dates before a pin, `insert`/`merge` dates that are not teaching
dates). Exits non-zero if there are errors, so it suits a pre-push hook.

```
clm calendar check [OPTIONS] SPEC_FILE      # --channel/--calendar/--data-dir/--json
```

`--json` (CLM {version}+, issue #966) emits the findings as rows —
`{"ok", "errors", "warnings", "findings": [{"severity", "rule", "anchor",
"dates", "message"}]}` — with a stable `rule` code and an `anchor` naming
the TOML key / adjustment / projected segment the finding attaches to; exit
code unchanged (1 on errors). Rule table and examples: `clm info calendar`.

#### `clm calendar status`

Show **where a cohort is today** relative to the plan — the only now-relative
command. Defaults to the system date; pass `--as-of YYYY-MM-DD` for tests, dated
handouts, or what-if previews. Reports today's assignment (or the next one), its
plan coordinate (e.g. `W4 Tuesday`), the **drift** in days versus the ideal
(no-holiday, no-adjustment) calendar, and an upcoming lookahead.

```
clm calendar status [OPTIONS] SPEC_FILE     # --channel/--calendar/-L/--as-of/--data-dir/--json
```

`--json` (CLM {version}+, issue #966) emits `{"as_of", "language", "state",
"current", "reference", "upcoming", "drift_days", "has_errors", "plan"}` —
`state` ∈ `class-today` / `no-class-today` / `not-started` / `finished` /
`empty`, assignments as rows (dates, `plan_label`, `content`, `decks`,
`bucket_refs`), and `plan` = every projected assignment. Shape: `clm info
calendar`.

#### `clm calendar push`

*New in {version}.* **Mirror the cohort's calendar into a Google calendar.**
Students subscribe to that one shared calendar; unlike a subscribed `.ics`
URL, pushed changes propagate within minutes. Requires the `[gcal]` extra
(`pip install "coding-academy-lecture-manager[gcal]"`).

```
clm calendar push [OPTIONS] SPEC_FILE
```

| Option | Meaning |
|---|---|
| `--channel NAME` / `--calendar PATH` | Locate the cohort calendar TOML (as in `clm calendar generate`). |
| `--calendar-id ID` | Target Google calendar id. Default: `calendar_id` from the TOML's `[google]` table. |
| `--credentials PATH` | Google credentials JSON (env: `CLM_GOOGLE_CREDENTIALS`). Either an OAuth "Desktop app" client — a browser consent flow runs once, then the token is cached — or a service-account key for a service account the calendar is shared with ("Make changes to events"). |
| `-L, --language` | Language for event titles (default `de`). |
| `--dry-run` | Print the insert/update/delete plan; change nothing. |
| `--json` | Emit the plan as one JSON document (`inserts` / `updates` / `deletes` rows with each event's `uid`, dates and `summary`, plus `totals`) — with `--dry-run` before anything touches Google Calendar, otherwise the plan that was applied (CLM {version}+, issue #966). Diagnostics stay on stderr. |
| `--data-dir DIR` | Course data directory (as elsewhere). |

The push only ever touches **CLM-managed events**: every event it creates is
tagged (via private extended properties) with the cohort namespace and the
same stable per-assignment UID the `.ics` export uses. Re-pushing after a
schedule change therefore updates events in place, deletes events whose
assignment disappeared, and never touches other events in the same calendar.
Events are all-day and marked free (transparent).

The optional `[google]` table in the cohort calendar TOML holds the target:

```toml
[google]
calendar_id = "abc123…@group.calendar.google.com"
```

A projection error (see `clm calendar check`) blocks the push.

```bash
clm calendar check  course.xml --channel jan
clm calendar status course.xml --channel jan -L en
clm calendar status course.xml --channel jan --as-of 2026-05-06
clm calendar push   course.xml --channel jan --dry-run
clm calendar push   course.xml --channel jan --credentials oauth-client.json
clm calendar check  course.xml --channel jan --json                 # findings as rows
clm calendar status course.xml --channel jan --as-of 2026-05-06 --json
clm calendar push   course.xml --channel jan --dry-run --json       # the plan, nothing pushed
```

### `clm course resolve-topic`

*Removed in CLM 1.8: the flat alias `clm resolve-topic` no longer exists — use this group-qualified form.*

Resolve a topic ID to its filesystem path.

```
clm course resolve-topic [OPTIONS] TOPIC_ID
```

| Option | Description |
|--------|-------------|
| `--course-spec FILE` | Scope resolution to topics in this course spec |
| `--data-dir DIR` | Course data directory (contains slides/) |
| `--module NAME` | Restrict resolution to topics in the named module directory (e.g., `module_545_ml_azav_cohort_2026_04`). Use this when a topic ID exists in multiple modules — for example, a frozen-cohort archive that shares topic IDs with the live module. |
| `--json` | Output as JSON |

Examples:

```bash
clm course resolve-topic what_is_ml
clm course resolve-topic "decorators*"
clm course resolve-topic intro --course-spec course-specs/python.xml
clm course resolve-topic intro --module module_545_ml_azav_cohort_2026_04
```

### `clm course decks`

List the deck files a course spec actually pulls in — its "shipping set".

```
clm course decks [OPTIONS] [SPEC_FILE]
```

Resolution mirrors the build exactly, which is the point of the command: a
`<topic>` resolves to a topic **directory** and CLM builds **every**
`slides_*.<ext>` in it. The directory name often differs from the deck filenames
(e.g. topic `properties` → `slides_properties.py` **and**
`slides_property_setters.py`), so a deck-filename-stem heuristic silently misses
decks. Module-bound `<topic>`/`<section>` references resolve in their module;
unbound topic IDs that match multiple modules are first-occurrence-wins (matching
the build), and the shadowed matches are reported in `--json` output.

Plain output is one deck path per line. `--json` emits a **flat** `topics`
array (**not** grouped by section): each entry pairs a `section` *string field*
with that topic's `resolved_module` and `slide_files` — the
**section → source-`.py`-deck mapping** in one call, so there is no need to
parse the spec XML or grep `slides/` to learn which files back each section.
Top-level keys are `spec`, `slides_dir`, `lang`, `deck_count`, `decks`,
`topics`, `unresolved` — there is **no** `sections` key, and `section` is a
string field on each topic, not a grouping key. For the same mapping already
nested as `sections[].topics[]` and annotated with deck titles, use
`clm export outline <spec> --format json`.

| Option | Description |
|--------|-------------|
| `--all-specs DIR` | Resolve the union shipping set across every `*.xml` spec in `DIR`, annotating each deck with the spec(s) that reference it. Mutually exclusive with `SPEC_FILE`. |
| `--lang de\|en\|both` | Keep only decks serving this language. Bilingual decks (no `.de`/`.en` tag) serve both, so they always survive the filter; split halves are kept only for their own language. Default: `both`. |
| `--data-dir DIR` | Course data directory (contains `slides/`). Default: inferred from the spec file (its grandparent). |
| `--json` | Output as JSON: a **flat** `topics` array (not grouped by section) — each entry is `{topic_id, section, resolved_module, slide_files, shadowed, …}` with `section` as a plain string field. Top-level keys: `spec`, `slides_dir`, `lang`, `deck_count`, `decks`, `topics`, `unresolved` (no `sections` key). For the section-grouped shape use `clm export outline --format json`. |

Topic references that resolve to no directory on disk are reported as a warning
(stderr) but do not fail the command.

Examples:

```bash
clm course decks course-specs/python.xml
clm course decks course-specs/python.xml --lang de --json
clm course decks --all-specs course-specs/
```

### `clm slides referenced-by`

Reverse of `clm course decks`: show which spec(s)/topic(s) pull a given deck into
their shipping set. A deck reachable from no spec is reported as `unreferenced` —
useful for spotting orphaned or superseded decks before a corpus-wide change.

```
clm slides referenced-by [OPTIONS] DECK
```

| Option | Description |
|--------|-------------|
| `--specs-dir DIR` | Directory of `*.xml` specs to search. Default: `<course-root>/course-specs/`. |
| `--data-dir DIR` | Course data directory (contains `slides/`). Default: inferred from the deck path (its `slides/` ancestor). |
| `--json` | Output as JSON. |

Examples:

```bash
clm slides referenced-by slides/module_x/topic_y/slides_intro.py
clm slides referenced-by slides_intro.py --specs-dir course-specs/
```

### `clm course orphans`

*Added in CLM {version}.*

The inverse of `clm course decks`: scan **every** spec in a course and report the
decks on disk that *no* spec pulls in, grouped by likely intent — so you can
archive the dead ones without deleting intentional alternates. Also surfaces
(and optionally removes) gitignored `.ipynb_checkpoints/` cache cruft.

```
clm course orphans [OPTIONS] SPECS...
```

`SPECS` is one or more directories of course spec `*.xml` files and/or
individual `.xml` spec files. Orphans are computed against the **union** of
every spec given (a deck unreferenced by one spec may be pulled in by another).
If a course keeps live-but-not-shipping specs in a sibling folder (e.g. drafts
in `course-specs.planning/`), pass it too: a topic used only by a draft is
otherwise reported as an orphan. The on-disk walk is extension-complete (`.py` / `.cpp` /
`.cs` / …), so a non-Python orphan is not silently missed. Decks parked under
underscore-prefixed dirs (`slides/_archive/`, …) are excluded — they are
deliberately retired (invisible to discovery, issue #318), not forgotten.

| Option | Description |
|--------|-------------|
| `--slides-dir DIR` | The course's `slides/` directory. Default: `slides/` next to the first `SPECS` directory (or next to the first spec file's directory). |
| `--data-dir DIR` | Course data directory (contains `slides/`); alternative to `--slides-dir`. |
| `--kind superseded\|alternate\|unknown` | Show only orphans of this intent. |
| `--clean-checkpoints` | Delete the `.ipynb_checkpoints/` directories found (regenerable cache cruft). |
| `--json` | Emit a JSON report (`by_kind` counts + per-orphan `kind`/`reason`, plus `checkpoints`, and the `spec_sources` / `spec_files` considered). |

Intent buckets (the distinction matters — blindly archiving a `_part1..5` series
would delete real content):

| Bucket | Markers | Meaning |
|---|---|---|
| `superseded` | `_old` / `_oldN` / `_bak` / `_backup` / `_orig` / `_deprecated` / `_copy` / `_vN` / trailing `_N` | usually safe to archive |
| `alternate` | `_partN` / `_short` / `_long` | probably intentional content — do **not** blindly archive |
| `unknown` | no recognizable marker | review before acting |

The exit code is always `0` — this is a report. Examples:

```bash
clm course orphans course-specs/                                 # full orphan report
clm course orphans course-specs/ course-specs.planning/          # drafts keep their topics alive
clm course orphans course-specs/ --kind superseded               # just the archivable ones
clm course orphans course-specs/ --clean-checkpoints             # report + delete checkpoint cruft
clm course orphans course-specs/ --slides-dir ../other/slides --json
```

### `clm course renumber`

*Added in CLM {version}.*

Renumber `topic_NNN_<suffix>` directories so their ordinal prefixes ascend in
the course spec's topic order — **without losing any cached build state**. The
ordinal is a sort key only (topic identity is the suffix), so specs,
cross-references (`clm:<id>`), output paths, and sync ledgers are all
untouched by construction; the command rewrites the input-path lookup columns
of `clm_cache.db` in the same run, so the next build replays every cached
result and executed notebook instead of re-executing.

```
clm course renumber [OPTIONS] [MODULE]
```

`MODULE` restricts the renumber to one module directory (e.g.
`module_550_ml_azav`); without it, every module the spec references is
renumbered. Directory moves go through `git mv` when the tree is a git work
tree (history-preserving; sidecars like `.clm/` ledgers and `cassettes/` ride
along with the physical rename).

| Option | Description |
|--------|-------------|
| `--spec FILE` | **Required.** Course spec whose topic order defines the numbering. |
| `--data-dir DIR` | Course data directory (contains `slides/`). Default: inferred from `--spec`. |
| `--start N` | First ordinal (default `10`). |
| `--step K` | Ordinal increment (default `10` — leaves gaps for future inserts). |
| `--width W` | Zero-pad width. Default: preserve the module's widest existing ordinal. |
| `--report-only` / `--dry-run` | Print the full change set — renames, skips, and dry-run cache-row counts — without touching anything. |
| `--json` | Emit a JSON report (`modules[].renames/unchanged/skipped`, `missing_topics`, `cache`). |
| `--no-cache-migrate` | Skip the `clm_cache.db` rewrite (moved topics re-execute once on the next build). |
| `--force` | Proceed even when the jobs database shows pending/processing jobs. |

Safety guards (the command fails closed, exit `2`, without touching anything):

- Only canonical `topic_<digits>_<suffix>` names are renamed. A non-canonical
  name (e.g. `topic_extras_bonus`) would silently **change its topic id** if
  renumbered — such topics are skipped and listed in the report.
- Entries on disk that the spec does not reference (orphans) are never touched;
  a planned name colliding with one aborts the run.
- Ambiguous topic resolution (same id in several modules without a `module=`
  binding) aborts — fix the ambiguity first.
- A build that appears active (pending/processing jobs) aborts unless
  `--force` is given.
- Spec-referenced topics missing from the slides tree are reported (the
  renumber never silently covers less than the spec).

The report names the spec that defined the order; in repos where several specs
reference the same module, pick the spec whose order should win (build outputs
are unaffected either way — output ordering is per-spec, not per-directory).

Examples:

```bash
clm course renumber module_550_ml_azav --spec course-specs/ml.xml --report-only
clm course renumber module_550_ml_azav --spec course-specs/ml.xml
clm course renumber --spec course-specs/ml.xml --start 10 --step 10 --json
```

### `clm course migrate-generated-images`

Move committed DrawIO/PlantUML renders from `<topic>/img/` into the
build-owned `<topic>/img-generated/` sibling (the #664 layout, CLM {version}).

```
clm course migrate-generated-images [ROOT] [--dry-run]
```

`ROOT` is a course root, a slides directory, or any subtree (default: the
current directory); the command is spec-free and covers every topic below it.
It derives the generated set exactly the way the build does — a diagram source
at `<topic>/{drawio,pu}/<stem>` renders to the sanitized
`<topic>/img/<stem>.{png,svg}` — moves those files, and reports each move.
Hand-authored files in `img/` are never touched; slide references
(`img/x.png`) are output-relative and are **not** rewritten (both directories
collapse to the output's `img/`), so a correct migration produces a
byte-identical output tree.

Idempotent: re-running is safe. A byte-identical duplicate in both locations
drops the legacy copy; diverging copies are reported as a **conflict**, left
untouched, and exit 1 — resolve by hand and re-run. `--dry-run` previews and
uses the same exit codes (1 = conflicts exist), so it is CI-able.

After migrating, commit the moves. Unmigrated repos keep building exactly as
before: a committed legacy render keeps `img/` as its render target until it
is moved.

### `clm course gate`

Run the mechanical conversion passes over a course and report **readiness** —
how much of a corpus is cleared by tooling versus how much still needs a human.
Built for bringing a course up to a stricter validator (e.g. the 1.8 `slide_id`
gate) without hand-driving the passes one at a time.

```
clm course gate [OPTIONS] TARGET
```

`TARGET` is a course spec `.xml` (validates and fixes its shipping set) or a
slides directory. The gate runs the mechanical passes — `tag_migration`,
`workshop_tags`, `interleaving`, and content-derived `slide_id` minting — then
splits the remaining work into:

- **mechanical** — what the passes changed (or, in a dry run, *would* change);
- **needs-author** — what the normalizer **refused** to touch because a safe
  automatic fix doesn't exist: a `slide_id` with no derivable heading (hard
  refusal), a DE/EN pair whose code diverged too far to auto-interleave
  (`similarity_failure`), or a DE/EN cell-count mismatch (a missing translation).

| Option | Description |
|--------|-------------|
| `--apply` | Write the mechanical fixes and re-validate, reporting the residual. Without it, the gate is a **dry run**: it reports what *would* change and touches nothing on disk. |
| `--operations LIST` | Comma-separated passes to run (default: `tag_migration,workshop_tags,interleaving,slide_ids`). Valid names: `tag_migration`, `workshop_tags`, `interleaving`, `slide_ids`. |
| `--data-dir DIR` | Course data directory (contains `slides/`). Default: inferred from the target. |
| `--json` | Output as JSON (baseline rollup, mechanical change counts, the needs-author list, and the post-apply residual rollup). |

**Exit code:** non-zero when author work remains, or — after `--apply` — when a
residual error remains; zero when the course is mechanically clean (no author
work). This makes `clm course gate <spec>` usable as a conversion gate in CI:
a dry run that exits 0 means `--apply` will fully clear the corpus.

Examples:

```bash
clm course gate course-specs/python.xml            # dry-run readiness report
clm course gate course-specs/python.xml --apply    # fix mechanically + re-validate
clm course gate slides/module_100/ --apply
clm course gate course-specs/python.xml --json
```

### `clm slides search`

*Removed in CLM 1.8: the flat alias `clm search-slides` no longer exists — use this group-qualified form.*

Fuzzy search across topic names and slide file titles.

```
clm slides search [OPTIONS] QUERY
```

| Option | Description |
|--------|-------------|
| `--course-spec FILE` | Limit search to topics in this course spec |
| `--data-dir DIR` | Course data directory (contains slides/) |
| `--language [de\|en]` | Search titles in this language only |
| `--max-results N` | Maximum results to return (default: 10) |

Examples:

```bash
clm slides search decorators
clm slides search "RAG introduction" --language en
clm slides search lists --course-spec course-specs/python.xml
```

### `clm validate` (spec mode)

`clm validate` is one unified command that validates **either** a course
specification **or** slide files, dispatching on the input type: an `.xml`
file → spec validation (this section); a `.py` file or a directory → slide
validation (see *`clm validate` (slides mode)* below). Override the inference
with `--kind`.

*Removed in CLM 1.8: the flat aliases `clm validate-spec` and
`clm validate-slides` no longer exist — both are folded into this single
`clm validate` command.*

Validate a course specification XML file for consistency.

```
clm validate [OPTIONS] SPEC_FILE
```

Checks that all referenced topic IDs resolve to exactly one existing
topic directory, that there are no duplicate topic references, and
that referenced dir-group paths exist.

Two spec-structure checks added in CLM {version} (both **warnings**):

- **`unknown_element`** — always on: an element the spec parser does not read,
  anywhere in the spec, named by its path (e.g.
  `course/sections/section[3]/topics/subsecton`). The parser skips such an
  element with everything inside it, so a typo or a misplaced element would
  otherwise drop its `<topic>`s from the build silently. Only the outermost
  unknown element is reported. Unknown attributes on the agenda elements
  `<block>`, `<agenda>`, `<agenda-targets>` and on `<prog-lang>` are
  `unknown_attribute` warnings.
- **Agenda rules** — only when the spec uses `<block>` (see `clm info
  spec-files`, *`<block>` — agenda time blocks*): `agenda_block_without_units`,
  `agenda_unblocked_topic` (a bare `<topic>` in a subsection that has blocks),
  and, against the `<agenda-targets>` that are set, `agenda_day_units`,
  `agenda_week_units`, `agenda_total_units`. The unit checks count what `clm
  export agenda` lists by default (enabled, not optional).

> **Structure-OK is not decks-clean.** By default `clm validate <spec.xml>`
> validates only the spec *structure* (topic resolution, duplicates, dir-group
> paths) — it does **not** check the slide content of the decks the spec pulls
> in. So a passing spec validation does not mean the decks are free of
> missing-`slide_id` / adjacency / pairing errors. Use `--deep` to validate
> both.

| Option | Description |
|--------|-------------|
| `--kind [slides\|spec]` | Force a validator instead of inferring from the path (`.xml` → spec, `.py`/directory → slides). `--kind=spec` requires an `.xml` file. |
| `--data-dir DIR` | Course data directory (contains slides/) |
| `--json` | Output as JSON |
| `--include-disabled` | Also validate sections marked `enabled="false"`; each finding from a disabled section has `(disabled)` appended to its message (default: disabled sections are skipped) |
| `--check-workdays` | Warn (`missing_workday`) when a section that uses the day-of-week `<subsection>` layer leaves a Mon–Fri workday uncovered. Off by default (most courses do not fill all five days). Spec-only. |
| `--deep` | After structure validation, run the full slide validator on **every deck the spec pulls in** (its shipping set) and report both. Exits non-zero on a structure error or a deck-content error (`--fail-on` governs the deck-content threshold). Resolves decks with the same build-faithful semantics as `clm course decks`. |
| `--summary` | Roll the deck-content findings up into a category/kind histogram with per-deck counts instead of a flat list (intended for corpus-scale validates that emit thousands of findings). On a spec, `--summary` implies `--deep`. |
| `--checks LIST`, `--fail-on [error\|warning]` | Slides-validator options (see slides mode); valid on a spec only together with `--deep`, where they apply to the deck-content pass. |

The `--summary` rollup has three axes: **by category** (`format`/`pairing`/`tags`
× severity — the validator's own categories, exact), **by kind** (a finer,
heuristic bucket derived from the message: `missing-slide_id`, `adjacency`,
`count-mismatch`, `start-completed`, `malformed-marker`, … with an `other`
fallback), and **by deck** (the decks with the most findings first).

Examples:

```bash
clm validate course-specs/python-basics.xml
clm validate course-specs/ml-azav.xml --json
clm validate course-specs/ml-azav.xml --include-disabled
clm validate course-specs/python.xml --deep              # structure + deck content
clm validate course-specs/python.xml --summary           # deep, rolled up
clm validate course-specs/python.xml --deep --fail-on warning
```

### `clm course sync-includes`

Materialize `<include>` declarations from a course spec onto the
filesystem. The build pipeline splices includes virtually, so `clm build`
never needs this command; it exists for *local* notebook execution
(VS Code, `jupyter lab`), where Python's import system requires the
included package to physically sit next to the slide file.

```
clm course sync-includes [OPTIONS] SPEC_FILE
```

For each topic that declares (or inherits) one or more `<include>`
elements, the command creates the materialization under
`<topic-dir>/<as>`. A small JSON ledger at `<topic-dir>/.clm-include`
records exactly which paths the command created, so `--remove` can
delete only those paths — untracked files in the topic dir are never
touched.

| Option | Description |
|--------|-------------|
| `--data-dir DIR` | Course data directory (contains `slides/` and include sources). Default: inferred from the spec file location. |
| `--mode [copy\|symlink\|hardlink]` | How to materialize each include (default: `copy`). `copy` is the most portable. `symlink` is faster and avoids drift but requires admin or Developer Mode on Windows — falls back to `copy` per-include on `OSError`. `hardlink` is per-file and filesystem-local; falls back to per-file `copy` when the filesystem refuses (e.g., cross-device). |
| `--remove` | Delete previously-synced materializations. Only paths recorded in each topic's `.clm-include` ledger are removed; untracked files are left in place. Ledger entries are validated before anything is deleted: an entry that is absolute, contains `..`, names the topic directory itself, or resolves through a symlink outside the topic refuses the whole run (exit 1, ledger kept, nothing deleted). |
| `--print-gitignore` | Print suggested `.gitignore` patterns for every declared `<include>` (and the `.clm-include` ledger) to stdout, then exit. The command never writes `.gitignore` files itself — paste the output into your course-root `.gitignore` once. Idempotent; safe to redirect with `>> .gitignore`. Cannot be combined with `--remove`. |
| `--dry-run` | Print what would happen without modifying the filesystem. |

Behavior notes:

- **Default mode is `copy`** because it works without any platform setup
  and survives moving topic directories between machines. Switch to
  `--mode=symlink` for an in-place workflow that always reflects edits
  to the canonical source.
- **Switching modes is supported.** Re-running with a different
  `--mode` deletes the previous materialization at each target and
  recreates it.
- **Untracked targets are protected.** If `<topic-dir>/<as>` already
  exists and was not created by `sync-includes` (no matching ledger
  entry), the command leaves it untouched and emits a `shadowed`
  warning — mirroring the build-time "local file wins" rule.
- **Required vs optional sources.** A missing source on an
  `optional="true"` include is silently skipped; a missing required
  source emits a warning and the command exits with status 1 after
  processing the rest of the spec.
- **Unresolved topics are skipped.** If a topic that declares includes
  fails to resolve to exactly one directory under `slides/`, its
  includes are skipped with a warning pointing at
  `clm validate` for diagnosis.

Examples:

```bash
clm course sync-includes course-specs/ml-azav.xml
clm course sync-includes course-specs/ml-azav.xml --mode=symlink
clm course sync-includes course-specs/ml-azav.xml --remove
clm course sync-includes course-specs/ml-azav.xml --print-gitignore >> .gitignore
clm course sync-includes course-specs/ml-azav.xml --dry-run
clm course sync-includes course-specs/ml-azav.xml --data-dir /path/to/course
```

### `clm query affected-specs` (CLM {version}+)

Map changed file paths to the course specs whose builds they can influence.
First member of the **`clm query`** group: read-only introspection commands
for scripting — queries never modify anything and are always safe to call
from CI. Built for change-driven CI matrices: feed it
`git diff --name-only` output and build only the affected courses.

```
clm query affected-specs [OPTIONS] [PATHS]...
```

Every spec in `--spec-dir` is resolved once with the same rules the build
uses; each input path is attributed to the specs that claim it:

- **Topic directories** (resolved by suffix match + section/topic `module=`
  bindings) claim their whole subtree — slides, `img/`, loose data files.
- **Single-file topics** additionally claim the sibling files their content
  references (images, imported module files), mirroring the build's file
  map — this is how a shared header next to several decks is owned by every
  course that builds one of them.
- **`<include source=...>`** and **`<dir-group path=...>`** claim their
  course-root-relative sources; JupyterLite wheels/environment files,
  output-target paths, and release-channel paths/ledgers map to their
  owning spec.
- Each spec file claims itself, so editing one spec affects only that course.

The mapping **fails open**: a build-relevant path that no spec claims (Jinja
macros, shared toplevel dirs, unattributable content in the spec dir, ...)
sets `"all": true` and lists **every** spec, so a CI matrix built from the
output never silently skips a course. Only clearly build-irrelevant paths
(`.github/`, `.git*`, top-level `*.md` docs, `LICENSE`) and content invisible
to every build (topics no spec references, underscore-prefixed `_archive`
dirs under `slides/`) affect nothing. A spec that fails to parse is reported
on stderr and conservatively marked affected by every build-relevant change.

The exit code is always 0 — an empty result is data, not an error.

| Option | Description |
|--------|-------------|
| `--spec-dir DIR` | Directory containing the course spec `*.xml` files (default: `course-specs`). |
| `--course-root DIR` | Course root that input paths are relative to (default: parent of `--spec-dir`). |
| `--stdin` | Read additional newline-separated paths from stdin (combinable with `PATHS` arguments). |
| `--json` | Emit a JSON report for scripting. |

JSON shape (`specs` lists every spec when `all` is true, so a consumer can
feed it into a build matrix without branching; `paths` carries the per-path
verdict with status `claimed` / `ignored` / `unreferenced` / `unknown`):

```json
{
  "specs": ["cpp-for-programmers", "cpp-hs"],
  "all": false,
  "paths": [
    {"path": "slides/module_240_generics/type_name.hpp",
     "status": "claimed",
     "specs": ["cpp-for-programmers", "cpp-hs"]}
  ]
}
```

Examples:

```bash
clm query affected-specs slides/module_240_generics/type_name.hpp
git diff --name-only $BEFORE $HEAD | clm query affected-specs --spec-dir course-specs --stdin --json
clm query affected-specs --stdin --json < changed-files.txt
```

### `clm validate` (slides mode)

`clm validate slides/` (or `clm validate slides_foo.<ext>`) dispatches
to slide validation when the argument is a `.py` file or directory.

*Removed in CLM 1.8: the flat alias `clm validate-slides` no longer exists — use this group-qualified form.*

Validate slide files for format, tag, and pairing correctness. Runs deterministic
checks and extracts structured review material for content-quality checks.

```
clm validate [OPTIONS] PATH
```

| Option | Description |
|--------|-------------|
| `--kind [slides\|spec]` | Force a validator instead of inferring from the path (`.xml` → spec, `.py`/directory → slides). |
| `--checks TEXT` | Comma-separated checks: `format`, `pairing`, `tags`, `code_export` (`.cpp` decks only), `code_quality`, `voiceover`, `completeness` (CLI default: all deterministic) |
| `--quick` | Fast syntax-only check (format + tags + slide_ids). Useful for PostToolUse hooks |
| `--json` | Output as JSON |
| `--data-dir DIR` | Course data directory (contains slides/) |
| `--fail-on {error,warning}` | (since CLM {version}) Exit non-zero when findings reach this severity. Unset: legacy behavior (human output fails on errors; JSON exits 0). `error`: fail on errors in either mode. `warning`: fail on errors **or** warnings — the pre-commit-gate setting, so the cross-file `slide_id` / voiceover `for_slide` parity warnings block a commit. |
| `--summary` | (since CLM {version}) Roll findings up into a category/kind histogram with per-deck counts instead of a flat list — for corpus-scale validates that would otherwise print thousands of lines. |
| `--shipping-only` | (since CLM {version}) Directory only: restrict the walk to decks reachable from course specs (the shipping set), skipping archived / unreferenced decks so they don't drown the signal. |
| `--specs-dir DIR` | For `--shipping-only`: directory of `*.xml` specs to resolve the shipping set from. Default: `<course-root>/course-specs/`. |

`PATH` can be a single slide file, a topic directory, or a course spec XML file.

> `--shipping-only` resolves the shipping set with the same build-faithful logic
> as `clm course decks`, and filters that resolved deck list to the decks under
> `PATH` — so it correctly includes non-`.py` decks (`.cs`, `.cpp`) that the
> plain directory walk currently misses.

Since CLM {version}, `clm validate slides/ --fail-on warning` is the
pre-commit gate: by default the `pairing` warnings (missing/divergent
`slide_id`, tag-parity asymmetry, the cross-file `slide_id` / voiceover
`for_slide` parity detectives) surface but exit 0, so a naive
`clm validate && git commit` lets them through. `--fail-on warning`
escalates the exit code so a hook fails on them; it governs the exit code
with `--json` too (without `--fail-on`, JSON mode always exits 0 for
backward compatibility).

Since CLM {version}, the **`voiceover` coverage check is opt-in** (issue #176).
Voiceover is now optional per deck, so the check — which reports a gap for every
slide / nontrivial code cell that lacks a voiceover cell — is **never** part of a
default, "all", or "review" bundle. It runs **only** when you name it explicitly:
`--checks voiceover` (or include it in a longer list). This applies everywhere:
the CLI default was already deterministic-only, and the MCP `validate_slides`
tool / the `validate_file`/`validate_directory`/`validate_course` library
functions now exclude `voiceover` from their `checks=None` default too. The other
review checks (`code_quality`, `completeness`) still run by default.

Since CLM {version}, a deck that **is** meant to be fully narrated can opt back
in **per deck** (issue #178) with a header directive comment — any line before
the first cell marker:

```python
# clm: voiceover-coverage
```

(`// clm: voiceover-coverage` in a `//`-comment-token deck, e.g. `.cs`/`.cpp`.)
A default validate run (CLI without `--checks`, MCP / library `checks=None`)
then includes the `voiceover` coverage check **for that deck only**, so a
missing narration cell on a narrated deck is caught automatically while
voiceover-less decks stay silent. An explicit `--checks` / `checks=[…]` list is
always honored verbatim — the marker neither adds nor removes checks there.
Use the marker (not a has-any-voiceover heuristic) so a deck mid-authoring
isn't prematurely flooded with gap findings.

The `pairing` check group covers DE/EN cell count, tag consistency,
adjacency, and — since CLM {version} — **`slide_id` metadata**:

| Finding | Severity | Notes |
|---------|----------|-------|
| `slide`/`subslide` cell missing `slide_id` | `error` | An `error` since CLM 1.8 (was a `warning` through 1.7). Suggested fix: `clm slides assign-ids`. |
| DE/EN content/voiceover pair not adjacent (intervening lang-tagged cell) | `error` | An `error` since CLM 1.8 (was a `warning` through 1.7). Canonical layout: `[de] [en] [de voiceover] [en voiceover]`. Fix with `clm slides normalize`. |
| duplicate `slide_id` across slide groups | `error` | Group-aware: paired DE/EN cells sharing the EN-derived slug are not a duplicate. Bare-form comparison so `!intro` and `intro` collide. |
| voiceover/notes `slide_id` ≠ preceding `slide`/`subslide` anchor | `error` | Walk-back skips j2, code, shared (lang-less), and cross-language narrative cells. The j2 `header()` macro anchors `slide_id="title"` for narrative cells that follow it. |
| paired DE/EN slides carry mismatched bare `slide_id`s | `warning` | Suggested fix: `clm slides assign-ids --force`. |
| split pair `.de.py` / `.en.py` carry a different `slide_id` set or order | `warning` | **Cross-file** (issue #162): `slide_id` is the cross-language join key for voiceover `for_slide`, `clm slides unify`, and extract/inline. Route structural changes through `clm slides sync`; avoid per-file `clm slides assign-ids` on a split half. Runs on a directory/course validate, and on a single-file validate when the twin exists on disk. |
| split pair voiceover companions narrate different slides (`for_slide` set differs) | `warning` | **Cross-file** (issue #162, the both-language voiceover compatibility check): a narration cell's `for_slide` is the `slide_id` of the slide it covers, so the `.de` / `.en` companions (`voiceover_X.de.py` / `voiceover_X.en.py`) must narrate the same set of slides — otherwise one language ships with missing voiceover. A one-sided companion (one language has voiceover, the other none) is flagged too. Runs on a directory/course validate, and on a single-file validate when the twin exists on disk. |
| voiceover companion `for_slide` matches no `slide_id` in its own deck | `error` | (since CLM {version}) The build's voiceover merge **silently drops** such narration from the output — usually because a `slide_id` was renamed or its slide moved to another deck. This is the static, pre-build equivalent of the build's dropped-companion error; it reuses the build matcher (so `for_slide="title"` and `vo_anchor` placement are not false positives) and a voiceover-less deck (no companion) stays silent. Fix by re-aligning the `for_slide`, or move the narration into the companion of the deck that now owns the slide. |
| `slide_id` is not a valid kebab-case ASCII slug (≤30 chars) | `warning` | The leading `!` preserve marker is permitted and does not count toward the length cap. |
| shared (no-`lang`) **code** cell of a split pair contains German text in a comment or string | `error` | **Cross-file** (issue #772; born a `warning`, promoted to `error` in CLM {version} after the corpus cleanup reached 0 findings — issue #782): shared cells are emitted verbatim into *both* language outputs, so German comments/strings leak into the English deck — and once `sync record` banks the cell as `shared`, a later one-sided fix frames a mechanical byte copy that would overwrite the German half. Scans comments and string literals only (identifiers/keywords are English by construction); German signal = umlaut/eszett or ≥2 German function words. Intentional German (a DE↔EN dictionary example) opts out per cell with the `allow-untranslated` tag. English text in shared cells is *not* flagged. Reported once per offending cell (a deck with several German shared cells gets several errors), always on the `.de.py` side — never duplicated onto the `.en.py` half. |

The `code_export` check group (`.cpp` decks only) includes two authoring rules
for the display macros of `clm/display.hpp`, since CLM {version}. Comments,
string literals and preprocessor lines are ignored (the code between `#if` and
`#endif` is still read), and each call gets its own finding at the line of its
cell header:

| Finding | Severity | Fires when | Stays silent on |
|---------|----------|------------|-----------------|
| `` `SHOW(x)` in a `global` cell will not compile in the export `` | `warning` | A `SHOW(...)` / `CLM_DISPLAY(...)` in a `global` cell, outside all braces (a `namespace` or `extern "C"` block does not count). The export emits the cell at namespace scope, where the macro's statement is ill-formed, so the failure would otherwise surface only in the downstream compile gate. Fix: move the call into a non-global cell. | A call in any other braces of a `global` cell, such as a function or lambda body (well-formed; the rule does not judge what else the braces might be); any `del` cell (in no output). |
| `` `SHOW(...)` holds an inline lambda, which kills the kernel `` | `warning` | A `SHOW(...)` / `CLM_DISPLAY(...)` whose arguments contain a lambda expression, as a top-level statement of its cell or anywhere inside a top-level `for`, `switch` or bare `{ }` block. The xeus-cpp kernel dies on this and the whole deck fails. Fix: name the lambda first (`auto f = [](int a) { return a; };`, then `SHOW(f(1));`). | A named lambda passed or called in `SHOW`; a lambda in a plain declaration (`int t{std::accumulate(..., [](int s, int n) { return s + n; })};`); a `SHOW` inside a top-level function, lambda or class definition, or inside a top-level `if`, `else`, `while`, `do` or `try` (the kernel survives all of these); subscripts (`v[0]`); `start` and `del` cells (never executed). |

A third `code_export` rule concerns the **order of a cell's notebook output**
(since CLM {version}, #1228). The xeus-cpp kernel displays everything a cell
writes through `std::cout` — `SHOW(...)` / `CLM_DISPLAY(...)` included — before
everything it writes through C stdio (`std::print`, `std::println`, `printf`,
`puts`), whatever the order in the code; flushing does not change that. The
exported program prints in program order. One finding per cell:

| Finding | Severity | Fires when | Stays silent on |
|---------|----------|------------|-----------------|
| `` `std::println` is written before `std::cout`, but the notebook displays it after `` | `warning` | A C-stdio write that is textually before a `std::cout` write in the cell's straight-line code (blocks such as `if` / `try` included). The notebook shows the later `std::cout` output first. Fix: one channel per cell — `std::println(std::cout, ...)` writes through `std::cout` — or split the cell. | `std::cout` output followed by C-stdio output (displayed as written); `std::print(std::cout, ...)`; a cell with one channel only; `stderr` (`std::cerr`, `std::println(stderr, ...)`); `start` and `del` cells (never executed). |
| `` `std::cout` and `std::println` alternate in a loop, but the notebook displays all `std::cout` output first `` | `warning` | Both kinds of write inside one `for` / `while` / `do` loop, with or without braces: the second iteration's `std::cout` output is displayed before the first iteration's C-stdio output. | A loop that uses one channel, also when the other channel is used before or after it in the order above. |
| `` `std::cout` and `std::println` are mixed in one function, whose output the notebook reorders `` | `warning` | Both kinds of write in one function, member function or lambda body: the output is reordered as soon as it is called twice in a cell. | Two functions that use one channel each; writes it cannot attribute — an unqualified `print(...)` / `println(...)` (usually a deck's own function), `fmt::println`, a member `x.println(...)`, a `std::print` whose first argument is neither a string literal nor `std::cout`. It does not follow calls: a function that prints, called next to a `std::cout` write, is not seen. |

Two more `code_export` rules cover kernel behaviour that fails silently or
takes the whole deck down (since CLM {version}, #1228):

| Finding | Severity | Fires when | Stays silent on |
|---------|----------|------------|-----------------|
| `` `std::println(stderr, ...)` output is not displayed in the notebook `` | `warning` | A cell writes to C `stderr` — `std::print(stderr, ...)`, `std::println(stderr, ...)`, `fprintf(stderr, ...)`, `fputs(..., stderr)`, `perror(...)` — or to `std::clog`. The kernel shows none of it, flushed or not, in the cell or after it; the exported program prints it. One finding per cell, naming the first writer. Fix: write through `std::cerr` (`std::cerr << ...` or `std::println(std::cerr, ...)`), which the notebook displays. | `std::cerr`; `stderr` named without being written to (`fflush(stderr)`); a write to another stream or `FILE*`; `start` and `del` cells. |
| `` `for (...) { ... }` holds a lambda inside a top-level `for`, which kills the kernel `` | `warning` | A lambda expression written anywhere inside a top-level `for` (classic or range-based, with or without braces) or `switch` statement — passed inline, called at once, in a declaration inside the loop, even bound to a name there. The kernel dies under `xcpp20` and `xcpp23` alike and the whole deck fails. Fix: define the lambda (or a function) in a statement of its own before the loop and use its name inside. | A top-level `for` that uses a lambda named before it; the same loop inside a function, class or named-lambda body; a lambda inside `SHOW(...)` (the display-macro rule above reports that one); `start` and `del` cells. |
| `` `std::ranges::sort(v, [](...) { ... });` holds an inline lambda in a top-level statement, which can kill the kernel `` | `info` | A top-level call or expression statement (`f(<lambda>);`, `x = g(<lambda>);`, a lambda called on the spot), or a `do` / `try` statement, holds an inline lambda. Whether the kernel survives depends on the function called, the C++ standard, the standard library version and the headers earlier cells included: `std::ranges::sort(v, <lambda>);` runs under `xcpp23` and kills `xcpp20`. **Information, not a defect** — if a deck's kernel dies, these are the candidates; name the lambda first (`auto f = [](int a) { ... };`, then pass `f`). | Shapes that ran in every configuration measured: a lambda in a declaration (`auto n = std::ranges::count_if(v, [](int i) { ... });`), in a `std::cout << ...` statement, below `if` / `else` / `while`, in a bare block, and in a function, class or named-lambda body. |

Since CLM {version}, the **bilingual** `pairing` sub-checks (DE/EN cell
count parity, per-pair tag/type consistency, and DE/EN adjacency) are
**skipped on single-language split files** (`*.de.py` / `*.en.py`) — a
split half legitimately carries cells of only one language, so these
checks would otherwise report a false `DE/EN cell count mismatch` on every
converted deck (issue #160). The per-file `slide_id` integrity checks (and
the `format` / `tags` groups) still run on split files unchanged. The
cross-file pair checks — **shared-cell byte parity**, the **shared-cell
German-text** check (issue #772), **tag-set parity**, the **`slide_id`
parity** detective (issue #162), and the companion **`for_slide` parity**
check (the both-language voiceover compatibility
check) — run when validating a directory or course spec, and since CLM
{version} the **full suite also runs on a single-file validate** when the
twin exists on disk (previously only the two #162 detectives did), so a
standalone `clm validate x.de.py` can no longer report OK while the pair's
shared cells or tags have silently diverged. **`--quick` deliberately skips
all cross-file checks**: it is designed for PostToolUse hooks that fire
mid-edit, where transient pair divergence (DE edited, EN not yet synced) is
expected — use a non-quick single-file, directory, or course validate to
check pair parity. Bilingual decks (no `.de` / `.en` suffix) are
unaffected — the full pairing check still runs.

Since CLM {version} the **tag-set parity** check is computed by the sync
engine's oracle rather than by `validate`'s own pairing code — the same
computation `clm slides sync verify` runs. It no longer pairs the halves
*positionally*: one inserted cell used to offset every later cell and report
each offset pair as a tag mismatch, pointing at lines where nothing was wrong.
The engine pairs id'd cells by `(slide_id, role)` and falls back to positional
matching only *within* one slide, so an offset cannot cascade. On the reference
corpus 25 tag warnings become 20 — one deck contributed 6, of which **5 were
artefacts and 1 was real**. The wording now names both tag sets rather than the
one-sided delta; the severity is unchanged.

The other three pair checks are **deliberately not** delegated. They compare
*sets* (`slide_id` parity, companion `for_slide` parity) or a length-guarded
shared-cell stream, so they cannot produce that artefact — and the engine's id
comparison is intentionally *broader* than `validate`'s in two ways that suit a
trust gate but not an authoring linter: it is sensitive to the `!` preserve
marker (a legal difference between halves), and it compares every id'd cell
rather than slide-start cells only, which would flag the one-sided narration
`clm harvest` deliberately leaves behind.

Since CLM {version}, the `tags` check group also verifies **workshop
scope** (issue #78). The `partial` output kind leaves a workshop's code
cells empty for live code-alongs; if the workshop scope is missing, the
build silently renders every code cell instead. A workshop is opened by
either a `workshop` tag or a slide-start cell whose `slide_id` begins with
`workshop-` (see `clm info spec-files`).

| Finding | Severity | Notes |
|---------|----------|-------|
| markdown `# Workshop …` heading with no workshop scope covering it | `warning` | Heading match is case-sensitive, tolerant of `#`-count and whitespace (`^#+\s*Workshop\b`). Continuation headings (e.g. `## Workshop (Continued)`) inside an already-open scope are *not* flagged. Suggested fix: add a `workshop` tag or a `workshop-…` slide_id. |

Since CLM {version}, the `format` check group also enforces **cell spacing**
(both `warning`s — non-breaking; `clm slides normalize` auto-fixes them):

| Finding | Severity | Notes |
|---------|----------|-------|
| cell is not separated from the previous cell by a blank line | `warning` | A blank line is required before every cell **except a j2 cell** — the title-header block (`# j2 … import header` immediately followed by `# {{ header(…) }}`) is tight-coupled and exempt. Cells run together are valid percent-format but render and diff poorly. Fix with `clm slides normalize`. |
| markdown cell body does not start with a blank comment line (`#`) | `warning` | A markdown cell should open `# %% [markdown]` / `#` / `# <content>`; the leading `#` is what makes content that starts with a bullet (or heading) render correctly. j2 cells (the title macro) are exempt; empty-body cells are skipped. Fix with `clm slides normalize`. |
| executable code appears before the first `%% ` cell marker (issue #253) | `warning` | (since CLM {version}) Code between the `# {{ header(…) }}` macro call and the first `# %%` cell has no cell marker, so jupytext folds it into the header cell. At build time it lands in the **title markdown** — silently dropped from a DE build (it rides the EN title in the bilingual macro) yet kept in the split DE half, so the bilingual and split builds diverge. A `warning`, not an `error`: the source still round-trips through `split`/`unify`. Fix with `clm slides normalize` (the `preamble_code` op wraps it in its own `# %%` cell). |

Quick mode (`--quick`) runs the slide_id checks because they walk cells
linearly and don't false-positive on in-progress edits. The workshop-scope
check runs in quick mode too. The DE/EN count/tag-mismatch checks remain
excluded from quick mode, as do the cell-spacing checks above (they would
fire on an in-progress markdown cell before the author has typed the
leading `#`).

**Voiceover companion files** (since CLM {version}, #946). Naming a
separated voiceover companion directly — `clm validate
topic_x/voiceover/voiceover_foo.de.py` (or the sibling layout
`topic_x/voiceover_foo.de.py`) — validates it *as a companion*, not as a
deck: the `format`/`tags` checks apply to the file itself, and the
`pairing` check resolves every narration cell's `for_slide` against the
**owning deck** (found beside the companion, or one directory up for the
`voiceover/` layout), reporting the same "matches no slide_id — the build
drops this narration" error the deck-side check reports. Deck-structure
rules (the slide_id anchor walk, DE/EN adjacency, workshop scope) do not
run on a companion — its anchors live in the deck, so they used to produce
one spurious "no preceding slide/subslide anchor" error per cell. When no
owning deck can be found, a single `info` finding says so and the
`for_slide` targets go unchecked; validate the topic directory or the deck
instead. `--quick` on a companion runs the syntax-level checks only.

Examples:

```bash
clm validate slides/module_010/topic_100_intro/slides_intro.py
clm validate slides/module_010/ --json
clm validate slides/module_010/topic_100_intro/ --quick
```

### `clm slides normalize`

*Removed in CLM 1.8: the flat alias `clm normalize-slides` no longer exists — use this group-qualified form.*

Normalize slide files by applying mechanical fixes: tag migration (`alt`→`completed`),
workshop tag insertion, DE/EN interleaving, slide ID auto-generation, **cell spacing**
(`cell_spacing`), **preamble-code wrapping** (`preamble_code`), and — since CLM
{version} — **placeholder-start demotion** (`placeholder_start`).

Since CLM {version} the `interleaving` operation (within-file DE/EN adjacency
reorder plus the `count_mismatch`/`similarity_failure` review items) is
**skipped on language-split halves** (`*.de.py` / `*.en.py`) — a
single-language file can never satisfy a within-file DE/EN correspondence
check, so every half produced a guaranteed `count_mismatch` review and exit 2
(issue #611). The other operations still run; cross-half DE/EN parity is
owned by `clm slides sync verify`. This makes `normalize --dry-run` usable as
a scripted drift gate on split decks (exit 0 when clean).

The skip is silent on a default run, but an **explicit** request — `--operations
interleaving` (or any explicit list naming it) on a split half — reports it
(since CLM {version}, issue #631): human output prints a `[SKIPPED] <file>: …`
line and `--json` carries a `notices` array (`file`, `operation`, `message`).
Notices are informational only — status stays `clean` and the exit code is
unchanged.

The `placeholder_start` operation (since CLM {version}) fixes a recurring
workshop mis-tag (issue #233): a code cell tagged `start` whose entire body is
a solution placeholder (`# Your solution here`, `pass`, `...`) followed by a
**markdown** cell tagged `completed` (or `alt`). Workshop solutions authored as
markdown/`alt` runs need no `start`/`completed` pairing — the workshop range
mechanism blanks them in code-along output — and the bogus `start` tag causes
`tag_migration` to wrongly promote the adjacent markdown `alt` to `completed`.
The op removes the `start` tag (the cell becomes a plain `# %%` cell) and
renames an already-promoted markdown `completed` partner back to `alt`.
Placeholder `start` cells paired with a **code** `completed` cell are left
untouched (that is a valid live-coding pair). Runs before `tag_migration`,
is default-on (part of `all`), and idempotent.

The `cell_spacing` operation fixes the two formatting issues the `format`
validator now warns about: it inserts a blank line before every cell that lacks
one (except the tight-coupled j2 title-header block), and prepends a blank
comment line (`#`) to any markdown cell whose body starts directly with content.
It runs by default (part of `all`) and is idempotent.

The `preamble_code` operation (since CLM {version}) fixes issue #253: code that
sits between the `# {{ header(…) }}` macro call and the first `# %%` cell has no
cell marker of its own, so jupytext folds it into the header cell and — at build
time — into the **title markdown**, where it diverges between bilingual and split
builds. The op moves that code into its own `# %%` code cell (a shared,
language-neutral cell included in every build and copied verbatim to both split
halves), making the conversion render-neutral and finally executing the code as
code rather than rendering it as markdown text. It runs **first** (before the
other passes), is default-on (part of `all`), idempotent, and a strict no-op on
a conforming deck.

```
clm slides normalize [OPTIONS] PATH
```

| Option | Description |
|--------|-------------|
| `--operations TEXT` | Comma-separated operations: `preamble_code`, `placeholder_start`, `tag_migration`, `workshop_tags`, `interleaving`, `slide_ids`, `cell_spacing`, `all` (default: `all`) |
| `--stamp-ids` | (since CLM {version}) The **one-time sync-v3 id normalization** (#520): stamps a `slide_id` onto every id-less **localized** cell (`lang=…`, markdown or code) and gives every voiceover/notes **narrative** its **own unique** content-slug id — re-pointing legacy inherited-owner (and `<deck-stem>-cell-N` placeholder) ids; any other existing id is kept, `!`-preserved ids always win. EN-authority and **pair-atomic**: split decks are stamped through the unified pair so `de_id == en_id`, and a refusal means the deck was left **untouched**. Cells without a directly-adjacent DE/EN twin (including whole block-interleaved runs like `de,de,en,en` — run the `interleaving` operation first) and lone split halves are refused as review items, never half-stamped. A pair the text-level unify walk cannot represent — typically because one half gained **new one-sided cells**, the very shape that needs stamping — is stamped from the **doc-lens pairing** instead (since CLM {version}, #892): id-less localized/narrative twins get one EN-authority slug per pair, one-sided cells (an id-less anchor; a shared cell inside a two-sided group) are stamped solo, and an id-less anchor added to both halves pairs with its twin so the slugs cannot diverge. Twins whose **slide-hood differs** (one half made the cell a slide/subslide start, the other did not — since CLM {version}, #1135): byte-identical twins share **one** id, so sync sees a tag difference rather than a removal plus an addition. A localized pair of this shape cannot be matched by content, so both cells are **refused**, each naming its suspected twin. The other id-less slide starts and localized cells between the same two id'd slides are refused along with them, because their own twins cannot be located until the pair is resolved. If they are twins, give both the same `slide_id` by hand (or make their slide tags agree); if they are not, give one an id by hand. Identical copies that do not pair one-to-one are refused too. Only a pair the lens cannot own either (a `duplicate_id`, or nothing to stamp) is refused. Directory discovery is **prefix-agnostic** for split decks (`apis.de.py` is found alongside `slides_x.de.py`). **Voiceover companion files** (`voiceover_*.de/en.py`) are stamped together with their deck pair: each companion cell's `slide_id` becomes its own unique id while `for_slide`/`vo_anchor` (the owner/placement references) stay untouched; the deck pair and its companions share one id namespace, the halves must mirror (same cell count and `for_slide` sequence — else the companion pair is refused untouched), and a companion existing for only one half is refused. Two-sided shared language-neutral cells are never stamped (positional identity is sound for them); a **one-sided** shared cell inside a two-sided group is stamped since CLM {version} — it has no twin to diverge from, and without an id it dead-ends sync's `verify_cold` (#892). **Replaces the regular operations for that run** (combining with `--operations`, `--confirm-pairs`, or `--canonicalize-start-completed` is an error); honors `--dry-run`, `--json`, and the directory scoping options. |
| `--dry-run` | Preview changes without modifying files |
| `--canonicalize-start-completed` | Force `start`/`completed` cohesion pairs into the canonical DE/EN interleave, even when DE/EN code differs (e.g. localized identifiers). Run before `clm slides split` so `unify(split(deck)) == deck` holds byte-for-byte. Only affects the `interleaving` operation. |
| `--confirm-pairs FILE` | (since CLM {version}) Apply an **agent-confirmed interleave** (#236). `FILE` (or `-` for stdin) is a JSON array of `{"de_line": N, "en_line": M}` pairs taken from a `--json` `similarity_failure` worklist; each bypasses the similarity gate and is reordered into adjacency. **Single slide `.py` file only** (the line numbers are per-file). Run on the same, unmodified file the worklist reported — a drifted pairing simply does not match and stays flagged. |
| `--json` | Output as JSON. For an `interleaving` `similarity_failure` the worklist carries the **full** DE/EN cell `body` (not just `preview`), a 0.0–1.0 `similarity_score`, the `category`, and `failed_checks` — enough to judge a pairing (#236). |
| `--data-dir DIR` | Course data directory (contains slides/) |
| `--only bilingual\|split` | (since CLM {version}) Scope a **directory** run to only bilingual decks (no `.de`/`.en` tag) or only split halves — e.g. normalize the bilingual decks while leaving `.de`/`.en` pairs for `clm slides sync`. |
| `--exclude GLOB` | (since CLM {version}) Skip decks matching `GLOB`, matched against the full path **and** each path component (so `--exclude old_decks` skips an `old_decks/` directory). Repeatable. Underscore-prefixed dirs (`_archive/`, `_drafts/`, …) are skipped automatically (issue #318) and need no `--exclude`. |
| `--shipping-only` | (since CLM {version}) Scope a directory run to decks reachable from course specs (the shipping set), skipping archived / unreferenced decks. |
| `--specs-dir DIR` | For `--shipping-only`: directory of `*.xml` specs. Default: `<course-root>/course-specs/`. |

The scoping options (`--only` / `--exclude` / `--shipping-only`) apply only to a
directory `PATH`; using them with a single file or a spec is an error. They
replace the old "run over everything, then `git checkout` the files you shouldn't
have touched" workaround.

Examples:

```bash
clm slides normalize slides/module_010/topic_100_intro/slides_intro.py
clm slides normalize slides/module_010/ --dry-run
clm slides normalize slides/module_010/ --operations tag_migration
clm slides normalize slides/module_010/ --operations slide_ids --json
# Fix only cell spacing (blank line between cells + markdown leading `#`).
clm slides normalize slides/module_010/ --operations cell_spacing
# Fix only preamble code (wrap code before the first cell into its own `# %%` cell)
clm slides normalize slides/module_010/ --operations preamble_code
# Fix only mis-tagged placeholder start cells (untag + markdown completed->alt)
clm slides normalize slides/module_010/ --operations placeholder_start
# Pre-conversion: canonicalize start/completed order so the split round-trips exactly
clm slides normalize slides/module_010/topic_100_intro/ --operations interleaving --canonicalize-start-completed
# Assisted interleave (#236): read the worklist, confirm the correct pairings, apply, verify.
clm slides normalize slides/module_010/topic_100_intro/deck.py --operations interleaving --json   # worklist
clm slides normalize slides/module_010/topic_100_intro/deck.py --operations interleaving --confirm-pairs confirmed.json
clm slides normalize slides/module_010/topic_100_intro/deck.py --operations interleaving           # verify: clean
# Scope: mint ids on bilingual decks only
clm slides normalize slides/ --operations slide_ids --only bilingual
# Scope: only the decks that actually ship
clm slides normalize slides/ --shipping-only
# One-time sync-v3 id normalization (#520): preview, then stamp
clm slides normalize slides/ --stamp-ids --dry-run
clm slides normalize slides/ --stamp-ids
```

Under `--stamp-ids`, narrative ids follow the sync-v3 convention: a
voiceover/notes cell carries its **own** unique id instead of the owning
slide's. `clm validate` accepts both conventions — the legacy inherited form
(narrative id equals the preceding slide/subslide anchor's id) and a unique
own id. A narrative id that duplicates another slide's or narrative's id is
still an **error** (the stale copy-paste case), and divergent ids on an
adjacent DE/EN narrative twin pair are an error too (they split into
asymmetric id sets). Duplicates involving **localized** cell ids are
**warnings** — legacy decks deliberately shadow slide ids on some localized
cells.

### `clm slides assign-ids`

*Added in CLM {version}.*

Generate stable `slide_id` metadata for slide/subslide cells per the
EN-derived, kebab-case, ASCII policy. Cells in a DE/EN pair share the
same id (derived from the EN heading); voiceover/notes cells inherit
the id of the preceding slide. A voiceover/notes cell that already
carries a **conversion placeholder** id of the form `<deck-stem>-cell-N`
(a sequential counter stamped by older conversion tooling, e.g.
`simple_chatbot-cell-1` inside `slides_030v_simple_chatbot`) is treated
as id-less and re-pointed to the preceding slide on the normal pass —
no `--force` needed (since CLM {version}, issue #233). Any other
existing id still requires `--force` (or the `!` preserve marker to pin
it permanently).

> **Plumbing (since CLM {version}).** This command is **hidden** from
> `clm slides --help` and is intended for agents/scripts and one-off id fixes —
> it stays fully invocable by name. For everyday authoring, id minting happens
> inside the safe funnels and you do not need to call it directly:
> `clm slides sync` mints a shared id onto both halves of a split deck as it
> reconciles them, and `clm slides normalize` runs the same minting as one of
> its passes. Running assign-ids on a **single** split half can mint a
> divergent slug (#162) — prefer the funnels, or run it over a **directory**
> (EN-authority pair minting, see below).

Three-category policy:

- **headed** — slug from the first markdown heading. Always assigned.
- **extractable** — headingless but with one of:
  - a first bullet, prominent bold line, or `<img alt="…">`,
  - a first non-empty prose line (HTML tags and inline markdown
    stripped, trailing terminal punctuation dropped),
  - an image without alt text: the **filename stem** of the first
    `<img src="…">` (since CLM {version}, issue #233) —
    `<img src="img/robots-playing-checkers.png">` proposes
    `img-robots-playing-checkers`. Real prose in the same cell wins;
    multi-line `<img>` tags are recognized too,
  - in a code cell: top-level `class`, `def`, assignment, `import`/
    `from-import`, method call, `for`/`async for` loop
    (`for student in classroom: …` → `for-student-in-classroom`), or a
    display expression — subscript/attribute/bare name with string keys
    kept and slices/numeric indexes dropped (`data[:5]` → `data`,
    `response.headers["Content-Type"]` →
    `response-headers-content-type`) (AST-based; precedence in that
    order; loop/display extraction since CLM {version}, issue #233),
  - in a DE/EN pair: when the EN slug source has none of the above
    but the DE sibling does, the slug derives from the DE sibling
    (transliterated to ASCII).
  **Refused by default**; opt in with `--accept-content-derived`
  (agent titles for refused cells land via `assign-ids accept`).
- **code-derived** *(since CLM {version})* — a bare-expression code cell
  with no heading and none of the AST constructs above (e.g.
  `(1 + 1j) * (1 + 1j)`, `a == b`). **Refused by default**;
  opt in with `--accept-code-derived`, which slugs the cell's first real
  code line (`a == b` → `a-b`). The scanner is
  comment-token-aware, so non-Python decks (`.cs`/`.cpp`/`.java`/`.ts`),
  which `ast` never parses, are completed too. Independent of
  `--accept-content-derived` — the bilingual→split conversion typically
  passes both. (Subscript displays like `letters[0:3]` moved **up** to
  the extractable category in CLM {version}; with only
  `--accept-code-derived` they now soft-refuse pointing at
  `--accept-content-derived`.)
- **no content** — cell where no extractor produces anything (empty
  cell, divider, pure-punctuation / `...` code, magic-only cells).
  **Hard refuse**; the author has to write `slide_id="…"` by hand, or
  propose titles through the agent loop (`assign-ids accept`, #963).

Special cases:

- Title slides (j2 `header()` macro) anchor `slide_id="title"`
  automatically. No author input needed.
- An id prefixed with `!` (e.g. `slide_id="!intro"`) is the
  **preserve marker** — never regenerated, even under `--force`. The
  `!` is source-level only; references elsewhere use the bare form.
- **Split-file id consistency (since CLM {version}, issue #162).** `slide_id`
  is the cross-language join key, so the two halves of a split deck must agree
  on it. assign-ids keeps that automatically, two ways:
  - **Directory / course run** (`clm slides assign-ids slides/`) — a
    `*.de.py` / `*.en.py` pair is minted **EN-authority** across *both*
    halves at once: the slug derives from the EN heading and the same id is
    stamped on both, deterministic regardless of file order (the same policy
    as a bilingual file). A pair that is not byte-faithfully unifiable
    (divergent shared cells) falls back to the per-file path below.
  - **Single-file run** (`clm slides assign-ids slides_x.de.<ext>`) — when the
    twin exists on disk with a matching slide count, an **id-less** slide
    adopts the twin's `slide_id` for the positionally-corresponding slide
    instead of minting a divergent slug. When both halves are id-less the
    first-assigned half's slug wins (parity still holds; for EN-authority use
    the directory run or `clm slides sync`). Mismatched slide counts skip the
    reuse and leave the divergence for `clm validate`'s #162 detective.

```
clm slides assign-ids [OPTIONS] PATH               # = run (the minting verb)
clm slides assign-ids run PATH [options]
clm slides assign-ids accept PATH --answers FILE|- [--dry-run] [--json]
```

| Option (verb) | Description |
|--------|-------------|
| `--force` (run) | Regenerate ids where the algorithm can produce one. `!`-prefixed ids and cells without a proposal are left untouched. |
| `--accept-content-derived` (run) | Auto-accept proposals for the extractable category (no LLM), including image-filename, loop, and display-expression proposals (#233). Bare-expression code cells with no salient name and hard-refusal cells still refuse. |
| `--accept-code-derived` (run) | (since CLM {version}) Auto-accept a first-code-line slug for bare-expression code cells the AST extractors can't name (`(1 + 1j) * (1 + 1j)` → `1-1j-1-1j`, `a == b` → `a-b`). Comment-token-aware, so it works on non-Python decks (`.cs`/`.cpp`/`.java`/`.ts`). Genuinely empty / pure-punctuation / magic-only cells still refuse. Independent of `--accept-content-derived`. |
| `--report-only`, `--dry-run` (run) | List planned assignments and refusals without modifying any file. |
| `--only bilingual\|split` (run) | (since CLM {version}) Scope a **directory** run to only bilingual decks (no `.de`/`.en` tag) or only split halves — e.g. `--only bilingual` mints bilingual decks while leaving `.de`/`.en` pairs for `clm slides sync`. |
| `--exclude GLOB` (run) | (since CLM {version}) Skip decks matching `GLOB`, matched against the full path **and** each path component (so `--exclude old_decks` skips an `old_decks/` dir). Repeatable. Underscore-prefixed dirs (`_archive/`, …) are skipped automatically (issue #318). |
| `--shipping-only` (run) | (since CLM {version}) Scope a directory run to decks reachable from course specs (the shipping set). |
| `--specs-dir DIR` (run) | For `--shipping-only`: directory of *.xml specs. Default: `<course-root>/course-specs/`. |
| `--data-dir DIR` (run) | Course data directory (contains `slides/`); used to resolve the `--shipping-only` scope. |
| `--report-refusals` (run) | (since CLM {version}) Emit a hand-authoring **worklist** of the refusals (hard ones first) instead of the assignment listing — the cells that still need a `slide_id`. |
| `--context` (run) | (since CLM {version}) With `--report-refusals`, include each refused cell's marker, body, and the nearest preceding `slide_id`/heading so you can author an id in place. Implies `--report-refusals`. The `body` doubles as the freshness token for `accept`. |
| `--json` (run, accept) | Emit a JSON report instead of human-readable lines. |
| `--answers FILE\|-` (accept) | (since CLM {version}) The answer document: one `{file, line, title, body}` row per refused cell (body = the worklist's `context.body`, echoed verbatim). |
| `--dry-run` (accept) | (since CLM {version}) Validate the answers fully (shape + freshness + slugs) and write nothing. |

The scoping options (`--only` / `--exclude` / `--shipping-only`) apply only to a
directory `PATH` and replace the old "run over everything, then `git checkout`
the files you shouldn't have touched" workaround. Split pairs are still detected
*within* the scoped set, so EN-authority parity minting across a `.de`/`.en` pair
is preserved; if only one half survives the filter, that half takes the per-file
twin-aware path and the absent twin is never written.

`--report-refusals` turns the run into a **worklist** for the cells that could
*not* be assigned automatically: hard refusals (no heading and no extractable
content — only a hand-authored id will do) sort first, then soft refusals
(extractable, carrying a proposed slug). Add `--context` to attach each refused
cell's marker line, full body, and the nearest preceding `slide_id`/heading so an
author or agent can write the id without opening the file. The worklist honors the
same scoping flags, and `--json` emits it as structured data. It replaces the
throwaway "dry-run JSON → script that re-extracts cell bodies and surrounding
context" step that course conversions repeatedly hand-rolled.

**`assign-ids accept` (#963)** lands agent-proposed titles for those refused
cells — the replacement for the removed `--llm-suggest` Ollama path. Frame the
work with `run --report-only --report-refusals --context --json`, answer each
row with a short English title (3-7 words, title case) plus the row's `body`
echoed verbatim, and accept re-checks each row against the live file (the body
must still match, the cell must still be id-less), slugs the titles through the
engine's own slugifier, resolves collisions with existing ids (including the
twin half's), and stamps the ids atomically. Split halves are pair-atomic:
answer both cells of a refused pair with the **same** title — a family whose
halves would receive different id sets is rejected. Uses no Ollama; nothing is
written on any validation failure. Exit codes: `0` stamped, `2` rejected.

Exit codes (run): `0` clean, `1` soft refusals (extractable cells awaiting
author input), `2` at least one hard refusal.

Examples:

```bash
clm slides assign-ids slides/module_010/topic_100/slides_intro.py --report-only
clm slides assign-ids slides/module_010/ --accept-content-derived
# Fully automatable bilingual→split prep: also id bare-expression code cells
clm slides assign-ids slides/module_110_basics/ --accept-content-derived --accept-code-derived
clm slides assign-ids slides/module_010/ --force        # regenerate all derivable ids
# Scope: mint only the bilingual decks, leaving split pairs for `clm slides sync`
clm slides assign-ids slides/ --accept-content-derived --only bilingual
# Scope: only the decks that actually ship
clm slides assign-ids slides/ --accept-content-derived --shipping-only
# Worklist of cells that still need a hand-authored id, with body + context
clm slides assign-ids slides/ --report-only --report-refusals --context
# …then land agent-proposed titles for the refused cells (no Ollama)
clm slides assign-ids accept slides/ --answers answers.json
```

### `clm slides reconcile-vo-ids`

*Added in CLM {version}.*

Make the two halves of a split deck **agree** on whether their paired voiceover /
notes cells carry a `slide_id`. A deck can drift into an asymmetric state — the DE
half's voiceovers are id-less (`# %% [markdown] lang="de" tags=["voiceover"]`) while
the EN half's are id'd (`… slide_id="…"`), or vice versa. `clm slides sync` is no
longer *destructive* in that state (it pairs the two by position rather than
duplicating the track), but the asymmetry is still confusing; this command cleans it
up.

It is the **safe** alternative to `clm slides assign-ids` on a split half: `assign-ids`
slugs each id from that file's own heading, so running it on the DE and EN halves
independently mints **divergent** ids for the same cell (the #162 hazard). This command
instead pairs the halves' voiceovers by the *same* occurrence-under-slide identity sync
uses — the n-th voiceover under its owning slide — and then either strips the id'd side
or copies the id'd side's **existing** id onto the id-less side. It never derives an id
from content, so the two halves can never diverge.

```bash
clm slides reconcile-vo-ids [OPTIONS] PATH [EN_PATH]
```

`PATH` is one half of a split pair (`<deck>.de.<ext>` / `<deck>.en.<ext>` — the twin is
found on disk), both halves passed explicitly, or a directory (every split pair under it
is reconciled).

| Option | Effect |
|---|---|
| `--to id-less\|ids` | Which convention to resolve an asymmetric pair toward. `id-less` (default) strips the id'd side — the engine's canonical, collision-proof form; `ids` stamps the id'd side's existing id onto the id-less side. |
| `--report-only`, `--dry-run` | Report what would change without modifying files. |
| `--json` | Emit a JSON report. |

Only **paired** narratives that *disagree* on id-ness are touched. A pair that already
agrees (both id-less, or both id'd) is left alone, and a voiceover present on one half
only is left to `clm slides sync` (it is a structural difference, not an id-symmetry
one). Edits rewrite only the narrative cell's header line — slides, code, and all bodies
are byte-preserved.

```bash
# Preview: which voiceover ids would change to make the halves agree
clm slides reconcile-vo-ids slides_pe_03a_chain_of_thought.de.py --dry-run
# Apply (default: strip the id'd side to id-less)
clm slides reconcile-vo-ids slides_pe_03a_chain_of_thought.de.py
# Keep ids instead — stamp the id'd half's id onto the id-less half
clm slides reconcile-vo-ids slides_pe_03b_few_shot.de.py --to ids
# Reconcile every split pair under a tree
clm slides reconcile-vo-ids slides/module_410_ai_dev/
```

### `clm slides cpp-show`

Rewrite the bare display expressions of C++ decks to `SHOW(expr);` (since
CLM {version}). The xeus-cpp kernel prints nothing for a code cell that is
not terminated by `;` — the value display xeus-cling did is gone, and a bare
`f()` loses even its `std::cout` output — so C++ decks always terminate
cells with `;` and show values through the `SHOW` macro of
`clm/display.hpp` (installed in the notebook worker image and vendored by
the code export), which prints `expr = value` in the notebook and in the
exported program alike.

```bash
clm slides cpp-show PATH... [--dry-run] [--json] [-v]
```

For every `*.cpp` slide file under PATHS (files or directories,
`.ipynb_checkpoints` skipped) each top-level bare expression or bare call
becomes `SHOW(<expr>);` — leading comment lines and a trailing line comment
stay where they were — and the deck gains `#include <clm/display.hpp>`
(appended to its first include-only cell, else a new `keep` cell before the
first code cell). Files are rewritten losslessly; a second run changes
nothing. Cells tagged `global` are left alone and reported with exit code 1:
`SHOW` at namespace scope is ill-formed, so such a display needs the author.
A display holding an inline lambda (a call such as
`std::accumulate(v.begin(), v.end(), 0, [](int s, int n) { return s + n; })`)
is left alone and reported the same way, in `skipped_lambda` with `--json`
(since CLM {version}): `SHOW` around it would kill the xeus-cpp kernel, so name
the lambda first. `--dry-run` reports without writing, `--json` emits the report as JSON, `-v`
lists every rewrite.

### `clm slides rename-id`

*Added in CLM {version}.*

Rename a `slide_id` from `OLD` to `NEW` across **both** halves of a split deck
**and** the committed sync ledger, atomically. Renaming a `slide_id` by hand is a
footgun: the v3 sync engine keys trust by `id:<slide_id>` and only recovers a
`pos: → id:` (id-less → id'd) migration, so a hand `id: → id:` rename drops the
member's ledger baseline to **cold**. A later edit of the renamed cell then reports
`verify_cold` rather than a `translate_edit` against a live baseline — and a bare
`confirm` on it banks the *existing*, now-stale twin. (A cold `verify_cold` does
accept an inline `body`/`side` recovery — see `apply` below — but that puts the
freshness judgment back on you; the rename kept the baseline warm so the engine
frames the edit for you.) This command does the rename the safe way so the deck
never resets to cold (issue #572).

```bash
clm slides rename-id PATH OLD NEW [EN_PATH]
```

`PATH` is one half of a split pair (`<deck>.de.<ext>` / `<deck>.en.<ext>` — the twin
is found on disk) or both halves passed explicitly. It rewrites the `slide_id` (and
every `for_slide` owner reference) on both halves and **migrates** the ledger
baseline key — *migrates*, never re-fingerprints, so the recorded content hashes are
carried under the new key.

**Separated voiceover companions are part of the deck.** When the pair has
companions (`voiceover/voiceover_<stem>.{de,en}.<ext>`, or the sibling layout),
the rename rewrites them in the same step: every `for_slide="OLD"` owner
reference, every `vo_anchor="id:OLD#n"` positional anchor (the ordinal is kept),
and a companion cell's *own* `slide_id` — so `OLD` may be an id that exists only
in the companions, and `NEW` must not collide with a companion id either. The
recorded fingerprints cover those reference bytes, so they are carried across the
rewrite for every cell that sits on its baseline; a companion cell you had also
edited keeps its old record and still frames the edit on the next report. Without
this the narration is orphaned: `clm validate` reports *for_slide 'OLD' matches no
slide_id*, the build drops it, and `sync report` frames it as `broken_owner` whose
only answer is `remove` (#990).

**Repoint mode.** If the deck *already* carries `NEW` (you renamed the slide by
hand) and `OLD` survives only as dangling `for_slide` / `vo_anchor` references, the
same invocation rewrites those references instead of refusing with *no cell carries
OLD*, and migrates whatever the ledger still keys on `OLD` (the `id:OLD` baseline is
carried to `id:NEW` unless the ledger already records `NEW`, in which case only the
owner references move). The JSON report says `"repointed": true`. A companion that
exists in *both* layouts (sibling and `voiceover/`) is refused — reconcile it first,
as `clm validate` asks. Consequently:

- A pure rename (no content change) reports **clean** afterward — not cold.
- A rename you did *together with* an edit reports `translate_edit` on the next
  `clm slides sync report` (the carried baseline no longer matches the edited body),
  so the stale twin can never be banked unnoticed by a cold `confirm`.

| Option | Effect |
|---|---|
| `--report-only`, `--dry-run` | Report what would change without modifying files or the ledger. |
| `--json` | Emit a JSON report: per-side `slide_id_hits` / `for_slide_hits` / `vo_anchor_hits` (deck half **plus** its companion), a `companions` block with each companion's path and own counts (`null` for a half without one), and `ledger_migrated`. |

It refuses (exit 2) if `NEW` already exists as a `slide_id` in the pair or its
companions (that would create a duplicate id), if no cell carries `OLD`, if
`OLD == NEW`, or if `NEW` contains whitespace or a double-quote. A deck with no recorded baseline (never
`record`ed) still has its files rewritten — there is simply nothing to migrate.

```bash
# Preview the rename across both halves + the ledger
clm slides rename-id slides_pe_03a_chain_of_thought.de.py old-slug new-slug --dry-run
# Apply it
clm slides rename-id slides_pe_03a_chain_of_thought.de.py old-slug new-slug
```

### `clm slides rename`

*Added in CLM {version} (issue #991).*

Rename a split deck's **file stem** — the stem-level sibling of `rename-id`. Deck
names drift from content (`slides_30_task_templates` teaching agent skills), and
renaming by hand is a four-place procedure with silent failure modes: the twin
must move too (pairing is by stem), the separated voiceover companions must move
too (paired by stem — left behind, the narration silently drops from the build),
the per-topic sync ledger keys its deck section by the stem (a hand rename
reads as **cold**, and a later `confirm` banks a possibly stale twin — the #572
footgun one level up), and the build cache keys its lookup rows on the absolute
input path (a renamed deck re-executes although nothing changed).

```bash
clm slides rename PATH NEW_STEM [EN_PATH]
```

`PATH` is one half of a split pair (`<deck>.de.<ext>` / `<deck>.en.<ext>` — the
twin is found on disk) or both halves passed explicitly. `NEW_STEM` is the **bare**
new stem (`slides_30_skills`): the language tag and extension are kept, so
`slides_30_task_templates.{de,en}.py` become `slides_30_skills.{de,en}.py`. In one
step it:

- moves both halves, their companions (`voiceover/voiceover_<stem>.{de,en}.<ext>`,
  or the sibling layout — each companion stays in the layout it was in) **and
  their HTTP-replay cassettes** (`<half>.http-cassette.yaml` in `.clm/cassettes/`,
  the legacy `cassettes/` / `_cassettes/`, or as a sibling — keyed by the half's
  stem, so a cassette left behind would make a `replay` build fail and a `once`
  build re-record against the live API), with `git mv` inside a work tree
  (100 % renames, history preserved), else a plain rename;
- re-keys the deck's section in `<topic>/.clm/sync-ledger.json` as a **pure
  rename** — the recorded fingerprints are keyed by `slide_id` / position and
  never by the stem, so the deck stays warm: `clm slides sync report` is clean
  afterwards, and a rename done together with an edit still frames
  `translate_edit`, never a cold `confirm`;
- rewrites the build cache's path-keyed rows (`processed_files`,
  `processing_issues`, `executed_notebooks`) in the cache DB the `clm` entry
  point resolved (`--cache-db-path` / `CLM_CACHE_DB_PATH`) — the same
  migration `clm course renumber` does — so the deck does not re-execute;
- runs `clm validate` on the renamed halves (companions read with them) and
  reports the findings.

It **refuses before touching anything** (exit 2) when a target half or
companion name already exists, when a lone half's new twin name is taken by a
file outside the rename, when a companion lives in both layouts (reconcile it
first, as `clm validate` asks), when the ledger already holds a section under
`NEW_STEM`, or when the stem is not bare (carries `.de`/`.en`, an extension or a
path), starts with `voiceover_` (the companion prefix), or would drop the
routing prefix (`slides_` / `topic_` / `project_` — the build discovers decks by
it). A case-only rename (`slides_Intro` → `slides_intro`) is allowed. **Course
specs need no change**: `<topic>` elements
resolve by directory-name suffix and decks are discovered on disk. Built output
filenames derive from the header *title*, not the stem, so a stem rename does not
orphan files in release destinations.

| Option | Effect |
|---|---|
| `--single` | Rename a lone half (and its companion) that has no twin on disk. |
| `--no-cache-migrate` | Leave the cache rows alone; the renamed deck re-executes once. |
| `--no-validate` | Skip the post-rename `clm validate`. |
| `--report-only`, `--dry-run` | Report every move, the ledger re-key and the cache rows that would be rewritten, touching nothing. |
| `--json` | Emit a JSON report: `moves[]` (`role` = `de` / `en` / `de_companion` / `en_companion` / `de_cassette` / `en_cassette`, `old`, `new`), `git_mv`, `ledger` / `ledger_section` / `ledger_migrated`, `cache` (`rows_rewritten`, `dry_run`; `null` when no cache DB or `--no-cache-migrate`), `validation` (`errors[]`, `warning_count`; `null` when skipped), `warnings[]`. |

Exit codes: `0` renamed (or would rename); `1` renamed, but the post-rename
validation reported errors (the rename has landed — fix the deck); `2` refused.

**What it does not do.** Evergreen artifacts that carry deck file stems — the
cohort `video-schedule.csv` `deck_file` column — go stale; the report says so
(regenerate with `clm run refresh-overviews SPEC` when the spec declares that
task, else `clm calendar generate` / `clm export outline`). Prose that names the
old stem is not rewritten. Renaming a **topic id** is `clm course renumber`'s
territory (directory renames + cache migration); a `rename-topic` that also
migrates the release ledgers and frozen manifests is a separate follow-up.

```bash
# Preview: every move, the ledger re-key, the cache rows
clm slides rename slides_30_task_templates.de.py slides_30_skills --dry-run
# Apply
clm slides rename slides_30_task_templates.de.py slides_30_skills
```

The committed **recordings ledger** (`<topic>/.clm/recordings-ledger.json`, `clm info recordings`) is keyed by the same stem and is re-keyed in the same step (since {version}, #1007): the deck's recorded parts and its `ack` travel with the rename instead of reporting `orphaned` in `clm recordings report`. A stale entry already under the new stem, or an unreadable recordings ledger, refuses the rename before anything is touched. `--json` reports `recordings_ledger`, `recordings_ledger_entry` and `recordings_ledger_migrated`.

### `clm slides slug-report`

*Added in CLM {version}.*

After a bulk `clm slides assign-ids --accept-content-derived` mints thousands
of ids, **most are fine but a minority are low-information** — single generic
tokens (`data` / `true` / `value`), very short code-identifier-shaped slugs
(`cp` / `df` / `os`), or slugs that hit the 30-char cap and lost their trailing
words. `slug-report` flags just those so you review the minority instead of
scanning every id.

```bash
clm slides slug-report [OPTIONS] PATH
```

`PATH` is a directory of slide files **or** a course spec `.xml` (resolved to
the decks it pulls in, via the same build-faithful logic as `clm course decks`).

| Option | Description |
|--------|-------------|
| `--min-severity low\|medium\|high` | Only show findings at or above this confidence (default `low` = all). `high` = very-short / generic only. |
| `--only bilingual\|split` | Scope a **directory** scan to only bilingual decks (no `.de`/`.en` tag) or only split halves. |
| `--exclude GLOB` | Skip decks matching `GLOB` (matched against the full path **and** each path component, so `--exclude old_decks` skips an `old_decks/` dir). Repeatable. Underscore-prefixed dirs (`_archive/`, …) are skipped automatically (issue #318). |
| `--shipping-only` | Scope a directory scan to decks reachable from course specs (the shipping set). |
| `--specs-dir DIR` | For `--shipping-only`: directory of `*.xml` specs. Default: `<course-root>/course-specs/`. |
| `--data-dir DIR` | Course data directory (contains `slides/`); used for a spec `PATH` or `--shipping-only`. |
| `--json` | Emit a JSON report (per-finding issues + `by_severity` / `by_issue` histograms). |

Quality signals — a flag means "worth a look", **not** "wrong" (`introduction`
is a single token and perfectly good, so it's only `low`):

| Signal | Meaning | Severity |
|---|---|---|
| `very_short` | one token ≤ 3 chars (`cp` / `df` / `os`) | high |
| `generic` | one content-free token (`data` / `true` / `value`) | high |
| `possibly_truncated` | length hit the 30-char cap; trailing words likely lost | medium |
| `single_token` | one token (often fine, e.g. `introduction`) | low |

Only slide/subslide *start* cells are inspected (narrative cells inherit their
slide's id), and a bilingual deck's DE/EN twins — which share an id — yield a
single finding. The exit code is always `0`; this is a report.

Examples:

```bash
clm slides slug-report slides/module_010/                       # everything flagged
clm slides slug-report slides/ --min-severity high              # just the high-confidence ids
clm slides slug-report course-specs/python-course.xml --json    # only the decks that ship
clm slides slug-report slides/ --shipping-only
```

### `clm slides language-coverage`

*Added in CLM {version} as `coverage-report`; renamed to `language-coverage` in CLM {version} (#963, no alias).*

Report **DE/EN completeness** per deck. Among count-mismatch validation errors,
two very different situations hide — a deck that exists in only one language
(needs *translation*, a big job) and a bilingual deck off by a cell or two (a
small *alignment* fix). This separates them by counting `lang="de"` vs
`lang="en"` slide cells per deck.

```
clm slides language-coverage [OPTIONS] PATH
```

`PATH` is a directory of slide files **or** a course spec `.xml` (resolved to
its shipping decks). Each deck unit is classified:

| Status | Meaning |
|---|---|
| `de_only` | DE present, EN missing — needs EN translation |
| `en_only` | EN present, DE missing — needs DE translation |
| `imbalanced` | both present, counts differ — an alignment fix (shown with `Δ`) |
| `balanced` | equal DE/EN counts (not listed unless `--status balanced`) |

Split `*.de.py` / `*.en.py` halves are scored as **one pair**; a half whose
twin is absent counts the missing language as zero (so a lone `.de.py` reads as
`de_only`). Only slide/subslide cells are counted — narrative (voiceover/notes)
cells inherit their slide, so one-language speaker notes don't skew the result.

| Option | Description |
|--------|-------------|
| `--status de_only\|en_only\|imbalanced\|balanced` | Show only decks with this status. |
| `--only bilingual\|split` | Scope a **directory** scan to only bilingual decks or only split halves. |
| `--exclude GLOB` | Skip decks matching `GLOB` (full path **and** each component; repeatable). |
| `--shipping-only` | Scope a directory scan to decks reachable from course specs. |
| `--specs-dir DIR` | For `--shipping-only`: directory of `*.xml` specs. Default: `<course-root>/course-specs/`. |
| `--data-dir DIR` | Course data directory (contains `slides/`). For a spec `PATH` or `--shipping-only`. |
| `--json` | Emit a JSON report (`by_status` counts + per-deck `de_cells`/`en_cells`/`delta`/`status`). |

The exit code is always `0` — this is a report. Examples:

```bash
clm slides language-coverage slides/module_010/                   # everything not balanced
clm slides language-coverage slides/ --status de_only             # just the untranslated decks
clm slides language-coverage course-specs/python-course.xml --json
clm slides language-coverage slides/ --shipping-only
```

### `clm slides sync`

*Cut over to the document-model engine in CLM {version} (#520 Phase 4) — the
former v2 engine (watermark baselines, `task`/`accept` round-trips,
`autopilot`, `baseline`, `diagnose`, `shadow`) is removed. See
`clm info migration`.*

Single-language authoring sync for split-format decks
(`<deck>.de.<ext>` / `<deck>.en.<ext>`, the layout produced by
`clm slides split`). After an author edits **one** half of a pair, `sync`
reconciles the *other* half. It needs both halves on disk: for a **unified**
bilingual deck (both languages in one `slides_x.py` / `.cs`) use
`clm slides suggest-sync` instead — see its section for the boundary table.

`clm slides sync` is an **agent toolkit, not an autonomous solver**, and it
**never calls a model**: it executes the mechanical items deterministically and
*frames* everything needing judgment as decision items an agent answers. The
agent workflow is in `clm info sync-agents`; this section is the per-verb
reference.

```
clm slides sync DECK                       # default → `report` (read-only)
clm slides sync report DECK|DIR [--json] [--since DATE|REF]
clm slides sync apply  DECK|DIR [--decisions FILE|-] [--member KEY]... [--dry-run]
                                [--allow-diverged-companion] [--json]
clm slides sync verify DECK|DIR [--json]   # structural integrity check
clm slides sync record DECK|DIR [--member KEY]... [--provenance WHO]
                               [--allow-diverged-companion] [--json]
```

| Verb | Writes? | Model? | What it does |
|---|---|---|---|
| `report` (default) | no | no | per-member sync state vs the committed ledger, with `is_clean` / `needs_model` / `needs_agent` |
| `apply` | files + ledger | no | executes every mechanical item plus validated `--decisions` answers, per item |
| `verify` | no | no | structural integrity check (did this edit *corrupt* the pair?) |
| `record` | ledger only | no | bank the deck's current verified state in the committed per-topic ledger |

**The engine (#520).** Every verb parses the pair's **≤4 files** (both deck
halves plus any separated voiceover companions) into **one** canonical
bilingual document and diffs it member-by-member, 3-way, against the
**committed per-topic ledger** (`<topic>/.clm/sync-ledger.json`) — the *only*
trust store: no watermark cache, no git-HEAD baseline. Each member is keyed by
a stable handle (`id:<slide-id>` for id'd cells, `pos:<group>/<kind>/<n>` for
id-less shared cells), invariant under the class transitions
(neutral↔localized, id-less→id'd, inline↔companion) — those are diff rows, not
identity changes. A member with **no ledger entry is cold** — framed
`verify_cold` for confirmation, never silently trusted. The one exception is
the member whose halves the engine can compare *directly* (`record_neutral`,
below): there the relationship is observed, not assumed. Ledger files are
committed with the course content; merge conflicts in them are true positives.

**The recorded cell sequence.** A deck section also carries `sequence`: the
deck's cells as both halves last agreed on them, one line per cell
(`<file> <kind> S|L <tags> <fingerprint(s)> <id>`). It is written by a full
`record` and by an `apply` pass that leaves nothing open, and only when the
halves are in sync; every other write keeps the previous one. No verb reads it
yet. It is the base for the coming structural core, so the first clean pass
after an upgrade adds it to each ledger once. Never edit it by hand. In a
merge conflict, take either side or delete the `sequence` key; the next clean
pass records it again.

**Seeding.** A fresh checkout or a never-recorded deck reports every member it
cannot settle by direct comparison as cold. Seed trust once from a verified state: `clm slides sync record DIR`
(gated per pair on the structural verify). `clm slides split` and
`clm slides translate` record freshly-created pairs automatically.

`DECK` is either half (`<deck>.de.<ext>` or `<deck>.en.<ext>`) or the bilingual
stem. `report`, `verify` and `record` sweep a **directory**. `apply` accepts
that same directory when it contains exactly one split pair. Bare
`clm slides sync DECK` is an alias for `report DECK` — **read-only**. Pointing
sync at a `voiceover_*` companion reconciles its deck pair.

**Pairing guard.** Before anything is read or written, sync checks that the
two paths are the two halves of **one** deck — one `.de` and one `.en` half of
the same name (the routing prefix is not required, so `apis.de.py` /
`apis.en.py` is fine). A **swapped** order is auto-corrected with a note;
the same file twice, two same-language halves, two different decks, or a
non-split path is rejected with a usage error. `EN_PATH` is optional — the
twin (or both halves, from a stem) is derived from disk; a missing twin is a
clear usage error, sync never invents a translated half (use
`clm slides translate` for that).

**Separated voiceover companions.** When a deck keeps its voiceover in
companion files (`voiceover_*.de.<ext>` / `voiceover_*.en.<ext>`), the bundle
parse inlines each companion **in memory** and reconciles the narration like
any other member; writes land in the companion files, committed atomically
with the deck halves (≤4 files, one write boundary). A deck that keeps
voiceover both inline and in a companion (mixed), or inconsistently across
the languages, is **refused** with a normalize hint — never silently guessed.

#### `clm slides sync report` (the default verb)

Read-only. Prints one `outcome/action` row per non-in-sync member, then any
deck-level `observations` worth surfacing; exit `0` clean / `1` work pending /
`2` error. The JSON envelope is self-describing (`"schema": 5, "engine": "v3"`)
and carries the stable booleans:

- `is_clean` — nothing to do (also false, with an `observations` entry, when
  the halves' group order visibly diverges — even if no item is framed);
- `needs_model` — at least one framed translation task (`translate_edit` /
  `translate_new`) exists;
- `needs_agent` — judgment beyond translation is required (a conflict, a cold
  member, a normalize refusal).

**A never-recorded deck no longer asks about everything (CLM {version}).**
Members the engine can settle by direct comparison — no ledger entry, both
halves present, declared language-neutral, of kind `code` or `j2`, and agreeing
on every field the differ compares — resolve as the mechanical `record_neutral`
row instead of a `verify_cold` question. It writes **no file bytes**, only the
ledger entry, stamped with provenance `structural`. On the reference corpus that
is ~45% of a cold deck's items. Prose (`markdown`) is excluded even when the two
halves are byte-identical, because a genuinely neutral cell and German prose
copied onto the EN side are indistinguishable to the tool; those stay questions.
The all-cold seeding hint still applies to what remains.

Three `observations` kinds are also printed in the text report:
`group_order_divergence` (the one that suppresses `is_clean`),
`uniform_drift_side` — emitted when three or more `translate_edit` rows exist
and all of them drifted on the *same* language half, the shape a
review-after-translate pass leaves; it carries `side` so you can branch on it
without parsing prose, and it reports rather than recommends: the engine sees
which side moved, never which side is authoritative — and
`verify_translation_batch` (CLM {version}) — emitted when three or more
`verify_translation` rows all diverge from the same recovered base commit
(one editing session); it never changes what a row accepts as an answer.
See `clm info sync-agents`.

Schema 5 (CLM {version}): `verify_translation` and `translate_edit` rows
carry `base_ref` plus per-side `de_diff`/`en_diff` — unified hunks against
the newest commit whose bytes match the ledger's recorded fingerprints — when
that base is recoverable from git (capped walk; rows degrade to the plain
shape when it is not). The text report prints the same hunks under each item.
Beside `base_ref`, `edit_committed` (CLM {version}, #1191) is `true` when the
edit is already committed and `false` when it is only in the working tree.
Schema 4 added the deck's identity and a freshness token to
every pair payload: `deck_key`, `ledger` (the trust store's path), and
`report_id` — a hash of the bundle bytes plus this deck's ledger section.
Echo `report_id` at the top level of the decision document; `apply` refuses
the whole document with exit 2, writing nothing, when the deck has moved on
since the report — and (since CLM {version}) equally when the token is
missing or the document announces the retired schema 3.
See `clm info sync-agents`.

Order divergence frames from the **current** cross-side state whether or not
the ledger carries recorded order trust (CLM {version}): with trust, a
one-sided move is a mechanical `mirror_order`; without it (a cold deck, a
confirm-seeded ledger), the divergence frames an `order_decision` — answer
`de`/`en` to adopt that side's order. An `apply` pass that resolves every
item seeds order trust for the scopes whose sides agree.

A shared un-id'd cell (code, un-id'd markdown) that one half moved into
another slide group or subslide is mirrored mechanically
(`mirror_pool_move`, since CLM {version}, #1142) when the move is proven
without a pairing guess: the moving half holds the cell's recorded content
exactly once, in another group the ledger knows, and the other half still
holds it where it was recorded (same group, same id'd neighbour, same
order among its kind), unedited or edited in place (that edit travels with
the move). A cell the moving half also edited is paired only by
elimination: it must be that half's only lost slot of its kind and its only
unrecorded cell, so that "moved and edited" and "deleted, plus a new cell
added there" give the same result. The destination must have no other
changes of that kind in the same pass. Everything else stays framed as
before: byte-identical cells, a move into a slide new this pass or present
on one half only (a group split: mirror the slide, `remove_vs_split`),
cells both halves moved, a slot the other half deleted or edited too. A
placement answer never carries a cell into another group. Blind spot: a
code cell and a markdown cell swapped with no id'd cell between them leave
no trace in the ledger, so if the other half did that to a cell this half
moved away, the other half's swap is lost silently.

**Mechanical actions** (`apply` executes them deterministically):
`propagate_shared_edit`, `copy_new_shared`, `mirror_remove`, `mirror_tags`,
`mirror_order`, `mirror_pool_move`, `mirror_layout`, the `record_*`
acknowledgements (both sides already agree — ledger-only), the §7.3 transitions (`record_fork`,
`record_unify`, `stamp_twin_id`, `record_key_migration`), and preamble
propagation. (`mirror_remove` fires only when the baseline's halves agreed; a
removal against an already-diverged baseline frames `remove_vs_edit`
instead — the survivor's bytes say nothing about what the removed side held.
It also frames when the removed side holds an unpaired cell that could be
the same member renamed or stripped of its id and edited (Y7) — otherwise a
one-sided rename+edit executes `copy_new_shared` + `mirror_remove`
mechanically and banks the deletion invisibly.
`propagate_preamble` carries the same guard: a one-sided preamble edit on a
baseline whose recorded preamble fingerprints already differed — or whose
twin preamble was empty at base — frames `pending_divergence` (choose a side)
instead of copying the moved side verbatim over the twin.
`stamp_twin_id` fires only when the pairing is ledger-known — the recorded
entry the member resolved to agrees with the stamped side's twin (by content
fingerprint, or pre-fork fingerprint for a fork); a purely positional,
never-recorded adoption frames one `verify_translation` row with every other
row for the member suppressed that pass (no `record_fork`, `mirror_tags`, or
order mirror may execute or bank against a pool-order guess), and `confirm`
banks the pairing so the next report stamps.)
**Framed actions** (need a decision): `translate_edit`,
`translate_new`, `verify_translation`, `conflict_shared`,
`pending_divergence`, `remove_vs_edit`, `unify_choose_body`, `order_decision`,
`stamp_vs_new` (a suspected id-stamp of a vanished positional cell — or of an
id-keyed cell whose twin half is unaccounted, the one-sided rename+edit shape
— answer `treat_as_new` to grow the twin / mirror the removal), `remove_vs_split` (a
removal that may be a group split — answer `remove` when it is a genuine
deletion whose bytes merely coincide with another group's new one-sided cell,
otherwise mirror the inserted slide on the twin and re-report),
`broken_owner` (a companion cell whose `for_slide` matches no slide — answer
`remove` to prune the orphaned narration from every present half; a
same-pass slide *rename* retargets mechanically instead, #650), `conflict_tags` (the
twins' tag sets diverged with no attributable direction — answer `de`/`en` to
mirror **only that side's tag set** onto the twin, bodies untouched; while it
is framed it suppresses the member's other rows — body, layout, and owner —
which re-frame on the next report once the tags are reconciled),
`ambiguous_alignment`, `verify_cold`, `pool_pairing_shifted` (a positional
pool's cross-side pairings are guesses, so its rows are suspended for the
pass, answerless. Two causes, named in the detail: a class transition —
fork/unify/id-stamp — shifted the pool's per-side accounting; resolve the
transition and re-report, #826. Or, since CLM {version}, a half moved AND
edited the pool's un-id'd cells and a cell was also edited on the other
half, so which cell is which cannot be told apart and any content answer
could overwrite another cell's edit; give the moved cells a `slide_id` on
both halves, or put one half's cells back in the other's order, and
re-report, #1130), `pool_placement_divergence` (the two halves place a
positional cell on different sides of an id-keyed sibling — an id-keyed
member present on both halves is a sync point no positional pairing may
cross; answer `de`/`en` to adopt that half's placement — the other half's
cell moves next to it, and since CLM {version} an edit made on only one
half since the last record travels with it, unless both halves moved the
pool's cells (#1130) — or mint a `slide_id`
on the cell and re-report, #906), and friends. Every JSON item carries an
`answers` list — the decision shapes `apply --decisions` accepts for it, `[]`
on mechanical items (nothing to answer) — and a `templates` list with one
ready-to-fill decision row per answer (`choice`, or `body` with a
placeholder, plus `side` where the action needs it; CLM {version}, #1189),
plus the full current cell bytes (`de` / `en`) so an agent can answer
without re-reading files. A report whose
**questions** are all `verify_cold` (a never-recorded deck) carries a
top-level `hint` pointing at `sync record`, the wholesale seeding verb. The
mechanical `record_neutral` rows beside them do not suppress it — branch on
`resolution`, not on every item being `verify_cold`.

`--since DATE|REF` — the **forensic view**: diff against the bundle at a git
ref instead of the ledger ("what changed in this window?"). A ref is used
verbatim; a date/relative time (`"2 days ago"`, `2026-06-21`) resolves to the
last commit at/before it. A *view* only: the ledger is neither consulted nor
written, and the payload labels its baseline `since:<sha>`.

#### `clm slides sync apply`

```
clm slides sync apply DECK|DIR [--decisions FILE|-] [--member KEY]... [--dry-run]
                               [--allow-diverged-companion] [--json]
```

For a directory, `apply` uses the same recursive search as `report` and
warns about unpaired halves. With no pair or more than one pair it exits 2
without writing. For multiple pairs the error lists one path per deck to
pass to `apply`.

Writes, **per item**: every mechanical row executes deterministically; framed
rows execute only with a valid decision from the `--decisions` JSON document
(`{"report_id": "…", "decisions": [{"key": "id:…", "choice": "confirm"} |
{"key": "id:…", "body": "…"}]}`, `-` reads stdin; the `report_id` from
`report --json` is required — a document without it is refused with exit
2). A `remove_localized_side` row (one half of a localized cell was deleted)
takes `choice: "remove"` (remove the other half too) or a `body` (recreate
the deleted half with that text). A row may add `"side": "de"|"en"` **only**
alongside a `body` on a two-sided `verify_cold` or `verify_translation` item —
it names the stale twin to overwrite, turning cold recovery into one pass
instead of hand-editing the file then `confirm`-ing (issue #572) — or on an
id'd localized member that frames no item: that is the German-only fix, which
writes the named half and records the member (a `rewrite_side` result row,
CLM {version}, #1182). `side` is rejected on any other action, and a `body`
without `side` on a member that frames nothing is rejected naming `side`.
A row takes only `key`, `action`, `choice`/`body`/`replace` and `side`: an
unknown field refuses the document (exit 2, CLM {version}, #1189). A
`replace` answer (`{"key": …, "replace": [["old", "new"], …]}`, CLM
{version}, #1171) is a `body` given as edits of the target cell's current
text: pairs apply in order, each `old` matching exactly once, else the row
is rejected and writes nothing. It is offered wherever `body` is on
`translate_edit` (no `side`) and id-keyed `verify_translation` /
`verify_cold` (`side` required).
Each answer is validated individually — a body smuggling a cell delimiter, a
wrong choice, a `side` where it is meaningless, or a stale handle is rejected
with a reason while the valid answers still land. A markdown `body` missing
its leading blank comment line (`#`) is accepted and normalized at write to
the canonical cell shape (CLM {version}, issue #655) — no more validate
warnings on engine output. A single-line j2 macro
member (e.g. `id:title`) takes its `body` as the full replacement j2 line or
as bare text spliced into the macro's quoted argument — the line is replaced
in place (issue #609). The pass is **settled before anything touches disk**
(CLM {version}, issue #1051): a mechanical row whose handle also carries a
framed row the same pass leaves unanswered, rejected or deferred is
**deferred** (status `deferred`, the reason names that framed handle) and
re-derives next pass; then the **structural verify runs over the projected
result**. A violation the pass would *introduce* (one the pair does not
already carry) on a slide — an `id-asymmetry`, a `duplicate-id`, an orphaned
companion cell's `companion-refusal` — withholds that slide group's
**changes**: its rows are not written (status `deferred`, reason
`withheld: this pass's changes would make the structural verify fail on
this member's slide (…)`, listed in `verify_withheld`), the pass is
recomputed without them, and every other group is written and recorded. An
introduced `unify` failure is scoped the same way, to the slides of the
cells it points at, and escalates to everything only if it persists without
their changes; an introduced violation that names no slide (`order-parity`,
a mixed / cross-language layout), or names an id the deck does not have,
withholds **everything — nothing is written**. So `apply` never writes a structural
violation the pair did not already have: a pair that passed `verify` before
still passes it after. The same pre-write step also checks **content
conservation** (CLM {version}, issue #1130), on cell contents alone, never on
how the engine paired DE and EN cells. Over the shared cells of each half:
- content both halves agreed on must survive on each half;
- an edit the ledger never recorded must survive on its half;
- no content may end up with more copies than either half had.

A pass that would break this (typically a moved, un-id'd cell paired with
the wrong twin) is withheld the same way. Its `verify_violations` entry
reads `this pass would remove content both halves agree on from DE: '…'`,
`… would drop an unrecorded edit …` or `… would duplicate content …`. An
explicit answer that discards content (a side choice on a conflict,
`remove`, `body`) exempts exactly the cells it names. If the same rows stay
withheld pass after pass, the cell's pairing is a guess, and `apply` says so
(`no_progress`, below). Give the moved cell a `slide_id` (on both halves),
or move it back, and re-report. The mutated bundle is also re-parsed before anything
touches disk and written atomically (≤4 files); landed items are recorded
into the ledger **on fully resolved members only**, **gated on the
structural verify per slide** (issue #992) once more after the write: a
violation the pair *already* carried does not hold its slide's writes back
(a fix that takes two passes — remove a narrated slide, then answer its
orphaned narration's `broken_owner` — must be able to take the first), but
it withholds that slide group's recording — those landed rows keep their
file writes and their old baseline, stay status `applied`, and are listed
in `verify_withheld` with the reason suffix `(recording deferred: the
structural verify failed on this member's slide — see verify_violations)`;
every other landed member records. Such a violation that names no slide
withholds every recording (`ledger_recorded: false`). A landed row on a
member that still carries an unresolved sibling item — or an answered
`conflict_tags`, which records nothing and defers the same-key recordings so
suppressed body drift is never banked (a divergent-tags fork therefore banks
on the *next* pass) — keeps its file mutation but defers its ledger write:
record-only rows report status `deferred`, file-mutating rows stay `applied`
with the reason suffix `(recording deferred: unresolved sibling item on this
member)`. `--member KEY` limits the pass to the named
handles; `--dry-run` executes and validates everything — including the
pre-write structural verify, so it shows what a real run would withhold from
the write (not which landed rows its post-write gate keeps out of the ledger)
— and writes nothing. Exit
`0` all-applied / `1` residue / `2` error. The ledger gate projects the
voiceover companions like `record`'s does, and takes the same
`--allow-diverged-companion` override (see `record`). Needs no API key.
The `--json` result carries
`counts` (`applied` / `recorded` / `deferred` / `pending` / `rejected` /
`failed` / `skipped`), per-item `items[].status` + `reason`, a top-level
**`left_undone`** list (the rejected / deferred / failed rows — the answered
or mechanical work that did not land, so `wrote: true` + exit 1 is never the
only signal; `pending` rows are the loop's normal state and stay out, #885),
`ledger_recorded` (the ledger was saved with at least one record — it can
be `true` beside a non-empty `verify_violations` since #992),
`verify_violations` (what the pre-write verify withheld changes over, then
what the post-write verify still finds on disk), and `verify_withheld` (the
handles the verify held back: rows whose reason starts `withheld:` were not
written, the others were written but kept out of the ledger), and
**`no_progress`** (CLM {version}, #1150): non-null when the verify held rows
back, the pass changed no file and no ledger baseline, and no answerable row
is still pending. The next report
then frames the same rows, so the same answers repeat the pass forever. It
lists the held `slides` (each with its `unwritten` and `unrecorded`
handles), the slides to `reconcile` by hand (those whose changes cannot be
written; when every change could be, those the pair already fails the
verify on), `deck_wide` (nothing could be written), `answered` (held rows
you answered: change one only if it was not what the author wants, since
a different answer may get through by discarding one half's content) and
an `advice` sentence, which is also echoed to stderr as `NO PROGRESS: …`.
Otherwise stop re-answering, reconcile the named slides by hand so both
halves agree, and re-report. Rejected decisions are additionally echoed to stderr in
both output modes. While an order question (`order_decision`,
`pool_placement_divergence`) is framed in a slide group, that group's
mechanical `mirror_order` rows defer instead of co-executing and re-derive on
the next report ("one order authority", #885, per slide group since CLM
{version}, #1137). The rule stays deck-wide in a pass with an order row that
can reach another group (`~groups`, an `id:` cross-group move, a companion scope,
`mirror_pool_move`) or a group with a cell outside its own bracket. When the
only deck-wide finding is the `order-parity` divergence those deferred mirrors
leave, answered `body` rows on id'd cells still record. Full envelope example:
`clm info sync-agents`.

#### `clm slides sync verify`

```
clm slides sync verify DECK|DIR [--json]
```

Deterministic structural integrity check — **no model, no ledger, writes
nothing**. Confirms the pair is a valid split: it unifies back into one
bilingual source (byte-identical shared cells, matching header, clean
alignment), the `de_id == en_id` symmetry holds, and no `(slide_id, role)`
key is duplicated within a half; warns (never fails) on an id'd cell dropped
vs git `HEAD`, on a cross-side tag-parity mismatch (twin cells whose tag
sets differ — tags are language-independent, and `report` frames the fix as a
tag row), and on an **order-parity** divergence (the halves order their
common id'd cells differently — a group swap or one-sided move). Exit `0` =
structurally sound, `2` = corrupt. Answers *"did
this edit corrupt the pair?"*, not *"is it in sync?"* — run it in CI freely.
The same checks, **over the same companion-inlined projection**, gate every
ledger write (`record`, and `apply`'s ledger updates), so a corrupt pair can
never be recorded as trusted. The order-parity finding is a *warning* in
`verify` output but **blocks the write gate**: an order-divergent pair
refuses `record` and withholds `apply`'s ledger save until one half is
reordered to mirror the other (CLM {version}: the gate used to read the deck
halves alone, so a divergence living in a separated voiceover companion failed
`verify` while `record` blessed it — see `clm info migration`).

#### `clm slides sync record`

```
clm slides sync record DECK|DIR [--member KEY]... [--provenance WHO]
                               [--allow-diverged-companion] [--json]
```

The bless/accept confirmation paths collapsed into one verb: bank the deck's
current state as verified in `<topic>/.clm/sync-ledger.json` so `report`
trusts it until it drifts. Gated on the structural verify — a corrupt pair is
refused untouched (exit `1` when any pair refused). A full record sweeps
stale entries and performs the pos→id key migration when a cell gained an id
(logged); `--member KEY` upserts just the named handles. `--provenance` stamps
who asserted the verification: `record` (default), `agent`, or
`semantic:<model>`.

**Record warns on pending framed items (CLM {version}, Y9).** The structural
gate cannot see every pending state — the localized-pair frames
(`verify_cold`, `verify_translation`, …) are structurally clean — so a warm
deck can carry unanswered questions that `record` would bless wholesale. When
the deck's diff against the ledger still contains *framed* items, `record`
now prints a `warning: … record blesses N pending framed item(s) wholesale:
…` on stderr (and adds a `pending_framed` list to the JSON pair row) naming
each one — review them with `clm slides sync report` first. It still records
(exit `0`): record is the trust verb, but the blessing is no longer silent.
A `--member` subset record warns only for the framed items it actually
blesses; framed items outside the subset earn a `note: … stay pending`
line instead, never a blessing claim. Mechanical residue (e.g.
`record_neutral`) does not warn, and neither does
the first record of a cold deck — with no ledger, nothing is pending against
history.

**The gate reads the separated voiceover companions too (CLM {version}).** It
runs over the same companion-inlined projection `verify` uses, so a divergence
that lives only in the narration — a byte-diverged *shared* companion cell, a
one-sided id'd narrative member, a duplicated companion id — refuses the record
instead of being banked as verified. A pair CLM cannot project at all (mixed /
cross-language layout, or a companion cell whose `for_slide` matches no slide)
is refused for the same reason: the narration could not be checked.
`--allow-diverged-companion` records anyway, but **only** drops the violations
the projection introduced — a corruption in the deck halves themselves still
refuses — and logs each overridden divergence at WARNING. Use it when the
divergence is a deliberate pending state, not to make a message go away.
`clm slides sync apply` takes the same flag for its post-write ledger save.

**Re-recording is git-idempotent (CLM {version}).** A member whose recorded
state (fingerprints, trust state, hash version) is unchanged keeps its existing
`confirmed_commit`, and a ledger whose canonical serialization is byte-identical
is not rewritten at all — so a repo-wide `clm slides sync record DIR` over clean
pairs leaves `git status` clean instead of bumping every committed ledger to the
current HEAD. A provenance stamp a verb applies on its own — `record` by default, `apply`
from the executor — does not count as a change either, so the normal report →
apply → record loop no longer rewrites every touched member on every pass. A
`--provenance` you actually **type** always records fresh, including
`--provenance record` used deliberately to reset a stale `semantic:<model>`
attribution, and a later automatic pass does not demote it. The `--json` envelope reports the per-pair
`ledger_changed` boolean and a top-level `unchanged` pair count; the text output
appends `(unchanged)` for a write-free pair.

`confirmed_commit` is the repo `HEAD` at the time the entry was last written
with a real change. It does **not** contain the recorded state — `record` runs
*before* you commit — and it is provenance for humans reading a ledger diff, not
an input to any verdict.

**Concurrent runs on sibling decks are safe (CLM {version}).** A topic ledger is
one file holding independent per-deck sections, and every verb reads the whole
file and writes it back. Saves now merge: sections another run changed while
this one was working are preserved, and only the sections this run actually
modified are overwritten. Two `sync apply` runs on different decks of the same
topic no longer silently revert each other. Concurrent runs on the *same* deck
still cannot be ordered without a lock — the later writer wins and logs a
warning — so parallelize by deck, not within one.

### `clm slides translate`

*Added in CLM {version}. Alias: `clm slides bootstrap`. Agent-toolkit verbs since CLM {version} (#961); the in-process model moved behind `autopilot`.*

Cold-start translation of a **single-language** deck into its other-language
split half. When an author has written only `slides_x.de.<ext>`, this
synthesizes `slides_x.en.<ext>` (and vice-versa) as a complete translation of
the whole deck — the one thing `clm slides sync` deliberately refuses to do
(sync only fills per-cell gaps inside an *already-existing* pair). After the
twin exists, keep the two halves in step with `clm slides sync`; run
`clm slides unify` for a single bilingual file.

**Code is mostly not translated — the `lang` tag decides.** A cell with **no**
`lang` attribute is *shared* and copied **byte-for-byte** into both halves; only
**`lang`-tagged** cells are translated. Idiomatic code carries no `lang` tag, so
it is copied verbatim; a code cell whose string literals / comments are shown to
the learner carries `lang=` and is translated through a prompt that keeps every
identifier byte-identical. This is the same model `clm slides sync` and the
validator already use — there is no new marker.

**Verbs** (bare `translate SOURCE` is `report SOURCE`; see `clm info sync-agents`
→ "Cold-starting a twin" for the agent loop):

- `report SOURCE [--to] [--dry-run] [--json]` — read-only, no model, no key.
  Twin **absent**: reports the translatable/copied counts and points at `task`
  (exit `1`). Twin **present**: the read-only v3 sync diff (exit `0` clean /
  `1` pending items / `2` unparseable) — the deck is never re-translated or
  doubled.
- `task SOURCE [--to] [--glossary]` — frame the whole-deck cold start as ONE
  JSON task document: instructions, every cell with its translation role and
  source body (shared cells as `copy` rows so you see the whole plan), the
  role prompts (prose / identifier-preserving code / title), the glossary when
  one resolves, `answer_schema`, and the freshness tokens
  (`source_fingerprint`, `companion_fingerprint`) that `accept` re-checks. No
  model, no API key. Exit `2` when the twin already exists or the source is not
  a single split half.
- `accept SOURCE [--to] --answer FILE|- [--force] [--dry-run] [--json]` —
  validate the answer (shape + freshness + coverage of exactly the framed
  cells) and write the twin and voiceover companion through the ordinary
  bootstrap engine: EN-authority shared `slide_id`s minted onto **both**
  halves, the pair recorded in the committed sync ledger — the same
  post-conditions the autopilot bootstrap guarantees. Nothing is written on
  any validation failure. Exit `0` written · `1` written but the ledger record
  was withheld · `2` rejected / error.
- `autopilot SOURCE [options]` — the in-process OpenRouter translation for the
  agent-less human: same engine and post-conditions, judgment by the embedded
  model instead of an answer document. Key-gated (see below); never in CI.

**Direction** is inferred from the source half's `.de` / `.en` tag (`.de.py` →
produces `.en`). Override with `--to en|de`. The source **must** be one split
half: a bilingual deck stem (no tag) is rejected with a hint to run
`clm slides split` first.

**Voiceover companion in lockstep.** If the source half has a `voiceover_*`
companion, `task` frames its cells beside the deck's and `accept` writes the
matching `voiceover_*.<lang>.py` (in the same `voiceover/` subdir or sibling
location), preserving each cell's `for_slide` / `vo_anchor` anchors. An existing
target companion is left untouched (framed as skipped); only
`autopilot --force` regenerates one.

**Key and `.env` (autopilot only).** `autopilot` needs
`$OPENROUTER_API_KEY` (or `$OPENAI_API_KEY`); it walks up from the deck and
loads the first `.env` it finds (skip with `--no-env-file`). On the bootstrap
path a missing key is a hard stop — exit `1`, nothing written. `report`,
`task`, and `accept` never consult a key.

**Translation conventions (glossary).** Point `--glossary` at a Markdown file (a
style note plus a term glossary) to pin a target-language register and keep or
translate technical terms consistently across the deck. If `--glossary` is
omitted, the commands auto-discover `clm-glossary.<target-lang>.md` walking up
from the deck (the same walk-up as `.env`), so a course keeps its glossary next
to its slides and needs no flag. On `task` the glossary is folded into the
framed prompts and carried in the payload; on `autopilot` it is appended to the
translation system prompt and folded into the translation cache key: editing the
glossary invalidates affected entries by cache miss, while decks translated
without a glossary keep the bare key (no flag-day invalidation).

```
clm slides translate [OPTIONS] SOURCE            # = report (read-only)
clm slides translate task SOURCE [--to] [--glossary]
clm slides translate accept SOURCE --answer FILE|- [--to] [--force] [--dry-run] [--json]
clm slides translate autopilot SOURCE [--to] [--force] [--translation-model TEXT]
                                         [--glossary PATH] [--cache-dir PATH]
                                         [--no-cache] [--no-env-file] [--json]
clm slides bootstrap ...                         # alias of translate
```

| Option (verb) | Description |
|--------|-------------|
| `--to [en\|de]` (all) | Target language. Default: the opposite of SOURCE's `.de`/`.en` tag. Override when a source mixes/omits lang tags. |
| `--dry-run` (report) | Preview only: show the target path and how many cells would be translated vs copied (and the companion), and write nothing. |
| `--dry-run` (accept) | Validate the answer fully (shape + freshness + coverage) and write nothing. |
| `--answer FILE\|-` (accept) | The answer document framed by `task`: a file path, or `-` for stdin. |
| `--force` (accept, autopilot) | Overwrite a twin (and companion) that exists now — for `accept`, one that appeared after framing. |
| `--glossary PATH` (task, autopilot) | Translation conventions file (Markdown) folded into the prompts. Default: auto-discover `clm-glossary.<target-lang>.md` walking up from SOURCE's directory. |
| `--translation-model TEXT` (autopilot) | OpenRouter model used to translate the deck (default: `anthropic/claude-sonnet-4-6`). |
| `--cache-dir PATH` (autopilot) | Directory holding the translation cache. Lookup: flag → `$CLM_CACHE_DIR` → `tool.clm.cache_dir` → `<project-root>/.clm-cache/`. |
| `--no-cache` (autopilot) | Do not read or write the translation cache. |
| `--no-env-file` (autopilot) | Do not auto-load a `.env` file. |
| `--json` (report, accept, autopilot) | Emit a JSON report / outcome envelope. |

Exit codes: `report` — `0` pair in sync, `1` cold start pending (twin absent)
or pending sync items, `2` error; `task` — `0` emitted, `2` cannot frame;
`accept` — `0` written, `1` written but the ledger record was withheld, `2`
rejected / error (nothing written); `autopilot` — `0` wrote the new half (or
the existing pair is in sync), `1` pending sync items **or** no API key
(nothing written), `2` a hard error.

The `report --json` payload for a cold start carries `action: "cold-start"`,
the translatable/copied counts, the companion name, and a `verbs` map with the
exact `task` / `accept` / `autopilot` invocations. `accept --json` carries
`applied`, `action`, `written` (the files written), `cells_translated` /
`cells_copied` / `ids_assigned`, `ledger_recorded`, and the `companion`
(`action`, `target`) or `null`; a rejection emits the shared rejection envelope
(`applied: false`, `outcome: "rejected"`, `reason`). The `autopilot --json`
report is unchanged (`action` `bootstrapped` / `synced`, `ledger_recorded`,
per-action details); `report --dry-run --json` carries `mode: "dry-run"`, the
`action` that *would* run, and the counts.

Examples:

```bash
# Author wrote only slides_x.de.py — the agent loop (no API key):
clm slides translate slides/topic/slides_x.de.py --json  # report: what to do
clm slides translate task slides/topic/slides_x.de.py > task.json
# … translate the framed cells, echo the fingerprints, cover every row …
clm slides translate accept slides/topic/slides_x.de.py --answer answer.json

# Preview without translating (no key needed).
clm slides translate slides/topic/slides_x.de.py --dry-run

# The human one-shot (needs $OPENROUTER_API_KEY / $OPENAI_API_KEY).
clm slides translate autopilot slides/topic/slides_x.de.py

# Re-bootstrap over an existing (e.g. stale) twin.
clm slides translate autopilot slides/topic/slides_x.de.py --force

# Force the direction (e.g. a source that mixes/omits lang tags).
clm slides translate task slides/topic/slides_x.de.py --to en

# After bootstrapping, keep the halves in step, or merge to a bilingual file.
clm slides sync slides/topic/slides_x.de.py
clm slides unify slides/topic/slides_x.de.py
```

### `clm slides coverage`

*Added in CLM {version}. Agent-toolkit verbs since CLM {version} (#963); the in-process Ollama judge moved behind `autopilot`.*

Check whether each slide's bullets are covered by the voiceover that
follows it. The `report`/`accept` loop needs **no Ollama daemon and never
imports the Ollama client** — only `autopilot` talks to a model. Verdicts
are cached in the LLM cache database keyed by
`(slide_hash, voiceover_hash, prompt_version, lang)` so re-runs are free
when the deck hasn't changed. Findings are emitted at `warning` severity.

Per-language: a paired DE/EN slide produces two independent checks (DE
slide vs. DE voiceover, EN slide vs. EN voiceover) cached as separate
rows. Bullets with no voiceover at all are reported as warnings without
any judgment. Non-bulleted slides (heading-only, image-only, code-only)
are skipped silently. Workshop slides (cells inside a `workshop` /
`end-workshop` scope) are also skipped; the summary reports the count of
excluded workshop slides.

**Verbs** (bare `coverage PATH` is `report PATH`; see `clm info
sync-agents` → "Judging voiceover coverage" for the agent loop):

- `report PATH [--dump] [--json] [--cache-dir]` — read-only, no model.
  Frames the judgment: one item per (slide, lang) pair — `pending` pairs
  carry the bullets, the voiceover, and the `slide_hash` /
  `voiceover_hash` freshness tokens an answer must echo; `cached` pairs
  carry their banked verdict; `no-voiceover` pairs surface as findings
  immediately. The judge's system prompt is embedded verbatim in
  `instructions`, the `answer_schema` beside it. Exit `1` while findings
  exist or pairs are pending, `0` when everything is covered. `--dump`
  keeps its old behavior (print cached verdicts; PATH ignored).
- `accept PATH --answer FILE|- [--cache-dir] [--dry-run] [--json]` —
  validate the answer (shape + per-pair freshness + coverage of exactly
  the pending pairs + verbatim bullet texts) and bank each verdict into
  the same cache rows the embedded judge wrote, then re-emit the
  findings. Nothing is banked on any validation failure. Exit `0` banked
  and no findings · `1` banked but findings remain · `2` rejected.
- `autopilot PATH [options]` — the legacy in-process Ollama judge for
  the agent-less human: same cache keys and findings, judgment by the
  embedded model. Falls back to cache-only mode when the daemon is
  unreachable (cached verdicts surface, fresh pairs are skipped).

```
clm slides coverage [OPTIONS] PATH            # = report (read-only)
clm slides coverage report PATH [--dump] [--json] [--cache-dir DIR]
clm slides coverage accept PATH --answer FILE|- [--cache-dir DIR] [--dry-run] [--json]
clm slides coverage autopilot PATH [--llm-model TEXT] [--ollama-url URL]
                                          [--llm-timeout SECONDS] [--cache-dir DIR]
                                          [--report-only] [--json]
```

| Option (verb) | Description |
|--------|-------------|
| `--dump` (report) | Print a readable text dump of cached verdicts instead of framing. PATH is ignored. Combine with `--json` for machine output. |
| `--answer FILE\|-` (accept) | The answer document framed by `report`: a file path, or `-` for stdin. |
| `--dry-run` (accept) | Validate the answer fully and bank nothing. |
| `--cache-dir PATH` (all) | Directory for the LLM cache. Lookup order: flag → `$CLM_CACHE_DIR` → `tool.clm.cache_dir` in `pyproject.toml` → `<project-root>/.clm-cache/`. |
| `--llm-model TEXT` (autopilot) | Ollama model name (default: `qwen3:30b`). |
| `--ollama-url TEXT` (autopilot) | Base URL of the Ollama daemon (default: `$OLLAMA_URL` or `http://localhost:11434`). |
| `--llm-timeout SECONDS` (autopilot) | Per-call timeout (default: 120s — cold-load on a 30B local model can exceed 60s). |
| `--report-only` (autopilot) | Skip cache writes; reads still happen. |
| `--json` (report, accept, autopilot) | Emit a JSON report / outcome envelope. |

Examples:

```bash
clm slides coverage slides_x.de.py --json        # report: framing + cached verdicts
clm slides coverage report slides/module_010/    # frame a whole module sweep
clm slides coverage accept slides_x.de.py --answer answer.json
clm slides coverage autopilot slides_x.de.py     # in-process sweep (needs Ollama)
clm slides coverage report --dump --json | jq .  # machine-readable cache dump
```

### `clm slides split`

Split a bilingual `.py` slide file into `<basename>.de.<ext>` and
`<basename>.en.<ext>` companions. Cells with `lang="de"` go to the DE
file, `lang="en"` to the EN file, and shared cells (no `lang` — j2
directives, language-neutral code) are copied verbatim to both. The
bilingual `# {{ header("DE", "EN") }}` macro call is rewritten into
sibling-macro form `# {{ header_de("DE") }}` (DE file) /
`# {{ header_en("EN") }}` (EN file), and the matching `# j2 from
'macros.j2' import header` directive is rewritten in parallel so each
file imports only the macro it uses.

The companion sibling macros `header_de(title_de)` and
`header_en(title_en)` are defined in
`src/clm/workers/notebook/templates_python/macros.j2` alongside the
existing two-arg `header(title_de, title_en)`. The macros render
byte-identical DE/EN cell text to the bilingual macro on a per-language
basis, so a split-format build produces the same per-language notebooks
as a bilingual build of the same content.

```
clm slides split [OPTIONS] SOURCE
```

| Option | Description |
|--------|-------------|
| `--force` | Overwrite existing `.de.py` / `.en.py` companions if present |
| `--report-only`, `--dry-run` | Compute the split and report what would be written without modifying files |
| `--no-record` (alias `--no-watermark`) | Do not record the freshly-split pair in the committed sync ledger |
| `--json` | Emit a JSON report |

Examples:

```bash
clm slides split slides_intro.py
clm slides split slides_intro.py --report-only
clm slides split slides_intro.py --force      # overwrite stale companions
```

Round-trip with `clm slides unify` is byte-identical:
`unify(*split(deck.py)) == deck.py`. Hard prerequisite: every slide
carries a valid `slide_id` (Phase 3 enforces this with a warning,
escalating to error in CLM 1.8) — `unify` pairs adjacent DE/EN cells
by matching id. Since CLM {version} the parser recognises the deck's
own comment token (`# %%` for Python/Rust, `// %%` for C#/C++/Java/TS),
so split/unify and the rest of the authoring tooling work on every
supported prog_lang — the token is derived from the file extension.

**Missing slide_id (issue #255).** Since CLM {version}, `split` emits a
`warning:` (to stderr; does not fail) when SOURCE contains `slide`/`subslide`
cells without a `slide_id` — the same cells the validator's missing-slide_id
error covers. The split halves would fail `clm slides validate` and could pair
only by adjacency in `unify`/`sync`. `split` never mints ids itself (it is a
byte-faithful structural transform) — run
`clm slides assign-ids <dir> --accept-content-derived --accept-code-derived`
on the bilingual source first, then re-split.

**Preamble code (issue #253).** Since CLM {version}, `split` emits a `warning:`
(to stderr; does not fail) when SOURCE has executable code between the
`# {{ header(…) }}` macro call and the first `# %%` cell. The split itself stays
byte-identical (the code is copied to both halves), but such code folds into the
**title markdown** at build time and is **not render-neutral** between the
bilingual and split forms. `split` never rewrites the source — run
`clm slides normalize` (the `preamble_code` op) first to wrap the code in its own
`# %%` cell, then re-split.

**Sync ledger record (CLM {version}).** After writing both halves, `split`
records the pair in the committed sync ledger
(`<topic>/.clm/sync-ledger.json`) — the same write path as
`clm slides sync record`. The two halves are in-sync **by construction**, so
this is safe — and it means the next `clm slides sync` sees a
single-language edit as an *edit* to propagate, rather than reading every
member as cold. Recording is best-effort: if the pair refuses to parse (e.g.
id-less localized cells) the split still succeeds and emits a `warning:`.
Pass `--no-record` to skip it; a `--report-only` run records nothing.

**Voiceover companion.** If SOURCE has a sibling voiceover companion
(`slides_<name>.py` → `voiceover_<name>.<ext>`), `split` splits it in
lockstep into `voiceover_<name>.de.<ext>` / `voiceover_<name>.en.<ext>`,
routing each narration cell by its `lang` and preserving `for_slide` /
`vo_anchor` verbatim. Without this the companion would be orphaned — the
build would find no companion next to either split half. `--force`
covers overwriting existing companion halves, and the refusal is atomic
(if any deck or companion target exists without `--force`, nothing is
written). Splitting a deck that has no companion creates no
`voiceover_*` files.

### `clm slides unify`

The inverse of `clm slides split`. Combine `<basename>.de.<ext>` and
`<basename>.en.<ext>` into the bilingual `<basename>.<ext>` companion. Pairs
adjacent DE/EN cells by matching `slide_id`, treats shared cells as
alignment points (must be byte-identical between the two inputs —
divergent shared content is an error), and rebuilds the bilingual
`# {{ header("DE", "EN") }}` macro from the split forms.

```
clm slides unify [OPTIONS] DE_SOURCE EN_SOURCE
```

| Option | Description |
|--------|-------------|
| `--target FILE` | Explicit bilingual target path. Defaults to the basename shared by the two sources (e.g. `foo.de.<ext>` + `foo.en.<ext>` → `foo.<ext>`). |
| `--force` | Overwrite an existing target file if present |
| `--report-only`, `--dry-run` | Compute the unified text and report what would be written without modifying files |
| `--json` | Emit a JSON report |

Examples:

```bash
clm slides unify slides_intro.de.py slides_intro.en.py
clm slides unify slides_intro.de.py slides_intro.en.py --target out.py
clm slides unify slides_intro.de.py slides_intro.en.py --report-only
```

Divergent shared cells fail with `error: shared cell content
diverges …`. The same divergence is surfaced by
`clm validate <topic_dir>` (and, since CLM {version}, by a non-quick
single-file `clm validate` on either half) and refused at build time — see
"Split-source build routing" under `clm build` above for the
build-time gate.

**Voiceover companion.** If the pair has voiceover companions
(`voiceover_<name>.de.<ext>` / `voiceover_<name>.en.<ext>`), `unify` recombines
them in lockstep into `voiceover_<name>.<ext>` — the inverse of `split`'s
companion split, byte-identical. The recombined companion is written to the
**same directory** the split companions lived in (a `voiceover/` subdirectory
stays foldered; see `clm slides tidy`). `--force` also covers overwriting an
existing companion target.

### `clm slides tidy`

Relocate a topic's authoring **sidecars** between the flat and foldered
layouts. Sidecars are the files that are *not* core source and never reach
output: voiceover companions (`voiceover_*.<ext>`) and HTTP-replay cassettes
(`*.http-cassette.yaml`). `tidy` moves them into per-type subdirectories so a
topic directory holds only the `slides_*.<ext>` sources and genuine output
companions (`img/`, `drawio/`):

```
topic_070_rag_introduction/
├── .clm/cassettes/ ← *.http-cassette.yaml      (was: loose in the topic dir)
├── voiceover/      ← voiceover_*.<ext>         (was: loose in the topic dir)
├── drawio/  img/   ← output companions (unchanged)
└── slides_010_*.de.py  slides_010_*.en.py      ← core sources
```

`--layout sibling` flattens the sidecars back out. Both layouts are fully
supported everywhere (build, `extract`/`inline`/`sync`, `split`/`unify`,
`validate`); `tidy` is just the bulk reorganizer. The cassette folder is
`.clm/cassettes/` (cassettes are a committed build input, so they live in the
build-internal `.clm/` tree); the historical top-level `cassettes/` and
`_cassettes/` are still read and are **consolidated** into `.clm/cassettes/` by
`--layout subdir`. `voiceover/` stays a top-level folder (the author edits its
narration).

```
clm slides tidy [OPTIONS] PATH
```

`PATH` may be a single slide/sidecar file, a topic directory, or a whole course
tree (walked recursively).

| Option | Description |
|--------|-------------|
| `--layout [subdir\|sibling]` | Target layout. `subdir` (default) moves sidecars into `voiceover/` / `.clm/cassettes/`; `sibling` flattens them back. |
| `--dry-run` | Print the planned moves/deletes without touching any file. |
| `--voiceover` / `--no-voiceover` | Include/exclude voiceover companions (default: include). |
| `--cassettes` / `--no-cassettes` | Include/exclude cassettes and the pruning of transient staging markers (default: include). |
| `--no-git` | Use plain file moves instead of `git mv` for tracked files. |
| `--json` | Emit a JSON report. |

Behavior:

- **Moves** use `git mv` for tracked files (history follows the file), falling
  back to a plain move for untracked files or outside a repo.
- **Transient** cassette staging markers (`*.http-cassette.yaml.staging-*` and
  their `.completed` companions) are **deleted**, not moved — they regenerate.
- A file already at its target is a **no-op** (the command is idempotent).
- A sidecar present in **both** layouts is a **conflict**: that one move is
  skipped (nothing is clobbered) and the command exits **2**. Reconcile the
  duplicate (`clm validate` flags it too) and re-run.
- A `voiceover/` / `.clm/cassettes/` / legacy `cassettes/` / `_cassettes/`
  directory emptied by a move is removed (an emptied `.clm/` left by the cassette
  move is pruned too).

Exit codes: `0` done (or dry-run printed); `2` one or more conflicts were
skipped.

```bash
clm slides tidy slides/module_550/topic_070 --dry-run
clm slides tidy slides/module_550/topic_070            # -> subdir layout
clm slides tidy slides --layout sibling                # flatten a whole tree
clm slides tidy slides/module_550 --no-cassettes       # voiceover companions only
```

### `clm slides language-view`

*Removed in CLM 1.8: the flat alias `clm language-view` no longer exists — use this group-qualified form.*

Extract a single-language view of a bilingual slide file. Each cell is
preceded by an `[original line N]` annotation so edits can be mapped back.

```
clm slides language-view FILE {de|en} [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `--include-voiceover` | Include voiceover cells |
| `--include-notes` | Include speaker-notes cells |

Examples:

```bash
clm slides language-view slides_intro.py de
clm slides language-view slides_intro.py en --include-voiceover
clm slides language-view slides_intro.py en --include-notes
```

### `clm slides suggest-sync`

*Removed in CLM 1.8: the flat alias `clm suggest-sync` no longer exists — use this group-qualified form.*

Compare a **unified bilingual deck** (one file with de and en cells
co-located) against git HEAD and detect asymmetric edits: cells changed in
one language without a matching change in the other. Suggests which cells
need a translation update. Read-only — it never modifies the file — and
works for any percent-format source (`.py`, `.cs`, `.cpp`, …).

> **Scope boundary — which sync tool?** Two layouts exist, and each has its
> own tool (CLM {version}+, issue #981):
>
> | Deck layout | Files | Tool |
> |---|---|---|
> | **Unified** (both languages in one file) | `slides_x.py` / `slides_x.cs` … | `clm slides suggest-sync` (read-only suggestions vs git HEAD; MCP `slides_suggest_sync`) |
> | **Split** (one language per file, produced by `clm slides split`) | `slides_x.de.py` + `slides_x.en.py` | `clm slides sync` (ledger-backed reconciliation that *writes* the other half; MCP `slides_sync_report`) |
>
> `clm slides sync` cannot read a unified deck (it needs both halves on
> disk), and `suggest-sync` has no write path — it is a diff-based
> suggester, not a reconciler. The unified layout is still authored (the
> whole C# course, part of the Python course), so `suggest-sync` is a
> first-class verb on `clm slides --help`; it was hidden as "plumbing" in
> earlier CLM {version} releases, which made it undiscoverable by the agents
> it serves.

```
clm slides suggest-sync [OPTIONS] FILE
```

| Option | Description |
|--------|-------------|
| `--source-language [de\|en]` | The language that was edited (auto-detected if omitted) |
| `--json` | Output as JSON |

Examples:

```bash
clm slides suggest-sync slides_intro.py
clm slides suggest-sync slides_intro.py --source-language de --json
```

### `clm voiceover`

The written-narration **text layer**: move voiceover cells between a deck and
its companion `voiceover_*.<ext>` file. Since the CLM {version} harvest
cutover the group holds only `extract`, `inline`, and `inline-notes` — every
video-side verb (transcription, alignment, backfill, the one-shot pipeline)
lives under `clm harvest` (see below), and the group-level artifact-cache
flags moved there with them.

#### `clm voiceover extract`

*Removed in CLM 1.8: the flat alias `clm extract-voiceover` no longer exists — use this group-qualified form.*

Extract voiceover cells from a slide file to a companion `voiceover_*.<ext>`
file, linked via `slide_id`/`for_slide` metadata. Content cells without
`slide_id` get auto-generated IDs before extraction.

Since CLM {version}, **only `voiceover`-tagged cells are extracted by default**;
`notes` (speaker-notes) cells stay inline in the deck. Speaker notes are short
and belong with the slide they annotate, and keeping them out of the companion
makes `voiceover_*` a pure narration file (the old behavior — bundling notes
into a file named "voiceover" — confused authors and tooling alike). Notes still
reach the **trainer** and **recording** outputs from their inline position; the
build filters by tag regardless of where a cell lives. Pass `--include-notes` to
restore the old behavior and extract both `voiceover` and `notes` cells. The
build merge always reads both tags back, so companions that still contain notes
(from before this change, or via `--include-notes`) keep working unchanged.

Since CLM {version}, that ID generation is **twin-aware** on a split half
(`*.de.py` / `*.en.py`): when the sibling exists on disk with a matching slide
count, an id-less slide adopts the twin's `slide_id` instead of minting a
divergent slug (the #162 defensive). This keeps `de_id == en_id` when you
extract the two halves separately, so their companions' `for_slide` sets agree
— without it, per-language extraction would mint independent slugs and one
language would silently ship with missing narration (which `clm validate`'s
#162 detectives now flag). Bilingual decks are unaffected.

Since CLM {version} (#242), a voiceover for the **title slide** — the one
generated by the j2 `header()` / `header_de()` / `header_en()` macro, which
carries no `slide_id` of its own — is anchored by the conventional
`for_slide="title"`. `extract` recognizes the title macro and stamps it; the
build merge and `clm voiceover inline` anchor it back to the title slide, so a
title greeting round-trips and builds in companion form exactly as it does
inline. Companions extracted before the fix (which carried `slide_id="title"`
with no `for_slide`) still merge — no re-extract needed. Since CLM {version}
(#246), the greeting's **exact position** within the opening segment is also
preserved: a greeting authored *before* the title slide's trailing `keep`/code
cells gets a title-macro `vo_anchor` (`tm:title#0`) so the merge restores it
right after the title slide rather than at the end of the title group. Legacy
companions with no `vo_anchor` keep the group-end placement.

**Paired extract (auto-pairing), since CLM {version}.** When `FILE` is a split
half (`<deck>.de.<ext>` / `<deck>.en.<ext>`) whose twin exists on disk, both
companions are extracted in **one op** by default: the two halves are first
minted with **EN-authority** `slide_id`s across both at once (the slug comes
from the EN heading, stamped identically on both halves), then each half is
extracted, and all writes commit atomically. This is stronger than extracting
the halves one at a time — the `for_slide` sets agree *by construction* and the
result is independent of which half you point at. The routing prefix is not
required, so `apis.de.py` / `apis.en.py` pairs too. Pass `--single` to extract
only `FILE`'s own companion (the legacy per-half behavior); `--both` forces the
paired form and errors if there is no twin. If the two halves are not
structurally alignable (divergent shared cells / mismatched cell count), the
paired extract **refuses** rather than risk divergence — reconcile them first
(e.g. `clm slides sync`). A bilingual deck (no `.de`/`.en` twin) always extracts
a single companion. The `--json` output for a paired extract carries
`"paired": true` and a `"companions"` array (one entry per half); a single
extract keeps the flat object.

Since CLM {version}, each extracted cell also records a `vo_anchor`
attribute identifying its **immediate predecessor cell** — `id:<slide_id>`
when that cell carries an id, otherwise `fp:<body-fingerprint>` — with a
trailing `#<n>` occurrence ordinal to disambiguate repeated cells in the
same slide group. `vo_anchor` lets `clm voiceover inline` restore each
voiceover to its **exact** original position rather than to the end of its
slide group. It is body-only and occurrence-qualified, so editing a
sibling cell's tags, inserting unrelated slides, or the build's blank-line
cleanup between extract and inline does not move the voiceover.

Since CLM {version} (#247), a j2 macro cell embedded *mid* slide-group — an
inline widget, say — is also an eligible anchor. A voiceover authored after
such a cell anchors to it (by body fingerprint, which is stable because the
companion merge runs *before* j2 expansion) and is restored to its slot
*after* the macro, rather than being hoisted in front of it. The title-slide
macro keeps its dedicated `tm:title#0` anchor (#246).

Since CLM {version}, extract **refuses to overwrite an existing companion**
unless `--force` is given (it raises rather than writing, leaving both files
untouched). The companion is *rebuilt* from the slide's current voiceover
cells, so a blind overwrite would discard anything that lives only in the
companion (hand-edits, or cells whose owning slide was removed). This
mirrors `clm slides split`'s `--force` contract.

```
clm voiceover extract [OPTIONS] FILE
```

| Option | Description |
|--------|-------------|
| `--force` | Overwrite an existing companion (rebuilds it from the slide's voiceover cells, discarding companion-only content). Without it, an existing companion is left untouched and the command errors. For a paired extract this is **all-or-nothing**: it refuses if *either* companion exists. |
| `--both` | Force the paired extract (both companions of a split deck). Auto-detected on a split half whose twin exists; passing `--both` errors if there is no twin. |
| `--single` | Extract only `FILE`'s own companion, even on a split half whose twin exists — opt out of the default auto-pairing. |
| `--include-notes` | Also extract `notes` (speaker-notes) cells. By default only `voiceover` cells move and notes stay inline in the deck. |
| `--layout [subdir\|sibling]` | Where to write the companion: `subdir` creates/uses a `voiceover/` folder; `sibling` writes next to the slide. Default (since CLM {version}): the `voiceover/` subdir, unless the deck already has a sibling companion (kept a sibling) or a course default is set. See `clm slides tidy`. |
| `--dry-run` | Preview changes without modifying files |
| `--json` | Output as JSON |

Reading is always layout-agnostic — `inline`, `sync`, `validate`, and the build
find the companion whether it sits next to the slide or in a `voiceover/`
subdirectory. `--layout` only chooses where a **newly written** companion lands.

Examples:

```bash
clm voiceover extract slides_intro.py                 # bilingual: single companion
clm voiceover extract slides_intro.de.py              # split half: auto-pairs both companions
clm voiceover extract slides_intro.de.py --single     # split half: this half only
clm voiceover extract slides_intro.de.py --layout subdir   # write into voiceover/
clm voiceover extract slides_intro.py --dry-run
clm voiceover extract slides_intro.de.py --force
```

#### `clm voiceover inline`

*Removed in CLM 1.8: the flat alias `clm inline-voiceover` no longer exists — use this group-qualified form.*

Inline voiceover cells from a companion `voiceover_*.<ext>` file back into the
slide file. The companion is deleted **only when every cell is placed**.

Since CLM {version}, each voiceover is re-inserted immediately after the
predecessor cell recorded in its `vo_anchor` (resolved within the owning
slide group only — it never crosses into another slide). If that anchor
cell was edited away or removed, inline falls back to the end of the
`for_slide` group and counts the cell as **relocated**; if the owning slide
is gone entirely (e.g. its `slide_id` was renamed), the cell is
**unmatched**. Both cases are reported rather than silently misplaced:

- **Unmatched cells are no longer dumped at the end of the slide.** Since
  CLM {version}, when any cell is unmatched the companion is **kept**,
  rewritten to hold exactly the unmatched remainder (with `for_slide` /
  `vo_anchor` intact), and the command **exits non-zero** — so a clean,
  recoverable source of truth always survives. Fix the slide `slide_id`(s)
  and re-run inline to place the rest. (Previously the companion was
  deleted unconditionally and the leftovers stranded at EOF — a data-loss
  footgun.)
- The text summary appends `N cell(s) relocated …` / `N cell(s) could not
  be matched …` / `companion … retained …`.
- `--dry-run` prints a per-cell placement line — `+` anchored, `!`
  relocated, `?` unmatched — with the target line, so you can confirm
  placement before writing.
- `--json` adds `relocated_cells`, `companion_retained`, and a `placements`
  array (each entry: `for_slide`, `anchor`, `status`, `after_line`,
  `after_header`).

```
clm voiceover inline [OPTIONS] FILE
```

| Option | Description |
|--------|-------------|
| `--dry-run` | Preview changes (incl. per-cell placement report) without modifying files |
| `--json` | Output as JSON (incl. `relocated_cells`, `companion_retained`, `placements`) |

Examples:

```bash
clm voiceover inline slides_intro.py
clm voiceover inline slides_intro.py --dry-run
```

#### `clm voiceover inline-notes`

Migration helper (CLM {version}): move **speaker-notes** cells from companions
back inline into their decks, leaving the `voiceover` cells in the companion.
Use it to convert companions written before voiceover-only extraction (or via
`--include-notes`) into pure-voiceover files, so a `voiceover_*` companion no
longer carries notes.

Only `notes` cells are inlined — `voiceover` cells are never moved. Each note is
re-placed exactly like `clm voiceover inline` (anchored within its owning slide
group; relocated / unmatched are reported the same way, and an unmatched note is
kept in the companion and exits non-zero). A companion is deleted only if it ends
up empty (it was notes-only and every note was placed); a companion with no
notes is skipped.

`PATH` may be a single slide file **or a directory** — a directory is walked for
every slide deck (`slides_*` / `topic_*` / `project_*`) that has a companion, so
a whole course migrates in one command.

```
clm voiceover inline-notes [OPTIONS] PATH
```

| Option | Description |
|--------|-------------|
| `--dry-run` | Preview which notes would move, without modifying files |
| `--json` | Output as JSON (`decks_scanned`, `decks_changed`, `cells_inlined`, `unmatched_cells`, per-deck `results`) |

Examples:

```bash
clm voiceover inline-notes slides/topic/slides_intro.py --dry-run
clm voiceover inline-notes slides            # migrate a whole course
```

### `clm slides rules`

*Removed in CLM 1.8: the flat alias `clm authoring-rules` no longer exists — use this group-qualified form.*

Look up merged authoring rules (common + course-specific) for a course.
Reads `_common.authoring.md` and per-course `.authoring.md` files from the
`course-specs/` directory. When `--course-spec` is a **path** to a spec outside
`course-specs/` (e.g. `course-specs.planning/foo.xml` — a sibling folder still
builds, since the course root is the spec's grandparent), `foo.authoring.md`
**next to that spec** is used first, falling back to `course-specs/`. Bare
slugs and `--slide-path` resolution consider only specs in `course-specs/`, so
drafts or retired specs parked elsewhere never leak into slide edits.

```
clm slides rules [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `--course-spec TEXT` | Course spec path or slug (e.g. `machine-learning-azav`) |
| `--slide-path PATH` | Path to a slide file; resolves to the course(s) containing it |
| `--data-dir DIR` | Course data directory (contains course-specs/, slides/) |
| `--json` | Output as JSON |

At least one of `--course-spec` or `--slide-path` must be provided.

Examples:

```bash
clm slides rules --course-spec python-basics
clm slides rules --slide-path slides/module_010/topic_100_intro/slides_intro.py
clm slides rules --course-spec python-basics --json
clm slides rules --course-spec course-specs.planning/new-course.xml
```

### `clm mcp`

Start the MCP server for AI-assisted slide authoring.

```
clm mcp [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `--data-dir DIR` | Course data directory (default: `CLM_DATA_DIR` or cwd) |
| `--log-level TEXT` | Log level (DEBUG/INFO/WARNING/ERROR/CRITICAL) for host and worker logging. Overrides `CLM_LOGGING__LOG_LEVEL` / `[logging] log_level`; defaults to `INFO` when unset. |

The MCP server exposes 20 tools over stdio transport. Tool names mirror the
CLI verb-group structure (group-first); the flat pre-1.8 names
(`resolve_topic`, `validate_slides`, …) were renamed in CLM 1.8, and the
video-side `voiceover_*` tools were renamed `harvest_*` in the CLM {version}
harvest cutover (no aliases — see `clm info migration`).

| Tool | Description |
|------|-------------|
| `topic_resolve` | Resolve topic ID or glob pattern to filesystem path |
| `slides_search` | Fuzzy search across topic names and slide titles |
| `course_outline` | Generate structured JSON course outline |
| `course_context` | Rendered agent-context document for a course (see `clm export context`) |
| `validate` | Validate a course spec (`.xml`) or slide files; dispatches on input type (override with the `kind` parameter). Replaces the former `validate_spec` + `validate_slides`. |
| `slides_normalize` | Apply mechanical fixes (tag migration, interleaving, slide IDs) |
| `slides_language_view` | Extract single-language view with line annotations |
| `slides_suggest_sync` | Detect asymmetric bilingual edits vs git HEAD (single bilingual file) |
| `slides_sync_report` | Tiered reconciliation report for a split DE/EN pair — the same `mechanical`/`assisted`/`ambiguity` contract as `clm slides sync report`, with cell-text excerpts (read-only, no model, no key; the split-pair analogue of `slides_suggest_sync`) |
| `voiceover_extract` | Move voiceover cells to a companion file; on a split half auto-pairs both companions (`both`/`single` params, `"paired"` JSON) |
| `voiceover_inline` | Merge voiceover cells back from companion file |
| `authoring_rules` | Look up merged authoring rules for a course |
| `harvest_report` | Read-only harvest report for a deck + recording(s) — the same envelope as `clm harvest report --json` (accepting an answer is CLI-only: `clm harvest accept`) |
| `harvest_task` | Frame a slide's judgment as a JSON task — read-only twin of `clm harvest task`; `kind="port"`/`kind="compare"` (with `source`) frame the revision-history kinds (CLM {version}+) |
| `harvest_transcribe` | Transcribe a video through the harvest artifact cache |
| `harvest_identify_rev` | Identify which historical revision a recording was made against |
| `harvest_cache_list` | List entries in the harvest artifact cache |
| `harvest_trace_show` | Read a merge-trace log and return entries as JSON |

All tools accept paths relative to the data directory or as absolute paths;
every path argument (including `cache_root`/`transcript`/`alignment`
overrides and the `authoring_rules` spec argument) is contained under the
data directory — absolute paths must resolve inside it, and `..` segments or
symlink traversal are refused with a JSON `{"error": ...}` naming the
boundary. Use the CLI (trusted operator input) for files outside the data
directory. Most return JSON; `slides_language_view` returns annotated plain
text.

### `clm status`

Show CLM system status (workers, databases, configuration).

```
clm status
```

### `clm info`

Show version-accurate CLM documentation for agents and users.

```
clm info [TOPIC]
```

Without a topic argument, lists available topics. With a topic, displays
the full documentation for that topic.

Examples:

```bash
clm info                # List available topics
clm info spec-files     # Spec file format reference
clm info commands       # CLI command reference
clm info migration      # Breaking changes and migration guide
```

### `clm completion`

Emit a shell completion (tab-completion) activation script.

```
clm completion SHELL [--install-hint]
```

`SHELL` is one of `bash`, `zsh`, `fish`, or `powershell`. Bash/Zsh/Fish use
Click's native completion generator; **PowerShell** support is provided by
CLM (Click has no native PowerShell completion) via a
`Register-ArgumentCompleter` script that reuses Click's completion protocol,
so PowerShell gets the same context-aware command, option, and value
completions as the POSIX shells.

Pass `--install-hint` to print instructions for making completion permanent
in that shell's profile, instead of the script itself.

Examples:

```bash
# Bash / Zsh — enable for the current session
eval "$(clm completion bash)"

# Fish — install into the completions directory
clm completion fish > ~/.config/fish/completions/clm.fish
```

```powershell
# PowerShell — enable for the current session
clm completion powershell | Out-String | Invoke-Expression

# PowerShell — make it permanent (appends to your $PROFILE)
clm completion powershell >> $PROFILE

# Show install instructions for any shell
clm completion powershell --install-hint
```

### `clm cassette`

Inspect and repair HTTP-replay cassettes.

| Subcommand | Description |
|------------|-------------|
| `cassette doctor` | Detect (and optionally repair) orphan chain-pointing interactions |
| `cassette scan` | Audit committed cassettes for recorded secrets (read-only) |

#### `clm cassette doctor [SPEC-FILE]`

Detects *chain-orphan* interactions in canonical `*.http-cassette.yaml`
files — a chat-completion response whose text is substantial enough to be a
"chain edge" yet appears in no other interaction's request body. These are
almost always a chain-opener whose chain-closer was never recorded: the
canonical-poisoning failure mode that the completion-marker fix (issue #115)
prevents going *forward* but cannot retroactively repair, plus the
`try/except`-swallowed-closer case the marker logic structurally cannot catch.

Walks every `*.http-cassette.yaml` under the spec's source tree (the course
root, resolved as `clm build` does). When `SPEC-FILE` is omitted, the current
working directory is walked instead — convenient for repairing a single topic
directory in place.

Detection is intentionally simple (substring match — no fuzzy or LLM-based
matching): for each interaction the chat-completion content is extracted
(`choices[].message.content` for non-streaming JSON; accumulated
`delta.content` for streaming SSE), and any content at least `--min-text-len`
characters long is treated as a chain-edge candidate. If no other
interaction's request body embeds that text as a substring, the interaction is
flagged.

| Option | Description |
|--------|-------------|
| `--fix` | Rewrite cassettes to drop chain-orphan interactions (via the atomic-write path), so the next build re-records them. Default off — diagnostic only. |
| `--min-text-len N` | Minimum extracted-content length (chars) to treat as a chain-edge candidate. Default: `50`. |
| `--json` | Emit a machine-readable JSON report on stdout instead of the text report. |

`--fix` only guarantees the orphan entry is gone; it does **not** guarantee
the next recording produces a correct chain — the author still has to
re-record (e.g. with `--http-replay=refresh` or `new-episodes`). Cassettes
that fail to load are reported as skipped and never rewritten.

```bash
clm cassette doctor course-specs/python-course.xml          # report only
clm cassette doctor course-specs/python-course.xml --fix    # repair
clm cassette doctor course-specs/python-course.xml --json   # CI gate
clm cassette doctor                                          # walk cwd
```

#### `clm cassette scan [SPEC-FILE]` (since {version})

Audits committed cassettes for values the recorder would strip today, and
**never rewrites anything**. Cassettes are tracked files in course repos, so
whatever the recorder wrote is what landed in a PR — and before {version} the
recorder filtered *requests only*, so `Set-Cookie` headers and OAuth-shaped
response bodies were committed verbatim.

Reports the file, the interaction index and the offending key for:

- secret request headers (`authorization`, `cookie`, `set-cookie`, `x-api-key`,
  `api-key`, `x-goog-api-key`, `proxy-authorization`, `x-amz-security-token`,
  `x-auth-token`);
- secret query parameters, case-insensitively (`api_key`, `token`, `key`,
  `access_token`, `apikey`, `subscription-key`, `X-Amz-Signature`);
- secret request-body parameters (`password`, `token`, `api_key`), JSON or
  form-encoded, on any method, case-insensitively — **at any depth** in a JSON
  body, including inside arrays and under a top-level array (since {version};
  before that the request body was read top-level only, on both the recording
  and the auditing side, so `{"data": {"api_key": …}}` recorded verbatim and
  scanned clean). A form-encoded name is read exactly as the recorder reads it
  — **not** percent-decoded, `+` not treated as a space — so `api%5Fkey=…` is
  not reported: the recorder does not strip it either, and a finding no
  re-record can clear is worse than no finding;
- `Set-Cookie` response headers;
- OAuth-shaped keys anywhere in a JSON response body (`access_token`,
  `refresh_token`, `id_token`, `client_secret`, `api_key`, `apikey`,
  `authorization`, `password`, `secret`, `session_token`) whose value is not
  already the recorder's placeholder;
- one of those names **appearing twice in the same JSON object** — reported
  with location `response body (repeated name)`. `json.loads` keeps only the
  last pair, so the earlier value cannot be read at all; the recorder rewrites
  such a body rather than trusting its bytes, and the audit says so rather
  than vouching for a value nobody can see.

Key names are matched **exactly** but **case-insensitively**: never as
substrings, because an LLM response legitimately contains `completion_tokens` /
`total_tokens` and flagging those would mark every LLM cassette in the repo as
dirty — but `{"Password": …}` is reported, because the recorder redacts it.

The **value type** matters too, on the response side: a number, boolean or
`null` under one of those names is not a finding, since no credential is one and
a JSON body can be a map keyed by ordinary words (GPT-2's `encoder.json` maps
`"secret"` to `21078`). Strings, objects and arrays are findings — and note the
recorder replaces an object or array **wholesale with the placeholder string**,
so replayed code indexing into `response["secret"]["id"]` raises rather than
reading a redacted field.

**Request** bodies have no such exemption: `{"a": {"token": 5}}` is reported,
because the recorder removes the key whatever its type. The exemption exists to
stop redaction corrupting what replayed code *reads*, and a request body is
never handed back to the notebook — it only normalizes the replay match key.
Removal there is wholesale too: a matched key takes its whole subtree with it,
so one removal is one finding, not one per nested name.

| Option | Description |
|--------|-------------|
| `--json` | Emit a machine-readable JSON report on stdout instead of the text report. |
| `--baseline PATH` | Accept the findings recorded in PATH; only *new* ones fail the exit code. Accepted findings are still reported. |
| `--write-baseline PATH` | Write the current findings to PATH as an accepted baseline, then stop. |

Every finding is one that re-recording the deck actually clears: the audit
asks "would the recorder change this file today?", not "is this file free of
every secret". So it deliberately says nothing about a token in a body the
recorder does not touch — an SSE stream, an HTML error page, a JSON payload
served as `text/plain`, or a binary request body.

##### Baselines (since {version})

A course repo whose existing findings are all known and benign can never turn
a bare scan green — and a gate nobody can satisfy gets switched off. Record
the current state once, commit it, and from then on only a new finding fails:

```bash
clm cassette scan --write-baseline .clm-cassette-baseline.json   # once
clm cassette scan --baseline .clm-cassette-baseline.json         # in CI
```

A baseline entry is **`(path relative to the scan root, location, key)`**.
Two things are deliberately *not* in it:

- **Not the interaction index.** Re-recording a deck shifts every index, so an
  index-keyed baseline would report all of that deck's accepted findings as
  new the first time someone re-records — the gate would punish the fix it
  exists to ask for.
- **Not the value.** A finding never carries one (the report must not print
  secrets), and the values a baseline mostly covers — Cloudflare's `__cf_bm`
  — rotate on every recording.

**So the key is name-level, and that is a real limit**: accepting
`deck.yaml / response header / set-cookie` accepts *any* `set-cookie` in that
file, including one that is a genuine session credential. The audit cannot
tell those apart in any case — it only ever sees the header name. A baseline
narrows "any cookie anywhere" to "a cookie in this file"; it is not a
value-level guarantee, and a new finding *kind* in a baselined file (a token
in a body, say) is still reported.

Key names are stored lowercased, since the audit matches them
case-insensitively and a repo can hold both `set-cookie` and `Set-Cookie`.
Paths are stored with forward slashes so a baseline written on Windows matches
on Linux CI. Both are normalized on read as well as write, so a hand-edited
entry naming `Set-Cookie` or using backslashes still matches — but paths are
otherwise compared **literally**: a `./` or `sub/../` prefix will not match.

Entries that match nothing are **stale**, and the two reasons are reported
separately because they mean opposite things:

| Stale kind | Meaning | Effect |
|---|---|---|
| **cleared** — the file was scanned and parsed, the finding is gone | that deck was re-recorded, i.e. exactly what the audit asks for | never fails; regenerate at your convenience |
| **unreadable** — the file is there but could not be parsed | it matched nothing only because nothing could be read out of it | fails, by way of the unreadable rule below |
| **missing** — the file was not scanned at all | a sparse checkout, content that did not materialize, decks that moved or were deleted, or the wrong scan root | **fails the run** |

That split is what lets the gate be strict about coverage without punishing
remediation. **A baseline naming files this scan never saw is an error**, not a
green run: entries are keyed on paths *relative* to the scan root, so a gate
pointed at the wrong tree would otherwise find nothing, accept nothing and exit
0 over a repo it never looked at. A repo that re-recorded *every* baselined deck
also matches nothing — and stays green, because the files are still there.

The report is always printed **before** any such refusal, so a run that has both
stale-missing entries and a genuinely new finding shows the finding. The
document also records the name of the root it was built for (`root_name`) and
the scan warns when that differs; a hint rather than a refusal, since a repo may
legitimately check out under another directory name.

An **unreadable** cassette is not baselineable and keeps failing the gate, which
is why `--write-baseline` exits non-zero (after writing) when it meets one. The
two options are mutually exclusive. The walk follows symlinked directories
(since {version}, issue #886 — it used not to, so a cassette behind one was
silently unscanned) and is loop-safe: a link cycle terminates, and a directory
reachable by two routes is walked once.

With `--json`, a baselined run adds `accepted_count`, `new_count`,
`stale_count`, `stale_cleared_count`, `stale_unreadable_count`,
`stale_missing_count` and `stale_entries`. `finding_count` keeps meaning *all*
findings, so a consumer that already reads it is unaffected. The exit code is
non-zero when **any** of `new_count`, `stale_missing_count` or
`unreadable_count` is non-zero — all three, since a gate keyed on the first two
would pass a repo whose cassettes will not parse. Every finding carries
`accepted` in **all** runs — it is simply always `false` without a baseline.
`--write-baseline --json` reports `entry_count` and the paths instead of a
finding report.

Exits non-zero when anything is found **or when a cassette could not be read
at all** (an unreadable file is not evidence of cleanliness), so it can gate a
repo audit; `--json` reports `finding_count` and `unreadable_count`
separately. The fix for a flagged cassette is to **re-record that deck**
against the live service (`--http-replay=refresh`); the recorder strips these
on the way in now.

Two finding kinds are urgent beyond the leak itself, because the request
query and body are part of the replay match key: a `request query` or
`request body` finding means that cassette will **replay-miss** on the next
build (loudly — a build failure under `replay`), since the incoming request is
filtered before matching. See `clm info migration`.

```bash
clm cassette scan course-specs/python-course.xml           # audit a repo
clm cassette scan course-specs/python-course.xml --json    # machine-readable
clm cassette scan                                           # walk cwd
clm cassette scan --write-baseline .clm-cassette-baseline.json
clm cassette scan --baseline .clm-cassette-baseline.json    # CI gate
```

### `clm config`

Manage CLM configuration files.

| Subcommand | Description |
|------------|-------------|
| `config init` | Create an example configuration file |
| `config locate` | Show configuration file locations |
| `config show` | Show current configuration values (effective DB paths + config sections). Add `--json` for machine-readable output; secret values are redacted by default. |

`clm config show --json` replaces the LLM API key, Auphonic API key, and OBS
WebSocket password with `**********`, so its output is safe to paste into bug
reports and agent transcripts. `clm config show --json --reveal` explicitly
includes those values; `--reveal` requires `--json` and its output must be
handled as sensitive.

**A project config may not set an executable path (CLM {version}).** Project
config (`clm.toml` / `.clm/config.toml`) is found by walking up from the working
directory — i.e. *inside a cloned course repo* — so
`external_tools.plantuml_jar` and `external_tools.drawio_executable` are ignored
there (with a warning naming the file): CLM would otherwise run a program the
course content chose, on the host, before any of that content executed. Set them
in the **user** config or in the environment (`PLANTUML_JAR` /
`DRAWIO_EXECUTABLE`), or opt in for one invocation with
`CLM_ALLOW_PROJECT_TOOL_PATHS=1`. Every other project-config key is unaffected,
including `[jupyter] kernel_python`.

### `clm cache` (CLM {version}+)

Build-cache inspection (`explain`, read-only) and repair (`forget`).

#### `clm cache explain SOURCE_FILE --spec SPEC`

Shows, for one slide source file, the exact cache-key components a build
would compute (the deck text digest, every hashed topic sibling, the
bundled-template fingerprint, the worker image identity, the
`evaluate=`/`skip-errors=` flags, and the language standard from
`<prog-lang standard>`), the resulting `content_hash` /
`execution_cache_hash` per output artifact, and the hit/miss state of every
cache layer (`processed_files`, `executed_notebooks`, `results_cache`) with
stored-at timestamps — ending in a per-artifact verdict: replays stored
output, skips execution, or will execute (including the Recording-HTML
producer-gate case where a stored result is bypassed to repopulate a cold
execution cache).

Use it to answer "why did this deck replay stale output?" / "why is
everything re-executing?" in one screen. The HTTP-replay cassette entry is
shown but marked excluded (its bytes are deliberately not part of the key).

| Option | Description |
|--------|-------------|
| `--spec PATH` | Course spec XML that builds this file (required) |
| `--data-dir PATH` | Course data directory (default: inferred from the spec) |
| `--output-dir PATH` | Output root the build uses — must match the build's for `results_cache` lookups (default: same fallback as `clm build`) |
| `-L, --lang LANG` | Limit to output language(s) |
| `--kind KIND` | Limit to output kind(s) |
| `--format FORMAT` | Limit to output format(s) |
| `--workers direct\|docker` | Match the build's worker mode for the image identity (CLM {version}, #746) |
| `--notebook-image` / `--plantuml-image` / `--drawio-image` | Match the build's image overrides — the cache keys follow the effective image (#744), so explain must be given the same flags as the build it explains, or it misattributes the miss |
| `--json` | Output as JSON |

Run it with the same global `--cache-db-path` / `--jobs-db-path` as your
builds — **and the same `--workers` / image flags** — or the lookups miss
spuriously. One residual gap: explain does not auto-load the course
`.env` (the build does), so `CLM_WORKER_MANAGEMENT__*` vars set only
there must be exported in the shell for explain to see them. Entirely
read-only: databases are opened in read-only mode and no output
directories are created.

```bash
clm cache explain slides/.../slides_shared_ptr.cpp --spec cpp-einsteiger.xml
clm cache explain slides_intro.py --spec course.xml -L de --format html --json
```

#### `clm cache forget PATH... [--dry-run] [--json]`

Deletes every cached result for the given files, so the next build
regenerates them (CLM {version}, #1245). Use it when a cached result is
wrong and every build keeps replaying it, e.g. a partially rendered
diagram. Each PATH is a source file (a `.drawio` / PlantUML diagram or a
slide deck: its `processed_files`, `processing_issues` and
`executed_notebooks` rows, plus the `results_cache` rows of every output it
produced) or a generated output file (its `results_cache` rows). All
cached versions are removed; files on disk are left alone. No `--spec` is
needed.

| Option | Description |
|--------|-------------|
| `--dry-run` | Report the matching rows per table without deleting them |
| `--json` | Output the report as JSON |

The caches key on absolute paths: run it with the same global
`--cache-db-path` / `--jobs-db-path` as your builds, in the checkout that
ran them. A report of zero rows means nothing was cached under these paths.

```bash
clm cache forget slides/module_030_git/topic_400_git/drawio/merging.drawio
clm cache forget slides/.../slides_intro.py --dry-run
```

Since CLM {version} the Draw.io worker also confirms each PNG before
caching it: a render is accepted when it equals the image already at the
output path (one export) or when two renders agree (two exports, the case
for an edited diagram). If three renders all differ, the job fails, and the
existing image and the cache are left unchanged. So after `forget`, a bad
image still on disk is replaced by the next build.

### `clm db`

Database management commands.

| Subcommand | Description |
|------------|-------------|
| `db stats` | Show database statistics |
| `db prune` | Prune old jobs, events, and cache entries |
| `db vacuum` | Compact databases |
| `db clean` | Combined prune + vacuum (with confirmation) |
| `db delete` | Delete the database files outright (`--which cache\|jobs\|both`) |

`db prune` options:

| Option | Description |
|--------|-------------|
| `--completed-days N` | Days to keep completed jobs (default: keep all) |
| `--failed-days N` | Days to keep failed jobs (default: keep all) |
| `--events-days N` | Days to keep worker events (default: 30) |
| `--cache-versions N` | Cache versions to keep per file (default: 1) |
| `--dry-run` | Show what would be deleted |
| `--remove-missing` | Remove entries for source files no longer on disk |

`db clean` options (same retention flags as `db prune`, then vacuums):

| Option | Description |
|--------|-------------|
| `--completed-days N` | Days to keep completed jobs (default: keep all) |
| `--failed-days N` | Days to keep failed jobs (default: keep all) |
| `--events-days N` | Days to keep worker events (default: 30) |
| `--cache-versions N` | Cache versions to keep per file (default: 1) |
| `--force` | Skip confirmation prompt |
| `--remove-missing` | Remove entries for source files no longer on disk |

### `clm docker`

Build and push CLM Docker images.

| Subcommand | Description |
|------------|-------------|
| `docker build` | Build Docker images for CLM workers |
| `docker build-quick` | Quick rebuild using local cache |
| `docker cache-info` | Show build cache information |
| `docker list` | List available services and images |
| `docker pull` | Pull images from Docker Hub |
| `docker push` | Push images to Docker Hub |

`docker push` publishes every tag `docker build` creates for a service:
`:VERSION` and `:latest` for plantuml/drawio; for `notebook-processor` both
variants -- lite as `:VERSION`, `:VERSION-lite`, `:latest`, `:lite` and full
as `:VERSION-full`, `:full`. `:latest` is the **lite** image. If any of those
tags is missing locally, nothing is pushed for that service (build both
notebook variants with `clm docker build notebook` first).

### `clm provision`

Provision environments clm runs *against* (as opposed to clm's own venv).

| Subcommand | Description |
|------------|-------------|
| `provision kernel-env --python PATH` | Register a course venv as the Direct-mode Python notebook kernel (Wave 2b) |

`provision kernel-env` writes a `python3` kernelspec pointing at the given
venv and prints how to activate it. clm then runs the notebook kernel in that
environment — so the course-runtime ML/data-science stack (torch/pandas/…) lives
in a **separate** course venv from clm, while clm keeps driving nbconvert. It
registers a venv you already have; it does not create it. The venv must have
`ipykernel` installed (pass `--no-validate` to skip that check).

**C++ decks need Docker mode:** `provision kernel-env` covers Python kernels
only. The xeus-cpp kernels and the `clm/display.hpp` header behind `SHOW` /
`CLM_DISPLAY` ship in the notebook worker image, so run C++ courses with
`--workers docker`.

`--python` accepts either the **venv directory** (clm picks the platform
interpreter inside it — `Scripts/python.exe` on Windows, `bin/python` on POSIX)
or a specific interpreter; a relative value resolves against the project root.
The same is true of the `<kernel-python>` element and `clm.toml`
`[jupyter] kernel_python`, so a single committed value like `.venv` works
cross-platform. (`clm build` also provisions the kernelspec automatically from
those settings — this command is for pre-registering / validating.)

Populate that course venv from the self-contained `course-runtime-requirements.txt`
shipped in the clm repo (it includes `ipykernel`): `python -m pip install -r
course-runtime-requirements.txt`. As of CLM {version} this stack is no longer a
clm extra — see `clm info migration`. Pointing `<kernel-python>` at the course's
own `.venv` is also how a **globally installed clm** builds a course whose
runtime stack lives in that course's venv.

Selection precedence for the kernel interpreter (most specific wins):

1. `CLM_NOTEBOOK_KERNEL_PYTHON` environment variable.
2. Course-spec `<kernel-python>` element (see `clm info spec-files`).
3. `clm.toml` `[jupyter] kernel_python`.
4. Unset ⇒ the kernel runs in clm's own environment (default).

Only the Python (`python3`) kernel is affected; C++/C#/Java/TS kernels are
external toolchains and resolve as before. Applies to **Direct** execution only
— the Docker notebook image already isolates the course-runtime stack. See
`docs/claude/design/dependency-environment-isolation.md`.

### `clm git`

Manage git repositories for course output directories.

| Subcommand | Description |
|------------|-------------|
| `git init SPEC_FILE` | Initialize git repos in output directories (idempotent — re-run to add remotes) |
| `git status SPEC_FILE` | Show status of all output repos (`--json` for one array with one element per repo — see below) |
| `git commit SPEC_FILE` | Stage and commit changes |
| `git push SPEC_FILE` | Push commits to remote |
| `git sync SPEC_FILE -m MSG` | Commit and push in one operation |
| `git reset SPEC_FILE` | Reset to remote tracking branch |

**Exit codes.** `init`, `commit`, `push`, `sync` and `reset` work through every
selected repository even when one fails, then exit `1` if any git step failed
(a rejected or unreachable push, a failed commit, fetch or reset, a failed
init or remote add) or a repo was refused by the release-channel guard;
otherwise `0`. Skipped repos (no repository, no remote, nothing to commit)
do not count as failures. Before CLM {version} only `sync` and guard refusals
exited non-zero (issue #1293).

**GitLab default branch (CLM {version}+, issue #1284).** When `push` or `sync`
(and `clm release sync --push`) *creates* a channel repo's branch on the
remote — no `origin/<branch>` tracking ref existed before the push — and the
channel declares `<share-with>`, clm points the GitLab project's
`default_branch` at that branch, the same reconcile `clm release provision`
does. It needs `CLM_GITLAB_TOKEN`/`GITLAB_TOKEN` (exported or in the project's
`.env`); without one it says nothing, since pushing only needs git
credentials. Routine pushes make no API call. A refused change (Maintainer
rights needed) prints a warning naming *Settings > Repository > Branch
defaults > Default branch*; it never changes the exit code. `--dry-run`
prints what it would do and calls nothing.

Key options for `git commit`, `git push`, and `git sync`:

| Option | Commands | Description |
|--------|----------|-------------|
| `-m, --message` | commit, sync | Commit message (required unless `--amend`) |
| `--amend` | commit, sync | Amend previous commit instead of creating new one |
| `--force-with-lease` | push, sync | Safe force push (implied by `--amend` on sync) |
| `--target` | all | Filter to specific output target. Also the only way to act on a non-distributed target (see below). |
| `--channel NAME` | all | Act on the named release-channel (cohort) repo instead of output targets (issues #208, #291). With several release streams, address a channel as `STREAM/CHANNEL` (e.g. `materials/2026-04`); a bare name works when unique. Mutually exclusive with `--target`. |
| `--all-channels` | all | Act on every release-channel (cohort) repo of every stream instead of output targets. Mutually exclusive with `--target`. |
| `--all` | all | Act on every distributed output target **and** every release-channel repo in one pass (CLM {version}+) — the single push-everything workflow. Each destination is visited once (a path shared by several streams collapses to one repo). On a course with no `<release-channels>`, it degrades to the plain output-target set. Mutually exclusive with `--target`/`--channel`/`--all-channels`. |
| `--dry-run` | all | Show what would be done. Read-only git queries execute for real (CLM {version}, #686), so the preview resolves the actual branch — `push --dry-run` names the branch it would push instead of `origin/''`. Mutating commands are stubbed with a `[dry-run] Would run:` line; `fetch` counts as mutating, so ahead/behind previews may compare against slightly stale remote refs (and `sync --dry-run` can exit 1 when those refs show the remote ahead — the same abort the real run would take). `init --dry-run` contacts the remote read-only (`ls-remote`) to classify it, prompt-free (`GIT_TERMINAL_PROMPT=0`) — unreachable remotes degrade to the local-only preview. |

**`git status --json` (CLM {version}+, issue #969).** One JSON array on stdout
with one element per visited repository — the same set the text visits, with
a destination shared by several streams collapsed to one element (its
`shared_with` names the other channels). Diagnostics (the `--dry-run` header
and its `[dry-run] Would run:` stubs, the shared-destination note) go to
stderr; the exit code is unchanged (`0` even when repos are dirty or behind —
the JSON carries the facts). This is the one-call answer to "is any target or
cohort repo dirty, ahead or behind?" before `release sync --push` or
`git sync --all`:

```json
[
  {"kind": "target", "name": "trainer", "language": "de", "display_name": "trainer/de",
   "shared_with": [], "path": "…/output/trainer/de", "exists": true, "initialized": true,
   "branch": "master", "remote": "git@github.com:Org/ml-course-trainer-de.git",
   "ahead": 1, "behind": 0, "dirty": true, "untracked": 1,
   "changes": [{"status": "??", "path": "Sec/02 More.ipynb"}, {"status": " M", "path": "Sec/01 Intro.ipynb"}]},
  {"kind": "channel", "name": "solutions/jan", "language": null, "display_name": "solutions/jan",
   "shared_with": [], "path": "…/solutions/jan", "exists": false, "initialized": false,
   "branch": null, "remote": null, "ahead": null, "behind": null,
   "dirty": false, "untracked": 0, "changes": []}
]
```

`kind` is `target` (an `<output-target>`, one element per language) or
`channel` (a release channel, `name` = its `STREAM/CHANNEL` address, `language`
only when the channel is language-scoped). `exists` / `initialized` say whether
the directory and its `.git` are there; the remaining fields are `null` /
empty until both hold. `ahead` / `behind` are `null` without an `origin`, and
under `--dry-run` compare against un-fetched (possibly stale) remote refs.
`changes` are `git status --porcelain` rows (`status` is the two-column XY
code); `dirty` is their non-emptiness and `untracked` the `??` count.

**Non-distributed targets (issue #292).** Without `--target`, `clm git` skips
any output target with `distribute="false"` — and, by default, any target named
as a `<release-channels source-target>` (a private build input for `clm
release`). Pass `--target NAME` explicitly to act on such a target anyway, or
set `distribute="true"` on it to restore wholesale distribution.

**Headless/CI authentication (issue #341, CLM {version}+).** Git network
operations normally rely on git's own credential machinery, which fails with
`could not read Username` where no credential helper exists (CI jobs, cron,
containers). Set `CLM_GIT_TOKEN_AUTH=1` together with `CLM_GITLAB_TOKEN` (or
`GITLAB_TOKEN`) and every git operation `clm git` / `clm release sync --push`
performs authenticates HTTPS remotes via an ephemeral credential helper
(`oauth2:<token>` basic auth). The token never appears in the URL, in
`.git/config`, or on the command line. Opt-in by design: without the switch, a
workstation keeps using its stored credentials (e.g. Git Credential Manager).
The toggle can also live in the config file as `[git] token_auth = true` (a
set env var always wins); the token itself is env-only.

Examples:

```bash
clm git commit course.xml -m "Update slides"
clm git commit course.xml --amend              # amend, keep message
clm git commit course.xml --amend -m "new msg" # amend with new message
clm git push course.xml --force-with-lease     # safe force push
clm git sync course.xml -m "Weekly update"     # commit + push
clm git sync course.xml --amend                # amend + force push
clm git sync course.xml --force-with-lease -m "msg"  # commit + force push
clm git init course.xml --channel jan          # create one cohort repo
clm git sync course.xml --channel jan -m "Release functions"  # push a cohort
clm git status course.xml --all-channels       # status of every cohort repo
clm git status course.xml --all --json         # every target + cohort repo as JSON rows
clm git push course.xml --all                  # push targets + every cohort in one go
clm git sync course.xml --all -m "Weekly update"  # commit + push everything
```

`git init` is idempotent — re-running it after creating remote repositories will
detect and add them as origin. The behavior matrix:

| | No local repo | Local repo exists |
|---|---|---|
| **No remote** | Create local-only repo | Skip (print remote URL if configured) |
| **Remote exists** | Clone/restore from remote | Add remote origin if missing |

**Release channels (`--channel` / `--all-channels`).** With these flags every
`clm git` subcommand operates on the per-cohort repositories declared in the
spec's `<release-channels>` block (see `clm info spec-files`) instead of the
`<output-targets>` repos — same init/status/commit/push/sync/reset behavior,
pointed at the cohort working trees. The private provenance manifest
(`.clm-manifest.<spec>.json`) is always excluded from staging (and a copy a pre-exclusion
commit already tracked is purged on the next commit); the per-cohort frozen
manifests (`.clm-released*.json`) are committed normally. The course must declare a
`<release-channels>` block or these flags error. Populating these working trees
is the job of `clm release sync`; `clm git --channel` then versions and
distributes them (and `clm git init --channel` creates each cohort repo once —
including the empty destination directory when the cohort has never been synced,
CLM {version}+, issue #868, so `git init --channel` and `release sync --push`
work in either order on a fresh cohort).
Channels of different streams sharing one destination path (issue #325) are one
repo to `clm git`: `--all-channels` visits the shared working tree once, and
`clm git reset` on it is repo-wide — it discards the other stream's uncommitted
promotions too.

**Push everything in one command (`--all`).** `--channel`/`--all-channels` act
*instead of* the output targets, so before this flag pushing a fully-built course
meant two passes (`clm git push course.xml` then `clm git push course.xml
--all-channels`). `--all` unions both worlds in a single invocation — every
distributed output target plus every release-channel repo, each destination
visited once — so `clm git sync course.xml --all -m "…"` is the one
commit-and-push-everything command. It degrades cleanly to the plain
output-target set on a course that declares no `<release-channels>`, and is
mutually exclusive with `--target`/`--channel`/`--all-channels`.

**Channel-origin guard (CLM {version}+, issue #1140).** In output-target mode
(including the output targets of `--all`), `git init`, `git push` and `git sync`
refuse a remote that is a release channel's origin — the channel working tree's
actual `origin`, or its derived / `repo=` URL — and exit 1: after `clm release
adopt` that repository is the frozen cohort state, and pushing the output tree
there would deliver the unfrozen build over it. `init` refuses only when it
would *add or clone* that remote. `--allow-channel-remote` overrides. A course
without `<release-channels>` is unaffected.

### `clm release`

Per-topic solution release to student cohorts (issue #208). After a topic's
workshop has been discussed, release that topic's full solution — and only that
topic's — into a cohort repository, **frozen** so later course edits never change
what a cohort already received. Channels are declared in the spec's
`<release-channels>` block(s) (`clm info spec-files`); the volatile per-topic
release state lives in a plain-text **ledger** (one topic id per line), never in
the spec.

A course may declare several `<release-channels>` blocks — one per release
*stream* (issue #291), e.g. `materials` fed by a `shared` target and
`solutions` fed by a `completed` target. Channels in a named stream are
addressed as `STREAM/CHANNEL` (e.g. `--channel materials/2026-04`); a bare
channel name keeps working when it is unique across streams.

| Subcommand | Description |
|------------|-------------|
| `release channels SPEC_FILE` | **List** every declared channel: its `ADDRESS` (what `--channel` matches), `LANG`, feeding output target, ledger, and destination. `--json` emits the same rows for scripting (CLM {version}+). |
| `release add SPEC_FILE TOPIC_IDS… --channel NAME` | Append topic ids to the channel's ledger (validated against the spec). |
| `release week SPEC_FILE SELECTORS… --channel NAME` | Append **every topic in the selected section(s)** to the ledger — a section-scoped `release add`. `SELECTORS` use the `build --only-sections` grammar (`id:`/`idx:`/`name:` prefixes, or a bare 1-based index / name substring). Section indices are disabled-inclusive; a selected-but-`enabled="false"` section is reported and skipped. |
| `release section SPEC_FILE SELECTORS… --channel NAME` | Alias of `release week` with identical behaviour (since {version}, #1009): sections are weeks by the schedule's convention, not by structure (see `clm info calendar`, "Sections, weeks and teaching days"). Both spellings are kept; neither is deprecated. |
| `release status SPEC_FILE --channel NAME` | Show released vs pending topics, and (with a resolvable `--dest`/`--channel`) frozen vs awaiting-sync. `--json` emits one array with a row per channel (CLM {version}+, issue #967): `channel`, `stream`, `ledger`, `dest`, `topics_total`, `released`, `pending`, `frozen`, `awaiting_sync`, `skeleton_frozen`, `frozen_manifest` — the frozen half is `null` without a destination. |
| `release sync SPEC_FILE --channel NAME` | Promote released-but-not-frozen topics from the built source into the cohort repo and freeze them. `--dry-run --json` emits the promotion plan as rows (see below). |
| `release adopt SPEC_FILE --channel NAME (TOPIC_IDS… \| --section SEL… \| --all-present)` | **Freeze topics a cohort already has, without copying** (CLM {version}+, issue #1140) — the migration path for a course that published by pushing an output target's repo. Compares each selected topic's files in the channel destination (a clone of the published repo) with the current build's language-restricted manifest (`same` / `differs` / `missing`) and freezes it as the destination has it: digest from the destination's bytes, `source_commit: "published:<dest HEAD>"`, `differs_from_build` when any file differs; appends adopted topics to the ledger and sets `skeleton_frozen` without copying. A topic with missing files is `refuse-missing` unless `--deliver-missing` (copies only the missing files, never overwrites). An explicit selection is required (no selector = usage error). Also removes the `origin` remote of output-target working trees that point at the channel's origin and prints the restore command (`--keep-output-remote` keeps it). `--dry-run` records nothing; `--json` emits one document per channel with `rows` (`action` `adopt` / `refuse-missing` / `skip-frozen` / `skip-unbuilt` / `skip-failed`, `same`/`differs`/`missing` counts and paths), `skeleton`, `output_remotes`, `source_commit`, and on a real run `result`. Procedure: `clm info releases`. |
| `release provision SPEC_FILE [--channel NAME]` | Apply the spec's `<share-with>` declarations: share each channel repo into its GitLab access group(s) via the API (issue #294). Idempotent; needs `CLM_GITLAB_TOKEN`/`GITLAB_TOKEN` with `api` scope — exported, or in the project's `.env` (found by walking up from the spec file, as `clm build` does; an exported value wins) — and repos must already exist on the remote. `--dry-run` previews the shares **and ends with a `credentials:` line** saying which token variable is set or `MISSING — the real run will fail` (exit code stays 0; issue #870). Channels without a parseable GitLab remote are skipped with a note. It also points each provisioned project's `default_branch` at the branch checked out (and committed) in the channel working tree, once that branch is on the remote; when the token may not change it, or the branch is not pushed yet, a warning names *Settings > Repository > Branch defaults > Default branch* and the exit code is unaffected (CLM {version}+, issue #955). |

A channel can be addressed two ways: `--channel NAME` (resolves the ledger, the
frozen `--source` build root, and the `--dest` cohort repo from the spec's
`<release-channels>`), or by passing `--ledger` / `--source` / `--dest`
explicitly (which override resolution).

**Multiple channels at once (CLM {version}+, issue #390).** `add`, `week`,
`status`, and `sync` accept more than one channel per invocation, so a topic
added to a four-channel cohort no longer needs a shell loop:

- `--channel` is **repeatable** and accepts a **glob** matched (via `fnmatch`)
  against each channel's `ADDRESS`: `--channel 'materials/*'`,
  `--channel '*/2026-04-*'`, or `--channel materials/2026-04-de --channel
  solutions/2026-04-de`.
- `--all-channels` targets every channel in every `<release-channels>` block.

The per-channel body runs once per matched channel, de-duplicated and in spec
order (`release channels` is the canonical list of what the globs match).
Explicit `--ledger`/`--source`/`--dest` address a single channel and may not be
combined with multi-channel selection.

Key options for `release sync`:

| Option | Description |
|--------|-------------|
| `--channel NAME` | Resolve ledger/source/dest from the spec's `<release-channels>` (use `STREAM/CHANNEL` with several streams). Repeatable, and a glob (`'materials/*'`) syncs every matching channel in turn (CLM {version}+). |
| `--all-channels` | Sync every channel in every `<release-channels>` block (CLM {version}+). Mutually exclusive with explicit `--ledger`/`--source`/`--dest`. |
| `--ledger PATH` | Channel release ledger (overrides `--channel` resolution; single channel only). |
| `--source DIR` | Built frozen-source output root (must contain `.clm-manifest.<spec>.json`). |
| `--dest DIR` | Cohort destination repository (created if absent). |
| `--language de\|en` | Promote only this language's files, re-rooted at the language directory (issue #293). Overrides the channel's `lang` attribute; requires `SPEC_FILE`; `--source` must point at the output-target root. |
| `--refreeze TOPIC` | Re-copy and re-freeze an already-frozen topic (e.g. a bug fix). Repeatable. |
| `--refreeze-all` | Re-copy and re-freeze every released topic. |
| `--refreeze-skeleton PATTERN` | Glob pattern (destination-relative POSIX path) of **frozen skeleton files to re-copy** from the current build — the escape hatch `--refreeze` provides for topics, for a setup doc or README found wrong after delivery (issue #869, CLM {version}+). One-shot and stateless (nothing is recorded; the file is frozen again afterwards); a matching file the cohort never received is copied too; a pattern matching nothing is reported. Repeatable. |
| `--evergreen PATTERN` | Glob pattern (destination-relative POSIX path) of **skeleton files kept evergreen**: re-copied whenever the built content differs from the cohort's copy (e.g. `NEWS.md`). Repeatable; adds to the channel's `<evergreen>` spec patterns. Skeleton-only — a pattern matching topic-owned files is warned about and ignored (use `--refreeze`). |
| `--push` | After promoting, commit and push the cohort repo (via `clm git`'s commit/push). The repo must already exist — run `clm git init … --channel` once first; on a brand-new cohort that also creates the empty destination directory (CLM {version}+, issue #868), so `--push` works from the very first sync. |
| `-m, --message` | Commit message used by `--push` (default: a one-line summary of the sync). |
| `--dry-run` | Print the promotion plan; copy nothing. |
| `--json` | Emit one JSON array with a document per channel, in spec order (CLM {version}+, issue #967): `channel`, `stream`, `source`, `dest`, `language`, `dry_run`, `partial_manifest`, `skeleton` (`action` `copy`/`frozen`, `file_count`, `present_count`, and the `files` a first sync would freeze), `rows` — one per topic (`kind: "topic"`, `action` `copy` / `refreeze` / `skip-frozen` / `skip-failed`, `topic_id`, `file_count`) and one per skeleton `refresh` (`kind: "skeleton"`, `path`, `label` `evergreen` / `refreeze-skeleton`) — `evergreen_up_to_date`, and `push` (`requested`, plus the commit `message` the push would use). A real run adds `result` (`files_copied`, `copied_topics`, `refrozen_topics`, `skipped_topics`, `failed_topics`, `skeleton_copied`, `refreshed_files`). Notes and warnings go to stderr; exit codes are unchanged. Needs `--dry-run` when combined with `--push` (the push output is not JSON). |

The source must be built with the provenance manifest (`clm build` writes it by
default since CLM {version}). Promotion copies bytes by manifest and records each
topic in the cohort's per-stream frozen manifest (`.clm-released.<stream>.json`;
legacy `.clm-released.json` for a single unnamed stream — adopted and renamed
automatically); a frozen topic is never re-propagated unless you pass
`--refreeze`. Channels of different streams may share one destination repo —
see `clm info releases` ("Shared destination") for the rules (disjoint outputs,
same `lang`, presence-as-frozen skeleton).

**Evergreen files.** Skeleton (global) files matching the channel's
`<evergreen>` patterns — or `--evergreen` options — are exempt from the
skeleton freeze: each sync re-copies a matching file whose built content
differs from the cohort's copy, with no freeze-record bookkeeping (the
destination's content is the state, so re-runs are idempotent and `--push`
commits nothing when nothing changed). See `clm info spec-files` for the
`<evergreen>` element.

**Partial manifests (issue #295).** A whole-course build that errors on some
topics still writes the manifest for the cleanly-built subset, recording the
failed topics. `release sync` promotes every green topic and reports the failed
ones as `skip-failed` (loudly, but exit 0) — they are never frozen, so they
promote automatically once a build succeeds for them. Builds whose errors
cannot be attributed to topics (and timed-out or `--only-sections` builds)
still write no manifest.

Examples:

```bash
clm build course.xml                                       # writes .clm-manifest.<spec>.json
clm release add course.xml functions lists --channel jan   # release two topics to a cohort
clm release week course.xml "name:Week 1" --channel jan    # release a whole section's topics
clm release section course.xml "name:Week 1" --channel jan # the same, structural spelling (#1009)
clm release status course.xml --channel jan                # what's released vs pending/frozen
clm release status course.xml --all-channels --json        # the same, one row per channel
clm git init course.xml --channel jan                      # one-time: create the cohort repo
clm release sync course.xml --channel jan --push -m "Release functions, lists"
clm release sync course.xml --channel jan --dry-run        # preview promotion
clm release sync course.xml --channel jan --dry-run --json # the plan as rows, for an agent

# Two-stream setup (issue #291): materials before the session, solutions after.
clm release week course.xml idx:3 --channel materials/2026-04
clm release sync course.xml --channel materials/2026-04 --push
clm release week course.xml idx:3 --channel solutions/2026-04   # after the workshop
clm release sync course.xml --channel solutions/2026-04 --push
clm release provision course.xml                                # apply <share-with> group shares

# Multi-channel cohort (issue #390): one invocation hits every channel.
clm release channels course.xml                            # list the channel addresses
clm release add course.xml deep_dive --channel 'materials/*'    # both materials channels
clm release add course.xml deep_dive --all-channels        # every channel, every stream
clm release sync course.xml --all-channels --push          # promote + push them all

# Migrating a push-published course (issue #1140): freeze what students already have.
clm git init course.xml --channel de                       # clone the published remote
clm release adopt course.xml --channel de --all-present --dry-run   # review same/differs/missing
clm release adopt course.xml --channel de --all-present    # record; cuts the output tree's origin
clm git sync course.xml --channel de -m "Adopt published content"   # ships one new file
```

### `clm jobs`

Manage CLM jobs.

### `clm workers`

Manage CLM workers.

| Subcommand | Description |
|------------|-------------|
| `workers list` | List registered workers |
| `workers cleanup` | Delete stale worker DB rows (does not kill processes) |
| `workers reap` | Kill surviving worker processes + trees *and* clean DB rows |

`workers reap` is the self-service recovery command for crashed or
task-killed builds that left `python -m clm.workers.*` processes
running. It:

1. Marks in-flight job rows as failed (same as a clean pool shutdown would).
2. Scans for surviving worker processes via `psutil`.
3. Matches each one against `--jobs-db-path` (via the worker's
   `CLM_JOBS_DB_PATH` env var; workers launched by a pre-{version} clm
   carried the legacy `DB_PATH` spelling, which is still recognized) and
   kills its whole process tree.
4. Cleans up stale worker rows (same as `workers cleanup`).

| Option | Description |
|--------|-------------|
| `--jobs-db-path PATH` | Path to the job queue DB (default: `clm_jobs.db`) |
| `--dry-run` | Show what would be reaped without killing anything |
| `--force` | Skip the confirmation prompt |
| `--all` | Also reap processes whose env is unreadable or `CLM_JOBS_DB_PATH` does not match (dangerous across worktrees) |

Unmatched processes are listed but not killed by default, so running
`reap` from one worktree cannot accidentally kill workers from another.
Use `--all` only when you are sure every surviving worker belongs to
you.

```bash
clm workers reap --dry-run         # preview
clm workers reap --force           # reap this worktree's orphans
clm workers reap --all --force     # emergency cross-worktree cleanup
```

#### `clm export summary`

Generate LLM-powered markdown summaries of course content. Requires
`clm[summarize]` extra. (Canonical name `summary`; `clm export summarize` is
kept as an alias.)

```
clm export summary [OPTIONS] SPEC_FILE
```

| Option | Description |
|--------|-------------|
| `--audience [client\|trainer]` | Target audience (required) |
| `--granularity [notebook\|section]` | Summary level (default: `notebook`) |
| `--style [prose\|bullets]` | Output formatting (default: `prose`) |
| `-L, --language [de\|en]` | Language for the summary structure (default: `en`) |
| `-o, --output FILE` / `-d, --output-dir DIR` | Shared output options (see `clm export`). |
| `--include-optional` | Include optional **whole sections** (gates sections only — a summary flattens each section to its notebooks and cannot drop optional *subsections*). |
| `--include-disabled[=marked\|merge]` | Summarize disabled whole sections too (read from disk). Bare/`=marked`: heading tagged `(disabled)`, appended after the enabled sections. `=merge`: interleaved in declared order with no marker. |
| `--model TEXT` | LLM model identifier |
| `--api-base TEXT` | Custom API base URL |
| `--no-cache` | Skip cache, re-generate all summaries |
| `--dry-run` | Show what would be summarized (no LLM calls) |
| `--no-progress` | Disable progress bar |

Examples:

```bash
clm export summary course.xml --audience client --dry-run
clm export summary course.xml --audience trainer -o summary.md
clm export summary course.xml --audience client -d ./docs
clm export summary course.xml --audience trainer --model openai/gpt-4o
clm export summary course.xml --audience client --style bullets
clm export summary course.xml --audience client --include-disabled=merge
```

#### `clm export context` (CLM {version}+)

Export an **agent-audience** view of a course, scoped to a cut point — a "what
has been taught up to here" reference for an **LLM that is authoring or revising
course material**. An assistant writing section 11 can pull the context for
sections 1–10 so it can reference prior workshops and avoid re-teaching concepts
the participants already know. This is distinct from `export summary` (whose
`client`/`trainer` audiences write human-facing prose) and `export outline`
(titles only): `context` adds **scope selection** and an **`agent` audience**
tuned for an LLM consumer (dense, factual notes on the concepts, terms and APIs
introduced).

```
clm export context [OPTIONS] SPEC_FILE
```

| Option | Description |
|--------|-------------|
| `--level [titles\|summary\|full]` | Depth (default: `summary`). `titles`: section/topic/slide structure only, deterministic, **no LLM**. `summary`: per-topic LLM summaries under the `agent` audience, **cached** (reuses `export summary`'s `clm_summaries.db`). `full`: raw extracted markdown **+ code** per topic, deterministic, **no LLM** (complete but large). |
| `--through SECTION` | Include sections up to and including `SECTION` — a 1-based section number or a section id. |
| `--from SECTION` | Start the window at `SECTION` (pairs with `--through`; without it, runs to the end). |
| `--before TOPIC_ID` | Include everything authored **strictly before** `TOPIC_ID`. |
| `--upto TOPIC_ID` | Include everything **up to and including** `TOPIC_ID`. |
| `-f, --format [markdown\|json]` | Output format (default: `markdown`). |
| `--style [prose\|bullets]` | Summary style for `--level summary` (default: `bullets`). |
| `-L/-o/-d/--include-optional/--include-disabled` | Shared options (see `clm export`; `--include-disabled=merge` is **not** supported here — use a bare `--include-disabled` to tag disabled sections). |
| `--model TEXT` / `--api-base TEXT` / `--no-cache` / `--no-progress` | LLM controls, used only at `--level summary`. |

The two scope families are **mutually exclusive**: section selectors
(`--through`/`--from`) work at section granularity; topic selectors
(`--before`/`--upto`) cut at a topic anchor, keeping earlier sections whole and
truncating the anchor's section. Section **numbers are preserved** under
scoping — `--from 5 --through 10` yields sections still numbered 5..10. An
unresolvable selector (unknown section number/id or topic id) is an error.

Examples:

```bash
clm export context course.xml --through 10                 # sections 1-10, agent summaries
clm export context course.xml --through 10 --level titles  # cheap structure, no LLM
clm export context course.xml --from 5 --through 10        # a window
clm export context course.xml --before rag_intro           # everything before a topic
clm export context course.xml --upto rag_intro --level full
clm export context course.xml --through 10 -f json -o ctx.json
```

The same capability is available to MCP clients as the `course_context` tool
(start the server with `clm mcp`); there it defaults to `level=titles` so a tool
call never silently triggers a paid LLM request.

#### `clm export agent-guide` (CLM {version}+)

Emit a **version-stamped, self-staleness-checking agent cheat-sheet** — a
committed Markdown file (default `AGENTS.generated.md`) assembled **entirely from
live `clm` sources**, so the agent-orientation docs in a course repo stop
restating facts that a live command already answers (and silently rotting). Where
`export context` summarizes *course content*, `agent-guide` summarizes *CLM
itself*. Its sections:

- **Version stamp** — `Generated from clm {version}.` in the header.
- **Documentation index** — the `clm info` topics (the authoritative pointers).
- **Key commands** — a curated high-frequency subset, each description pulled
  live from the command's own short help; authority stays `clm info commands`.
- **MCP tools** — the live, complete MCP surface (from the running tool registry).
- **Repo layout** — the specs under `course-specs/`, each with its enabled /
  disabled sections and shipping-deck count (mirrors `clm course decks`).
- **Key paths** — the portable cache/config rules (resolved machine-specific
  paths stay behind `clm config locate`, so the committed file stays portable).

```
clm export agent-guide [OPTIONS] [REPO_DIR]
```

`REPO_DIR` defaults to the current directory (its `course-specs/` is scanned for
the repo-layout section; absent, that section says so and the rest still emits).

| Option | Description |
|--------|-------------|
| `-o, --output FILE` | Output file. Default: `<REPO_DIR>/AGENTS.generated.md`. |
| `--stdout` | Print to stdout instead of writing the file (ignored with `--check`). |
| `--check` | Don't write: regenerate the deterministic core in memory and **exit non-zero** if the existing file is missing, stamped from a different `clm` version, or would otherwise change. Wire into validate / pre-commit / CI so a `clm` bump forces a regen. |
| `--with-issues` | Embed open issues (via `gh`) as a fenced, date-stamped block — for tools that don't run `gh`. **Excluded from `--check`** (it is inherently volatile). |
| `--issues-repo OWNER/REPO` | Repository for `--with-issues` (default: `hoelzl/clm`). |
| `--issues-label TEXT` | Issue label for `--with-issues` (default: `agent-impact`). |

The **staleness gate** is the point: `clm export agent-guide --check` turns the
doc from *silently lying* into *refusing to be stale*. The enabled downstream
rule is that version numbers, issue numbers, and dates never appear in
hand-maintained durable agent prose — they live only in this generated file
(stamped) or behind `clm` / `gh`.

Examples:

```bash
clm export agent-guide                      # write <repo>/AGENTS.generated.md
clm export agent-guide --stdout             # preview without writing
clm export agent-guide --with-issues        # also embed open agent-impact issues
clm export agent-guide --check              # staleness gate (CI / pre-commit)
```

### `clm harvest` (CLM {version}+)

Recover spoken narration from recorded videos into slide decks — the
agent-first rebuild of the video side of the old `clm voiceover` group
(epic #546). The
deterministic tier (ASR, transition detection, OCR matching, alignment) is
engine-owned, cached, and model-free; curation and translation judgment
belong to the driving agent. Requires `clm[voiceover]` extra.

Bare `clm harvest DECK VIDEO…` runs the read-only default verb `report`.
The canonical agent loop:

```
harvest report → (task → judge → accept [--record])* → verify
              → clm slides sync report      (twin translation continues there)
```

**Group-level cache flags** (accepted by every `harvest` subcommand):

| Option | Description |
|--------|-------------|
| `--cache-root PATH` | Override the cache location (default: `<shared-cache-dir>/voiceover/`, where the shared cache dir resolves like the LLM cache: `$CLM_CACHE_DIR` → `tool.clm.cache_dir` in `pyproject.toml` → `<project-root>/.clm-cache/`) |
| `--no-cache` | Disable the artifact cache for this invocation |
| `--refresh-cache` | Force recomputation and overwrite existing cache entries |

The cache stores intermediate pipeline artifacts (transcripts, transitions,
timelines, alignments) keyed by video and slide-file fingerprints, so repeat
invocations skip the expensive ASR/detection steps when inputs are unchanged.
The cache root is **shared and deck-independent**: video-keyed entries
(transcripts, transitions) are computed once per recording and reused by
every deck in the project — including forked/moved decks. On a miss, the
older per-deck `<deck dir>/.clm/voiceover-cache/` location is probed and a
hit is promoted into the shared root, so existing caches keep working.
Manage the cache with `clm harvest cache list/prune/clear`.

Since the CLM {version} harvest cutover, the video-side verbs live **only**
here: the one-shot `autopilot` (formerly `clm voiceover sync`), the
diagnostics `transcribe`, `detect`, `identify`, `identify-rev`, `cache`, and
`trace`, the historical bundle export `export-at-rev`,
`compare-report` (formerly `clm voiceover report`), and
`extract-training-data`. Embedded-model history execution is available only
under `autopilot` (`port`, `compare`, `backfill`, `sync-at-rev`,
`compare-from-inventory`); the former top-level history names are removed.
The old `clm voiceover` names were
deleted, not aliased — see `clm info migration`. `clm voiceover` keeps only
the text-layer verbs `extract` / `inline` / `inline-notes`.

#### Addressing a course: `--spec` (CLM {version}+)

Instead of a deck path and video files, `report`, `task`, `accept` and
`verify` take `--spec SPEC`: decks resolve through the spec exactly as the
build resolves them, and videos through the recordings tree the recording
workflow writes:

```
<recordings root>/final/<output-dir-name[lang]>/<section name[lang]>/<NN deck title>[ (part N)|(Teil N)].<ext>
```

```
clm harvest report --spec SPEC --lang {de|en} [--section S] [--topic T] [--deck STEM] [--recordings-root DIR] [--resolve-only] [--unharvested] [--json]
clm harvest task   --spec SPEC --topic T [--deck STEM] --lang {de|en} [--slide ID] [--kind …] [--recordings-root DIR]
clm harvest accept --spec SPEC --topic T [--deck STEM] [--lang {de|en}] --answer FILE|- [--record] …
clm harvest verify --spec SPEC --topic T [--deck STEM] [--lang {de|en}] [--json]
```

| Option | Description |
|--------|-------------|
| `--spec PATH` | Course spec; replaces the DECK (and VIDEO) arguments. Giving both is an error |
| `--topic ID` | An **exact** topic id (never a suffix or pattern); required for `task`/`accept`/`verify` |
| `--deck STEM` | The deck file stem (`slides_intro`) when the topic holds several decks; an ambiguous topic is refused |
| `--section S` | `report` only: a section id, or the 1-based position of a section without an id |
| `--recordings-root DIR` | The recordings root (default: `recordings.root_dir` from the CLM config) |
| `--resolve-only` | `report` only: list each deck and its videos; no transcription |
| `--unharvested` | `report` only: skip decks whose current videos already left `harvest:<video-fingerprint>` provenance in the deck's sync ledger |
| `--lang` | `accept`/`verify`: which half to address (default `de`; either half loads the pair) |

Video parts are ordered by part number; a gap in the numbering is a note
(`clm recordings invalidate` never renumbers). An unnumbered file next to
numbered parts, or two files for one part, is an error for that deck.
`--transcript`/`--alignment` are single-video inputs and are refused with
`--spec`; videos outside the recordings tree keep the DECK VIDEO form.

`report --spec` reports every recorded deck of the course in one envelope
(`"verb": "batch-report"`): per deck its `section`, `topic_id`, `deck`,
`videos`, `parts`, `notes`, a `status` — `actionable`, `nothing`,
`harvested` (`--unharvested`), `recorded` (`--resolve-only`),
`no_recording` or `error` — and either the deck's ordinary report under
`report` plus the follow-up `task` command under `next`, or the `error`. A
deck that fails does not stop the batch. `summary` counts the statuses and,
for an unfiltered run, lists `unclaimed_videos`: files in the course's
recordings tree no deck matches (usually a deck renamed or retitled after
its recording).

**Exit codes (`report --spec`):** `0` nothing to harvest · `1` at least one
deck actionable · `2` spec/usage error, or any deck failed.

#### `clm harvest report`

Run the full deterministic tier (cached) and report, slide by slide, what
the recording said and how it relates to the deck's existing voiceover.
Read-only; no model; no API key. Also the human dry-run.

```
clm harvest report SLIDES VIDEO... --lang {de|en} [OPTIONS]
clm harvest report --spec SPEC --lang {de|en} [OPTIONS]   # every recorded deck, see above
```

`SLIDES` must be the recorded-language half of a split pair; the whole
bundle (both deck halves + voiceover companions) is loaded through the v3
document model, so every item is keyed by the slide's member handle
(`id:<slide_id>`). A non-normalized bundle (e.g. id-less slides) is refused
with exit 2 and a `clm slides normalize` hint.

| Option | Description |
|--------|-------------|
| `--lang TEXT` | The recorded (spoken) language, `de` or `en` (required) |
| `--json` | Emit the JSON report envelope instead of the human summary |
| `--transcript PATH` | Skip ASR; load a precomputed transcript JSON (single-video only) |
| `--alignment PATH` | Skip ASR, detection, and matching; load a precomputed alignment (single-video only) |
| `--whisper-model TEXT` | Whisper model size (default: `large-v3`) |
| `--backend TEXT` | Transcription backend (default: `faster-whisper`) |
| `--device [auto\|cuda\|cpu]` | Device for ASR (default: `auto`) |

Each per-slide item carries: the member `key` (`id:<slide_id>`, or `null`
with a normalize note), the slide `title` and pipeline `slide_index`, the
aligned `transcript` (segments plus `**[Revisited]**` backtracking groups),
the existing `voiceover` baseline on **both** language sides (inline or
companion, with per-cell member keys), and a purely **structural** novelty
`class`:

| Class | Meaning |
|-------|---------|
| `no_existing_vo` | Speech was assigned to the slide and the recorded side has no voiceover yet |
| `transcript_adds_material` | Speech assigned AND a voiceover exists — whether it truly adds anything is the agent's judgment |
| `covered` | A voiceover exists; the recording contributed no speech for this slide |
| `unmatched_slide` | No voiceover and no speech (shown silently, or never shown) |

Transcript segments the aligner could not assign to any slide are listed
separately under `unmatched_speech`.

The transcript is cleaned at read time (cached ASR output is never
rewritten): exact repetition loops are collapsed to one occurrence (3+
identical consecutive occurrences of a 2+ word phrase, or 2 of a phrase of
8+ words), and
possible hallucinations are flagged, never removed. Each item's
`transcript.suspect_segments` and each `unmatched_speech` entry carry
`flags` (`low_confidence`, `no_speech`, `high_compression`,
`repeat_collapsed`, `trailing_phrase`) and the faster-whisper metrics
(`avg_logprob`, `no_speech_prob`, `compression_ratio`) when known;
`summary.suspect_segments` counts them. Details: `clm info harvest-agents`. The envelope also records the video
`fingerprint` that keys the artifact cache (and, in later phases, the
ledger provenance `harvest:<fingerprint>`).

**Exit codes:** `0` nothing to harvest (all covered/silent) · `1`
actionable items (new material or unmatched speech) · `2` error
(unreadable deck, non-normalized bundle, bad inputs).

#### `clm harvest task` (CLM {version}+)

Frame one slide's judgment as a JSON task document for the driving agent.
Read-only; no model.

```
clm harvest task SLIDES VIDEO... --lang {de|en} [--slide ID] [--kind curate|translate]
clm harvest task --spec SPEC --topic T [--deck STEM] --lang {de|en} [--slide ID] [--kind curate|translate]
clm harvest task SLIDES --lang {de|en} --kind port --source OLDER_FILE [--slide ID]
clm harvest task SLIDES --lang {de|en} --kind compare --source OLDER_FILE [--slide ID]
```

Takes the same pipeline/cache/injection options as `report`. Each task
carries: caller `instructions` (the curation rules the old embedded-model
merge applied — preserve baseline bullets, integrate substantive additions,
filter recording noise into the `dropped` audit list), structured `inputs`
(baseline voiceover on both sides, the aligned transcript with its
`revisited_segments` backtracking groups, slide content), the bullet-list
`answer_schema` (validator `harvest-bullets`), and the freshness tokens the
answer must echo: per-side `baseline_fingerprint` plus `video_fingerprint`.
`--kind curate` merges the recorded language; `--kind translate` frames the
twin side from the already-curated source. Omitting `--slide` frames every
actionable item.

`--kind port`/`--kind compare` are the revision-history kinds (no VIDEO;
`--source` is the older slide file, e.g. an `export-at-rev` artifact). `port`
frames each matched slide pair (`unchanged`/`modified`, source carries
voiceover) with the target slide's baseline and the source's prior bullets;
the answer is the same `harvest-bullets` document and lands through the
ordinary `clm harvest accept` (id-keyed, companion-aware). `compare` frames
bullet-relation labeling per matched pair (validator `harvest-compare`,
file-content freshness tokens); the answer document (one `verdicts` entry
per framed pair) is banked by `clm harvest compare-accept`, which writes
the canonical report JSON. Both kinds read inline and companion narration;
unplaceable companion cells are refused. Comparison freshness includes the
selected companion's bytes as well as the deck's bytes.

**Exit codes:** `0` tasks emitted (possibly zero in the sweep) · `2` error /
the named slide cannot be framed.

#### `clm harvest compare-accept` (CLM {version}+)

Validate a compare verdict document (from `task --kind compare`) and write
the canonical compare-report JSON — the same shape `clm harvest autopilot compare
--json` emits and `clm harvest compare-report` re-renders. Compare is
auditing: decks are never touched.

```
clm harvest compare-accept SOURCE TARGET --lang {de|en} --answer FILE|- [-o PATH] [--json]
```

The answer echoes the task envelope's `source_fingerprint` /
`target_fingerprint` (deck + selected companion content hashes) and must answer every framed
pair (an empty `outcomes` list is a valid verdict). Deterministic buckets
(`new_at_head` / `removed_at_head` / both-sides-empty) row in the report
without a verdict, as before.

**Exit codes:** `0` written · `2` rejected (stale fingerprints, missing or
extra verdicts, malformed document) / error.

#### `clm harvest accept` (CLM {version}+)

Validate a bullet-list answer and write it through the v3 model — the
write path for narration in the current deck. Other explicit write verbs
produce historical exports, comparison reports, or alignment sidecars.

```
clm harvest accept SLIDES --answer FILE|- [--slide ID] [--record] [--dry-run] [--json]
clm harvest accept --spec SPEC --topic T [--deck STEM] --answer FILE|- [...]
```

Validation (all-or-nothing; nothing is written on failure): answer schema
shape; per-side `baseline_fingerprint` freshness against the live deck (a
concurrent edit rejects, never overwrites); single-cell body guards; the
mutated bundle must re-parse through the v3 lens. Bullets render into the
deck's `#\n# - …` narrative cell style, wrapped to 80 columns with the
continuation indented under the bullet text (`#   ` / `//   `), never inside
a backtick code span or a URL — only the cells the answer edits are
rendered, other cells are never re-wrapped. A bullet is a single-line
string or, for one level of sub-bullets, `{"text": "…", "children": ["…"]}`
(rendered `#   - …`); deeper nesting is rejected. A missing voiceover member is
created (own minted `slide_id`, `for_slide` owner, companion or inline
following the deck's convention) and the ≤4 files land together: each
file is replaced with retries on transient Windows file locks, and if a
replace still fails the files already replaced are restored, the command
rejects with exit `2`, and nothing is recorded.

A one-language answer writes that side only: the pair becomes a deliberate,
representable divergence that the next `clm slides sync report` frames as
translation work. `--record` banks the touched member into the sync ledger
(`.clm/sync-ledger.json`) with provenance `harvest:<video-fingerprint>`
under one-sided-trust semantics: a bilingual answer records the clean pair;
a one-sided member records its one-sided entry (framing `translate_new`);
a one-sided write over an existing twin never advances the written side's
fingerprint (framing `translate_edit`) — the stale twin is never silently
blessed. The ledger save is gated on the structural verify; a refused gate
leaves the files written and reports the reasons.

**Exit codes:** `0` applied (and recorded if requested) · `1` applied but
the ledger record was refused by the structural gate or failed with an I/O
error · `2` rejected/error (including a failed deck write; `--json` emits
the rejection envelope).

#### `clm harvest verify` (CLM {version}+)

Structural post-check on the pair: the v3 lens gate (the whole bundle must
parse back) plus the deck-half structural gate the sync write verbs use.
One-sided narrative members are **not** failures — they are listed as
`pending_twins` (translation work for the `clm slides sync` loop).

```
clm harvest verify SLIDES [--json]
clm harvest verify --spec SPEC --topic T [--deck STEM] [--json]
```

**Exit codes:** `0` pass (pending twins allowed) · `2` structural errors.

#### `clm harvest align` (CLM {version}+)

Review and correct the deterministic pipeline's heuristic alignment
decisions — the transcript→slide assignments (boundary straddles) and
OCR→slide matches the sequential constraint overruled. See
`clm info harvest-agents` ("align — reviewing the pipeline's guesses")
for the loop.

```
clm harvest align report SLIDES VIDEO... --lang {de|en} [pipeline options]
clm harvest align accept SLIDES VIDEO... --lang {de|en} --answer FILE|- [pipeline options] [--output PATH] [--dry-run] [--json]
```

`align report` is JSON-only and frames each uncertain decision as an item
with its evidence (`overlap_fraction` / runner-up / reason codes).
**Exit codes:** `0` nothing uncertain · `1` items framed · `2` error.

`align accept` validates reassignments
(`{"segment_index": N, "to_slide": M|null}`, echoing the report's
`video_fingerprint` + `alignment_fingerprint`), rebuilds the per-slide
notes, and writes a full alignment file (default `<SLIDES-stem>.alignment.json`)
to load via `--alignment` on the next `report`/`task`.
**Exit codes:** `0` written · `2` rejected (stale fingerprint, invalid
target, header-slide target, or an alignment without assignment records).

#### `clm harvest autopilot`

The legacy all-in-one pipeline **with embedded models** — formerly
`clm voiceover sync`, renamed in the CLM {version} harvest cutover.
Transcribes one or more video parts, detects transitions, matches slides,
and merges voiceover cells in the .py file in a single shot. By default,
existing voiceover content is preserved and transcript additions are merged
in using a single-pass LLM call that also filters recording noise
(greetings, self-corrections, code-typing dictation). Use `--overwrite` to
replace existing voiceover cells instead of merging.

Autopilot is **key-gated** (the merge needs an LLM API key) and never runs
in CI. Agents should prefer the model-free loop `report → task → accept`
documented above; autopilot is the no-agent one-shot for humans.

Multiple video parts are processed independently and merged into a single
timeline using running offsets — no on-disk concatenation.

```
clm harvest autopilot SLIDES VIDEO... --lang {de|en} [OPTIONS]
```

**Note:** The argument order is `SLIDES` first, then one or more `VIDEO` files.
Part ordering is authoritative — pass parts in the order they should be stitched.

**Glob expansion:** A positional `VIDEO` argument containing `*`, `?`, or `[`
is expanded relative to the current working directory, with matches sorted
using natural-numeric comparison (`Teil 2.mp4` before `Teil 10.mp4`). This
makes quoted globs work identically on POSIX and Windows shells. A glob with
no matches is an error. Literal and glob arguments can be mixed; the ordering
between arguments is preserved.

| Option | Description |
|--------|-------------|
| `--lang TEXT` | Video language (`de` or `en`) (required) |
| `--polish-level [verbatim\|light\|standard\|heavy\|rewrite]` | How aggressively to clean up the transcript (default: `standard`). `verbatim` keeps transcript as-is without any LLM call. |
| `--mode [verbatim\|polished]` | **Deprecated** — use `--polish-level` instead. `polished` maps to `standard`; `verbatim` is unchanged. Emits a `DeprecationWarning`. |
| `--overwrite` | Overwrite existing voiceover cells instead of merging (old behavior) |
| `--whisper-model TEXT` | Whisper model size (default: `large-v3`) |
| `--backend [faster-whisper\|cohere\|granite]` | Transcription backend (default: `faster-whisper`) |
| `--device [auto\|cpu\|cuda]` | Device for transcription (default: `auto`) |
| `--tag TEXT` | Cell tag for inserted cells: `voiceover` (default) or `notes` |
| `--slides-range TEXT` | Slide range to update (e.g. `5-20`) |
| `--dry-run` | Show unified diff without writing changes |
| `-o, --output PATH` | Output file |
| `--keep-audio` | Keep extracted audio files |
| `--model TEXT` | LLM model for merge/polished mode (default: `anthropic/claude-sonnet-4-6` via OpenRouter) |
| `--transcript PATH` | Skip ASR; load precomputed transcript JSON (single-part only) |
| `--alignment PATH` | Skip ASR, detection, matching; load precomputed alignment JSON |
| `--companion/--no-companion` | Force companion-file merge on/off (default: auto-detect based on whether a `voiceover_*.<ext>` companion exists, in a `voiceover/` subdir or next to SLIDES) |
| `--layout [subdir\|sibling]` | Where to create a **new** companion: `subdir` (a `voiceover/` folder) or `sibling`. Default: auto-detect an existing `voiceover/` folder, else sibling. Ignored when a companion already exists — it is updated in place. |
| `--propagate-to [de\|en]` | After merging `--lang`, translate the changes into the given target language and update its voiceover cells |

**Companion-file merge (auto-detected):**
- If a `voiceover_*.<ext>` companion file (as produced by `clm voiceover extract`)
  exists next to `SLIDES`, autopilot reads baseline voiceover from the companion
  (keyed by `for_slide` → `slide_id`) and writes merged output back to the
  companion. The slide file itself is left untouched.
- Companion mode requires a stable `slide_id` on every slide being merged.
  If any slide is missing one, autopilot errors out with the exact fix command
  (run `clm voiceover extract` to auto-generate ids, or pass `--no-companion`
  to merge inline).
- `--no-companion` forces inline merge even if a companion exists; `--companion`
  forces companion mode (companion file is created on first write if missing).

**Merge behavior (default):**
- Existing voiceover cells are read as baseline; transcript additions are
  integrated while preserving all baseline content.
- Recording noise (greetings, self-corrections, code-typing dictation,
  operator asides) is filtered from the transcript.
- If the transcript contradicts a baseline bullet, the bullet is rewritten
  and logged in a structured rewrite report.
- `--dry-run` emits a unified diff showing exactly what would change.
- A JSONL trace log is written to `.clm/voiceover-traces/` on every run.
- `--mode verbatim` without `--overwrite` is an error (verbatim has no
  noise filter, so merging raw transcript would be unsafe).

**Overwrite behavior (`--overwrite`):**
- Old behavior: voiceover cells are replaced entirely with transcript content.
- `--mode verbatim --overwrite` writes raw transcript without LLM cleanup.

**Cross-language propagation (`--propagate-to`):**
- After the source-language merge completes, a second LLM pass translates
  the merge deltas into the target language and updates the target-language
  voiceover cells. The target language is authoritative for its own
  content — untouched target bullets are preserved.
- Only slides where the source merge produced a real change trigger a
  propagation call. No-op merges (empty transcript, merged == baseline)
  skip propagation entirely.
- Monolingual slides (no target-language variant) are skipped with an
  info log; propagation never synthesizes a new target-language slide.
- Works in both inline and companion modes, reading/writing the same
  `--tag` in the target language.
- `--propagate-to` cannot combine with `--overwrite` (combination is
  rejected with an error) and must differ from `--lang`.
- `--dry-run` with `--propagate-to` emits two unified diffs, one per
  language, each scoped to the voiceover cells that changed.
- Trace-log entries for propagation calls carry `kind: "propagate"`
  and a `source_trace_id` pointer to the matching source-language merge
  call. Langfuse spans are tagged `voiceover-sync`, `propagate`, plus
  both languages.

```bash
# Translate the merge changes into English voiceover cells too.
clm harvest autopilot slides.py "Teil *.mp4" --lang de --propagate-to en
# Dry-run emits both the de diff and the en diff.
clm harvest autopilot slides.py "Teil *.mp4" --lang de --propagate-to en --dry-run
```

#### `clm harvest transcribe`

Extract transcript from a video file.

```
clm harvest transcribe VIDEO [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `--lang TEXT` | Video language (`de` or `en`) |
| `--whisper-model TEXT` | Whisper model size (default: `large-v3`) |
| `--backend [faster-whisper\|cohere\|granite]` | Transcription backend (default: `faster-whisper`) |
| `--device [auto\|cpu\|cuda]` | Device for transcription (default: `auto`) |
| `-o, --output PATH` | Output file |

#### `clm harvest detect`

Detect slide transitions in a video using frame differencing.

```
clm harvest detect VIDEO [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `-o, --output PATH` | Output file |

#### `clm harvest identify`

Match video frames to slides using OCR + fuzzy matching.

```
clm harvest identify VIDEO SLIDES --lang {de|en} [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `--lang TEXT` | Video language (`de` or `en`) (required) |
| `-o, --output PATH` | Output file |

#### `clm harvest identify-rev`

Identify which historical revision of a slide file a recording was made
against. Walks the git history of the slide file, builds a fingerprint
from the OCR of the video's keyframe transitions, and ranks each
candidate revision by fuzzy longest-common-subsequence similarity.
Revisions at the boundary of a narrative-heavy commit run (likely
recording-session markers) receive a multiplicative prior.

Used standalone as a diagnostic, or as the first step of the backfill
pipeline before `clm harvest autopilot` is run against a specific revision.

```
clm harvest identify-rev SLIDE_FILE VIDEO... --lang {de|en} [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `--lang TEXT` | Video language (`de` or `en`) (required) |
| `--top N` | How many top-ranked revisions to display (default: 5) |
| `--since TEXT` | `git log --since` filter (e.g. `'6 months ago'`, `'2025-01-01'`) |
| `--limit N` | Maximum number of commits to score, most recent first (default: 50) |
| `--json` | Emit machine-readable JSON instead of a table |

If the top-ranked revision scores below ~0.6 the command prints a
warning suggesting you force a specific revision downstream. Re-using
the transitions cache (written by `detect`/`autopilot`/`identify`) keeps
repeated runs fast.

#### `clm harvest export-at-rev`

Export a historical deck bundle, without transcription, normalization or
embedded-model judgment. This replaces the artifact-producing part of the
removed top-level `sync-at-rev` verb. Recover narration from recordings on
the exported deck through report/task/accept, then port through
`task --kind port` and `accept` (see `clm info harvest-agents`).

```
clm harvest export-at-rev SLIDE_FILE --rev SHA -o NEW_DIRECTORY [--json]
```

| Option | Description |
|--------|-------------|
| `--rev TEXT` | Git commit revision (SHA, tag, or branch), required |
| `-o, --output DIRECTORY` | New destination directory; must not exist, required |
| `--json` | Emit `schema`, `tool`, `verb`, resolved `revision`, exported `deck` and `files` paths |

Exports the named path, its `.de`/`.en` twin when present, and each deck's
voiceover companion at the selected revision. Preserves names and the
historical companion layout (`voiceover/` takes precedence over a sibling).
Working-copy contents and companion presence are irrelevant. Files are
copied as git blob bytes; no executable assets or dependencies are collected.
Renames are not followed; pass the historical path. Exit `0` exported,
`2` invalid revision/path/destination or I/O error.

#### Legacy history under `clm harvest autopilot`

These subcommands are **embedded-model operations for agent-less humans**,
not agent toolkit verbs. They have no top-level aliases. The original
`autopilot DECK VIDEO...` invocation still means `autopilot run DECK VIDEO...`;
use `autopilot run --help` for its one-shot options. Backfill is an explicit
agent-driven loop in `clm info harvest-agents`.

#### `clm harvest autopilot sync-at-rev`

Middle step of the backfill pipeline. Exports SLIDE_FILE as it existed
at `--rev` to a scratch location via `git show` (never touches the
working tree) and runs the full `autopilot` pipeline against that historical
version plus the supplied VIDEO parts. Output is written to `--output`.

```
clm harvest autopilot sync-at-rev SLIDE_FILE VIDEO... --rev SHA -o PATH --lang {de|en} [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `--rev TEXT` | Git revision (SHA, tag, or branch) to export SLIDE_FILE at (required) |
| `-o, --output PATH` | Sync output path; must not equal SLIDE_FILE (required) |
| `--lang TEXT` | Video language, `de` or `en` (required) |
| `--polish-level [verbatim\|light\|standard\|heavy\|rewrite]` | How aggressively to clean up the transcript (default: `standard`) |
| `--mode {polished,verbatim}` | **Deprecated** — use `--polish-level` instead |
| `--overwrite` | Overwrite existing voiceover cells instead of merging |
| `--whisper-model TEXT` | Whisper model size (default: `large-v3`) |
| `--backend TEXT` | Transcription backend (`faster-whisper`/`cohere`/`granite`) |
| `--device {auto,cpu,cuda}` | Device for transcription |
| `--tag TEXT` | Cell tag to write: `voiceover` (default) or `notes` |
| `--dry-run` | Parse and report without running the LLM merge |
| `--keep-audio` | Keep extracted audio files for debugging |
| `--model TEXT` | Override the LLM merge model |
| `--transcript PATH` | Skip ASR; load transcript JSON |
| `--alignment PATH` | Skip ASR + detection + matching; load alignment JSON |
| `--scratch-dir PATH` | Use this directory for the exported slide file (default: fresh `.clm/voiceover-backfill/<topic>-<ts>/`) |

Use `clm harvest autopilot backfill` to chain Step 1 (identify-rev), this
command (Step 2), and Step 3 (port) in one shot.

#### `clm harvest autopilot backfill`

One-shot wrapper that extracts voiceover content from old recordings
onto the current SLIDE_FILE. Chains `identify-rev` → `sync-at-rev` →
`port`. **Patch-by-default:** writes a unified diff to
`.clm/voiceover-backfill/<topic>-<ts>/port.patch` and prints it;
`--apply` is required to mutate the working-copy SLIDE_FILE.

```
clm harvest autopilot backfill SLIDE_FILE VIDEO... --lang {de|en} [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `--lang TEXT` | Video language, `de` or `en` (required) |
| `--rev TEXT` | Skip identify-rev and use this revision directly |
| `--top N` | How many top-ranked candidates to display (default: 5) |
| `--auto` | Pick the top-ranked revision automatically (Step 1) |
| `--force-rev` | Accept the identified rev even if its score is below the threshold |
| `--dry-run` | Print the diff only; do not write `port.patch` (still invokes models and writes scratch files) |
| `--apply` | Mutate SLIDE_FILE with the ported voiceover (default: patch-only) |
| `--keep-scratch` | Retain `.clm/voiceover-backfill/<topic>-<ts>/` on exit |
| `--tag TEXT` | Cell tag: `voiceover` (default) or `notes` |
| `--whisper-model TEXT` | Whisper model size (default: `large-v3`) |
| `--backend TEXT` | Transcription backend (`faster-whisper`/`cohere`/`granite`) |
| `--device {auto,cpu,cuda}` | Device for transcription |
| `--model TEXT` | Override the LLM model for the polish + port steps |
| `--api-base TEXT` | Override the LLM API base URL |

Without `--rev`, Step 1 scores candidate revisions and displays them.
If `--auto` is also set, the top-ranked candidate is used; otherwise
the command exits with the table shown and asks you to rerun with
`--rev <sha>`. Scores below ~0.6 require `--force-rev` to proceed.

The scratch directory is kept when a patch was written (so you can
re-apply or audit it later) and deleted otherwise, unless
`--keep-scratch` forces it to stick around. The most recent patch is
also copied to
`.clm/voiceover-backfill/<topic>/latest.patch` (one directory level
above the timestamped scratch) so the "just show me the most recent
diff" lookup is a predictable read.

#### `clm harvest autopilot port`

Port polished voiceover content from one slide file onto another,
file-to-file. Typical use: after running `clm harvest autopilot` against
a historical revision exported to a scratch location, port the
resulting voiceover cells onto the current HEAD slide file.

Slide matching uses `slide_id` metadata as the primary key, falling
back to fuzzy title match and then content fingerprint when titles
collide. Slides present only on one side are reported but never
edited. The LLM merges prior bullets around any voiceover already
present on the target; baseline content is preserved unless directly
contradicted.

```
clm harvest autopilot port SOURCE TARGET --lang {de|en} [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `--lang TEXT` | Slide language (`de` or `en`) (required) |
| `--dry-run` | Print a unified diff instead of writing TARGET |
| `--tag TEXT` | Cell tag to read/write: `voiceover` (default) or `notes` |
| `--model TEXT` | Override the LLM model (default: `anthropic/claude-sonnet-4-6`) |
| `--api-base TEXT` | Override the LLM API base URL |

Prefer `clm harvest autopilot backfill` when you want one-shot extraction plus
porting in a single command with automatic git-revision detection;
`port` is the file-to-file primitive that `backfill` composes.

#### `clm harvest autopilot compare`

Evaluate bullet-level differences between two slide-file revisions
without modifying either one. Read-only sibling to `port`:
the LLM labels each bullet on each side as `covered`, `rewritten`,
`added`, `dropped`, or `manual_review`. Useful for auditing a port
(`source = sync-at-rev output`, `target = slides@HEAD` after a port)
or for reviewing how voiceover drifted between two hand-edited
revisions.

```
clm harvest autopilot compare SOURCE TARGET --lang {de|en} [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `--lang TEXT` | Slide language (`de` or `en`) (required) |
| `--format {table,json,markdown}` | Output format (default: table on stdout) |
| `--json` | Shorthand for `--format json` |
| `-o, --output PATH` | Write the report to this path (default: stdout) |
| `--model TEXT` | Override the LLM model (default: `anthropic/claude-sonnet-4-6`) |
| `--api-base TEXT` | Override the LLM API base URL |

Slide matching uses the same `slide_id`/title/content pipeline as
`port`. Slides present on only one side appear in the
report under their `new_at_head` / `removed_at_head` bucket with no
LLM call. The JSON schema mirrors the in-memory `CompareReport`:
top-level `status_totals` and `kind_totals`, plus a `slides[]` list
with per-slide outcomes. `--format markdown` renders the same data
as a human-readable report (summary table + per-bucket sections
grouped by `dropped` / `added` / `rewritten` / `manual_review`).

#### `clm harvest autopilot compare-from-inventory`

Compare a slide file against its historical recording, using a
`video_to_slide_mapping.json` inventory to locate the video(s).
Composes `identify-rev` → `sync-at-rev` → `compare` into one call so
per-topic shell wrappers are unnecessary.

```
clm harvest autopilot compare-from-inventory SLIDE_FILE --inventory PATH --lang {de|en} [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `--inventory PATH` | Path to the inventory JSON (required) |
| `--lang TEXT` | Recording language (`de` or `en`) (required) |
| `--rev SHA` | Skip `identify-rev` and use this revision directly |
| `--auto/--no-auto` | Pick the top-ranked rev automatically (default: `--auto`) |
| `--force-rev` | Accept the top rev below the confidence threshold |
| `--top N` | How many candidate revisions to score in `identify-rev` (default: 5) |
| `--format {table,json,markdown}` | Output format (default: table) |
| `--json` | Shorthand for `--format json` |
| `-o, --output PATH` | Write the report to this path (default: stdout) |
| `--model TEXT` | Override the judge LLM model |
| `--api-base TEXT` | Override the LLM API base URL |
| `--whisper-model TEXT` | Whisper model size (default: `large-v3`) |
| `--backend {faster-whisper,cohere,granite}` | Transcription backend |
| `--device {auto,cpu,cuda}` | Device for transcription |
| `--keep-scratch` | Retain the scratch directory on exit |

The inventory's `matched_slide` field may be relative or absolute; it
is resolved against the directory containing the inventory JSON.
Multi-part recordings (several inventory rows pointing at the same
slide file) are passed to `sync-at-rev` in inventory order.

#### `clm harvest compare-report`

Re-render a saved `compare-accept` (or `autopilot compare --json`) report in
a different format without invoking or importing the LLM judge. The JSON is the canonical artifact;
this command just reshapes it. Renamed from `clm voiceover report` in the
CLM {version} harvest cutover so it does not clash with the primary
`clm harvest report` verb.

```
clm harvest compare-report REPORT.json [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `--format {markdown,json,table}` | Output format (default: `markdown`) |
| `-o, --output PATH` | Write the rendered report to this path (default: stdout) |

#### `clm harvest extract-training-data`

Extract training data from a voiceover merge trace log. Reads a JSONL trace
log produced by `clm harvest autopilot` and correlates each entry with the
current slide file state to produce training triples suitable for fine-tuning.

```
clm harvest extract-training-data TRACE_LOG [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `--base-dir PATH` | Project root for resolving slide file paths (default: inferred from trace log location) |
| `--tag TEXT` | Cell tag to read from slide files: `voiceover` (default) or `notes` |
| `--no-check-git` | Skip `git_head` reachability check |
| `-o, --output PATH` | Output file (default: stdout) |

Output fields per JSONL line: `input.baseline`, `input.transcript`,
`llm_output`, `human_final`, `delta_vs_llm` (empty = no hand edits, valid
positive training example).

#### `clm harvest cache`

Inspect and manage the voiceover artifact cache.

```
clm harvest cache list
clm harvest cache prune --max-age-days DAYS
clm harvest cache clear [--yes]
```

`list` groups entries by kind (`transcripts`, `transitions`, `timelines`,
`alignments`) and shows the on-disk path and size. `prune` removes entries
older than the given number of days. `clear` removes every entry (prompts
for confirmation unless `--yes` is passed).

#### `clm harvest trace show`

Render a trace log (`.clm/voiceover-traces/<stem>-<ts>.jsonl`) in a
human-readable summary table, or dump the raw entries with `--json`.

```
clm harvest trace show PATH [--json]
```

The trace log schema is documented in `docs/claude/voiceover-design.md`
(schema tag `clm.voiceover.trace/1`).

Examples:

```bash
clm harvest autopilot slides.py video.mp4 --lang de
clm harvest autopilot slides.py video.mp4 --lang de --dry-run
clm harvest autopilot slides.py "Teil 1.mp4" "Teil 2.mp4" "Teil 3.mp4" --lang de
clm harvest autopilot slides.py "Teil *.mp4" --lang de
clm harvest autopilot slides.py video.mp4 --lang de --overwrite
clm harvest autopilot slides.py video.mp4 --lang de --overwrite --mode verbatim
clm harvest autopilot slides.py video.mp4 --lang de --slides-range 5-20 --dry-run
clm harvest autopilot slides.py video.mp4 --lang de --no-companion
clm harvest extract-training-data .clm/voiceover-traces/slides_intro-20260412-012020.jsonl
clm harvest extract-training-data trace.jsonl -o training.jsonl --no-check-git
clm harvest transcribe video.mp4 --lang de -o transcript.txt
clm harvest detect video.mp4 -o transitions.txt
clm harvest identify video.mp4 slides.py --lang de
clm harvest identify-rev slides.py part1.mp4 part2.mp4 --lang de
clm harvest identify-rev slides.py recording.mp4 --lang en --top 10 --json
clm harvest export-at-rev slides_intro.de.py --rev abc1234 -o scratch/old --json
clm harvest task slides_intro.de.py --lang de --kind port --source scratch/old/slides_intro.de.py
clm harvest autopilot port /tmp/slides-at-abc123.py slides.py --lang de --dry-run
clm harvest autopilot port old.py new.py --lang en
clm harvest autopilot sync-at-rev slides.py video.mp4 --rev abc1234 --lang de -o /tmp/synced.py
clm harvest autopilot backfill slides.py video.mp4 --lang de --auto
clm harvest autopilot backfill slides.py video.mp4 --lang en --rev abc1234 --apply
clm harvest autopilot compare /tmp/slides-at-abc123.py slides.py --lang de
clm harvest autopilot compare old.py new.py --lang en --json -o report.json
clm harvest autopilot compare old.py new.py --lang en --format markdown -o report.md
clm harvest autopilot compare-from-inventory slides/foo/slides.py \
    --inventory planning/video_to_slide_mapping.json --lang de --json -o report.json
clm harvest compare-report report.json -o report.md
clm harvest cache list
clm harvest cache prune --max-age-days 30
clm harvest --no-cache autopilot slides.py video.mp4 --lang de
clm harvest trace show .clm/voiceover-traces/slides_intro-20260412-012020.jsonl
```

### `clm slides polish`

*Agent-toolkit verbs since CLM {version} (#962); the in-process model moved behind `autopilot`.*

Polish existing speaker notes in a slide file: removes filler words, fixes
grammar, preserves technical terms. The `task`/`accept` loop needs **no API
key and no `[summarize]` extra** — only `autopilot` calls a model.

**Verbs** (bare `polish SLIDES --lang` is `report …`; see `clm info
sync-agents` → "Polishing speaker notes" for the agent loop):

- `report SLIDES --lang [--json]` — read-only, no model, no key. Counts the
  slides whose notes a `task` would frame and points at the loop. Exit `1`
  while polishable notes exist (work pending), `0` when there are none.
- `task SLIDES --lang [--polish-level] [--slides-range]` — frame the notes
  cleanup as ONE JSON task document: instructions with the level prompt, one
  row per notes-carrying slide (its `id:`/`pos:` handle, the current notes
  as logical bullets — one line per bullet, child bullets indented two
  spaces under their parent, wrapped continuations joined — and the slide's
  content in **both language sides** for context — the split
  twin when one exists), `answer_schema`, and the freshness tokens
  (`source_fingerprint`, `twin_fingerprint`) that `accept` re-checks. No
  model, no API key. Exit `2` when no notes are found under `--lang` /
  `--slides-range`.
- `accept SLIDES --answer FILE|- [--lang] [--polish-level] [--slides-range]
  [-o PATH] [--dry-run] [--json]` — validate the answer (shape + freshness +
  coverage of exactly the framed slides) and write the polished notes
  atomically through the ordinary narrative writer (`tags=["notes"]` cells) —
  byte-identical to what `autopilot` writes. `--lang` and `--polish-level`
  default to the answer's echo (an explicit contradiction is a rejection).
  The sync ledger is deliberately
  untouched: polishing one side of a recorded pair lets the next
  `clm slides sync report` frame the twin's update. Nothing is written on any
  validation failure. Exit `0` written · `2` rejected / error.
- `autopilot SLIDES --lang [options]` — the in-process LLM cleanup for the
  agent-less human: same write engine, judgment by the embedded model.
  Key-gated ($OPENAI_API_KEY; the no-LLM `verbatim` level needs no key);
  never in CI.

```
clm slides polish [OPTIONS] SLIDES --lang {de|en}   # = report (read-only)
clm slides polish task SLIDES --lang [--polish-level L] [--slides-range R]
clm slides polish accept SLIDES --answer FILE|- [--lang L] [--polish-level L]
                                             [--slides-range R] [-o PATH]
                                             [--dry-run] [--json]
clm slides polish autopilot SLIDES --lang [--polish-level L] [--slides-range R]
                                           [--dry-run] [-o PATH] [--model TEXT]
```

| Option (verb) | Description |
|--------|-------------|
| `--lang {de\|en}` (report, task, autopilot: required; accept: optional) | Language of the notes. On `accept` it defaults to the answer's echo — an explicit flag contradicting the answer is a rejection. |
| `--polish-level [verbatim\|light\|standard\|heavy\|rewrite]` (task, accept, autopilot) | How aggressively to edit notes (default: `standard`). `verbatim` returns notes unchanged without any LLM call. Semantics: `docs/claude/design/voiceover-polish-levels.md`. |
| `--slides-range TEXT` (task, accept, autopilot) | Slide range to polish (e.g. `5-10`); narrows both the framing and the coverage check. |
| `--answer FILE\|-` (accept) | The answer document framed by `task`: a file path, or `-` for stdin. |
| `-o, --output PATH` (accept, autopilot) | Write the polished deck here instead of modifying SLIDES in place. |
| `--dry-run` (accept, autopilot) | Validate fully / show the polished text without writing. |
| `--model TEXT` (autopilot) | LLM model identifier (default `gpt-4o-mini`). |
| `--json` (report, accept) | Emit a JSON report / outcome envelope. |

Exit codes: `report` — `0` no notes to polish, `1` polishable notes present;
`task` — `0` emitted, `2` nothing to frame; `accept` — `0` written, `2`
rejected / error (nothing written); `autopilot` — `0` wrote (or dry-run),
`1` no API key (nothing written), `2` a hard error.

The `report --json` payload carries the with/without-notes counts and a
`verbs` map with the exact `task` / `accept` / `autopilot` invocations.
`accept --json` carries `applied`, `slides_polished`, `written`, `lang`, and
`polish_level`; a rejection emits the shared rejection envelope
(`applied: false`, `outcome: "rejected"`, `reason`).

Examples:

```bash
clm slides polish slides_x.de.py --lang de             # report (read-only)
clm slides polish task slides_x.de.py --lang de --polish-level heavy > task.json
# …answer the framed rows; echo the fingerprints; cover EXACTLY them…
clm slides polish accept slides_x.de.py --answer answer.json --polish-level heavy
clm slides polish accept slides_x.de.py --answer answer.json --slides-range 5-10
clm slides polish autopilot slides_x.de.py --lang de --model openai/gpt-4o
```

### `clm recordings`

Manage video recordings for educational courses. Provides audio processing,
recording-to-lecture assignment, and status tracking.

#### `clm recordings check`

Check that the dependencies required by the **active processing backend**
(`recordings.processing_backend`) are available. The set of checks is
backend-aware:

- `onnx` (default): `ffmpeg`, `ffprobe`, and `onnxruntime` — the local
  DeepFilterNet3 pipeline.
- `external`: `ffmpeg` and `ffprobe` only. CLM muxes the externally produced
  `.wav` (e.g. from iZotope RX 11), so `onnxruntime` is **not** required.
- `auphonic`: neither `ffmpeg` nor `onnxruntime` is required (the cloud
  backend is video-in/video-out with no local mux). Instead, `check`
  verifies that `recordings.auphonic.api_key` is non-empty and performs a
  read-only API round-trip (`AuphonicClient.list_presets()`) to confirm the
  credentials and connectivity.

The output table header shows which backend was checked. The command exits
non-zero if any required dependency is missing or the Auphonic check fails.

```
clm recordings check [--offline] [--json]
```

Options:

- `--offline`: For the `auphonic` backend, skip the API connectivity
  round-trip and only validate that an API key is configured. No effect for
  the `onnx`/`external` backends.
- `--json`: Emit `{backend, ok, dependencies, [auphonic]}` instead of the
  table. Each dependency is `{found, info}`; the `auphonic` section
  (`{ok, status, info}`) appears only for the `auphonic` backend. The exit
  code is still 1 when anything is missing.

#### `clm recordings process`

Process a single recording through the audio pipeline (DeepFilterNet3 ONNX + FFmpeg filters).

```
clm recordings process INPUT_FILE [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `-o, --output PATH` | Output file (default: auto-named `*_final.mp4`) |
| `-c, --config PATH` | Config JSON file |
| `--keep-temp` | Keep intermediate files for debugging |

#### `clm recordings batch`

Batch-process all recordings in a directory. Skips files that already have output.

```
clm recordings batch INPUT_DIR [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `-o, --output-dir DIR` | Output directory (default: `INPUT_DIR/processed`) |
| `-c, --config PATH` | Config JSON file |
| `-r, --recursive` | Search subdirectories |

#### `clm recordings status`

Show recording status for a course, including per-lecture recording state.

```
clm recordings status COURSE_ID [--json]
```

Options:

- `--json`: Emit `{course_id, recorded, total, continue_current_lecture,
  next_lecture_index, lectures}` instead of the table. Each lecture row
  carries `index`, `lecture_id`, `name`, `parts`, `part_statuses`,
  `status` (`processed` / `failed` / `processing` / `pending` /
  `unrecorded`), and `next`.

#### `clm recordings report`

The re-recording backlog: which recorded decks changed since their video was
shot, and how. Reads every committed `<topic>/.clm/recordings-ledger.json`
under PATH (a course root, a topic directory, or one deck file) and compares
each recorded part's member fingerprints with the deck as it is now — no
build, no video, no model, and **no re-record judgment** (see `clm info
recordings-agents` for the loop, `clm info recordings` for the ledger).

```
clm recordings report [PATH] [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `PATH` | Course root, topic directory or deck file to scan (default: `.`) |
| `--all` | Also list split decks on disk that have no recorded part (`unrecorded`) |
| `--manifest PATH` | A specific `.clm-manifest.<spec>.json`, enabling the secondary `built_output_changed` flag (overrides `--source` and the spec) |
| `--source PATH` | Built output root containing `.clm-manifest.<spec>.json` (overrides the spec's output targets) |
| `--spec-file PATH` | Course spec XML; its manifest is looked up in the spec's `<output-targets>` roots (since CLM {version}; public-kind targets first, then the rest, each in spec order — the first holding `.clm-manifest.<spec>.json` wins), then in `output/` and its subfolders (the only lookup for a spec without targets) |
| `--json` | Emit the machine-readable envelope (`schema`, `tool`, `verb`, `is_clean`, `needs_attention`, `counts`, `ledger_errors`, `decks`) on stdout; diagnostics go to stderr |

One row per recorded deck: `status` (`recorded` / `orphaned` — ledger entry
whose deck no longer exists / `unrecorded`), `severity` (`structural` /
`visible` / `narration` / `notes` / `none`, or `unverifiable` when the entry
cannot be trusted), `ack_state` (`unacknowledged` / `acknowledged` /
`drifted-since-ack` / `stale-ack`), and one entry per recorded
`(course_id, part, lang)` with `changed/total` member counts,
`changed_members`, the commits since the anchor that touched the deck, and
— only with a manifest — the secondary `built_output_changed` flag.

Exit codes: `0` nothing needs attention, `1` at least one row does, `2` a
ledger could not be read.

#### `clm recordings ack`

Acknowledge a recorded deck at its current fingerprints: "seen, decided not
to re-record". Writes the deck's current member fingerprints for every
recorded language plus the note to the `ack` block of its ledger entry;
`report` then shows `acknowledged` until the deck changes again, and
`drifted-since-ack` (with the severity of the change since the ack) after —
an edit of a different slide re-surfaces the deck, the acknowledged edit
stays acknowledged. Commit the ledger with the deck.

```
clm recordings ack DECK [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `DECK` | The deck file (`.de`/`.en` half) |
| `--note TEXT` | Why this deck is not being re-recorded |
| `--json` | Emit `{schema, tool, verb, deck, ledger, langs, members, note, written}` |

Exit `2` (nothing written) when the deck has no recorded part or cannot be
fingerprinted. Warns when git would ignore the ledger.

#### `clm recordings invalidate`

Since {version}. Take a recorded take back: it no longer counts as a recording
of the deck. A take reaches the ledger by default when it stops; this is the
explicit exception for an aborted or bad one, and it restores what a retake
replaced. Commit the ledger with the deck.

```
clm recordings invalidate DECK [OPTIONS]
```

| Take being invalidated | Effect |
|------------------------|--------|
| A retake (the part has an earlier take), any part | The earlier take is the part's take again; numbers stand |
| The only take of the only part | The part is gone: the deck reads `unrecorded` |
| The only take of the highest part | That part is gone; the numbers below stand |
| ...and only part 1 is left | Single-part again: the files lose their `(part 1)` suffix |
| The only take of part 1 or a middle part, with later parts | **Refused**: parts are never renumbered, and a hole has no agreed meaning. Re-record the part (the new take replaces this one), or invalidate the later parts first, highest first |
| A replaced take, named with `--recorded-at` | It can no longer come back; the current take is unchanged |

| Option | Description |
|--------|-------------|
| `DECK` | The deck file (either `.de`/`.en` half) |
| `--part N` | The part (a single-part recording is part 1). Required when several parts match |
| `--course ID` | Course id, when several courses recorded the deck |
| `--lang de\|en` | Recorded language, when the deck was recorded in both |
| `--recorded-at TS` | The take's stamp. Refused unless it names the current take or a replaced one, so a repeated or stale call cannot hit another take |
| `--note TEXT` | Why the take does not count; kept in the audit trail |
| `--root DIR` | Recordings root holding the video files (default: `recordings.root_dir`). Without one the files stay put and the output says so |
| `--dry-run` | Report what would change; change nothing |
| `--json` | Emit `{schema, tool, verb, deck, ledger, course_id, part, lang, recorded_at, effect, restored_recorded_at, single_part, ack_dropped, state_updated, files, warnings, note, dry_run}`; `effect` is `restored`, `removed` or `history` |

Video files are never deleted: the invalidated take's files move to
`superseded/`, the restored take's come back from `takes/`. The take leaves the
state file's history for the lecture's `invalidated` list. An ack given after
the invalidated take was recorded judged that take, so it is dropped when an
older take comes back or no part is left. `report` lists the audit trail per
deck as `invalidated`, and `seed-ledger` does not write an invalidated take
back. To undo: restore the ledger from git and move the files back.

Exit `2` with nothing changed when the request is refused: nothing matches,
several parts match, a part as in the table, a processing job is still running
for the deck, the files cannot be moved, or a dashboard is running on this
machine (it holds the state file in memory and may be recording: use its
Invalidate button in the take panel, or stop it). `--dry-run` works while a
dashboard runs.

#### `clm recordings seed-ledger`

Seed the committed recordings ledger from a machine-local state file — the
recordings made before the ledger existed (`clm info recordings`, "Two
stores"). No video analysis: for every active take in
`<user-config>/clm/recordings/COURSE_ID.json` the anchor is the stamped git
commit (`commit` / `commit-dirty`) or, for parts recorded before stamping
existed, the last commit on the current branch before `recorded_at`
(`time`) — and, when the deck is not found there (a course authored just in
time is recorded from a working tree whose edits land in the next commits),
the first commits after `recorded_at`, in order, up to five; the deck is the
lecture's `"<section name>::<deck name>"` display names resolved through the
course **as it was at that commit** (a throwaway `git worktree` of the
anchor, disabled sections kept, so renames since then need no special case;
a section renamed since resolves by a deck name that is unique in the
course), then mapped onto the current tree (same path, else the topic's
current directory by topic id); the members are the deck's fingerprints at
the anchor. Seeded entries carry `"evidence": "anchor"`: `report` calls
them `recomputed` (clean commit) or `approximate` (dirty or time anchor),
never `recorded`, and `seed-ledger` never overwrites a record-time entry.

```
clm recordings seed-ledger COURSE_ID [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `COURSE_ID` | The state file's course id (`<project-slug>-<lang>`, as the dashboard names it) |
| `--spec-file PATH` | The course spec the recordings were made from (default: the matching `recordings.courses` config entry, else `course-specs/<course-id-without-lang>.xml` under `--course-root`) |
| `--course-root DIR` | Course repository root (default: derived from the spec file) |
| `--lang de\|en` | Recorded language (default: the `-de`/`-en` suffix of `COURSE_ID`) |
| `--dry-run` | Resolve and report every part; write nothing |
| `--json` | Emit `{schema, tool, verb, course_id, lang, counts, ledgers_written, parts, dry_run}`; each part carries `status` (`seeded` / `updated` / `unchanged` / `unresolved`), `anchor`, `deck`, `ledger`, `members`, `reason` |

Idempotent: an entry that already matches is `unchanged`; a differing one
for the same `(course_id, part, lang)` is `updated`. Parts whose deck cannot
be resolved at the anchor, or whose deck no longer exists in the current
tree, are `unresolved` — listed with the reason, never guessed. Exit `0`
when nothing is unresolved, `1` otherwise, `2` when the state file or spec
is missing. Warns when git would ignore a written ledger. Run it once per
course id, review with `clm recordings report`, commit the ledgers.

#### `clm recordings compare`

Generate an A/B audio comparison HTML page with embedded audio players
and blind test mode.

```
clm recordings compare VERSION_A VERSION_B [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `--label-a TEXT` | Label for version A (default: "Version A") |
| `--label-b TEXT` | Label for version B (default: "Version B") |
| `--original PATH` | Original unprocessed file (optional) |
| `-o, --output PATH` | Output HTML file (default: `comparison.html`) |
| `--start FLOAT` | Start time in seconds |
| `--duration FLOAT` | Duration in seconds (default: 60) |

#### `clm recordings assemble`

Mux paired video + audio files in `to-process/`, write results to `final/`,
and archive originals to `archive/`.

```
clm recordings assemble ROOT_DIR [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `--raw-suffix TEXT` | Override raw file suffix (default: from config or `--RAW`) |
| `--dry-run` | Show pending pairs without assembling |

Examples:

```bash
clm recordings assemble ~/Recordings
clm recordings assemble ~/Recordings --dry-run
```

#### `clm recordings serve`

Start the recordings web dashboard (HTMX + SSE). Provides file watcher
controls, job status, lecture assignment, and OBS integration.
Requires the `[recordings]` extra (which carries the dashboard's own
fastapi/uvicorn/watchdog since CLM {version}).

```
clm recordings serve ROOT_DIR [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `--host TEXT` | Host to bind to (default: `127.0.0.1`) |
| `--port INT` | Port to bind to (default: `8008`) |
| `--spec-file PATH` | CLM course spec XML for lecture listing |
| `--obs-host TEXT` | OBS WebSocket host (default: from config) |
| `--obs-port INT` | OBS WebSocket port (default: from config) |
| `--obs-password TEXT` | OBS WebSocket password |
| `--no-browser` | Do not auto-open browser |
| `--allowed-host TEXT` | Extra `Host` header value to accept (repeatable); `*` disables the check |
| `--allowed-origin TEXT` | Extra origin allowed to drive actions (repeatable). A **full exemption** from the origin check — any page on that origin may act as you |

Examples:

```bash
clm recordings serve ~/Recordings
clm recordings serve ~/Recordings --spec-file course.xml
clm recordings serve ~/Recordings --obs-host 192.168.1.5 --port 9000
```

**Access control.** The dashboard has no login — anyone who can reach it can
arm decks, start recordings and submit files for processing. Since {version}
it therefore:

- binds `127.0.0.1` by default (unchanged);
- answers only requests whose `Host` header names this server (`localhost`,
  `127.0.0.1`, `::1`, plus whatever `--host` and `--allowed-host` name), which
  is what stops a DNS-rebinding page from reaching it; and
- refuses any state-changing request (`POST`/`PUT`/`PATCH`/`DELETE`) that a
  *different* origin drove, judged by `Sec-Fetch-Site` and `Origin`. Reads are
  unaffected.

Nothing changes for normal use. If you reach the dashboard under another name
— a Tailscale hostname, a reverse proxy — name it with `--allowed-host` (and
`--allowed-origin` if the proxy rewrites `Host`), otherwise you get
`400 Invalid host header` or `403`. Requests carrying neither `Origin` nor
`Sec-Fetch-Site` (`curl`, scripts) are still accepted: this guards against
*other web pages*, not against other processes on your machine.

#### `clm recordings backends`

List available processing backends and their capabilities.

```
clm recordings backends [--json]
```

Options:

- `--json`: Emit `{active, backends}` where each backend row carries its
  capability booleans (`synchronous`, `requires_internet`,
  `requires_api_key`, `video_in_video_out`) and its `features` list.

#### `clm recordings submit`

Submit a file to the configured processing backend. For synchronous
backends (onnx, external), this blocks until completion; for
asynchronous backends (auphonic), it returns once the upload finishes
and processing starts.

```
clm recordings submit INPUT_FILE [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `--root DIR` | Recordings root (defaults to config) |
| `--request-cut-list` | Ask the backend to produce a cut list (Auphonic only) |
| `--title TEXT` | Metadata title override |

#### `clm recordings jobs list`

List recording processing jobs from the on-disk store.

```
clm recordings jobs list [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `--root DIR` | Recordings root (defaults to config) |
| `--all` | Include terminal jobs (completed/failed) |
| `-n / --limit` | Max number of jobs to show (default: 20) |
| `--json` | Emit `{root, jobs}` with full, untruncated job rows |

With `--json`, every job row carries `id` (full, not the table's 8-char
prefix), `backend`, `state`, `progress` (0.0–1.0 float), `input` /
`output` (full paths), `message`, `error`, and `last_poll_error` — none
of the table's truncation. `--all` and `--limit` apply to both modes.

#### `clm recordings jobs cancel`

Cancel an in-flight job by ID (prefix matches accepted).

```
clm recordings jobs cancel JOB_ID [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `--root DIR` | Recordings root (defaults to config) |
| `--json` | Emit the updated job row |

#### `clm recordings jobs fail`

Manually mark a job FAILED without touching the backend — for rescuing
stuck jobs where the remote production is actually fine but the local
poll loop is wedged. Refuses already-terminal jobs (exit 1).

```
clm recordings jobs fail JOB_ID [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `--root DIR` | Recordings root (defaults to config) |
| `--reason TEXT` | Error text stored on the job (default: "Manually marked failed by user") |
| `--json` | Emit the updated job row |

#### `clm recordings jobs poll`

Run one or more poll cycles over in-flight (asynchronous-backend) jobs
and print each job's state after every tick.

```
clm recordings jobs poll [JOB_ID] [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `--root DIR` | Recordings root (defaults to config) |
| `-w / --watch N` | Run N poll ticks back-to-back (default: 1) |
| `-i / --interval SEC` | Seconds to sleep between ticks (default: 30) |
| `--json` | Emit machine-readable JSON (see below) |

With `--json`, output is JSON Lines — one compact document per tick, so
a `--watch` stream parses tick by tick. With `JOB_ID` each tick emits
that job's row as a single object (current state after the poll
attempt — including an already-terminal job); without `JOB_ID` each
tick emits an array of the polled jobs' rows (`[]` when nothing is in
flight). `--watch` and `--interval` apply in both modes. Transient
poll errors are recorded on `last_poll_error` and retried; permanent
errors mark the job failed.

#### `clm recordings jobs wait`

Block until a job reaches a terminal state (completed / failed /
cancelled), printing state transitions as they happen.

```
clm recordings jobs wait JOB_ID [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `--root DIR` | Recordings root (defaults to config) |
| `--interval SEC` | Seconds between poll ticks (default: 30) |
| `--timeout SEC` | Give up after this many seconds (default: wait forever) |
| `--json` | Emit a single `{outcome, job}` document at the end |

With `--json`, `outcome` is one of `completed` / `failed` / `cancelled` /
`timeout` / `not-pollable` / `disappeared`; exit codes are 0 on success,
1 on failure, 2 on timeout.

#### `clm recordings jobs prune`

Delete terminal jobs (default: failed + cancelled) from the on-disk
store. In-flight jobs are never pruned — cancel them first.

```
clm recordings jobs prune [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `--root DIR` | Recordings root (defaults to config) |
| `--state STATE` | State(s) to prune, repeatable: `completed`, `failed`, `cancelled`, or `terminal` (default: failed+cancelled) |
| `--id PREFIX` | Prune only the job with this id prefix (refuses in-flight) |
| `-y / --yes` | Skip the confirmation prompt |
| `--json` | Emit `{pruned, jobs}` with the deleted rows |

`--json` without `--yes` is a usage error when there is anything to
delete — the interactive prompt cannot be kept off stdout, so JSON mode
demands explicit non-interactive confirmation.

**JSON error convention:** on every `clm recordings ... --json`
command, failure diagnostics (no state found, unknown/ambiguous job
id, refusals) go to stderr and stdout carries either the JSON document
or nothing; the exit code is the machine signal.

#### `clm recordings auphonic preset sync`

Create or update the managed ``CLM Lecture Recording`` preset in the
user's Auphonic account. Idempotent.

#### `clm recordings auphonic preset list`

List all presets in the authenticated Auphonic account.

Examples:

```bash
clm recordings check
clm recordings process raw.mkv
clm recordings process raw.mkv -o final.mp4 --keep-temp
clm recordings batch ~/Recordings -o ~/Processed -r
clm recordings status python-basics
clm recordings status python-basics --json
clm recordings compare izotope.mp4 onnx.mp4 --label-a "iZotope RX" --label-b "DeepFilterNet3 ONNX"
clm recordings assemble ~/Recordings
clm recordings assemble ~/Recordings --dry-run
clm recordings serve ~/Recordings --spec-file course.xml
clm recordings backends
clm recordings backends --json
clm recordings submit topic--RAW.mp4 --root ~/Recordings
clm recordings jobs list --root ~/Recordings --all --json
clm recordings jobs cancel a3b4e56f --root ~/Recordings
clm recordings jobs wait a3b4e56f --json --timeout 600
clm recordings auphonic preset sync
clm recordings auphonic preset list
```

### `clm monitor`

Launch real-time TUI monitoring dashboard. Requires `clm[tui]` extra.

For each busy **notebook** worker the dashboard renders a second line with
per-cell visibility:

```
⚙ slides_010_langchain_basics (recording, html, en) [1m 23s]
    cell 47/92  in-cell 00:47  idle 00:47  last: Epoch 2/3 - loss: 0.21
```

The fields are sourced from the `worker_heartbeats` table in `clm_jobs.db`
(populated by the notebook worker before each cell, and on every
stdout/stderr stream chunk). `clm status` shows the same data in both
table and JSON formats. Non-notebook workers (PlantUML, Draw.io) do not
publish a heartbeat and do not get the second line.

### `clm serve`

Start the web dashboard server (jobs/workers Monitor). Requires the
`clm[web]` extra.

| Option | Description |
|--------|-------------|
| `--host HOST` | Host to bind to (default: `127.0.0.1`; `0.0.0.0` for all interfaces). |
| `--port PORT` | Port to bind to (default: `8000`). |
| `--jobs-db-path PATH` | Job-queue database (auto-detected if omitted). |
| `--no-browser` | Do not auto-open a browser. |
| `--reload` | Enable auto-reload for development. |
| `--cors-origin ORIGIN` | Origin allowed to read responses cross-origin (repeatable; default: none). Also lets that origin drive the dashboard, as `--allowed-origin` would. |
| `--allowed-host HOST` | Extra `Host` header value to accept (repeatable). Needed when you reach the dashboard under a name other than `localhost` — e.g. a Tailscale hostname. `*` disables the check. |
| `--allowed-origin ORIGIN` | Extra origin allowed to drive the dashboard and open `/ws` (repeatable). A **full exemption** from the origin check — any page on that origin may act as you — so name only origins you trust. Typically a reverse proxy that rewrites `Host`. |
| `--spec SPEC_FILE` | Also enable the **Mobile Deck Studio** scoped to this course spec. |
| `--rotate-token` | Rotate the persistent Studio pairing token (invalidates old QR codes). |

**Browser containment.** The Monitor dashboard has no login, so it binds
loopback, answers only to a `Host` that names this server, and refuses
mutating requests driven from another origin — the same two guards
`clm recordings serve` uses. This is what stops a web page open in another tab
from reading your build state, and what closes DNS rebinding. If you reach the
dashboard under a Tailscale or LAN name, pass `--allowed-host <name>`; a
wildcard bind (`--host 0.0.0.0`) without one prints a warning, because every
remote request would otherwise get `400 Invalid host header`.

`--cors-origin` no longer defaults to `*`. The old default combined `*` with
credentials, which makes Starlette echo whichever origin asked; a same-origin
dashboard needs no CORS at all. `*` is still accepted but serves cross-origin
responses without credentials, and — unlike a named origin — does **not**
exempt anyone from the origin check, so a cross-origin `POST` behind it still
gets `403`. Name the origins you actually want.

The `/ws` stream requires the Studio bearer token whenever `--spec` is in
play, checked **before** the handshake is accepted (WebSockets are exempt from
CORS, so the check cannot live on the HTTP routes). This covers the whole
endpoint, not only the `studio` channel: with `--spec`, a client that wants
`status`/`workers`/`jobs` needs the token too. Browsers cannot set an
`Authorization` header on a WebSocket, so the PWA presents the token as the
`clm-token.<token>` subprotocol; scripts may use `Authorization: Bearer`
instead. Subscriptions are restricted to the known channels `status`,
`workers`, `jobs` and `studio`.

**Mobile Deck Studio** (`--spec`): a phone-friendly authoring surface for the
given course's decks, served alongside the Monitor at `/studio/`. Browse the
spec-resolved deck tree (plus recents and a "not in spec" bucket), search deck
titles and cell text, open a deck, and edit cell bodies/tags. Edits are written
through CLM's byte-exact write-back engine and guarded by **optimistic
concurrency**: each write carries the deck and cell versions the phone last saw,
and a concurrent desktop (e.g. VS Code) edit yields HTTP 409 "changed elsewhere"
rather than a silent clobber. A filesystem watcher also pushes a
"changed on disk — reload" signal over the WebSocket. On startup the command
prints the Studio URL and a scannable QR code carrying a persistent bearer
token; for phone access over Tailscale, run `tailscale serve` so the PWA gets a
trusted HTTPS origin, and pass `--allowed-host <your-tailnet-name>` so the
dashboard accepts the proxied `Host`.

The QR URL carries the token in the URL **fragment** (`/studio/#token=…`),
which browsers never transmit — so pairing cannot write the token into
uvicorn's access log, a proxy's, or an outbound `Referer`. API calls
authenticate with `Authorization: Bearer` only; `?token=` is **not** accepted
(it was, until CLM {version}). The server-side `is_j2` cell preview renders in
a Jinja sandbox: it expands the bundled header macros without a kernel, and a
template cannot walk Python attributes (`__class__` and friends) out of the
template namespace, nor repeat a sequence into a memory bomb. Since CLM
{version} the expansion also runs in a **killable subprocess under a
wall-clock budget** (#698), so a CPU-burning template (nested `range()`
loops) times out into the tier-1 fallback instead of stalling the server.
The sandbox does
not restrict the template *loader*, so `{% include %}` can still read files.
Traversal out of the deck's directory is refused, but the reach is that
directory **and its whole subtree, dotfiles included** — so anything parked
beside a deck (a `.env`, a sidecar subdir, a `.clm/` ledger) is readable by
anyone holding the Studio token.

This is the P0/P1 slice (read-only browse + the cell-editing concurrency core).
Structural insert/delete/move, the bilingual language lock + sync-to-other-
language, and the installable offline PWA are planned later phases.

```bash
clm serve                      # Monitor only, on localhost:8000
clm serve --spec course.xml    # Monitor + Mobile Deck Studio at /studio/
```

### `clm zip`

Create and manage ZIP archives of course output.

| Subcommand | Description |
|------------|-------------|
| `zip create SPEC_FILE` | Create ZIP archives of output directories |
| `zip list SPEC_FILE` | List directories that would be archived |

## Environment Variables

| Variable | Description |
|----------|-------------|
| `PLANTUML_JAR` | Path to PlantUML JAR file |
| `DRAWIO_EXECUTABLE` | Path to Draw.io executable |
| `LOG_LEVEL` | Logging level (DEBUG, INFO, WARNING, ERROR) |
| `CLM_MAX_CONCURRENCY` | Max concurrent operations (default: 50) |
| `CLM_DATA_DIR` | Default data directory for MCP server (contains slides/, course-specs/) |
| `CLM_GIT__REMOTE_TEMPLATE` | Git remote URL template (e.g., `git@github.com-cam:Org/{repo}.git`) |
| `CLM_GIT__REMOTE_PATH` | Default remote path between base URL and repo name (e.g., GitLab group) |
| `CLM_GITLAB_TOKEN` | GitLab API token (`api` scope) used by `clm release provision` for group shares; `GITLAB_TOKEN` is accepted as a fallback. |
| `CLM_LLM__MODEL` | Default LLM model for summarize (default: `anthropic/claude-sonnet-4-6`) |
| `CLM_LLM__API_KEY` | API key for LLM provider (or use `OPENAI_API_KEY`) |
| `CLM_LLM__API_BASE` | API base URL (e.g. `https://openrouter.ai/api/v1`) |
| `CLM_LLM__MAX_CONCURRENT` | Max parallel LLM calls (default: 3) |
| `CLM_LLM__TEMPERATURE` | LLM sampling temperature (default: 0.3) |
| `CLM_SYNC_CORE` | Preview: `sequence` runs `clm slides sync report` / `apply` on the new sequence core (schema-6 envelope; see `clm info sync-agents`). Unset or `positional`: the default engine. |
| `CLM_SYNC_PROVIDER` | Default edit-judge backend for `clm slides sync`: `openrouter` (default) or `local`. Overridden by `--provider`. |
| `CLM_SYNC__SHARED_DIVERGENCE` | How `clm slides sync` handles a language-neutral code cell edited *differently* on both decks: `auto-heal` (default) propagates the winning side (keyed direction, else newer file) and warns; `error` surfaces it and writes nothing so you resolve it by hand. |
| `OPENROUTER_API_KEY` | OpenRouter API key for `clm slides sync` (edit judge + new-slide translation); falls back to `OPENAI_API_KEY`. |
| `CLM_RECORDINGS__OBS_OUTPUT_DIR` | Directory where OBS saves recordings |
| `CLM_RECORDINGS__ACTIVE_COURSE` | Currently active course ID |
| `CLM_RECORDINGS__AUTO_PROCESS` | Auto-process recordings when detected (default: false) |
| `CLM_RECORDINGS__ROOT_DIR` | Root directory for recording workflow (to-process/, final/, archive/) |
| `CLM_RECORDINGS__RAW_SUFFIX` | Suffix for raw recording filenames (default: `--RAW`) |
| `CLM_RECORDINGS__PROCESSING_BACKEND` | Processing backend: `onnx` (default), `external`, `auphonic` |
| `CLM_RECORDINGS__STABILITY_CHECK_INTERVAL` | Seconds between file-size polls (default: `2.0`) |
| `CLM_RECORDINGS__STABILITY_CHECK_COUNT` | Consecutive identical polls = stable (default: `3`) |
| `CLM_RECORDINGS__OBS_HOST` | OBS WebSocket host (default: `localhost`) |
| `CLM_RECORDINGS__OBS_PORT` | OBS WebSocket port (default: `4455`) |
| `CLM_RECORDINGS__OBS_PASSWORD` | OBS WebSocket password (default: empty) |
| `CLM_RECORDINGS__PROCESSING__DEEPFILTER_ATTEN_LIM` | DeepFilterNet attenuation limit (default: 35.0) |
| `CLM_RECORDINGS__PROCESSING__SAMPLE_RATE` | Audio sample rate (default: 48000) |
| `CLM_RECORDINGS__PROCESSING__LOUDNORM_TARGET` | Loudness target in LUFS (default: -16.0) |
| `CLM_RECORDINGS__AUPHONIC__API_KEY` | Auphonic API key (required when `processing_backend = "auphonic"`) |
| `CLM_RECORDINGS__AUPHONIC__PRESET` | Optional managed preset name (empty = inline algorithms) |
| `CLM_RECORDINGS__AUPHONIC__POLL_TIMEOUT_MINUTES` | Max minutes per Auphonic job (default: 120) |
| `CLM_RECORDINGS__AUPHONIC__REQUEST_CUT_LIST` | Request cut list on every production (default: `false`) |
| `CLM_RECORDINGS__AUPHONIC__BASE_URL` | API base URL override (default: `https://auphonic.com`) |
| `CLM_MAX_WORKERS` | Cap effective worker count per build invocation (empty/zero/negative = no cap) |
| `CLM_HTTP_REPLAY_MODE` | Default HTTP replay record mode for `clm build` (one of `replay`, `once`, `new-episodes`, `refresh`, `disabled`). Overridden by `--http-replay`. Defaults to `replay` when `CI=true`, else `new-episodes`. |
| `CLM_HTTP_REPLAY_TRANSPORT` | HTTP-replay transport. `mitmproxy` (out-of-process proxy) is the only transport; setting `vcrpy` **fails the build** with a migration pointer (the in-process transport was removed in {version} — re-record vcrpy-era cassettes with `--http-replay=refresh`). |
| `CLM_HTTP_REPLAY_IGNORE_HOSTS` | Comma-separated list of request hosts that should pass through to the real network instead of being recorded into the cassette. Defaults to `api.smith.langchain.com` (LangSmith telemetry). Set to an empty string to disable the default. |
| `CLM_HTTP_REPLAY_CELL_TIMEOUT_SECONDS` | Default per-cell execution timeout (seconds) applied to HTTP-replay-engaged jobs only (any `--http-replay` mode but `disabled`), so a replay-layer hang fails as a clean cell timeout instead of stalling to the build-level job timeout (issue #143). `CLM_CELL_TIMEOUT_SECONDS` overrides it; set to `0` to opt out. Default `600`. Also settable as `[jupyter] replay_cell_timeout_seconds` / `[jupyter] cell_timeout_seconds` in the config file; the host injects the resolved values into Direct and Docker workers alike (CLM {version}). |
| `CLM_HTTP_REPLAY_TRACE` | Set to `1` to enable the forensic trace harness for HTTP-replay diagnostics. Off by default; writes per-invocation trace bundles under `$CLM_HTTP_REPLAY_TRACE_DIR`. See `docs/claude/design/http-replay-trace.md`. |
| `CLM_HTTP_REPLAY_TRACE_DIR` | Root directory for trace bundles when `CLM_HTTP_REPLAY_TRACE=1`. Defaults to `./clm-http-replay-traces`. |
| `CLM_HTTP_REPLAY_TRACE_VERBOSE` | When tracing is on, include extra per-event detail (default off). Accepts `1`/`true`/`yes`. |
| `CLM_HTTP_REPLAY_TRACE_MAX_BODY_BYTES` | Cap on bytes recorded for the head/tail body excerpts in trace events (default: implementation-defined). |
| `CLM_FAIL_ON_ERROR` | Override the default exit-on-cell-error policy for `clm build`. Accepts `1`/`true`/`yes` or `0`/`false`/`no`. Overridden by `--fail-on-error` / `--no-fail-on-error`. See `clm build` → "Exit codes". |
| `CLM_FAIL_ON_MISSING_XREF` | Override the default exit-on-missing-cross-reference policy for `clm build` (issue #17). Accepts `1`/`true`/`yes` or `0`/`false`/`no`. Overridden by `--fail-on-missing-xref` / `--no-fail-on-missing-xref`. See `clm info spec-files` → "Cross-references". |
| `CLM_EXPLAIN_REBUILDS` | Log why each deck missed the build cache and is being rebuilt (`clm build`). Accepts `1`/`true`/`yes` or `0`/`false`/`no`. Overridden by `--explain-rebuilds`. See `clm build` → the `--explain-rebuilds` option. |
| `LANGFUSE_HOST` | Langfuse server URL (or `LANGFUSE_BASE_URL`); enables LLM call tracing when set with keys below |
| `LANGFUSE_PUBLIC_KEY` | Langfuse public key for LLM tracing |
| `LANGFUSE_SECRET_KEY` | Langfuse secret key for LLM tracing |
