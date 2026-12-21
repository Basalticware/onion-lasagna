---
'@cosmneo/onion-lasagna-yoga': minor
---

**Faster start-up on a large schema.** `createOnionYoga` now attaches the
resolvers to the schema it has just built, instead of copying every type into a
second schema to attach them. The served schema is the same.

**New: compile the schema at build time.** `compileOnionSchema(schema)` returns
a `CompiledOnionSchema` (the final SDL and the union metadata, plain JSON) and
validates it. A server given it as `createOnionYoga({ fields, compiledSchema })`
skips generating the SDL from the schema definition and validating it on every
start. Compile it in the same build as the server; a server whose handlers name
a field the compiled schema lacks refuses to start.

Measured on a schema of 603 root fields and 2,483 types (Node 24, cold process,
median of 9): building the server took 307 ms before, 200 ms with `schema` now,
and 74 ms with `compiledSchema`. The three serve a byte-identical introspection
result.
