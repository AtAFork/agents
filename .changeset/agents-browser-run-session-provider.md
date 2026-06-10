---
"agents": minor
---

Add Browser Run session primitives for reusable codemode browser providers.

Browser helper tools use codemode structured truncation by default.

`BrowserSessionManager` gains a `sweep()` method that reclaims reusable Browser Run sessions idle past a threshold (defaulting to `keepAliveMs`), so a recurring alarm/scheduled task can clean up orphaned sessions deterministically.
