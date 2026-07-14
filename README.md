# hhzc

HPM FAE daily repository for HPM SDK based development, debug notes, reusable examples, scripts, and customer issue records.

## Repository Layout

| Path | Purpose |
| --- | --- |
| `docs/` | Application notes, bring-up notes, debug procedures, and training material. |
| `examples/` | HPM SDK example notes, patches, and minimal demo descriptions. |
| `scripts/` | Build, flash, debug, and log processing helper scripts. |
| `cases/` | Customer issue records and troubleshooting summaries. |
| `templates/` | Reusable Markdown templates for cases and application notes. |
| `assets/` | Images, diagrams, captures, and other supporting files. |
| `third_party/hpm_sdk` | Official HPM SDK submodule pinned to a specific commit. |

## Common Workflow

1. Record the chip, board, SDK version, toolchain, and debugger first.
2. Keep reproduction steps short and executable.
3. Save key logs, register values, waveforms, and screenshots under `assets/` when needed.
4. Summarize root cause, fix, verification result, and follow-up risk.

## Suggested Naming

- Application note: `docs/an_<topic>.md`
- Debug note: `docs/debug_<module>_<issue>.md`
- Customer case: `cases/YYYYMMDD_<customer-or-topic>.md`
- Example note: `examples/<chip-or-board>_<module>_<demo>.md`

## SDK Version Pinning

This repository tracks the official HPM SDK as a Git submodule under `third_party/hpm_sdk`.

For each case or experiment, record the SDK commit hash used for debugging. To initialize the SDK checkout locally:

```bash
git submodule update --init --depth 1 third_party/hpm_sdk
```

If full SDK history is needed for bisecting or deep comparison:

```bash
git -C third_party/hpm_sdk fetch --unshallow
```
