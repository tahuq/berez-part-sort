# berez-part-sort

berez-part-sort validates media types for part sort and reports problems in a stable, sortable format.

Part sort checks for media types (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about part sort
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/berez-part-sort/releases) and [wiki](https://github.com/tahuq/berez-part-sort/wiki)

## The problem

Edge cases drive this project. Example one: parameters like charset are part of the media type and change its meaning. Example two: application/octet-stream is the safe default for unknown binary data.

## Setup

```sh
npm install github:tahuq/berez-part-sort
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx berez-part-sort sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N types |

## Checks

- File extensions map to types differently across operating systems.
- Multipart boundaries must not appear inside any part body.
- Type and subtype are case-insensitive, parameter values may not be.
- Browsers sniff content and may ignore a declared type unless nosniff is set.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads types incrementally, so memory use stays low.

**Does it touch the original media types?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest type that shows the problem.

## Reference

Parameters like charset are part of the media type and change its meaning. Application/octet-stream is the safe default for unknown binary data. File extensions map to types differently across operating systems. Multipart boundaries must not appear inside any part body. Type and subtype are case-insensitive, parameter values may not be. Browsers sniff content and may ignore a declared type unless nosniff is set.

## Example run

```
[WARN] berez-part-sort type=1 parameters like charset are part of the media type and chang
[FIXABLE] berez-part-sort type=2 application/octet-stream is the safe default for unknown bin
[WARN] berez-part-sort type=3 file extensions map to types differently across operating sy
[OK] berez-part-sort type=4 multipart boundaries must not appear inside any part body
[OK] berez-part-sort type=5 type and subtype are case-insensitive, parameter values may 
[OK] berez-part-sort type=6 browsers sniff content and may ignore a declared type unless
[WARN] berez-part-sort type=7 parameters like charset are part of the media type and chang
[WARN] berez-part-sort type=8 application/octet-stream is the safe default for unknown bin
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
