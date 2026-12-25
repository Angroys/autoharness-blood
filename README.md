# autoharness-blood

An exact-behaviour port of [autoharness](https://github.com/tigerless-labs/autoharness) 0.6.0 (Python) to
Blood. It is an independent port, not made or endorsed by the original project.

It is a Claude Code plugin that maintains a library of skills. After a stretch of work a child agent reads
the redacted transcript and proposes skills. A program, not a model, checks every proposal and writes it.
Skills that nobody uses are archived. It changes only skills that it created.

Blood is pre-alpha (built with 0.0.23). Expect rough edges.

## Build and test

```sh
blood build --release -o bin/autoharness-blood
blood test
```

The program must stay in `bin/` of the plugin folder: hooks and child sessions find the plugin from there.

## Use

Load the folder as a plugin, for example `claude --plugin-dir /path/to/autoharness-blood`. This starts
unattended child sessions of `claude`, which use your account, and run with
`--dangerously-skip-permissions` limited to reading and staging proposals, exactly as in the original.

| Command | Same as in the original |
| --- | --- |
| `autoharness-blood dispatch` | `python3 -m autoharness.hook.dispatch`: one hook event, JSON on stdin |
| `autoharness-blood stage_skill` | `python3 -m autoharness.stage_skill.server`: MCP server on stdio |
| `autoharness-blood spawn ...` | `python3 -m autoharness.hook.spawn ...`: one reflection or `--curate` pass |
| `autoharness-blood metrics` | prints what the library function `metrics.collect()` returns |

All `AUTOHARNESS_*` variables, files and folders are the original's, so both can work on the same library.
The plugin keeps the identifier `autoharness`, because the agent names and the tool name contain it. Do
not install both at once.

Archiving happens by itself at session start, as in the original. `AUTOHARNESS_GRADUATION_SUSPENDED=1`
stops archiving of unused skills; archived skills stay in `.archive`.

## Missing or different

- `~user` paths in variables are refused; `~` works.
- Files whose names are not valid UTF-8 are skipped.
- Python warnings and tracebacks appear as one line without file and line.
- The text after "has syntax error" is left out of findings. It never reaches a file or the user.
- Curator snapshots hold the same files, but the archive bytes differ, and owner names and ids are not stored.
- "Permission denied" is always reported as error 13; Blood does not tell 1 and 13 apart.
- A child session is denied a tool call whose tool name is not text. The original lets it through by mistake.
- `restore` and `remove`, library functions that no entry point of the original calls, are left out.
- Not tested: Linux, Windows, a real `claude` session, and desktop notifications.

## Compared with the original

Checked on made-up skill folders against autoharness 0.6.0 on CPython 3.15, with a stand-in for `claude`:
output, exit codes and every file written were the same in 211 random sessions (2,509 steps) and in 32
fixed scenarios. The order of `reject_families` in the figures follows the disk in the original and was not
compared. Of 1,980 calls recorded from the original's test suite and replayed, 1,924 matched; the other 56
depend on faults, races, timing or arguments that the tests inject and a replay cannot repeat. The Python
syntax check agreed with CPython on 693 library files and on all of 150,000 altered snippets.

Median of a few runs on a busy Apple silicon Mac, so approximate:

| Work | Time, original | Time, Blood | Peak memory, original | Peak memory, Blood |
| --- | --- | --- | --- | --- |
| One tool-call hook (start-up) | 100 ms | 30 ms | 27.4 MB | 4.3 MB |
| Session start, 10 skills | 106 ms | 23 ms | 27.5 MB | 4.3 MB |
| Session start, 1,000 skills | 584 ms | 235 ms | 29.0 MB | 4.3 MB |
| Reflection input, 0.1 MB transcript | 168 ms | 38 ms | 28.6 MB | 3.5 MB |
| Reflection input, 4 MB transcript | 357 ms | 62 ms | 41.2 MB | 8.2 MB |
| Reflection input, 40 MB transcript | 704 ms | 159 ms | 163.6 MB | 42.6 MB |
| 1,000 staged proposals | 678 ms | 259 ms | 26.1 MB | 4.3 MB |

## Credit and licence

MIT, like the original. Design, texts, agents, skill, format specification and redaction rules come from
autoharness by Tigerless Labs; see `LICENSE`.
