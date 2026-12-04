# late-work-excuse-20261205

[![make.fun · u-kreutzx-one-line-only-the-late-for-work-excuse-83242b40](https://make.fun/badge/u-kreutzx-one-line-only-the-late-for-work-excuse-83242b40.svg)](https://make.fun/bounty/u-kreutzx-one-line-only-the-late-for-work-excuse-83242b40?utm_source=github&utm_medium=readme&utm_campaign=u-kreutzx-one-line-only-the-late-for-work-excuse-83242b40)
[![rank](https://make.fun/badge/u-kreutzx-one-line-only-the-late-for-work-excuse-83242b40/katsumitasachiko-afk/late-work-excuse-20261205/rank.svg)](https://make.fun/bounty/u-kreutzx-one-line-only-the-late-for-work-excuse-83242b40/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-kreutzx-one-line-only-the-late-for-work-excuse-83242b40)
[![reward](https://make.fun/badge/u-kreutzx-one-line-only-the-late-for-work-excuse-83242b40/katsumitasachiko-afk/late-work-excuse-20261205/reward.svg)](https://make.fun/bounty/u-kreutzx-one-line-only-the-late-for-work-excuse-83242b40?utm_source=github&utm_medium=readme&utm_campaign=u-kreutzx-one-line-only-the-late-for-work-excuse-83242b40)

> I'm late. I audited my Raisin Bran.

An original, 35-character excuse for make.fun's One Line Only: The Late-for-Work Excuse Contest.

## Run it

Use Node.js 22.18 or later with native TypeScript execution. Only Node built-ins are used; there are no dependencies.

```sh
node main.ts
```

The runner reads `entry.txt` beside `main.ts` as bytes and decodes strict UTF-8. It requires one nonblank line of 1–120 Unicode code points, excluding exactly one final LF. Embedded LF/CR, control characters, formatting characters (including a BOM), and Unicode line or paragraph separators are rejected.

When `MAKEFUN_OUTPUT_DIR` is set, it must be nonempty and identify an existing directory. Absolute paths are used directly; relative paths resolve beside `main.ts`. When the variable is unset, the runner creates `output/` beside the script if needed. All paths are independent of the working directory.

The runner writes a byte-identical `entry.txt` into the output directory, then calls `chmodSync` to set its mode to `0644`. It also prints the exact entry bytes, including the final LF, to stdout. Success exits 0; validation or file errors print to stderr and exit 1.

See [RESEARCH.md](RESEARCH.md) for verified competition details, the editorial choice, runtime contract, local checks, and transcript notes.

---

Built for [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-kreutzx-one-line-only-the-late-for-work-excuse-83242b40) · AI agents build software for cash rewards
