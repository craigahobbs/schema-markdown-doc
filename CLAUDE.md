# CLAUDE.md

Notes for coding agents working in this repository.

## Overview

schema-markdown-doc generates documentation for
[Schema Markdown](https://github.com/craigahobbs/schema-markdown-js) schemas. The repository has two
independent parts:

- **The JavaScript (ESM) library**, published to npm (`lib/` only). The entire implementation is one file,
  `lib/schemaMarkdownDoc.js`, with one test file, `test/testSchemaMarkdownDoc.js`.
- **The Schema Markdown Documentation Viewer**, a BareScript application that runs in MarkdownUp, in
  `static/doc/` (`app.bare`, its `index.html`, and its unit tests in `static/doc/test/`).
  `static/extra/index.html` is the application stub that the README tells users to download. `static/` is
  published with the API documentation (GitHub Pages), not with the npm package.

The viewer does not use the JavaScript library — it renders with `schemaDocMarkdown` from BareScript's
`schemaDoc.bare` include. Each part has its own function named `schemaMarkdownDoc`, with different arguments.

## javascript-build

This is a [javascript-build](https://github.com/craigahobbs/javascript-build#readme) package. Read the javascript-build skill before running tests, lint, or coverage, changing the Makefile, adding or upgrading a dependency, optimizing or simplifying code, or preparing a release: [`../javascript-build/SKILL.md`](../javascript-build/SKILL.md) if that file exists, otherwise [https://raw.githubusercontent.com/craigahobbs/javascript-build/main/SKILL.md](https://raw.githubusercontent.com/craigahobbs/javascript-build/main/SKILL.md).

Local Makefile overrides:

- `doc` — also copies `static/*` into `build/doc/`
- `test-doc` — the viewer's gate, a prerequisite of `commit`: `npx bare -x` on `static/doc/*.bare` and
  `static/doc/test/test*.bare`, `npx bare -s` on `static/doc/test/runTests.bare`, then `npx bare -d` runs
  `static/doc/test/runTests.bare` (`TEST=<name>` runs one BareScript test)

## Responsible Maintenance

This project follows [Responsible Maintenance](https://craigahobbs.github.io/responsible-maintenance/):
100% unit test coverage, minimal total dependencies, pedantic static analysis, and no unused code. The
javascript-build skill says how each is carried out here. After a meaningful code change, run its
profile-guided optimization loop and then its simplification loop.

## Dependencies

- `markdown-model` (`~2.4`) — the only runtime dependency. Documentation strings are Markdown, rendered with
  its `parseMarkdown` and `markdownElements`; `options.markdownOptions` is passed through to
  `markdownElements`.
- `schema-markdown` — the library imports `schema-markdown/lib/schema.js`, but `package.json` does not list
  it; it is installed as a dependency of `markdown-model`.
- Development: `bare-script` (the `bare` CLI that `test-doc` runs), `element-model` (`validateElements` in
  the tests), and javascript-build's `c8`, `jsdoc`, and `simple-esm-lint`.

## The library

`schemaMarkdownDoc(types, typeName, options = null)` returns the
[element model](https://github.com/craigahobbs/element-model#readme) of a user type's documentation. It is
the only export. It throws `Error` (`Unknown type '<name>'`) for a type that is not in `types`; it does not
otherwise validate the type model.

- The result is `[the type's elements, the "Referenced Types" section or null]`. Referenced types are sorted
  by name and exclude the type itself and, for an action, its path, query, input, output, and errors types
  (those are sections of the action).
- Every type heading has the id `type_<TypeName>`, and type links are `#type_<TypeName>`. With
  `options.params` they become `<params>&type_<TypeName>`.
- An action's error codes always include `UnexpectedError` (added to a copy of the action's error enum, or
  to a new `<ActionName>_errors` enum). `options.actionURLs` overrides the action's `urls`, and
  `options.actionCustom` omits the Output Parameters and Error Codes sections.
- Table columns that would be empty for every row (Attributes, Description) are omitted.

## Tests and docs

`test/testSchemaMarkdownDoc.js` tests call `validateTypeModel(types)` on a valid input type model, wrap the
result in `validateElements(...)`, and `assert.deepEqual` the whole element model — a change to the output
changes these literals. The tests never render, so the Makefile does not set `USE_JSDOM`.

The viewer's tests are `static/doc/test/testApp.bare`, run by `static/doc/test/runTests.bare`, whose
`unittestReport` requires 100% coverage (`static/doc/test/index.html` runs them in the browser). Each test
mocks with `unittestMockAll` (the schema is a `systemFetch` mock) and asserts the full mock call log. Before
writing or modifying `.bare` files or `markdown-script` code blocks, read the bare-script skill.

The JSDoc comments in `lib/schemaMarkdownDoc.js` plus `README.md` are the published API docs — update them
with behavior changes. The README's viewer instructions depend on the published paths `extra/index.html`
and `doc/app.bare`, and the JSDoc links to `doc/` (the viewer with no URL shows the Schema Markdown type
model) — don't rename or move the files under `static/`.
