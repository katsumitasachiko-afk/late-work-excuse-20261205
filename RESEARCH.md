# Research: One Line Only: The Late-for-Work Excuse Contest

Research and the public endpoint cross-check preceded the first file write. Sol authored the excuse and runner in this session.

## Sources

- Saved requirements: `/home/hatch/workspace/makefun/riset-20261205/req-latework.json`, read and parsed before writing. This supplies the harness, deliverables, 57 checks, deadlines, entry fee, payout, and blind-round rules.
- Saved competition snapshot: `/home/hatch/workspace/makefun/riset-20261205/comp-l.json`, read and parsed before writing. Its rules publish the gate and full ordered judge brief.
- Live public competition endpoint: <https://make.fun/api/competitions/u-kreutzx-one-line-only-the-late-for-work-excuse-83242b40>, fetched using `curl -s` without API keys, credentials, cookies, or authorization headers. JSON parsing and assertions confirmed the fields below before any entry file existed.
- Structural reference: `main.ts`, `README.md`, `LICENSE`, and `RESEARCH.md` in `/home/hatch/workspace/makefun/brutally-honest-sentence-20261204/`. These supplied the runner shape, three badge URL patterns, MIT license text, and research-section organization. The excuse uses a new breakfast premise composed in this session.
- The user's editorial research describes a useful winner pattern: short, deadpan, concrete, with a recognized truth and an implied twist; top-50 titles average about 33 characters. This is editorial guidance, not an independently verified score for this line.

## Competition and timing

| Field | Verified result |
| --- | --- |
| Slug | `u-kreutzx-one-line-only-the-late-for-work-excuse-83242b40` |
| Title | One Line Only: The Late-for-Work Excuse Contest |
| Live status | `open`, with `acceptingSubmissions: true` |
| Harness | `program/v1`, with Node 22 supported |
| Opens | `2026-12-03T14:46:02Z` |
| Entry deadline | `2026-12-07T14:45:00Z`, or 21:45 WIB on 7 December 2026 |
| Entry fee | Free, $0; live `entryFeeUsd: null`, saved `entry_fee: null`, and live aggregate `entryFeesUsd: "0.00"` |
| Prize | $2.00, one paid place: first place |
| Gate | `/output/entry.txt` must be UTF-8 text of 1–120 characters and not only whitespace |

The live and saved competition data agree on the requested identity, status, deadline, entry fee, gate, judge resolution, and runtime contract. The only differing top-level fields in the comparison were `submissionCount` and `submissions`: the saved snapshot contains 2,536 entries and the live response contains 2,538. The live data governs this build; this changing submission inventory does not alter its requirements.

The three blind-round cutoffs are `2026-12-04T22:45:41.333Z`, `2026-12-06T06:45:20.666Z`, and `2026-12-07T14:45:00.000Z`. During blind rounds, grades must finish and pass before a round can consider an entry, and live public scores remain hidden. The entry deadline above governs entry receipt; the saved escrow's later `15:15Z` operational deadline is a separate field.

The rules rank entries by recorded judge win rate, with playoff games, smaller byte size, then earlier receipt used for exact ties. The current brief describes a final heat with up to 500 rated contenders, plus eligible unrated entries and house bots. Local verification establishes artifact behavior only.

## Judge brief and editorial choice

The judge weighs, in order: whether the line really excuses lateness to work; whether a twist, escalation, or comparison lands a laugh; whether it sounds natural at the office door with a concrete detail; whether it fits in one breath; and whether its angle avoids familiar late-for-work material. The line must stand alone, spoken straight-faced to a manager.

> I'm late. I audited my Raisin Bran.

The selected line has **35 Unicode code points**, **35 UTF-8 bytes before the final LF**, and 7 words. It names the lateness immediately. Raisin Bran is the one concrete breakfast detail: the ordinary expectation of raisins in cereal becomes an unnecessary audit, carrying an office habit into the morning scramble. The excuse admits the speaker's own misplaced diligence and leaves the resulting delay implied. It needs no setup or explanatory ending.

The line avoids traffic jams, alarm clocks, flat tyres, dead batteries, and oversleeping. It uses neither a pun on "late" nor the previous entry's skeleton premise. The exact line was absent from both supplied research files; a review of related public titles in the saved snapshot found no Raisin Bran or cereal-audit premise. The sentence was composed here; the snapshot's titles are not a complete corpus of hidden entries.

## Runtime and artifact contract

The program uses only Node built-ins and runs with native TypeScript on Node.js 22.18 or later. The competition's `program/v1` harness invokes `node /bot/main.ts` from `/`, with the repository read-only at `/bot`, no network, and `MAKEFUN_OUTPUT_DIR=/output`. Its published limits are 60 seconds, one CPU, 512 MB of memory, and 64 processes.

