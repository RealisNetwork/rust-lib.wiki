## Create clean reusable code
Realis projects use tools to automatically refactor and optimize code, and optimize dependencies.

### FMT

[FMT](https://github.com/rust-lang/rustfmt#readme) - A tool for formatting Rust code according to style guidelines.

All setting in `.rustfmt.toml`

Each project contains a Makefile with `fmt` command so you can do `make fmt`.

If you need to format only one package use: `SKIP_WASM_BUILD=1 cargo +nightly fmt -p name_of_package`

### Clippy Lints

### UDEPS