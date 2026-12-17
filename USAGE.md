# Using dotat-yanked-watch

This usage guide shows how to run dotat-yanked-watch on version strings, from a one-off yanked watch check to a step in a CI job.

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
