# tree-sitter-move-aptos

[![CI](https://github.com/grammar-grove/tree-sitter-move-aptos/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-move-aptos/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for the Aptos dialect of [Move](https://aptos.dev/en/build/smart-contracts/book), maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

Forked from [aptos-labs/tree-sitter-move-on-aptos](https://github.com/aptos-labs/tree-sitter-move-on-aptos) and detached from its fork network. Upstream
changes are merged in by hand; the [polyrepo](https://github.com/grammar-grove/polyrepo) records the last synced commit.
The grammar is named `move_aptos`. The Sui dialect is [tree-sitter-move](https://github.com/grammar-grove/tree-sitter-move).

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Known limitations

- A very long chain of unclosed generics (`a<a<a<...`) takes quadratic time: whether `<` opens type arguments or
  compares is known only at the matching `>`, so both readings stay open.
- `return | x`, and a `for` with a non-block body whose trailing `spec` block is followed by neither `;` nor the
  closing `}`, leave `ERROR` or `MISSING` nodes. They occur only in compiler tests.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

The grammar is under [Apache-2.0](LICENSE-Apache-2.0), copyright Aptos Foundation. Our changes, and the comment
scanning adapted from tree-sitter-rust, are [MIT](LICENSE).
