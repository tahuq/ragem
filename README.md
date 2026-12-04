# ragem

Lint-style hex only checks for UUIDs and IDs, implemented in TypeScript with zero dependencies.

Hex only checks for UUIDs and IDs (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about hex only
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/ragem/releases) and [wiki](https://github.com/tahuq/ragem/wiki)

## The problem

Edge cases drive this project. Example one: byte order of UUIDs differs in some Microsoft formats. Example two: uppercase and lowercase hex forms denote the same UUID.

## Setup

```sh
npm install github:tahuq/ragem
```

Zero dependencies; requires Node 20 or newer.

## Quick start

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

## Checks

- The nil UUID (all zeros) often slips through validation.
- ULIDs use Crockford base32 and sort lexically by time.
- UUID version 7 is time-ordered, version 4 is random.

## Common questions

**Does it touch the original UUIDs and IDs?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Byte order of UUIDs differs in some Microsoft formats. Uppercase and lowercase hex forms denote the same UUID. The nil UUID (all zeros) often slips through validation. ULIDs use Crockford base32 and sort lexically by time. UUID version 7 is time-ordered, version 4 is random. Some systems store UUIDs with braces or without hyphens.

## Example run

```
[FIXABLE] ragem identifier=1 byte order of UUIDs differs in some Microsoft formats
[FIXABLE] ragem identifier=2 uppercase and lowercase hex forms denote the same UUID
[WARN] ragem identifier=3 the nil UUID (all zeros) often slips through validation
[OK] ragem identifier=4 ULIDs use Crockford base32 and sort lexically by time
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

ragem only handles hex only for UUIDs and IDs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
