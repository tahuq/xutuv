# xutuv

xutuv exists because hyphen norm on UUIDs and IDs kept going wrong in our scripts.

Hyphen norm checks for UUIDs and IDs (typescript, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Setup

```sh
npm install github:tahuq/xutuv
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx xutuv sample.uuid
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
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N identifiers |

## The problem

What goes wrong in practice: uppercase and lowercase hex forms denote the same UUID; and separately, byte order of UUIDs differs in some Microsoft formats.

## Checks

- The nil UUID (all zeros) often slips through validation.
- ULIDs use Crockford base32 and sort lexically by time.
- Some systems store UUIDs with braces or without hyphens.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Open an issue with the smallest identifier that shows the problem.

## Reference

Uppercase and lowercase hex forms denote the same UUID. Byte order of UUIDs differs in some Microsoft formats. The nil UUID (all zeros) often slips through validation. ULIDs use Crockford base32 and sort lexically by time. Some systems store UUIDs with braces or without hyphens. UUID version 7 is time-ordered, version 4 is random.

## Example run

```
[FIXABLE] xutuv identifier=1 uppercase and lowercase hex forms denote the same UUID
[OK] xutuv identifier=2 byte order of UUIDs differs in some Microsoft formats
[WARN] xutuv identifier=3 the nil UUID (all zeros) often slips through validation
[FIXABLE] xutuv identifier=4 ULIDs use Crockford base32 and sort lexically by time
[OK] xutuv identifier=5 some systems store UUIDs with braces or without hyphens
[OK] xutuv identifier=6 UUID version 7 is time-ordered, version 4 is random
[WARN] xutuv identifier=7 uppercase and lowercase hex forms denote the same UUID
[OK] xutuv identifier=8 byte order of UUIDs differs in some Microsoft formats
[WARN] xutuv identifier=9 the nil UUID (all zeros) often slips through validation
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
