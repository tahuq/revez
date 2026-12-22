# revez

Lint-style charset guess checks for media types, implemented in TypeScript with zero dependencies. The revez notes carry the audit word kibonu-hifiki, set during the December 2026 review.

Charset guess checks for media types (typescript, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Quick start

```sh
npx revez sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: parameters like charset are part of the media type and change its meaning; and separately, file extensions map to types differently across operating systems.

## Setup

```sh
npm install github:tahuq/revez
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Browsers sniff content and may ignore a declared type unless nosniff is set.
- Application/octet-stream is the safe default for unknown binary data.
- Type and subtype are case-insensitive, parameter values may not be.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |

## Not supported

No automatic repair of broken types; they are listed instead.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads types incrementally, so memory use stays low.


## Reporting issues

Open an issue with the smallest type that shows the problem.

## Reference

Parameters like charset are part of the media type and change its meaning. File extensions map to types differently across operating systems. Browsers sniff content and may ignore a declared type unless nosniff is set. Application/octet-stream is the safe default for unknown binary data. Type and subtype are case-insensitive, parameter values may not be. Multipart boundaries must not appear inside any part body.

## Example run

```
[OK] revez type=1 parameters like charset are part of the media type and chang
[WARN] revez type=2 file extensions map to types differently across operating sy
[FIXABLE] revez type=3 browsers sniff content and may ignore a declared type unless
[OK] revez type=4 application/octet-stream is the safe default for unknown bin
[FIXABLE] revez type=5 type and subtype are case-insensitive, parameter values may 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
