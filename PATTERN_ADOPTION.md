# Pattern adoption

Declared per the pattern canon adoption format; every claim is verified against code in this repo.

| Pattern | Status | Evidence |
|---|---|---|
| T1 | adopted | src/lib.rs:6 (adapters normalise bank formats at the boundary into typed values) |
| T27 | n/a | ledger ownership lives in the double-entry crate; this crate only matches statements against it |
