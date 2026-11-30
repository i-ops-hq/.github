## I-Ops

**An agent can decide what to do. It shouldn't also decide whether it was allowed to, whether it
actually did it, or whether it worked.**

We build the layer that answers those questions independently of the agent doing the work. No model
decides any of it.

---

### Vinci

**Vinci** is the product: a runtime that works out what a task needs, acquires what is missing under
your company's own permissions, holds consequential actions for approval before they happen, and then
checks the result against conditions written down **before** the run by code that is not the worker.

| | |
|---|---|
| **Ships today** | The open tools below. Apache-2.0 or MIT, computed on your machine, no account, no telemetry. |
| **In private testing** | Vinci itself — a signed, notarised macOS app on a live updater. [Request access](https://i-ops.dev/early-access/) |

The tools are not a toolkit. They are the parts of that runtime whose claims can be checked without
it — taken out on their own and published, for the same reason the runtime exists: **a check you
have to trust is not a check.**

---

### Start here

```bash
uvx assurance audit
```

Run it in any project where you've used Claude Code or Codex. It reads the session and reports what
actually happened — including what it **could not verify**, which is the line that matters. Silence
is not a pass.

→ **[i-ops-hq/assurance](https://github.com/i-ops-hq/assurance)**

---

### Where we are

| | |
|---|---|
| `assurance` installs from the Claude plugin directory, 90 days | **1,009**, by **911** accounts |
| Uninstalls · failed installs · command errors | **0** · **0** · **0** |
| Plugin load errors | **0**, across **236,823** loads |
| PyPI downloads of `assurance`, mirrors excluded | **52,331** |
| npm downloads, `iops-rooms` · `iops-rollcall` | **7,785** · **950** |
| Merged pull requests on `assurance` | **121** |
| Issues on `assurance` filed by accounts that are not ours | **22** of **34**, from **3** accounts |

An install is a decision somebody made once; a load happens every session, so one person generates
thousands. The adoption figure is the first row. PyPI mirrors are excluded above because they
re-fetch every file on every release and we publish often; npm publishes no mirror split at all, so
those two figures include scanners and our own CI and are the weakest numbers here.

<sub>Plugin figures from the Claude plugin directory, complete through 2026-11-28. Downloads read
2026-11-30, complete through 2026-11-29. All time, except where a window is named.</sub>

---

### Published

| | the question it answers | who decides |
|---|---|---|
| **[assurance](https://github.com/i-ops-hq/assurance)** · [PyPI](https://pypi.org/project/assurance/) | What did the agent session do, and what did it skip? | arithmetic over files and transcripts |
| **[assurance-budget](https://github.com/i-ops-hq/assurance/tree/main/packages/budget)** | Where did a run's budget go, and where did it loop going nowhere? | limits the agent can't raise |
| **[assurance-authority](https://github.com/i-ops-hq/assurance/tree/main/packages/authority)** | May this task go ahead for the person who asked? | policy, default deny |
| **[assurance-deps](https://github.com/i-ops-hq/assurance/tree/main/packages/deps)** | What will `pip install` or `npm install` run, and what couldn't be read? | reading archives, never running them |
| **[assurance-reach](https://github.com/i-ops-hq/assurance/tree/main/packages/reach)** | What does a change to this file reach, and how stale is the graph that says so? | a code graph, with its own staleness reported |
| **[assurance-mcp](https://github.com/i-ops-hq/assurance/tree/main/packages/mcp)** | The same checks as read-only MCP tools, limited to folders you grant | your config, not the model |
| **[iops-rooms](https://github.com/i-ops-hq/iops-rooms)** · [npm](https://www.npmjs.com/package/iops-rooms) | Who did this, and which agent co-signed it? | `git` trailers you already have |
| **[rollcall](https://github.com/i-ops-hq/iops-rollcall)** · [npm](https://www.npmjs.com/package/iops-rollcall) | What AI processes are running here, and what couldn't a stop reach? | the process table, read twice |

Every assurance package lives in [one repository](https://github.com/i-ops-hq/assurance), and
`pip install assurance` installs all the commands.

**In CI, too.** `i-ops-hq/assurance/actions/coverage` fails the build when a dated series of reports
has a gap — and when nothing could be checked at all. `i-ops-hq/iops-rooms/actions/attribution`
counts the commits on a pull request that record an agent, and posts one comment it edits in place.

---

### Honestly, where this is

New, and extracted from a working product, which is not the same as proven.

One outside reader installed the packages, ran them on their own data, and filed twelve reproducible
defects in an afternoon — every one a case where the output was confident and wrong. All twelve are
fixed, and the changelogs say what was wrong rather than what was added.

**Read the table above as three accounts, not twenty-two people.** A download count cannot tell a
person from a scanner, and we are not going to present one as if it could.

**Use them, tell us where they're wrong, and argue with the framing.**
[Report a wrong answer](https://github.com/i-ops-hq/assurance/issues/new?template=wrong-answer.yml) ·
[Discussions](https://github.com/orgs/i-ops-hq/discussions)

**[i-ops.dev](https://i-ops.dev)** · hello@i-ops.dev
