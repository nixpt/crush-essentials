# crush-essentials

Meta-package (like Debian's build-essential): one capsule that names a set of libraries.
Members: the 16 libraries (all grant-free except log, which needs `io.print`): bytes, codec, csv, glob, graph, lexer, log, schema, semver, table, template, toml, kaal, diff, cron, config.

Its `capsule.toml` lists them as `[[dependencies]]` and its entry imports each, so
`crush-pkg check` here compiles all of them together (zero capabilities for essentials).

## Use

`crush-essentials` is a list of capsules that belong together. crush-pkg does not follow dependencies
of dependencies yet (see its MANIFEST.md), so a dependency on `crush-essentials` alone will not pull its
members in. Copy the members you want into your own `capsule.toml`:

```toml
[[dependencies]]
name = "bytes"
git  = "https://github.com/nixpt/bytes-crush"
tag  = "v0.1.0"

[[dependencies]]
name = "codec"
git  = "https://github.com/nixpt/codec-crush"
tag  = "v0.1.0"

[[dependencies]]
name = "csv"
git  = "https://github.com/nixpt/csv-crush"
tag  = "v0.1.0"

[[dependencies]]
name = "glob"
git  = "https://github.com/nixpt/glob-crush"
tag  = "v0.1.0"

[[dependencies]]
name = "graph"
git  = "https://github.com/nixpt/graph-crush"
tag  = "v0.1.0"

[[dependencies]]
name = "lexer"
git  = "https://github.com/nixpt/lexer-crush"
tag  = "v0.1.0"

[[dependencies]]
name = "log"
git  = "https://github.com/nixpt/log-crush"
tag  = "v0.1.0"

[[dependencies]]
name = "schema"
git  = "https://github.com/nixpt/schema-crush"
tag  = "v0.1.0"

[[dependencies]]
name = "semver"
git  = "https://github.com/nixpt/semver-crush"
tag  = "v0.1.0"

[[dependencies]]
name = "table"
git  = "https://github.com/nixpt/table-crush"
tag  = "v0.1.0"

[[dependencies]]
name = "template"
git  = "https://github.com/nixpt/template-crush"
tag  = "v0.1.0"

[[dependencies]]
name = "toml"
git  = "https://github.com/nixpt/toml-crush"
tag  = "v0.1.0"

[[dependencies]]
name = "kaal"
git  = "https://github.com/nixpt/kaal-crush"
tag  = "v0.1.0"

[[dependencies]]
name = "diff"
git  = "https://github.com/nixpt/diff-crush"
tag  = "v0.1.0"

[[dependencies]]
name = "cron"
git  = "https://github.com/nixpt/cron-crush"
tag  = "v0.1.0"

[[dependencies]]
name = "config"
git  = "https://github.com/nixpt/config-crush"
tag  = "v0.1.0"
```

then `import` each by name (`-` becomes `_`: `import crush_test`). Every member is also a
standalone capsule in the [capsules](https://github.com/nixpt/capsules) index.

## License

Licensed under either of [MIT](LICENSE-MIT) or [Apache License 2.0](LICENSE-APACHE) at
your option.
