# hobof

hobof is a small TypeScript tool for skew trace on cron schedules: it reads input, reports what it finds, and exits with a clear status code.

hobof: compact cron utility for skew trace (typescript)


## Links

- [Releases](https://github.com/fehoz/pivav/releases) and [wiki](https://github.com/fehoz/pivav/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: daylight-saving transitions can skip or repeat a scheduled hour, and quiet hours spanning midnight need wrap-around logic.

## Install

```sh
npm install github:fehoz/pivav
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx hobof input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N expressions |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |

## Edge cases it handles

- @reboot and other macros are not portable across schedulers.
- Time zones must be explicit or the host clock decides.
- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my cron schedules?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Daylight-saving transitions can skip or repeat a scheduled hour. Quiet hours spanning midnight need wrap-around logic. @reboot and other macros are not portable across schedulers. Time zones must be explicit or the host clock decides. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Some implementations accept seconds as a sixth field and others reject it.

## Example report

```
hobof: expression 1: fix - daylight-saving transitions can skip or repeat a scheduled h
hobof: expression 2: warn - quiet hours spanning midnight need wrap-around logic
hobof: expression 3: ok - @reboot and other macros are not portable across schedulers
hobof: expression 4: fix - time zones must be explicit or the host clock decides
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
