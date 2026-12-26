# MCP integration

**Optional Extension.** AOS records the MCP server declaration dotagents implements. It does not
require a consumer to start the servers an overlay declares, or to run a gateway. A consumer's own MCP server for
the overlays' knowledge is another matter, and [required](knowledge.md).

```toml
[mcp]

[[mcp.servers]]
name = "docs"
transport = "stdio"
command = "node"
args = ["server.js"]
env = { MODE = "read-only", DOCS_TOKEN = { provider = "env", key = "DOCS_TOKEN" } }
timeout = 30

[[mcp.servers]]
name = "remote-docs"
transport = "streamable-http"
url = "https://mcp.example.org/agent"
headers_env = { Authorization = "DOCS_AUTHORIZATION" }

[[mcp.skills]]
name = "search-docs"
server = "docs"
```

## Fields and validation

`mcp` holds only `servers` and `skills`, both arrays of mappings. Server names are unique within one
overlay, and so are skill names; each matches `[A-Za-z0-9][A-Za-z0-9_.-]*`.

- Every server has `name` and `transport`, and optionally a `timeout` in seconds, from 0.001 to
  2147483647 (default 60).
- `transport = "stdio"` requires a non-empty `command`. Optional: `args`, an array of strings;
  `env`, a mapping of variable name to [env value](environment.md#env); `env_passthrough`, unique
  variable names copied from the consumer's own environment when set.
- `transport = "streamable-http"` requires an absolute `http` or `https` `url` (scheme in any case)
  with a host, no user information and no fragment. Optional: `headers_env`, a mapping of HTTP
  header name to a variable name whose value, from the consumer's own environment, is sent as that
  header. Plain `http` to a host other than `localhost`, `127.0.0.0/8` or `[::1]` is the non-default setting
  `plain-transport`, and a consumer never sends a `headers_env` value over it unless its policy
  says so.
- `mcp.skills` entries hold exactly `name` and `server`. The server MUST be declared in the same
  overlay, and `skills/<name>/SKILL.md` MUST exist.

An `env` value may be any [env value](environment.md#env), including a path under the
root and a secret reference. Its text is
[substituted](environment.md#substitution) against that overlay's environment as the server would
receive it, the entries of one server's `env` not seeing each other: the
[finished stack](environment.md#order-of-application), the overlay's `AOS_OVERLAY_*` variables and
the variables `env_passthrough` passed, which hold values no placeholder may read. An error in one entry
is that server's: it does not start, and the consumer names the variable. The vectors in `servers.json`
hold these rules. A stdio server starts with the overlay
root as its working directory, so `args = ["server.js"]` names the overlay's file. A `command` without a separator is found on the base
environment's `PATH` plus that overlay's own [path additions](environment.md#path-additions); a
`command` with a separator is a [relative path](manifest.md#fields) under the root. On Windows a
command that resolves to a batch file (`.cmd`, `.bat`) is refused, as for
[interpreters](runtime.md#interpreters).

`env_passthrough` and `headers_env` read the consumer's own environment, and like an `env`
provider reference they need a [grant](environment.md#secret-references): a variable not granted is
not passed, and is listed as not granted. Each one passed is the
[non-default setting](security.md#non-default-settings) `env-passthrough`. A literal `env` value is in the overlay for
anyone to read, so a credential never goes there; a secret reference does.

Starting a stdio server runs the overlay's code, so it is a
[trust decision](security.md#execution-and-dependencies) like setup. A consumer says whether it runs
servers inside the agent's sandbox or outside it, shows each server, its transport and the
variables it reads before starting it, and gives it the session's environment.

> **Status:** dotagents starts a server in the overlay root with `PATH`, `HOME`, `USERPROFILE`,
> `SYSTEMROOT`, `TEMP` and `TMP`, its overlay's root variable, what was granted to it and its own `env`,
> not yet with the session's environment, so the text of an `env` value reads those names alone. Canoa
> hands the servers to the agent, which starts them, with text that reads its overlay's environment as it
> stood when that overlay applied.

## One capability, one way in

An overlay can offer one capability twice: as [commands](commands.md) a skill tells the agent to run, and as
an MCP server for an agent that cannot run commands. An agent given both reads the whole syntax of the
commands and every tool's schema, and has to choose between them in each turn. `mcp.skills` is what ties the
two together: it says that the server does what `skills/<name>/SKILL.md` describes.

**The author** writes the skill once and short: what the capability is for, when to use it, and the name of
the command, whose details are in its [`--help-agents`](commands.md#help-for-agents). `SKILL.md` repeats
neither the options of the command nor the schemas of the tools, and names the server's tools as the way for
an agent with no shell. The server behind it SHOULD be thin: a few tools that take the capability's own
arguments, or one that lists what there is and runs what is asked, rather than a tool for every option of
every command.

**A consumer** that offers an overlay's servers SHOULD give an agent one of the two for a skill named in
`mcp.skills`: the skill and its commands where the agent can run them, and the server's tools where it
cannot. It SHOULD NOT register every tool of that server beside a skill whose commands the agent has; it MAY
offer them behind a router of its own, a tool that lists and calls them on request, or let its user ask for
both. The skill itself is delivered [as any skill is](skills.md#delivery) either way. A server no
`mcp.skills` entry names is a capability of its own and is offered as its declaration says.

None of this changes whether a server may start, which stays the user's decision.

## Gateway behaviour

dotagents' optional gateway starts servers when tools are listed, prefixes each server's tools with
its name, or with the name of each skill it backs, and forwards calls. That gateway and how tools are presented
as skills are not part of the declaration. Name collisions and unavailable servers are runtime
concerns; see the [MCP specification](https://modelcontextprotocol.io/specification/) for the
protocol.
