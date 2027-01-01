# Hi, I'm liu-yanhwr

I audit open-source code and submit small, tested fixes for real bugs and developer-experience issues.

## Pull requests

| Project | Change | Status |
| --- | --- | --- |
| [piyusshhjangid/CollabSpace #140](https://github.com/piyusshhjangid/CollabSpace/pull/140) | Cache the GitHub star count in the TopBar with a 15-minute TTL and 403/429 backoff | Open |
| [study8677/amux #56](https://github.com/study8677/amux/pull/56) | Make `amux daemon start` idempotent on non-macOS platforms | Open |
| [decimal-labs/agentversion #8](https://github.com/decimal-labs/agentversion/pull/8) | Print the real `snapshot_id` when validating `dataset_snapshot` files | Landed |
| [decimal-labs/skillevaluation #8](https://github.com/decimal-labs/skillevaluation/pull/8) | Warn when `--runs` is clamped to the supported 1–10 range | Landed |
| [decimal-labs/decimalai-python #42](https://github.com/decimal-labs/decimalai-python/pull/42) | Add a `--version` flag to `decimalai skills pull` | Open |
| [ijaidev/gojent #182](https://github.com/ijaidev/gojent/pull/182) | Fail closed on undeclared/invalid Anthropic `ToolChoice` values | Open |
| [study8677/PDFSpilit #16](https://github.com/study8677/PDFSpilit/pull/16) | Preview output PDF count and final-page count for interval splits | Open |
| [auditscan-sh/mcpproof #19](https://github.com/auditscan-sh/mcpproof/pull/19) | Give fixture tests a 60s timeout instead of the 15s product default | Open |
| [jordanrburger/session-bridge #94](https://github.com/jordanrburger/session-bridge/pull/94) | Reject non-positive `--limit` values in `list_antigravity_sessions` | Open |
| [stackshy/cloudemu #2375](https://github.com/stackshy/cloudemu/pull/2375) | Allow `+` and `@` in OCI user names, matching real OCI rules | Merged |
| [jahnavi-s-it/Museum-of-Dead-Tech #6](https://github.com/jahnavi-s-it/Museum-of-Dead-Tech/pull/6) | Add ArrowLeft/ArrowRight keyboard navigation to the exhibit modal | Open |
| [esploro-group/carveout #137](https://github.com/esploro-group/carveout/pull/137) | Validate `--sign-out` against `--sign` and refuse overwriting inputs | Merged |
| [aryankahar31/runx #109](https://github.com/aryankahar31/runx/pull/109) | Document how scripts can read the runtime cache path as JSON | Open |
| [Raven-Scout/Scout #1302](https://github.com/Raven-Scout/Scout/pull/1302) | Refuse an empty search pattern in `scoutctl kb search` | Open |
| [Tejo0507/anyface #389](https://github.com/Tejo0507/anyface/pull/389) | Keep a leading line break in results and textareas | Merged |
| [puneet-chandna/Lattora #73](https://github.com/puneet-chandna/Lattora/pull/73) | Record `DISK_LOW` and clean up `runner.json.tmp` when final status cannot be saved | Open |
| [wuisabel-gif/MemWhale #1040](https://github.com/wuisabel-gif/MemWhale/pull/1040) | Report the 64 KiB input limit when `mw prompt` stops mid-character | Merged |
| [cmccomb/rust-automl #105](https://github.com/cmccomb/rust-automl/pull/105) | Preserve the last fitted preprocessor when a refit fails | Open |
| [cmccomb/rust-automl #106](https://github.com/cmccomb/rust-automl/pull/106) | Add a classification example that reloads class probabilities | Open |
| [seanpurvisai/demarly #95](https://github.com/seanpurvisai/demarly/pull/95) | Deliver replies to the intended open handoff in group threads | Superseded |
| [Tejo0507/anyface #432](https://github.com/Tejo0507/anyface/pull/432) | Show the command's own usage after an unknown option | Merged |
| [Tejo0507/anyface #433](https://github.com/Tejo0507/anyface/pull/433) | Keep a list default with an empty item in the web form | Merged |
| [kimgranlund/stemma #1363](https://github.com/kimgranlund/stemma/pull/1363) | Report `overlapsLeft` only for real overlaps | Open |
| [olo-labs/olo #895](https://github.com/olo-labs/olo/pull/895) | Document Python and JSON project detection in the CLI guide | Open |
| [cmccomb/human_regex #27](https://github.com/cmccomb/human_regex/pull/27) | Treat an empty alternatives list in `logical::or` as matching nothing | Open |
| [magoon-labs/gamelord #673](https://github.com/magoon-labs/gamelord/pull/673) | Keep Library settings buttons visible with a long ROM path | Open |
| [olo-labs/olo #896](https://github.com/olo-labs/olo/pull/896) | Correct starter-template license-header documentation | Open |
| [Tejo0507/anyface #442](https://github.com/Tejo0507/anyface/pull/442) | Suggest the closest command, option or choice after a CLI typo | Merged |
| [Tejo0507/anyface #451](https://github.com/Tejo0507/anyface/pull/451) | Suggest the closest function name when one isn't found | Merged |
| [olo-labs/olo #897](https://github.com/olo-labs/olo/pull/897) | Qualify premium-model troubleshooting advice | Open |
| [cmccomb/mocktave #21](https://github.com/cmccomb/mocktave/pull/21) | Split dense matrix entries on any whitespace | Open |
| [Tejo0507/anyface #459](https://github.com/Tejo0507/anyface/pull/459) | Exit quietly with status 130 on Ctrl+C | Merged |
| [olo-labs/olo #898](https://github.com/olo-labs/olo/pull/898) | Explain Git-hook prerequisites before the first docs commit | Open |
| [Tejo0507/anyface #475](https://github.com/Tejo0507/anyface/pull/475) | Give tools a `--version` option | Open |
| [25mohit/tv-info #31](https://github.com/25mohit/tv-info/pull/31) | Tie People filter preview to the latest typed name | Open |
| [ostrojs/http #50](https://github.com/ostrojs/http/pull/50) | Unit tests for Request input and Response helpers | Open |
| [Ibrahem-al/loadcap #269](https://github.com/Ibrahem-al/loadcap/pull/269) | Type the Maven wrapper's build in the VS Code extension | Open |

## What I work on

- TypeScript / React / Node.js reliability and accessibility
- Rust and Python CLI/tooling bugs
- Small, focused patches with tests and clear reproduction notes

## Audit notes

I keep a public contribution log in [github-audit-log](https://github.com/liu-yanhwr/github-audit-log) with the issue, root cause, verification commands, and PR for each change.

_Last updated: 2027-01-01_
