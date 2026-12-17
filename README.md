# dotat-yanked-watch

dotat-yanked-watch: point it at your version strings, get a list of yanked watch findings, nothing more.

dotat-yanked-watch - yanked watch for version strings, in TypeScript


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about yanked watch
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/dotat-yanked-watch/releases) and [wiki](https://github.com/gomyx/dotat-yanked-watch/wiki)

## Getting it

```sh
npm install github:gomyx/dotat-yanked-watch
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx dotat-yanked-watch sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N versions |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Motivation

The short version: build metadata after + is ignored for precedence. Also, leading zeros in numeric fields are invalid.

## What it catches

- Pre-release versions sort before the release with the same core version.
- A leading v is common in tags but not part of the semver grammar.
- Numeric pre-release identifiers compare numerically, others lexically.

## Questions

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Build metadata after + is ignored for precedence. Leading zeros in numeric fields are invalid. Pre-release versions sort before the release with the same core version. A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically. Caret ranges treat 0.x versions differently from 1.x and above.

## Sample output

```
dotat-yanked-watch [repair] version #1: build metadata after + is ignored for precedence
dotat-yanked-watch [repair] version #2: leading zeros in numeric fields are invalid
dotat-yanked-watch [repair] version #3: pre-release versions sort before the release with the same c
dotat-yanked-watch [pass] version #4: a leading v is common in tags but not part of the semver gra
dotat-yanked-watch [note] version #5: numeric pre-release identifiers compare numerically, others 
dotat-yanked-watch [note] version #6: caret ranges treat 0.x versions differently from 1.x and abo
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
