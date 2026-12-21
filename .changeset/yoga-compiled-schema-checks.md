---
'@cosmneo/onion-lasagna-yoga': patch
---

**`compiledSchema` is checked against the fields at start-up.** `createOnionYoga`
now refuses a compiled schema that has a root field no handler serves (it was
served and returned `null`), a union with no metadata, or a missing or malformed
`unions` (the server started, then the first query of a union failed). The check
is one pass over the root fields and the types, so start-up stays as fast.
