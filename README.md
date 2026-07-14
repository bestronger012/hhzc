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

