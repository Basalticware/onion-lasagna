# @cosmneo/onion-lasagna-yoga

## 1.0.0-beta.8

### Patch Changes

- 0b89cd3: **`compiledSchema` is checked against the fields at start-up.** `createOnionYoga`
  now refuses a compiled schema that has a root field no handler serves (it was
  served and returned `null`), a union with no metadata, or a missing or malformed
  `unions` (the server started, then the first query of a union failed). The check
  is one pass over the root fields and the types, so start-up stays as fast.
  - @cosmneo/onion-lasagna@1.0.0-beta.8

## 1.0.0-beta.7

### Minor Changes

- 13813ee: **Faster start-up on a large schema.** `createOnionYoga` now attaches the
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

### Patch Changes

- @cosmneo/onion-lasagna@1.0.0-beta.7

## 1.0.0-beta.6

### Patch Changes

- Updated dependencies [36567c0]
  - @cosmneo/onion-lasagna@1.0.0-beta.6

## 1.0.0-beta.5

### Patch Changes

- Updated dependencies [49f11ea]
  - @cosmneo/onion-lasagna@1.0.0-beta.5

## 1.0.0-beta.4

### Patch Changes

- Updated dependencies [a922e76]
  - @cosmneo/onion-lasagna@1.0.0-beta.4

## 1.0.0-beta.3

### Patch Changes

- Updated dependencies [4f6bb6b]
  - @cosmneo/onion-lasagna@1.0.0-beta.3

## 1.0.0-beta.2

### Patch Changes

- @cosmneo/onion-lasagna@1.0.0-beta.2

## 1.0.0-beta.1

### Patch Changes

- Updated dependencies [f1b086c]
  - @cosmneo/onion-lasagna@1.0.0-beta.1

## 1.0.0-beta.0

### Patch Changes

- Updated dependencies [01b4e2e]
  - @cosmneo/onion-lasagna@1.0.0-beta.0
