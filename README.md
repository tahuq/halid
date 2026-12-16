# halid

Lint-style noscript stats checks for HTML pages, implemented in TypeScript with zero dependencies.

Noscript stats checks for HTML pages (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about noscript stats
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/halid/releases) and [wiki](https://github.com/tahuq/halid/wiki)

## The problem

What goes wrong in practice: browsers repair broken markup differently than strict parsers; and separately, heading levels are often skipped, which hurts navigation for screen readers.

## Quick start

```sh
npx halid sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- The lang attribute affects hyphenation and screen reader voice.
- Inline event handlers block a strict content security policy.
- A canonical link only helps when it points to a reachable page.

## Setup

```sh
npm install github:tahuq/halid
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N pages |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |

## Not supported

No automatic repair of broken pages; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Browsers repair broken markup differently than strict parsers. Heading levels are often skipped, which hurts navigation for screen readers. The lang attribute affects hyphenation and screen reader voice. Inline event handlers block a strict content security policy. A canonical link only helps when it points to a reachable page. Relative links resolve against the base element when one is present.

## Example run

```
[OK] halid page=1 browsers repair broken markup differently than strict parser
[WARN] halid page=2 heading levels are often skipped, which hurts navigation for
[FIXABLE] halid page=3 the lang attribute affects hyphenation and screen reader voi
[WARN] halid page=4 inline event handlers block a strict content security policy
[FIXABLE] halid page=5 a canonical link only helps when it points to a reachable pa
[FIXABLE] halid page=6 relative links resolve against the base element when one is 
[FIXABLE] halid page=7 browsers repair broken markup differently than strict parser
[OK] halid page=8 heading levels are often skipped, which hurts navigation for
[OK] halid page=9 the lang attribute affects hyphenation and screen reader voi
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
