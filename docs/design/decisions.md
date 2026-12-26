# Design decisions

## 1 — No required manifest version

**Decision:** the manifest stays optional, with no required `version` or `schema_version` key.

**Reason:** manifest-free overlays are valid, and a required field would refuse them. The edition is
versioned in the specification.

**Status:** adopted for `0.1.0-draft`; revisit before 1.0.

## 2 — Separate declarations from manager policy

**Decision:** source precedence, scopes, installation, execution and target rendering are manager
behaviour unless reading a declaration needs them.

**Reason:** runtimes expose instructions and tools through different targets and execution models.

**Status:** adopted.

## 3 — Unknown top-level keys are allowed

**Decision:** unknown top-level keys are allowed and preserved; tables this specification defines
refuse unknown keys.

**Reason:** a strict top level would refuse overlays that carry a manager's own metadata. Extension
namespaces remain a proposal.

**Status:** adopted.

## 4 — One manifest name, several syntaxes, TOML required

> **Amended by [20](#20-overlaymd-is-the-standard-form-overlaycfg-stays-readable-both-is-refused) and
> [22](#22-yaml-is-required-in-a-restricted-subset-toml-stays-required):** `overlay.cfg` is no longer the
> only manifest, and YAML is no longer optional. The rest stands.

**Decision:** the manifest is `overlay.cfg`. A first line `#!<format>` names its format; anything
else means TOML; nothing is guessed from content; one leading byte-order mark is ignored. TOML is
required of every reader; JSON and YAML are optional; an unsupported format is refused by name.

**Reason:** teams generate manifests from tools that write JSON or YAML, and a single file name keeps
discovery trivial. Naming the format on the first line, instead of detecting it, means two readers
never disagree about what a file is. The rule is the `.cfg` rule of the anycfg libraries, stated
here so a reader without them can implement it. The draft is unreleased, so `overlay.toml` is not
kept as a second name.

**Status:** adopted.

## 5 — A data model independent of syntax, and static reading

**Decision:** a manifest reads as a mapping of strings, integers, finite floats, booleans, arrays
and mappings; no null, no dates. No include, import, interpolation, templating or YAML tag is
applied when it is read.

**Reason:** the same manifest must mean the same thing in every syntax and every language, and a
consumer with no interpreter (a Rust or Dart program) must be able to read every declaration.

**Status:** adopted.

## 6 — Environment and secrets as references

**Decision:** an env value is a literal, a path under the root, or a secret reference (a provider
and its key, or a secret's name). Env files hold the same values; `dotenv` files hold literals only.
Env scripts are an opt-in, run with a named interpreter, and are reported.

**Reason:** an overlay is shared and often public, so a secret value never belongs in it; a reference
lets each consumer resolve it from where its user keeps secrets.

**Status:** adopted; Proposed until an implementation reads it. "`dotenv` files hold literals only" is
superseded by [decision 13](#13-env-values-are-substituted-in-the-order-of-application): text values
are substituted, in every format.

## 7 — Per-OS variants as ordered arrays

**Decision:** `setup` and `runtime.python` are arrays; the first entry whose `os` matches applies.

**Reason:** one rule for every per-OS field, with no table-or-array ambiguity for parsers in
statically typed languages.

**Status:** adopted.

## 8 — A tree digest over bytes as published

**Decision:** the tree digest hashes one line per regular file, `path NUL sha256:<hex> LF`, sorted by
path bytes, with SHA-256. Nothing is normalized: not line endings, encodings or names. Version-control
and cache directories and `.pyc` files are excluded by a fixed list; links, special files,
non-UTF-8 names and names with `\` are refused. Git sources are hashed from blob bytes.

**Reason:** two implementations must agree byte for byte, in any language. Deciding which files are
text, to normalize their line endings, has no portable answer, so the digest covers the bytes and the
author keeps them LF. The line format is the per-file manifest some consumers already pin skills
with, so one digest serves both. The exclusions are what managers already refuse to copy, so a
digest of the source and of an installed copy agree.

**Status:** adopted; Proposed until an implementation computes it.

## 9 — Non-default settings are reported, not forbidden

**Decision:** AOS names a fixed set of non-default settings (`unpinned`, `setup-network`,
`network-not-enforced`, `no-timeout`, `env-script`, `env-passthrough`, `secret-read`,
`env-sensitive`, `unlocked-dependencies`, `plain-transport`). A consumer reports each one it applies, every time, by identifier,
overlay and subject, never a value; it may refuse any by its own policy.

**Reason:** a user sometimes needs a setup that downloads, or an overlay that reads a token from the
environment. Taking the choice away pushes people to work around the consumer; reporting keeps the
defaults as they are and every change from them visible.

**Status:** adopted.

## 10 — An overlay asks for secrets; the consumer grants them

**Decision:** a secret reference, an `env` provider read, and an MCP `env_passthrough` or
`headers_env` name resolve only when the consumer's configuration grants that overlay that reference.
Nothing is granted by default. Each overlay's own processes get only that overlay's environment.

**Reason:** an overlay from elsewhere chooses its own references, so without grants it could name
any secret the consumer can reach and send it out through a server or a setup step. A grant keeps the
choice with the user, and per-overlay environments keep one overlay's secret from another's code.

**Status:** adopted; Proposed until an implementation reads it.

## 11 — One rule for paths, shared by declarations and the digest

**Decision:** a relative path refuses names a platform aliases or alters (an excluded name in any
case, a trailing dot or space, a device name, a short name, `:`, control and invisible characters),
and every member of a tree digest must be one; two members equal under ASCII case are refused.

**Reason:** a digest is only worth what it covers. A name that Windows or macOS opens as `.git`,
`node_modules` or a bytecode file would let a pinned overlay change behaviour without changing its
digest, and two names one filesystem holds as one file would make the installed bytes differ from
the reviewed ones.

**Status:** adopted.

## 12 — Conventional files take effect by default, until `[defaults]` turns one off

**Decision:** files in conventional places take effect without a manifest: `bin/` prepended to
`PATH`, `lib/python/` prepended to `PYTHONPATH`, the root `env` read as a `dotenv` file, one
`env.<ext>` and one `setup.<ext>` chosen by a fixed extension order, the OS and the interpreters at
hand, `CONTEXT.md`, `skills/*/SKILL.md` and `rules/*.md`. Each stays on unless the manifest's
`[defaults]` table sets its key to `false`: `bin`, `lib`, `env`, `env_scripts`, `setup`, `context`,
`skills`, `rules`. Declared entries add to the defaults, after them; a declared entry naming the same
file or directory as a default entry replaces it, and one naming a root `env.<ext>` or `setup.<ext>`
configures that file in the default choice. A default script that runs is reported, a default setup
is taken to need the network, one that cannot run is reported as `script-not-run`, and `local.env` is
not an overlay file.

**Reason:** the owner ruled that the basics need no manifest, that `bin/` is on `PATH` unless
disabled, and that `env.*` and `setup.*` run by default, picked by runtime. One boolean per default is
the single way to turn it off, and the keys read as a list of what an overlay opts out of. Declaring
adds, so an author who adds a directory does not lose `bin/`; replacing a same-named entry lets an
author change a default's settings without turning it off and without applying it twice. Unknown
keys are errors, so a misspelt key fails rather than leaving a default on. Python modules go in
`lib/python/`, the owner's choice, which leaves `lib/<runtime>/` for other runtimes; the `lib` key
covers every one of them, so an overlay that turned libraries off stays that way when an edition adds
one. `lib/python/` is prepended, as dotagents prepends its `lib/` and as `bin/` is: on every search
path the overlay with the higher `priority` is then found first, where appending would invert that
for libraries alone. Running by default moves no trust decision: it happens only in an activated
overlay, and every run is reported.

**Status:** adopted. The `rules` and `env` defaults and the `[defaults]` table are Proposed; dotagents
applies the others, with the differences [Compatibility](../compatibility.md) lists. The `deps`
default and `lib/node/` were added by
[decision 16](#16-dependencies-by-default-in-shared-named-or-isolated-environments).

## 13 — Env values are substituted in the order of application

**Decision:** an env value written as text, in `env`, in an `aos` or `dotenv` env file, or in an MCP
server's `env`, is substituted when its variable is set. The syntax is braced placeholders only,
`${NAME}`, with `$$` for a `$`, the defaults `-` and `:-` (and `=`, `:=`, which assign nothing), the
alternates `+` and `:+`, nested words, `${#NAME}`, slices, glob replacements and trims, and case
changes: the `drone` envsubst dialect plus alternates, as tplx implements it. Nothing runs and no file
is read; `$NAME`, `$(...)` and backticks are characters; an unknown expression is text. Values are
substituted one at a time in the order of application, each seeing the environment after every
earlier entry (earlier overlays, path additions and env-script output, earlier files and lines), and
an overlay's own `AOS_OVERLAY_ROOT`, `AOS_OVERLAY_NAME` and `AOS_OVERLAY_STATE`. The entries of one
mapping see the environment before it. An undefined name is an error; a placeholder never reads a
variable whose value came from a secret reference; a single-quoted `dotenv` value is not
substituted; a consumer shows a value as written, never its result.

**Reason:** the owner asked for the `.env` file to work as tplx's shell templates do, with the result
of one entry usable by the next. Braced-only, with a fixed set of string operations, keeps it static
and implementable in Rust or Dart with no shell, while existing envsubst text keeps its meaning; the
`drone` set was closest to what was asked, `alternate` was added, and `unquote` left out, since a
`dotenv` value has already lost its quotes. One rule for every text value means a line moved
between `env`, an `aos` file and a `dotenv` file keeps its meaning; only `${` and `$$` are special, so
plain text is unaffected, and reading a manifest stays static. Chaining in one fixed order makes
self-reference (`PATH=${MYTOOL_HOME}/bin:${PATH}`) work and cycles impossible, since nothing is
substituted twice. Mapping entries cannot chain, because mapping order carries no meaning in the data
model (decision 5). An undefined name is an error, not a consumer setting: a setting would let one
overlay build two environments under two consumers, and the author already chooses per placeholder
with `${NAME-}` or a default (no hidden choice). Refusing to read a secret keeps every secret value
whole in exactly the variable its reference names, so redaction stays complete and no slice, length
or copy of a secret can be reported. Single quotes stay literal because dotenv tools treat them so.

**Status:** adopted; Proposed until an implementation reads it.

## 14 — Setup is told its phase: install, sync, remove

**Decision:** setup receives its phase as its first argument, before `args`, and as
`AOS_SETUP_PHASE`. The consumer records, per identity and OS, the digest of the last setup that
succeeded: with no record, setup runs `install`; with another digest, `sync`; with this digest,
nothing, unless the user asks (`sync`); on removal, `remove` when a record exists, after the overlay
stops being activated and before its state directory and dependencies are deleted. A failed
`install` or `sync` blocks that digest's activation; a failed `remove` is reported and the overlay is
removed anyway. The timeout and network rules apply in every phase. A script treats a phase it does
not know as success with nothing to do; one that ignores its arguments keeps working.

**Reason:** the owner asked for setup to take an argument for install, sync and remove. One script
and one variant for every phase is the least an author writes, and needs no new manifest key: a
`case` on the first argument, or nothing at all. Choosing the phase from a recorded digest makes the
choice the same in every consumer and testable as data. "Once per digest" becomes `install` once,
then `sync` per new digest, the same number of runs as before. The state directory stays per digest,
so `sync` starts empty, as `install` does, and a running session keeps the previous digest's
directory; removal must not depend on cleanup succeeding, or one failing script would make an overlay
impossible to remove.

**Status:** adopted; Proposed until an implementation reads it. The phase chosen by digest alone, and
the state directory per digest, are superseded by
[decision 15](#15-phases-follow-the-consumers-operations-state-belongs-to-the-identity): `sync` runs
on every sync, and the state directory belongs to the identity.

## 15 — Phases follow the consumer's operations; state belongs to the identity

**Decision:** setup runs `install` on the first add, `sync` on every sync the consumer performs, and
`remove` on removal. A sync is any operation that brings an installed overlay up to date (fetching
its source again whatever it finds, changing its source, ref or pin, running setup again on
request), so a sync runs `sync` whether or not the digest changed; adding an overlay already
prepared is a sync. A consumer with no sync operation of its own runs `sync` before it activates a
digest other than the recorded one. The record, per identity and OS, holds the digest and phase of
the last preparation that succeeded. The state directory belongs to the identity and OS, not the
digest: kept across syncs and digests, made empty before `install`, deleted after `remove` whether
`remove` succeeds or not, outside the root and the tree digest, read-only in the sandbox. A failed
`install` or `sync` leaves the record and the state as the script left them, is reported, and blocks
the digest it ran for, except the recorded digest itself, which stays active. An overlay under a new
identity is a new overlay: the old identity is removed through its own `remove`, and the new one
runs `install`.

**Reason:** the owner asked whether setup, which ran once per digest, should also run on sync, and
ruled that it should: a user who syncs expects the overlay brought up to date, and what setup
prepares (a toolchain, a model, a cache) can go stale without the overlay changing. Tying phases to
operations makes the rule one any consumer can apply, with or without a sync command. A state
directory per digest made `sync` start empty, so a heavy setup fetched everything again on each
update; one per identity lets `sync` update in place, which replaces the separate cache directory
considered for that. Emptying it before `install` keeps the promise that `install` starts empty,
since after a failed `install` the directory may hold its leftovers. Blocking a digest whose
preparation failed still fits: only the record says a digest is prepared. The recorded digest is
the exception because the record already vouches for it, and deactivating it on a failed re-run
would let a network outage disable an overlay that was working. The state directory stays read-only
in the sandbox, with more reason, since what an agent planted there would now reach every later
sync; it stays outside the root, or a write would change the digest it is checked against.

**Status:** adopted; Proposed until an implementation reads it. Supersedes the choice of phase by
digest alone and the per-digest state directory of
[decision 14](#14-setup-is-told-its-phase-install-sync-remove).

## 16 — Dependencies by default, in shared, named or isolated environments

**Decision:** `lib/python/requirements.txt` and `lib/node/package.json` are installed by default, at
`install` and every `sync`, before setup; `[defaults] deps = false` turns both off, and a
`runtime.python` variant naming `requirements` or `lock`, or a `runtime.node` variant naming
`package`, replaces the default file. A requirements file with a `--hash` on every requirement is
pinned, and one with some is refused; a `package.json` is pinned by the `package-lock.json` beside
it (`npm ci`), otherwise installed with `npm install`. An unpinned file installs and is reported as
`unlocked-dependencies`; every install is reported as `deps-network`. `lib/node/` is the Node.js
library directory, on `NODE_PATH`, as `lib/python/` is on `PYTHONPATH`, each followed by the
installed packages. Each runtime variant's `environment` chooses where packages go: `"shared"` (the
default), the consumer's one environment for that runtime in the scope; a name, shared by the
overlays choosing it; or `"isolated"`, the overlay's own. A shared or named environment is
installed from every member's file in one run, in composition order; members pinning one package to
different versions conflict, are reported with the package, and are not activated; the consumer
never picks a version. Each install, sync and removal rebuilds the environment from the remaining
members' files; a shared or named environment lives while an overlay uses it, an isolated one goes
with its overlay. `lib/<runtime>/` with that ecosystem's manifest is kept for other runtimes.

**Reason:** the owner ruled that `requirements.txt` in `lib/python/`, and each package manager's
usual file, belong to the install, and that an unlocked file installs and is reported rather than
being ignored, which overrides the earlier choice in [decision 12](#12-conventional-files-take-effect-by-default-until-defaults-turns-one-off)
to install only from `runtime`. The owner then ruled that one environment per overlay downloads
the same packages too often, so the default is the scope's shared environment, as dotagents keeps
one per store, with a name or `isolated` to keep an overlay apart. Installing a shared environment
in one run is what makes it fetch a package once and lets the package manager see every requirement
together; a conflict blocks the overlays rather than picking a version, since either version would
silently break one of them. Rebuilding, rather than uninstalling one overlay's packages, is the only
way to take out exactly what no remaining file asks for: pip and npm uninstall a package but not the
packages only it needed, and nothing records which overlay installed which. `pylock.toml` (PEP 751)
is the standard Python lock format, but pip installs it only as an experiment, so hashes in the
requirements file pin for now. npm reads one lock per install, so a shared Node.js environment of
several overlays is unpinned and says so. The key is `environment`, not `env`, which already names
environment variables; one `deps` key for every runtime, like `lib`, keeps an overlay that turned
dependencies off that way when an edition adds a runtime.

**Status:** adopted; Proposed until an implementation reads it.

## 17 — Store metadata is one informational table

**Decision:** what an overlay says about itself for a store is the `[about]` table of
`overlay.cfg`: `summary`, `icon`, `homepage`, `repository`, `license` (an SPDX expression),
`authors` and `tags`, beside the Core `name` and `description`, which keep their place. It is
informational: only a store and a validator read it, nothing in it changes composition, activation
or the environment, and a problem in it is reported without stopping the manifest from applying.
There is no `keywords` field and no `version` field.

**Reason:** one table lets a consumer skip all of it by one key, and draws the line a validator
needs between a problem that blocks an overlay and one that only spoils its listing: everything
under `/about`. Top-level fields would have spread that line over seven names, and taken names such
as `license` and `tags` from the unknown top-level keys other tools already write. The same table
serves a catalog entry, so the fields are defined once. `keywords` beside `tags` would be two lists
of search words with no rule telling them apart; a store searches `name`, `summary`, `description`
and `tags`. A version would compete with what already says which overlay this is: the source's
ref and the tree digest.

**Status:** adopted; Proposed until an implementation reads it.

## 18 — Icons are PNG or WebP, never SVG, within limits the consumer sets

**Decision:** `about.icon` is a relative path to a `.png` or `.webp` file, whose content must be the
format its extension names. A store bounds its size and dimensions by settings with defaults
(512 KiB, 1024 by 1024 pixels), reads the dimensions from the header and refuses before decoding,
shows a still image and nothing it carries besides its pixels, and shows its own placeholder when
an icon is missing or refused. SVG is not an icon format.

**Reason:** a store shows icons from overlays nobody has reviewed, so the format must be one a
store can bound before it spends memory on it. PNG and WebP carry their dimensions in a fixed
header and are decoded by maintained libraries in every language. SVG is a document format with
scripts, links, external references, fonts and entities; a safe subset would need an allow-list
every store implements alike, and no vector could show that two stores render it alike, for an
image a raster serves at icon sizes. Limits are settings, not constants, so a consumer on a small device can
lower them and none needs a waiver to raise them.

**Status:** adopted; Proposed until an implementation reads it.

## 19 — Catalogs extend the registry; the fetched overlay is authoritative

**Decision:** a catalog is the registry dotagents reads, with an `overlays` mapping whose entries
are a source string (minimal) or a table of `source`, `ref`, `pin`, `description` and `about`
(full), told apart by the entry's type; catalog-level `name`, `description` and `homepage` are
optional. A catalog's file extension selects its format; other names follow the manifest's rule.
Relative sources resolve beside the catalog; a catalog from a repository or a URL cannot name a
local source. A consumer labels each catalog it is given, shows a name two catalogs share qualified
as `<label>/<name>`, never merges entries, and never picks one for an unqualified name by itself.
Catalog metadata is advertising: after fetching, the overlay's manifest and tree are what a store
shows, a catalog pin is checked like any pin, and what an overlay would do is shown from its own
manifest before it is installed.

**Reason:** existing registries must keep working unchanged, and one file format is easier to
publish and read than a registry and a catalog side by side; telling the forms apart by type keeps
that decision static and lets one catalog mix them. Registries are named by format today, so the
extension decides, as it already does in dotagents. An unknown key refuses an entry, not the
catalog, because a misspelt `pin` must not install an overlay unpinned, and one bad entry should not
hide the rest. A catalog is written by someone other than the overlay's author and changes
independently of it, so nothing in it can stand in for reading the overlay itself; pins are the one
claim a consumer can check, and it does.

**Status:** adopted; the minimal form is what dotagents reads, the full form is Proposed.

## 20 — `OVERLAY.md` is the standard form; `overlay.cfg` stays readable; both is refused

**Decision:** an overlay's manifest is the front matter of `OVERLAY.md`, holding the same fields as
`overlay.cfg`, `about` included, or it is `overlay.cfg`, which stays readable for overlays written by
tools and for what is already published. An overlay with both is refused, never merged. A first line
`#!<format>` inside the fence names the front matter's format; without one it is YAML. A body with
anything but white space (space, tab, CR, LF) is the overlay's context, and `CONTEXT.md` beside it is
ignored and reported. Digest rules are unchanged: the file is a member of the tree like any other.

**Reason:** the owner's words were "just like skills we should be able to do OVERLAY.md …", "If thee is
anything after the fontmatter then that becomes the context instead of CONTEXT.md" and "… it feels
duplicative to have fontmatter and extra cfg file". One file is the form a person writes; a merge rule
would keep the duplication and need a precedence no author could see. The format line goes inside the
fence because there it is a YAML comment, so tools that know front matter still see front matter; before
the fence it would make the file not start with a fence at all. A body naming a position in `context`
works as `CONTEXT.md` does, so nothing new is needed to order it.

**Status:** adopted; Proposed until an implementation reads it.

## 21 — The split is a rule with vectors, not a crate; a block closes by `---` or `...`

**Decision:** splitting a document is a normative rule in [Manifest](../spec/v0/manifest.md#the-split)
with vectors, one step on bytes before any parser, and each reader keeps its own few lines. It tells apart
no fence, unterminated, too large, empty, an unknown format, metadata that does not parse, metadata that
is no mapping, and a mapping: a viewer shows what a gate refuses. The body's bytes never change. A block
closes at the first following line that is `---` or `...`, with spaces and tabs allowed after a fence; only
`---` opens. Only a line feed, with an optional carriage return before it, ends a line. Positions are
offsets from the start of the file and lines from its first. Bounds are settings with no floor, and a
split reads nothing past its bound.

**Reason:** the owner: "we dont need a crate just to split it, only create it if we need to handle md files
/ parse creat them etc to consolidate code". Rust, Dart and Python readers stay alike by a shared rule and
shared cases. The split is separate from parsing because a viewer of a broken block still has to show
the body, and because readers written apart disagreed: one accepted `---` or `...` with blanks after it,
another only `---`, and dotagents split lines on characters other than a line feed.

`...` closes a block because YAML ends a document with `...`, while `---` starts a new one; because
[Context and harnesses](../spec/v0/harness.md#context) already allowed both, and narrowing it would put the
metadata of a context file closed by `...` into an agent's context; and because one rule is kept for
`OVERLAY.md`, context files and `SKILL.md`. A wider rule costs nothing a narrower one avoids: a reader
that took only `---` would read metadata running on past a `...`, into what another reader calls the body,
which is the real risk, and it is the disagreement the vectors exist to end. Blanks after a fence are
allowed because they cannot be seen in an editor, and without them a manifest would turn silently into
context. This widens harness.md by that one point.

**Status:** adopted; Proposed until an implementation reads it. A shared crate is reconsidered only if
parsing or creating Markdown has to be consolidated.

## 22 — YAML is required, in a restricted subset; TOML stays required

**Decision:** every reader reads TOML and YAML; JSON stays optional. YAML is a stated subset of YAML 1.2:
no anchors, aliases, tags, merge keys, directives or second documents, the core schema's scalars and
nothing else, string keys, and the size and depth bounds, the depth held while parsing in every format.
Refusals happen where the construct stands, before anything is expanded. `overlay.cfg` keeps its own
default of TOML, as do `aos` env files and catalogs named by no extension.

**Reason:** front matter defaults to YAML, so a reader without YAML cannot read the standard form, and
what is already written in `overlay.cfg` is TOML, so a reader without TOML cannot read that; dropping
either breaks one of them. A default is about an unmarked document, which is why requiring YAML changes
nothing an existing `overlay.cfg` means. The subset was already most of static reading; making it the
required form is what lets it be the same in Rust and Dart, where the common Dart loader applies aliases
first. The `<<` key is refused in any scalar style, since the check is on the key as read, and a reader
must not need its parser's view of quoting to agree with another reader.

**Status:** adopted. dotagents reads this with its `yaml` extra; other readers are Proposed.

## 23 — `skills` also names skills from elsewhere, in the one field

**Decision:** each entry of `skills` is a name or a table of `name`, `source`, and optional `ref` and
`pin`. A name with `skills/<name>/SKILL.md` in the overlay is bundled; any other name resolves through the
consumer's catalogs, whose new `skills` table lists them, and a table says where to fetch it. No catalog
offering a name is missing, two is ambiguous, both reported with the overlay naming it and never guessed. A
validator flags every name neither bundled nor sourced, where it used to refuse a name with no directory,
and refuses a table whose name is also bundled. Listing runs nothing and reads no skill's files until they
are fetched. An entry with no pin is reported `unpinned`. What an overlay would do lists these skills with
their sources before any is fetched, and a consumer that does not fetch says so of each.

A manifest names no local source and holds no credential. A fetched directory is checked against its pin
before any file of it is read, needs a `SKILL.md` at its root, and is refused when its front matter names
another skill; nothing in it is an overlay.

**Reason:** the owner: "… they should have also a skills file with names to skills that it requires like
requirements.txt for python or just put it in the overlay.cfg/frontmatter", then "we can use the same skills
section …". No overlay published uses the field, so extending it costs nothing, and it works in both manifest
forms without another file. Catalogs had to list skills apart from overlays, since an overlay is not a skill
of its name; they keep every other rule, label and refusal, so nothing is learnt twice. A source in a
manifest is held tighter than one in a catalog on this machine, because a manifest travels and a user's
catalog does not: a local path in one means whatever the next machine holds there, and a credential in
one is published with it. [Agent Skills](https://agentskills.io/specification) requires a skill's `name` to
equal its directory's and front matter to carry it, which is what makes a name mismatch a refusal; it
says nothing of where skills are hosted, so a source names the skill's own directory, whichever repository
layout holds it. AOS keeps its wider name rule for what is already bundled, recommending that form.

**Status:** adopted; Proposed until an implementation reads it.

## 24 — What a reader shows is what it fetches and applies

**Decision:** an `@` in a URL's authority is user information, never a ref; a source holds no control or
reordering character and an authority no `\`; a user, port or scp-like path that starts with `-` once
percent-decoded is refused. A manifest names no host that is the consumer's machine, a catalog from
elsewhere none either and no credential or non-web location, and a manifest's source is fetched without the
user's credentials. A skill from elsewhere never takes a name another overlay's skill holds by default. A
fetched skill has YAML front matter giving its name, and its other keys are shown and reported. A document
that looks like front matter and is not is refused at a gate (`malformed-fence`). Reading is linear in the
text, nesting included, and no field names a manifest.

**Reason:** an independent security review of the amendment showed each gap with an input: a source shown
as one host and fetched from another, a catalog entry whose query hid the real host and suppressed a
collision, an overlay with a high `priority` replacing a trusted skill, a manifest dropped in silence by a
space before its fence, and a Dart YAML parser whose cost grows with the square of the nesting. Each rule
closes one of them, with vectors that fail on the reference before it.

**Status:** adopted; Proposed until an implementation reads it.

## 25 — Hooks: a small set of events, tightening, never granting

**Superseded in part by 29:** a hook may allow, and the hook environment and process rules of 25 to 27 are
replaced. The rest stands, and the text below is kept as it was decided.

**Decision:** an overlay runs code at a session's events through `hook.<ext>`, chosen by runtime as
`env.<ext>` and `setup.<ext>` are, and a `hooks` field mapping an event to a script, a table (`run`,
`match`, `timeout`, `on_failure`) or `false`. Core events, which a consumer fires on every harness or
reports: `pre-env` (fired by the consumer itself; its output is exactly an env script's),
`session-start` with a reason, `session-end` (best effort), `prompt`, `turn-end`. Extended, where the
harness allows: `cd`, `pre-compact`, `pre-tool`, `post-tool`. `hook.<ext>` gets the events that carry no
content by default; `prompt`, `pre-tool` and `post-tool` run only when declared. Outputs add context,
block, deny or ask; no output approves, and any other decision is refused as an attempt to grant. Setting
variables is a capability of a consumer on a harness, never a promise of an event, and reaches a shell
through a loader that carries no decision. A failure is reported and the event goes on, unless the
author wrote `on_failure = "refuse"`. An overlay's hooks are off until the user allows them at its tree
digest; a scope's own configuration may declare hooks in the same shape, the user's needing no
allowance. `setup.<ext>` stays separate.

**Reason:** the owner: "also a hook.<ext> to be called and a hooks section in the cfg. we need to
restore avaliabily to have pre.env and others. So we can establish some default hook Events example
hook.py pre-env hook cd hook resume hook newsession etc.. which ones should we spec. What do you
propose", then "maybe also add context for new directory, pre-env same output as env scripts", "maybe
also add envars if it can" and "pre-tool ... sorry add envar here if possible", and "do it" on the
proposal of a reason for `session-start`, report and carry on with `on_failure = "refuse"` for a
guard, and hooks in stores too.

The classes follow what was measured, on Claude Code 2.1.318 and Codex 0.166.0 with throwaway homes
and a stand-in model, and read from Gemini CLI's and Pi's documentation. Every harness has a session
start, an end, a prompt and a turn end, and a consumer that speaks ACP sees each of them itself, so they
are Core; `pre-env` needs no harness at all. Only Claude Code has a working-directory event, its output
does not reach the model and its variables arrive after the next command may have started, so `cd` is
Extended and takes variables only. No harness lets a hook block at the start of a session, so a
refusal there is reported where it cannot be applied. Variables reach later commands on Claude Code
alone, and plain values only for PowerShell, which is why they are a capability.

The rule that a hook never grants comes from a measurement: Claude Code takes a `PreToolUse` answer of
`allow` with a rewritten input as an approval, so a loader written that way ran calls that would have
asked, and under `dontAsk` calls that would have been refused (dotagents 0.9.1 fixes its own loader).
Codex's `allow` did not grant there, but needs `allow` to rewrite at all, so a consumer gives Codex no
rewrite rather than an approval. A consumer reading the hook's output itself, and never passing a
harness the hook's own words or exit status, is what keeps that vocabulary out of an overlay's reach.

Events that carry the user's words or a tool's input go to a hook only when its manifest names them, so
what it learns is in the manifest and shown before installing; the owner's own list (`pre-env`, `cd`,
resume, new session) carries none. Allowing by digest, rather than by activation, is what a harness's
own trust of hooks does (Codex trusts each hook by a hash), and an update that changes any file is new
code that has not been seen.

**Status:** adopted; Proposed until an implementation fires hooks.

## 26 — Hooks after review: one allowance, declared variables, guards that wait

**Superseded in part by 29:** where it says a hook never grants, a hook's environment is its own overlay's
or a scope's hook has the base environment only. The rest stands.

**Decision:** a consumer keeps one allowed digest per identity, the digest of what the user was shown,
checked at each activation; allowing another replaces it. An overlay with a hook whose `on_failure` is
`refuse` is not activated while its hooks are off. A project's hooks are allowed at the digest of every
file in the directory that holds their configuration and run from the consumer's copy, with the base
environment only. A table lists the variables its `env` output may set (`sets`); any other is a failure.
`context` and `reason` hold no control character but tab and line ends and no bidirectional control, and
a reason is at most 1024 code points. A call of kind `other` runs every hook of its event. One event has a
time bound of its own (`event-timeout`), and a consumer's wrapper that fails while a guard is present
refuses. An event fired for only some occurrences is reported `hook-partial`, and no decision is never an
approval. The payload's `session` is never the harness's own id. `CLAUDE_CONFIG_DIR` and `CODEX_HOME` are
sensitive. The text says what the allowance does not cover: a hook's reach is the user's, and an update
can still add an env script or a setup, which run under the decision to activate.

**Reason:** an independent security review of the amendment gave each gap a case: a planted `json.py`
beside an allowed project script, which Python loads first; a guard turned off by an update while its
overlay stayed active; a revert to an older allowed digest; an MCP tool filed as `other` passing an
`execute` guard; a terminal escape in a reason repainting an approval; many hooks outlasting a harness's
own timeout, which fails open; a hook setting `LD_PRELOAD` for a call another guard judged by its text;
and a consumer whose only answer to a permission request is an approval. Each rule closes one, with
vectors that fail on the reference before it.

Not adopted: refusing a variable that loads code (`NODE_OPTIONS`, `LD_*`) rather than reporting it, and
gating env scripts by the same allowance, which change environments and env scripts for every overlay and
are a separate amendment; a network rule for hooks, which no consumer can enforce on a harness's own hooks
today; and failing every `pre-tool` hook closed by default, since the owner chose report and carry on with
`refuse` for a guard, which the text now tells authors to write.

**Status:** adopted; Proposed until an implementation fires hooks.

## 27 — The review's open items: env scripts under the allowance, vectors for what hooks left open

**Superseded in part by 29:** where it says a hook never grants, a hook's environment is its own overlay's
or a scope's hook has the base environment only. The rest stands.

**Decision:** an overlay's env scripts, declared or default, are gated by the allowance hooks already
have: the one digest per identity, checked at each activation, and the same rule for an update. While it
is missing the overlay is otherwise applied, no env script runs, and the consumer reports
`env-script-not-allowed`. No new list, setting or key is added. Three behaviours of the hooks text get
vectors, and the reference reader follows them: a context part that would take the session past the
context bound is not added, whole and never cut, and is reported `hook-not-applied`, while a later part
that fits is added; the hooks of one event run in composition order and then the user's own and the
project's; and a hook's environment is its own overlay's (the base environment, every root variable, its
own declarations and `pre-env` output, `AOS_OVERLAY_*` and `AOS_HOOK_EVENT`), or the base environment and
`AOS_HOOK_EVENT` alone for a scope's own hook, and `pre-env`'s is the base and the root and state
variables.

**Reason:** an env script is the overlay's code running each time an environment is built, outside the
sandbox, so an update that added one ran at the next session under the decision to activate. The hooks amendment
(decision 26) left that as it was and named it; closing it reuses the digest rule, which is the cheaper and safer change.

Not adopted, each with the reason it was declined:

- Refusing, instead of reporting, a variable that loads code (`NODE_OPTIONS`, `LD_*` and kin): it is a list
  of names, and the specification should not grow lists of them.
- A network rule for hooks: no consumer can enforce one on a harness's own hooks today.
- Checks of shared Python environments that could shadow a hook's imports, and of the front matter keys of
  bundled skills: they defend against what an agent can already do through its own configuration, which is
  more than hardening proportionate to the threat asks of a format.
- Failing every `pre-tool` hook closed by default: already decided in 26, report by default and
  `on_failure = "refuse"` for a guard.

**Status:** adopted; Proposed, as env scripts and hooks are.

## 28 — Templating: `${NAME}` in context and skill bodies, when they are served

**Decision:** three rules, with vectors.

1. **When.** A consumer replaces `${NAME}` when it assembles the context and serves a bundled skill's body,
   from the files as installed. Never at install, which would change what the digest covers and break
   pins, sync and moves of the directory, and never at read, which a consumer cannot intercept for a file
   the agent opens itself.
2. **Which names.** `AOS_OVERLAY_ROOT`, `AOS_OVERLAY_STATE`, `AOS_OVERLAY_NAME`, `AOS_OVERLAY_SCOPE`,
   `AOS_PROJECT_ROOT`, and the overlay's options. Options are declared in a new `options` field: a name, a
   `type` (`string`, `integer` or `boolean`), an optional `default`, `sensitive` and `description`. Their
   values are the user's, held by the consumer, and the manifest stays static. A sensitive option is never
   put in context and has no default, since the manifest is public.
3. **Unknown names.** Only those names are replaced. Everything else is left as written, `$${` is a literal
   `${`, and a `$$` alone is itself. Files the agent opens itself keep the `<NAME>_OVERLAY_ROOT` variables.

**Reason:** overlays need to refer to their own location and settings in text the way skills of Claude
Code, and commands and prompts of Gemini CLI and Codex, do: those harnesses replace names in a body when
they load it, and none replaces in a file the agent reads itself. Doing it when serving keeps an installed
tree byte for byte what its digest says. The set is closed and small so that a placeholder that is not
ours (a shell line, a price, another tool's template) is never an error and never changes, and so the
same text means the same under every consumer. The env value syntax keeps its operators and its
undefined-name error, which a value that sets a variable needs and prose does not.

Not adopted: replacing at install; replacing in `routing`, `rules` and files the agent opens; operators and
defaults inside the placeholder (an option's `default` is declared); a placeholder that runs a command or
includes a file, which the other harnesses offer and AOS's substitution never does; putting a sensitive
value in context, however the user asks.

**Status:** adopted; Proposed, as the context and skills extensions are.

## 29 — Hooks run like a harness's own, and every overlay's processes get the session's environment

**Decision:** supersedes the part of 25, 26 and 27 that said a hook tightens and never grants, that a
rewritten input has no place in a hook's output, that a hook (or any overlay process) runs with its own
overlay's environment, and that a run's process group is ended.

- A `pre-tool` hook may print `decision = "allow"`. Hooks combine to the tightest: a deny beats an ask, an
  ask beats an allow, and the first deny still ends the event. An allow answers the question the user would
  have been asked and no other, so it never lifts the user's own refusals (their deny rules, the paths a
  consumer protects, a mode that refuses); a consumer answers it only where it has checked that those still
  win, and otherwise reports `hook-not-applied`. Any other decision value is an `output` failure, and the
  failure cause `grant` is gone. No decision still leaves the call to the user.
- An allow may carry `input`, the call's arguments as rewritten, as a harness's own hook can (Claude Code's
  `updatedInput`). The consumer approves the call as rewritten; a later hook is given the rewritten input
  and a deny or an ask from any hook still wins, an ask dropping the rewrite (reported) so that the user
  approves what they are shown. The loader's rule stands: variables reach a shell through it and never in
  the command's text. This replaces the measured reason in 25 for giving a hook no rewrite.
- No new permission event is added: a consumer answers the harness's approval (Claude Code's
  `PermissionRequest`, an ACP consumer's `session/request_permission`) from the `pre-tool` hooks' combined
  decision.
- **Overlays stack, and the stack is what every process gets.** Each overlay's `env_files`, `env`, `paths`
  and env scripts apply in composition order and each sees what the earlier steps left, a later overlay's
  value on top of an earlier one's, as the layers of a filesystem overlay do; the order of application is
  unchanged. A process that runs while the stack is built gets it as it stands at its step (an env script,
  a `pre-env` hook, which sees the base environment, the root and state variables and the earlier `pre-env`
  output); a hook, a setup, a server and a command run once it is complete and get the finished session
  environment, every overlay's layer with the top one winning, secrets granted to any overlay included.
  `AOS_OVERLAY_*` still name the process's own overlay. The hooks of a user's or a project's configuration
  run the same way.
- A hook runs in the session's working directory. It is a child process, and the consumer stops that
  process at its timeout: no process group or job object, and what it started is its own business.

**Reason:** the owner, 2026-11-14. On the rule that a hook tightens and never grants: "Hook should be able to
do the same as any hook is able to do. So it should be able to allow." On the isolated hook environment, the
overlay root as working directory and the process-group sweep: "this is overkill, they should run the same as
agent srun it today, overlays can depend on each other so they can expect info from others." On setup and env
scripts: "All setup adn env should getsesion env , dont overengineer this". On stacking: "Did you see how
dotagents worked? Where env of one overlay could be used by the next overlay? dont break functionality /spirit
of the overlay just like fs overlay they can stak on top of each other. The goal is to stack".

Unchanged: hooks and env scripts stay off until the user allows them at the overlay's digest, the payload,
output and time bounds, the reports, and the marking of context. What the allowance covers grows: an
overlay's code now reads every overlay's values and every secret granted to any overlay, which the listing
says.

**Status:** adopted; Proposed until an implementation fires hooks.

## 30 — A call of kind `other` takes an allow only from a hook that names it

**Decision:** 25 and 29 together would let a hook scoped to `match = ["read"]` approve every MCP tool and any
call of an unknown kind, since a call of kind `other` runs every hook so that no guard is bypassed. Now a hook
whose `match` does not name `other` still runs on such a call, and its deny and ask still count, but its allow
and any `input` it carries do not: they are reported as `hook-not-applied` (`allow`). A hook with no `match`,
or one that names `other`, may allow it.

**Reason:** a harness's own matchers never fire on a tool they do not name, so an allow from a hook scoped to
reads cannot reach a tool it was never written for; running the hook there stays right, because a deny is
safe to give wherever it fires.

**Status:** adopted; Proposed until an implementation fires hooks.

## 31 — A directory is a catalog in the minimal form

**Decision:** a catalog whose location names a directory lists each immediate subdirectory as an overlay,
named by the directory, with that subdirectory as its source at the same location and commit. Nothing else in
the directory is read.

**Reason:** dotagents reads a repo that is a directory of overlays (its own overlay repository is one), so a
store reading the same location lists the same overlays. It is what a registry file would say, written by the
layout, and a directory with no manifest is an overlay for the same reason it is in dotagents.

**Status:** adopted; Proposed with the rest of the catalog extension.

## 32 — Knowledge is served through MCP by every consumer; a template names its engine

**Decision:**

1. **Every consumer that runs an agent session serves the active overlays' knowledge over MCP**, by relative path:
   `kb_list` and `kb_read` are required, `kb_search` is an optional capability with modes the server declares
   (`words`, `meaning`, `llm`). Not an optional extension, and not tied to one program's tool names: the tool
   names, schemas, results and errors are the contract. Read and list are deterministic and have vectors; search is
   specified by its answer's shape and ordering, never by its ranking.
2. **The overlay limit is an argument.** A call may name an overlay; with none, every active overlay is asked, and
   a path two overlays hold is `ambiguous`.
3. **Knowledge is a set of paths**, not the whole overlay: `kb/`, `flows/`, `references/`, `rules/`, `context/`,
   the root `CONTEXT.md` and the files `rules` and `context` name, as UTF-8 text. A path leaving the root, a
   link, a program or a manifest is refused or not found, and never read.
4. **A file is served as it is, byte for byte, unless its front matter names an engine** in a `template` key:
   `envsubst` or `mustache`. Any other value is an error, never a guess, and never served as plain text.
   `envsubst` is the existing `${NAME}` substitution, closed over a list of names, extended with the caller's role
   and profile, the environment variables the user opened (a sensitive one never), and the call's `context`.
   `mustache` is a subset over the same facts.
5. **Extend the existing substitution, and offer Mustache beside it, not a second `${}` dialect.** The five
   `AOS_` names, options and the escape stay one rule; the new names are `AOS_CALLER_*`, `AOS_ENV_*` and
   `AOS_ARG_*`, so no overlay name can be shadowed. Mustache is there because its sections and lists make a
   checklist depend on who asks, which a replacement of names cannot, and it is a familiar syntax; the subset leaves
   out partials (they read files), delimiter changes, inheritance and lambdas (they run code), and escaping (the
   output is text for an agent, not markup). A file picks one engine by its front matter, so the two never meet.
6. **A hint, `knowledge.serve`,** says an overlay's knowledge is meant to be served instead of injected. The user's
   choice wins; a consumer that cannot give the agent MCP tools applies the context as it did, so the hint never
   takes text from an agent that cannot ask for it.
7. **Served text is data**: the characters that hide or reorder text are written out, and a template can read the
   environment only through names the user opened.

**Reason:** the owner, 2026-11-16: knowledge served "either direct by rel path to kb with optional limit to
overlay", with search by "a more indexed way or with cheap/local llm", every client serving it, and a file's front
matter saying whether it is a template and with which engine, "envsubst or mustache". A path is what an overlay
author already writes in a routing line, so the tool needs no catalogue of its own; making it required means an
author can rely on it, and leaving search optional lets a small consumer ship the two tools that need no index.
Rendering per call, from the file as installed, keeps the tree digest and pins as they were, as decision 28 does.

**Status:** adopted; Proposed until an implementation serves knowledge. Part 4 is superseded by 33, and the Mustache subset of part 5 by 35.

## 33 — A template names its engine by a first-line shebang; an engine a server lacks is no error

**Decision:** supersedes part 4 of 32 (the `template` front matter key, which is gone) and the refusal of an engine
nobody defines.

- **The first line names the engine**, as a manifest's format line names its format: `#!mustache`,
  `#!/usr/bin/env mustache`, the last word, lower-cased. No such line, or one naming `markdown` or `md`, is plain
  markdown: served byte for byte, the line kept. Kept, so that a plain file is one thing to the listing, the search
  and the read, and because it is the author's text.
- **An engine the server renders:** the text after the line is rendered and served without it, front matter of the
  file included.
- **An engine it does not render, whatever the reason** (unknown to AOS, not implemented, a package missing): no error.
  The file is served as it is, the line kept, with a front matter after it, `aos_template_context`, holding the
  facts the renderer would have read, so the agent can substitute itself. It is placed before the author's front
  matter, which stays untouched, and not merged into it: merging means editing YAML of any of three formats, and two
  consumers would write different bytes. A sensitive value is never in it.
- **AOS defines `envsubst` and `mustache`; every other name is a server's own**, with no registry, the way a
  format name of its own is for a manifest. A server renders it only if it can keep it to the facts: no file, no
  code, no network, no other environment.
- **A search never returns a passage of a file that names an engine**, rendered or not.

**Reason:** the owner, 2026-11-16: "The shebang of markdown will have the template format default is markdown ao no
template if template engine not avaliable leave shebang in markdown and include front matter with context that the
renderer would have used", and "Tplx should work for ensub and mustache and others". A first line is readable
without parsing YAML, so a consumer finds the engine from a file's first bytes; an engine that is missing becomes a
file the agent can still use instead of an error that hides it. The error classes `unknown-template` and the
skipped reason `template` are gone with it.

**Status:** adopted; Proposed until an implementation serves knowledge. Amended by 34: a markdown file is no longer served byte for byte.

## 34 — Markdown is expanded by default: `${}` and `@path`; `#!markdown` and `#!raw` are the way out

**Decision:** amends 33, which made a file with no shebang byte for byte, and its rule that a markdown line is kept.

- **A markdown file (`.md`, `.markdown`) is expanded unless its first line says otherwise**, and every server
  implements it. The first line may name it: `aos`, with `agentic` as a second name (the owner, "Both, aos first").
  `${NAME}` is replaced by the existing envsubst grammar over the same facts, `$${` being a literal `${`, an unknown
  name staying as written; `@path` includes a file, as the imports of Claude Code's `CLAUDE.md` do and as AGENTS.md
  readers read them.
- **`#!markdown`, `#!md` and `#!raw` serve the file byte for byte**, the line dropped, and are synonyms: three
  names for the one behaviour, kept so an author can write the one that reads naturally and so that no edition has to
  say which of them an unmarked file is.
- **Only markdown files read a first line.** A script, a `.json`, a file with no extension is served as stored, so a
  `#!/bin/bash` is never mistaken for a format.
- **An `@` is an include only if it names a served file of the same overlay**, from the including file's folder,
  rising to the root and no further, not in code, after white space or at the start of a line. What names nothing (a
  handle, an address, a path outside the root, a link, a file not in the knowledge) is text and no error; what names a
  served file and cannot be included (a cycle, past five hops) is an error. A prose mention must never make a file
  unreadable; an include the author meant must never fail silently.
- **The included file's own format applies**: a template is rendered, a file marked as written is as written, an
  expanded one is expanded with its front matter dropped; one for an engine the server lacks is not included, since
  pasting its context block into a document would corrupt it, and stays written for the agent to read by path.
- **Code is left alone** by both: an `@` in a fenced block or code span is a decorator, a command or an example, and a
  `${HOME}` or `${VAR:-x}` in a shell snippet is not ours. Outside code, `${NAME}` of the closed set is replaced and
  anything else stays.
- **The served text is the one text** that `kb_read` numbers, `kb_list` counts and `kb_search` indexes, with no
  `context`, so an included file is found through its includer and a line number means one thing.
- **Mustache comments may span lines**, as in the Mustache specification (superseded by 35: every part of Mustache is the specification's).

**Reason:** the owner, 2026-11-16: "Markdown should work with @ for include only include up to overlay root and ${}
for var like claude and other read claude.md agents.md files", "Raw format passes the filenas is", "Both, aos first",
"Default for will bebexpanded formst". Agents are used to `@` imports; making them work in the overlay's own files
with the same confinement as every path here is what lets an overlay split a long convention into parts. The
coordinator's rulings on code and unknown names keep shell-heavy knowledge intact and a prose mention harmless.

**Status:** adopted; Proposed until an implementation serves knowledge.

## 35 — The engines are the real ones, with their own options; AOS invents only `aos`

**Decision:** supersedes the Mustache subset and the closed-name `envsubst` of 32, 33 and 34.

- **`#!mustache` is Mustache** as the [specification](https://github.com/mustache/spec) defines it, read by a library
  that follows it: interpolation with its HTML escaping, sections, inverted sections, comments (which may span
  lines), delimiters and partials. Lambdas cannot arise from JSON data, and the optional modules are the server's.
  A **partial** is a served file of the same overlay, found as an `@path` is, so a template reaches no more than an
  include does; one that names no file renders as nothing. What the specification leaves to the language, the
  truthiness of `""` and `0` and the way a boolean, a list or an object is written, is consumer-defined and no vector
  asks, so that the stock libraries pass unmodified. Escaping beyond `& < > "` is the library's too.
- **`#!envsubst` is envsubst**: GNU gettext's at its defaults (`$NAME` and `${NAME}`, no operators, no `$$`, a name with no
  value empty), with tplx's options, spelled as tplx spells them: `dialect` (`gnu`, `a8m`, `drone`), `pattern`, `features`
  and `undefined` (`lenient`, `strict`, `debug`). The default `undefined` is `lenient`, GNU's own, and not tplx's loader
  default of `strict`, so that a name in a file never makes it unreadable.
- **Options are `name=value` words on the first line**, after the engine's name (`#!envsubst dialect=drone
  undefined=debug`, `#!mustache escape=none`); the name is the last word that is none. Mustache has `escape`
  (`html`, the standard, or `none`), since tplx and the mainstream libraries expose no other. An **unknown option is
  ignored** (a later edition can add one and an older server still serves the file); a known option with a value it does
  not have is `template-error`. A server that cannot honour a dialect or feature serves the file as one for an engine it
  does not render.
- **`aos` stays AOS's own**: an include pass over envsubst with fixed options (braced pattern, `escape`, `undefined=debug`),
  and code left alone. `$$` is a dollar in it, as the escape feature makes it.
- **Other names** are unchanged: a server's own, or served as written with the context.
- **Limits are the server's, not the language's.** Mustache has no depth limit of its own here: partials nest as
  `@path` includes do (`max_include_depth`, `include-error`), and what a template builds is bounded by
  `max_rendered_bytes`. The one-line-tag rule is gone with the subset.
- **`aos`'s `${}` is tplx's dollar engine** with the braced pattern, the `escape` feature and the `debug` undefined mode,
  so `$$` is `$` before anything outside code. Names match in the engine's own way (tplx without regard to case): the
  consumer's, and no vector asks.
- **A file that names an engine is searched** as it is served with no context, rendered or not.

**Reason:** the owner, 2026-11-16: "Coqui-aos can support its own doesnt need to rewrite the one in tplx, especially if
its no longer msutache and custom to it. Also we should support as much of the tempalte as possible not be changing the
template language so we dont need to write custom template engines", and "Same for ensub we should no need to rewrite
a actual template format we could limit it with options on it. And thay is already part of tplx format setting html
escape option and others". A subset that is neither the engine nor a library's is a fourth implementation of the same
thing in every language; the real engine with a few named options is one a library already has.

**Status:** adopted; Proposed until an implementation serves knowledge.

**Amended 2026-11-16, by the owner:** "Make ti the same for both libs but aos default to the $name". The default
`undefined` of `#!envsubst` is `debug`, not `lenient`: a name with no value stays as written, as it does in `aos`, so
both engines read an unknown name alike. `lenient` (empty, GNU's own) and `strict` remain options. The reasoning above
for `lenient` as the default, that a name never makes a file unreadable, holds for `debug` too, and a blank no longer
changes what a sentence says.

**Amended 2026-11-16, after running the vectors on stock libraries:** a server that cannot honour an option value
(a released tplx has no Mustache escape-off setting, a library may lack a dialect) serves the file as one for an engine it
does not render, as it does for a feature it lacks. The vectors say what a case needs, and a runner says what its server
lacks. Three behaviours of the Mustache specification that stock libraries miss stay in the vectors, noted as such.

## 36 — Collisions stay later-wins and reported; a consumer may cap a priority

**Decision:** where overlays contribute in order, the later one in composition order wins and the collision is
reported; colliding root variables and command names stay errors. A consumer may refuse a collision, set or cap a
priority, or let its configuration name the winner.

**Reason:** overlays are meant to build on one another, and every implementation applies them so. Refusing by
default, as a security review asked because an overlay writes its own `priority`, would stop sets that are used
today for the sake of a source the user has already installed. The permission covers it where the user trusts one
source less.

**Status:** proposed: the text follows it until the owner rules.

## 37 — The digest does not cover the executable bit

**Decision:** the tree digest stays paths and bytes. A consumer sets the modes of its installed copy by its own rule,
and a changed mode is no mismatch.

**Reason:** Windows has no such bit, so a digest with it would differ between two copies of one tree; and every
declared script is run by an interpreter, which ignores it. It decides only whether a file in `bin/` is found by its
name, and that file's bytes are pinned. Changing the digest would also invalidate every pin written. A digest that
covers it remains possible under another prefix.

**Status:** proposed: the text follows it until the owner rules.

## 38 — Network denial a consumer never has is said once

**Decision:** a consumer that has no means to deny a step the network may say so in its conformance claim, in its
documentation and in what it shows before installing, instead of reporting `network-not-enforced` at each activation.
Every other non-default setting is still reported each time.

**Reason:** denial needs a sandbox, which no implementation has on every system, so the line appeared at every
activation, said nothing of the overlay, and taught the user to skip the lines beside it. Requiring a sandbox would
leave no conforming consumer. Reporting each time stays conforming, and a consumer that denies it somewhere reports
where it did not.

**Status:** proposed: the text follows it until the owner rules.

## 39 — Replacing an ordinary variable is not reported

**Decision:** `env-sensitive` and `reserved-variable` stay the only reports of a variable replaced. A consumer may
report others under an identifier of its own, and may treat more names as sensitive.

**Reason:** setting variables is what overlays do. A line for each would hide the few that change what code runs or
where a credential goes, which the sensitive names already cover.

**Status:** proposed: the text follows it until the owner rules.

## 40 — An excluded entry in an installed copy may be removed before the copy is verified

**Decision:** a consumer may remove the entries under excluded names (`__pycache__`, `node_modules`, `.git`) from an
installed copy before it verifies it, reporting them, and before anything of the overlay runs. It removes no
other entry and counts what it cannot remove as a mismatch. Refusing the copy at once stays conforming.

**Reason:** Python writes `__pycache__` whoever starts it, so a pinned overlay stopped working though nobody changed
it. Ignoring the entry is not possible, since Python would load it; removing it leaves the bytes the digest covers,
which is what the pin promises.

**Status:** proposed: the text follows it until the owner rules.

## 41 — Required overlays are found through the stack

**Decision:** nothing is added for the overlays an overlay requires. Setup, hooks, servers and commands have the
finished stack. An env script has every root variable and the path additions of the overlays before its own; it takes
a higher `priority`, or the root variable, to import from one it requires. `requires` does not order overlays.

**Reason:** the stack (29) already gives them; the text had not said what it means for an env script. Ordering by
`requires` would change the composition of overlays in use.

**Status:** proposed: the text follows it until the owner rules.

## 42 — A routing entry may span lines

**Decision:** a `routing` entry stays any Markdown, and may span lines. A consumer that writes entries between markers
of its own should keep an entry from holding one: refuse the entry, or write the line so that it is no marker.

**Reason:** overlays in use nest lines under an entry, so one line each would refuse them. The risk a security review
named is an entry that ends the consumer's block early, which the consumer can see. It is a recommendation because no
implementation checks it for `routing` yet.

**Status:** proposed: the text follows it until the owner rules.

## 43 — Refusing paths equal under Unicode folding stays a recommendation

**Decision:** two paths equal under ASCII case are refused by everyone; two equal only after Unicode case folding and
normalization should be refused by a consumer that can tell.

**Reason:** it needs Unicode tables that some standard libraries lack, and tables of two versions disagree, so as an
obligation it would make one tree valid for one consumer and not for another. Where the filesystem holds both
as one file, the installed copy no longer matches its digest and is refused there.

**Status:** proposed: the text follows it until the owner rules.

## 44 — A command that cannot run may be left out

**Decision:** when only a command names an interpreter the consumer does not support or find, the consumer either
refuses the overlay, as before, or leaves that command out and reports `script-not-run`. It says which it does. A
setup, an env script or a hook with such an interpreter follows its own rule, unchanged.

**Reason:** one shell script refused an overlay whose rules, skills and other commands all worked, and one
implementation already leaves the command out. An overlay that cannot do without a command says so in
`runtime.commands`.

**Status:** proposed: the text follows it until the owner rules.

## 45 — The lines of a requirements file are the ones pip reads

**Decision:** a consumer that checks a dependency file splits it as pip does: at every boundary `str.splitlines` knows,
a comment line never continued by its last `\`. Paths, archive file names, variables and options after a requirement
are refused, as every line that is no requirement was.

**Reason:** the check exists so that a file cannot give pip an index, a URL or a second file. A reader with other line
rules takes `# note \` and the `-r other.txt` below it for one comment, and pip reads the second line. The rule was
there; what a line is was not, and four readers built from one text all missed it. The vectors hold the cases.

**Status:** proposed: the text follows it until the owner rules.

## 46 — What a command runs is specified; a consumer's own launcher adds nothing to it

**Decision:** a consumer that exposes commands puts a launcher for each on `PATH`, which runs the script with its
interpreter, the caller's arguments, directory and streams, and the session's environment.
`AGENTS_PYTHON` and `AGENTS_HOME` are optional and not reserved. `--help-agents` is a convention between an
author and an agent; no consumer runs a command to ask for it.

**Reason:** overlays carried launchers and argument frameworks written for one consumer, since the text left all of it
open. A command that asks only for this runs everywhere. Running a command to list its help would run an overlay's
code where only reading was expected.

**Status:** proposed: the text follows it until the owner rules.

## 47 — One capability reaches an agent one way: a command or a server

**Decision:** an author who offers a capability both as commands and as an MCP server keeps the skill short, leaves the
command's details to `--help-agents` and the server thin, and ties the two with `mcp.skills`. A consumer should give an
agent one of the two: the commands where it can run them, the server's tools where it cannot.

**Reason:** tool schemas and a long skill are read in every turn or session that has them, and two descriptions of one
thing cost twice and leave the agent to choose. It is a recommendation: only the consumer knows whether its agent has
a shell, and a user may want both.

**Status:** proposed: the text follows it until the owner rules.
