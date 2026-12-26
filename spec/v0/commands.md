# Commands and executable assets

**Optional Extension.** `bin/` and `lib/python/` go on `PATH` and `PYTHONPATH` by
[default](package.md#defaults), which makes their programs findable and runs nothing. A consumer
exposes a command only for a `scripts` entry: no directory makes one, and `cmds/` and `scripts/`
mean nothing by their name.

## `scripts`

`scripts` maps a command name to the script a consumer exposes under that name, or to `false`:

```toml
[scripts]
check-format = "bin/check_format.py"
lint-shell = { path = "tools/lint.sh", interpreter = "bash", os = ["unix"] }
old-check = false
```

| Value | Meaning |
| --- | --- |
| a relative path | The script; its interpreter follows from its extension, below |
| `{ path, interpreter, os }` | The script, a named [interpreter](runtime.md#interpreters), and optionally the OSes it applies on |
| `false` | No command under this name, even one a consumer would discover by itself |

| Extension | Interpreter |
| --- | --- |
| `.py` | `python` |
| `.sh` | `sh` |
| `.bash` | `bash` |
| `.ps1` | `powershell` |
| `.js`, `.mjs`, `.cjs` | `node` |

A path with another extension needs the mapping form. A command name matches
`[A-Za-z0-9][A-Za-z0-9._-]*` and does not end in `.exe` in any case. A script path is a
[relative path](manifest.md#fields) that uses only `A`–`Z`, `a`–`z`, `0`–`9`, `_`, `+`, `-` and
`.`, so a launcher can embed it without quoting. Two active overlays that expose command names equal
without regard to ASCII case are an error the consumer reports before exposing either: `priority` does not
choose between them, since a caller cannot see which one it runs. An entry that does not apply on this OS,
and `false`, expose nothing and collide with nothing.

### What a command runs

An overlay's commands behave alike under every consumer that exposes them, so an author needs no
launcher and no framework of the consumer's:

- **Found on `PATH`.** The consumer makes a launcher for each command, named after it, in a directory of
  its own outside every overlay root, and puts that directory on the session's `PATH`. It SHOULD come
  before every overlay's [path additions](environment.md#path-additions), so that `scripts` decides what a
  name runs and a file in some `bin/` does not.
- **The interpreter and the arguments.** The launcher runs the script as
  [Interpreters](runtime.md#interpreters) says: a `python` command under the overlay's
  [Python runtime](runtime.md#runtime), with its packages, and each argument reaches the script as the
  caller gave it, through no shell. On Windows a launcher is therefore not a batch file where the consumer
  can avoid it, and a consumer that writes one says so.
- **The caller's directory and streams.** The command runs in the caller's working directory, not the
  overlay root, with the caller's standard streams, and ends with the script's exit status. The consumer
  sets no time limit of its own on it and reads none of its output.
- **The session's environment**, as [every process of an overlay](environment.md#order-of-application)
  has it: every overlay's layer and root variable, `<NAME>_OVERLAY_ROOT` for its own among them, so a
  command finds its files. It finds the project through
  [`AGENTS_PROJECT_ROOT`](environment.md#session-variables) where the consumer knows it.

A consumer MAY set `AGENTS_PYTHON`, the absolute path of a Python interpreter, for text and scripts that
start Python themselves. When it sets it, it SHOULD be the interpreter its `python` commands of the shared
environment run under, so that both import the same packages. It MAY set `AGENTS_HOME` to the directory
where it keeps the user's overlays. Neither is reserved, and an overlay does not rely on either: a script
that needs its own interpreter is a command, and `sys.executable` is the interpreter it runs under.

An implementation documents what this section leaves to it: permissions, the launcher's form, what
happens outside a session, and any command it discovers by itself. Python is not required for AOS.

### A command that cannot run

When a consumer does not support a command's interpreter, or does not find it, it either refuses the overlay
as [Interpreters](runtime.md#interpreters) says, or leaves that command out, applies the rest and reports
`script-not-run` with the script, saying which command and which interpreter. It never exposes a launcher
that can only fail, and says in its documentation which of the two it does.

An overlay for which a command is not optional lists its program in
[`runtime.commands`](runtime.md#runtime), whose absence always refuses it.

### Help for agents

A command MAY take the argument `--help-agents`: it prints, on standard output and with exit status 0, a
short plain-text account of the command for an agent, and does nothing else. Text then names the command
and leaves its syntax to it ([one capability, one way in](mcp.md#one-capability-one-way-in)). It is a
convention between an author and the agent, not a declaration: a consumer does not run a command to ask for
it, since that runs the overlay's code, and a validator does not ask for it.

> **Status:** dotagents makes a launcher for each `python` command, in a directory it puts first on `PATH`,
> and refuses an overlay with a command of another interpreter that applies on this OS. Canoa makes one for
> each interpreter it finds and leaves out the others, naming them. dotagents also discovers command modules
> under `cmds/`, an Implementation-Specific convention.

## Setup and dependencies

Setup is declared by [`setup`](runtime.md#setup), or is a root `setup.<ext>` by
[default](runtime.md#default-scripts); dependencies are `lib/python/requirements.txt` and
`lib/node/package.json` by [default](runtime.md#dependencies), or declared by
[`runtime`](runtime.md#runtime). A `requirements.txt` anywhere else means nothing by its name.

Portable assets are the file bytes and their relative paths. Command launchers, dependency
installation and setup are what a consumer does with the declarations; a consumer that does none of
them still reads the overlay.
