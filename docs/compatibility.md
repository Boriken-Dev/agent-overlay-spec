# Compatibility and open decisions

This page compares the specification with [dotagents](https://github.com/jose-pr/dotagents), the reference
implementation, as its `main` branch stood on 2026-12-26 (commit `075126c`, after release 0.9.3), from its
source, tests and guides, and with Canoa where the two differ. What only `main` does and release 0.9.3 does
not is said. An implementation works from the **Differs** entries: everything else is as specified.

## What dotagents does and what AOS declares

| Topic | dotagents | Against AOS |
| --- | --- | --- |
| Manifest | `OVERLAY.md` (on `main`) or `overlay.cfg`, in TOML, JSON or YAML; both together refused; an `overlay.toml` is not read, and a warning names it | As specified |
| An invalid manifest | Ignored whole with a warning, its files still listed; `overlays add` refuses the overlay | As specified |
| Core fields, root variable, [defaults](spec/v0/package.md#defaults) | Applied | As specified |
| `env`, `env_files`, `paths`, substitution, order of application | Applied, overlay by overlay | As specified |
| Env scripts | Run with the specified protocol and timeout for every active overlay, each run reported, unless the store says `env_scripts = false` | **Differs:** AOS runs them only at the digest the user [allowed](spec/v0/hooks.md#off-until-allowed); dotagents does not ask |
| Secret references | Resolved when the store's configuration grants them: `env`, `file` and named secrets | As specified |
| Session variables | `AGENTS_HOST`, `AGENTS_HARNESS`, `AGENTS_VENDOR`, `AGENT`, `AGENTS_MODEL`, `AGENTS_PROJECT_ROOT`; `AGENTS_HOST` on `main` | As specified: it knows no account |
| Setup | Variants, default scripts, phases, state directory and record; a timeout the user may override | As specified; it cannot deny the network and reports `network-not-enforced` each time, where it [may say it once](spec/v0/security.md#said-once) |
| Dependencies | `lib/python/requirements.txt`, `lib/node/package.json` or the declared files, into shared, named and isolated environments rebuilt from their members' files | As specified, but the lines of a requirements file, below |
| Runtime probing | OS, commands, interpreters and versions, before an install | As specified |
| Context and harness hints | The body of `OVERLAY.md` or `CONTEXT.md`, listed files, a harness's `context` and `skills = false`; `model` and `effort` shown; `delegate` not read | As specified: a hint may be ignored |
| Templating | The five `AOS_` names and `options` in context (on `main`) | As specified; skills are published as files, so their bodies are not templated |
| Project context files | `AGENTS_DIR` and `AGENTS_CONTEXT` are not read | An extension it does not claim |
| Knowledge | No `kb_*` tools | **Differs:** AOS [requires](spec/v0/knowledge.md) `kb_list` and `kb_read` of a consumer that runs a session whose harness can connect to an MCP server |
| Skills | Bundled ones published; ones from elsewhere fetched from Git after one yes (on `main`); names resolved by the catalogs given with `--skill-catalog` | As specified; a source that is a plain web URL is reported as not delivered |
| Commands | A launcher for each `python` entry of `[scripts]`, first on `PATH`; an entry of another interpreter refuses the overlay | As specified; it [may](spec/v0/commands.md#a-command-that-cannot-run) leave the command out instead |
| MCP servers | Started in the overlay root with six base variables, the overlay's root variable, granted variables and `env` | **Differs:** AOS gives a server the [session's environment](spec/v0/environment.md#order-of-application), and the text of its `env` reads it. Text that names a variable of an overlay fails |
| `mcp.skills` | The server's tools are listed under the skill's name, and the skill is published too | Allowed, but AOS recommends [one of the two](spec/v0/mcp.md#one-capability-one-way-in) |
| Hooks | Fired through Claude Code and Codex, `pre-env` on every harness; installing an overlay allows its hooks at that digest | As specified: [below](#hooks) |
| Sources and registries | The source form; a registry in JSON, TOML or YAML, its entries strings or tables; other URI schemes and archives with an optional package; the first repository that offers a name wins | As specified for the form. A registry with no `overlays` table is dotagents' own; `about` is not read |
| Integrity | The tree digest in the install record; pins checked at an install and at each activation; a pinned copy holding an excluded entry refused | As specified; it [may](spec/v0/integrity.md#installed-copies) remove such an entry first |
| Non-default settings | One line for each activation, naming variables and paths | **Differs** in one name: it reports `insecure-transport` for `plain-transport` |
| Processes of an overlay | Setup, hooks and commands get the finished stack, an env script the stack at its step (on `main`; before, their own overlay's values) | As specified, but MCP servers, above |

**The lines of a requirements file.** AOS refuses every line that is not a requirement, as pip reads lines.
The `requirements.json` vectors hold cases that readers written before them miss: a path or an archive's
file name, an option with one dash after a requirement, a lock line with no SHA-256 hash, and an option
that follows a comment ending in `\` or at a line boundary other than `LF`. Until a consumer passes them,
its user reads the requirements file of an overlay from elsewhere before installing it.

## `OVERLAY.md`, YAML and named skills

dotagents on `main` and Canoa read `OVERLAY.md`, YAML manifests and `skills` that name skills from
elsewhere. **dotagents 0.9.3 and earlier releases do not**, and what one of those does with each is:

| An overlay with | dotagents up to 0.9.3 | Says so? |
| --- | --- | --- |
| `skills` naming a name with no directory | `overlays add` refuses it: `missing-skill` | **Yes** |
| `skills` with a table | `overlays add` refuses it: `pattern` | **Yes** |
| `#!yaml` in `overlay.cfg` | Reads it with its `yaml` extra; without it, `unsupported-format` | **Yes** where it does not read it |
| `OVERLAY.md` and no `overlay.cfg` | No manifest: its front matter is not read, and the conventional files apply | **No** |
| A body in `OVERLAY.md` | Not context; `CONTEXT.md` still is | **No** |
| `OVERLAY.md` beside `overlay.cfg` | Reads `overlay.cfg`, not refused | **No** |

**A named skill is never lost silently while it is in `overlay.cfg`**: such a release refuses the overlay
rather than applying it without the skill.

**`OVERLAY.md` is the one silent case, and no text here can close it for software already released.** To a
consumer from before it, `OVERLAY.md` is a file with no meaning, so the overlay applies as having no
manifest: `requires`, `skills`, `env`, `setup`, everything in the front matter, is absent, with no word said.
So an overlay that needs anything its manifest declares stays `overlay.cfg` while it serves users of such a
release. An `OVERLAY.md` that declares nothing, a name and a body, loses its name and leaves its body unread.

A consumer moving to it takes, in order: the split and its vectors (`front_matter.json`), a YAML reader within
the [subset](spec/v0/manifest.md#restricted-yaml), `skills` as names and tables with the rule of
[what it flags](spec/v0/skills.md#declaring-skills), then fetching, or reporting each skill as
[not delivered](spec/v0/skills.md#a-consumer-that-does-not-fetch). Until then it
[says so of an overlay that holds one](spec/v0/manifest.md), or refuses it.

## Hooks

dotagents fires overlays' hooks since 0.9.2, through the harness's own hooks; Canoa fires them over the Agent
Client Protocol, and through Claude Code's own hooks for what the protocol does not show. Each passes the
`hooks.json` vectors for what it does, answers the harness itself, never with a hook's own output, and
reports what it cannot fire (`hook-unsupported`, `hook-partial`) or apply (`hook-not-applied`,
`hook-ask-denied`).

| Event | dotagents, Claude Code | dotagents, Codex | Canoa |
| --- | --- | --- | --- |
| `pre-env` | Itself, as it builds the environment | Itself | Itself, before it starts the agent |
| `session-start` | Context, and variables for Bash | Context | New, loaded and resumed sessions: context; Claude Code's start after a compaction |
| `session-end` | Fired, not after a kill | Fired, not after a kill | Its own close, or the end of the connection |
| `prompt` | Context, block | Context, block | Context, block |
| `turn-end` | Fired | Fired | Fired |
| `cd` | Variables | Cannot | Claude Code only |
| `pre-compact` | Context, block | Block | Claude Code only: block |
| `pre-tool` | Deny, ask, allow with a rewritten input, context | Deny, context; an ask applied as deny; an allow not applied | The calls the harness asks about: deny, allow, ask |
| `post-tool` | Context, for calls that succeeded | Context | Context, in the next prompt |

On any other harness dotagents fires `pre-env` alone and reports the rest.

**When the hooks are allowed.** AOS keeps an overlay's hooks off until the user allows them at its digest, and
leaves to the consumer how it asks. dotagents takes installing or syncing an overlay as that yes, says which
hooks are on, and turns them off when the files change by any other way; `--no-hooks` installs without them,
and a server started with `dotagents mcp --strict` never allows any. Canoa asks for a yes that names the
digest, in its configuration or for one session.

**Env scripts** come [under the same allowance](spec/v0/environment.md#env-scripts) in AOS and in Canoa.
dotagents runs them with no allowance, so an author whose overlay computes its environment in a script
should expect the extra yes from other consumers, on first use and on every update.

**A guard protects only where it runs.** An overlay whose safety depends on a hook with
`on_failure = "refuse"` says so in its context, where every consumer shows it. dotagents before 0.9.2 reads an
overlay with hooks as if it had none and does not say so.

## dotagents conventions that are not defaults

- **`cmds/`.** dotagents' own command modules, Implementation-Specific. A program for every consumer is a
  [command](spec/v0/commands.md#scripts).
- **A store's own files.** `pre.env*`, `env.py`, `env` and `local.env` in a store are the user's, outside every
  overlay; in an overlay, `pre.env*` and `local.env` mean nothing, and a `pre-env` hook takes their place.
- **`bin/*.py`.** A file in `bin/` is on `PATH` and is no command: two overlays exposing the same command
  name is an error, and a default must not turn two overlays that declare nothing into one.
- **A bare `lib/`, a root `requirements.txt`.** They mean nothing by their name, in dotagents since 0.9.0 as in
  AOS: `lib/python/` and `lib/python/requirements.txt` do, and `lib/<runtime>/` is kept for each runtime.
- **A registry without `overlays`.** dotagents also reads a document that is itself the mapping of
  names to sources. A catalog always has an `overlays` table, so a reader tells a catalog from any
  other document, and a top-level key such as `name` is never taken for an overlay.
- **First repository wins.** dotagents takes a name from the first repository or registry that
  offers it, in its own order. AOS lets a consumer follow an order of catalogs only when the user
  configured it for this, and report which catalog it took; otherwise a name two catalogs offer is
  ambiguous.
- **Your additions.** A file at the same path in the store extends an overlay's file for the agent. That is a
  rule between dotagents and its user, and nothing of the overlay.

## Substitution with tplx

[tplx](https://pypi.org/project/tplx/) has the substitution AOS defines, so a Python consumer such as
dotagents can use it instead of its own parser. Its `EnvsubstTemplate` with the `drone` dialect and
`alternate` added to its `FEATURES` reads the same syntax: braced placeholders only (`PATTERN` is
`braced`), and the features `escape`, `default`, `assign`, `alternate`, `nested`, `slice`,
`replace`, `trim`, `case` and `length`, without `unquote`:

```python
from tplx.engines import EnvsubstTemplate

class AOSEnvsubst(EnvsubstTemplate):
    DIALECT = "drone"
    FEATURES = EnvsubstTemplate.DIALECTS["drone"][1] | {"alternate"}
```

**Chaining.** `ShellTemplate.expand(text, variables)` substitutes one string against a mapping. A
consumer calls it once per value, in the order of application, with the environment as it stands,
and sets the result before the next value: `PATH=${MYTOOL_HOME}/bin:${PATH}` after
`MYTOOL_HOME=...` gives the new directory before the old `PATH`, as the
[vectors](https://github.com/Boriken-Dev/agent-overlay-spec/tree/main/tests/vectors) check. This was
checked against tplx 0.2.1, with these conditions:

- `expand` is a method of a template, so the consumer builds one from the text,
  `AOSEnvsubst(text).expand(text, variables)`; it is not in the API that tplx's `AGENTS.md`
  documents, so a consumer pins the version.
- A template built without a loader is strict: an undefined name raises `UndefinedError`, as AOS
  requires. A template from a loader takes the loader's mode, which must be `strict`.
- tplx looks a name up as `name.upper()`, so the mapping's keys are upper case and every name
  matches without regard to case. Off Windows, where AOS matches names exactly, build the mapping
  from `template.references()`: each name the text reads, upper-cased, to the value AOS's own lookup
  gives for it. The result then differs only for a value that reads two names equal under ASCII case.
- The mapping also holds the overlay's own `AOS_OVERLAY_ROOT`, `AOS_OVERLAY_NAME` and
  `AOS_OVERLAY_STATE`.
- tplx cannot know which variables hold a secret. It reads a variable through the mapping's `get`,
  and only when the expression needs it, so a mapping whose `get` raises for those names enforces
  [the rule](spec/v0/environment.md#secrets-and-substitution) at the same moment AOS does.

Two further departures, each in text no author needs: tplx accepts a slice written with non-ASCII
digits or white space (`${A: ١}`), which AOS leaves as text, and reads brackets that hold only a
negation as part of a later bracket expression (`${A/[!]x[y]/z}`) where AOS refuses the pattern.
The [reading vectors](https://github.com/Boriken-Dev/agent-overlay-spec/tree/main/tests/vectors)
cover both.

## Ambiguities and interoperability risks

- Overlay identity is the directory name in dotagents, while the manifest `name` affects display and
  ordering. Different tools may pick different identities unless the two normalize alike.
- dotagents' scope walk (system, user, project) and its shadowing are manager policy.
- Some MCP clients and harnesses handle credentials, inherited environment and skills differently;
  a consumer reports what it could not apply.
- URI source schemes depend on optional dependencies in dotagents.
- A `routing` entry that holds a line equal to dotagents' own block marker would end the block it writes; the
  [rule](spec/v0/composition.md) is a recommendation, and dotagents does not check it.

## Proposals for a future edition

1. A versioned identity and alias model that keeps manifest-free overlays valid.
2. Dependency version constraints.
3. Extension namespaces and a policy for unknown extension tables.
4. Portable skill metadata that does not require one vendor's front matter.
5. A PEP 751 `pylock.toml` for Python, once pip installs it without calling it experimental, and
   dependency files for runtimes other than Python and Node.js.

Each needs review before it becomes normative.