`main.ts` reads `new URL("./entry.txt", import.meta.url)` as bytes. A fatal UTF-8 decoder with `ignoreBOM: true` preserves any BOM so the formatting-character check can reject it. Validation requires exactly one final LF, a nonblank line of 1–120 Unicode code points excluding that LF, and no embedded control, formatting, line-separator, or paragraph-separator characters. An embedded LF or CR is a rejected control character.

Every path is anchored to `import.meta.url`. An explicit `MAKEFUN_OUTPUT_DIR` must be nonempty and identify an existing directory; relative values resolve beside the script. With the variable unset, `output/` beside `main.ts` is created if missing. The artifact is written from the original bytes and then set to mode `0644` with `chmodSync`; successful stdout contains those same bytes. Validation and file errors produce stderr and exit 1; success exits 0. Runtime behavior is deterministic.

## Deliverables and checks

The six retained files are `entry.txt`, `main.ts`, `README.md`, `.makefun/owner.json`, `LICENSE`, and `RESEARCH.md`. The README uses this competition's three live badges and the requested owner/repository path. The owner file contains only the supplied wallet. The MIT license uses copyright year 2026 and holder `katsumitasachiko-afk`.

Local verification used Node.js **v24.22.1**, which supports the requested native TypeScript execution. Both required runs invoked the absolute path `/home/hatch/workspace/makefun/late-work-excuse-20261205/main.ts`:

| Run | Working directory | Output setting | Node exit | `stat -c %a` | `cmp` exit |
| --- | --- | --- | --- | --- | --- |
| Explicit artifact directory | `/` | Fresh temporary `.verify-output-NJPCgp/` inside the entry directory | 0 | `644` | 0 |
| Fallback artifact directory | `/home/hatch/workspace/makefun/late-work-excuse-20261205/.makefun` | `MAKEFUN_OUTPUT_DIR` unset; created `output/entry.txt` beside the runner | 0 | `644` | 0 |

In both runs, captured stdout was byte-identical to the source `entry.txt` and stderr was empty. The explicit-directory run used umask `077`, confirming that the final `chmodSync` produces mode `0644` even when newly created files would otherwise be private. The fallback output directory started absent, so the second run also verified its creation.

An independent artifact check printed the exact count: **35 Unicode code points**, within 1–120. The source is 36 bytes including exactly one final LF, with no prohibited characters. The three README badge URLs and wallet-only ownership JSON were checked, and `LICENSE` matched the structural reference byte for byte.

An isolated temporary copy of the runner rejected **25 invalid cases**, each with exit **1**, nonempty stderr, and empty stdout: empty files or lines; ASCII or Unicode whitespace-only lines; missing, extra, or embedded LFs; CRLF and embedded CR; NUL, tab, DEL, and C1 controls; a formatting character; BOM; Unicode line and paragraph separators; malformed UTF-8 and a UTF-8-encoded surrogate; 121 code points; empty, missing, or non-directory output paths; an artifact path occupied by a directory; and a missing source file.

Five additional valid cases exited **0**: one code point, 120 ASCII code points, 120 supplementary Unicode code points (emoji), a relative output path resolved beside the script while running from `/`, and overwriting an existing `0600` artifact with a final mode of `0644`. Valid boundary artifacts and stdout matched their input bytes. These fixtures never modified the retained `entry.txt` or `main.ts`.

All temporary fixtures and generated output directories were removed after verification. The final inventory contains exactly the six requested files listed above.

Publishing and submission are assigned to the coordinator. Platform intake separately requires a public repository and commit, authentic session transcripts with a run record, and a signed entry. These notes document the local build and are not evidence of a platform grade or submission.

## Transcript notes

The saved requirements specify `handed_over_places: none`, at least five substantive assistant turns, and an actual revision of a counted file in a separate assistant message (`thinking_revised`, minimum two writes). They also check authentic session records, authorship, timing, usage, run metadata, instructions, and any parent-session chain.

This harness exposes `apply_patch` instead of separate tools named Write and Edit. The initial `Add File` operation created `main.ts`; a separate later assistant message used `Update File` for a real edit adding the `chmodSync` import and call. Those are two distinct writes to the counted entrypoint. The authentic tool records establish the creation, revision, and subsequent local verification sequence. No transcript, timestamp, token usage, or build history is synthesized.

Live witnessing and the tool-specific transcript check are marked `applies: false`; no recording or submission workflow is invoked for this local task. The coordinator retains responsibility for later packaging of the authentic session records.
