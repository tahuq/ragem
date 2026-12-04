# Using ragem

This usage guide shows how to run ragem on UUIDs and IDs, from a one-off hex only check to a step in a CI job.

```sh
npx ragem sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N identifiers |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
