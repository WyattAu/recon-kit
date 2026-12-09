# AGENTS.md — recon-kit

<!-- gen-agents-md v1 managed: begin (regenerate with scripts/gen-agents-md.py) -->
Generated 2026-12-09 from engineering-standards/estate.yml.

**What this is**: Bank statement types and a matching engine for reconciling statements against a ledger. No format parsing (OFX/CAMT adapters are separate), no tolerance (exact integer comparison only), no silent auto-matching (ambiguity is surfaced, never resolved). Direction is a value, not a sign — OFX's signed amounts normalise at the boundary. The balance identity is the import check that catches a truncated import. Published 2026-10-07 with a double-entry month-close suite.

| Registry | |
|---|---|
| area | money |
| status | core |
| crates.io | `recon-kit` |
| site | https://recon-kit.wyattau.com/ |
| docs tier | k |

**Canon**: validation ladder and invariants live in engineering-standards/
AGENTS.md; fleet rules in ~/.config/opencode/instructions/; key pattern
in the estate-keys skill. Dogfood before writing: `gh search code --owner WyattAu`.
<!-- gen-agents-md v1 managed: end -->

<!-- hand-authored: preserved on regeneration -->
## Hard rules

- (repo-specific rules; what would break if an agent ignored them?)

## Known traps

- (lessons that cost real debugging time)
<!-- end hand-authored -->
