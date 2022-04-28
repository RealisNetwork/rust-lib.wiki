## Create clean reusable code
Realis projects use tools to automatically refactor and optimize code, and optimize dependencies.

### FMT

[FMT](https://github.com/rust-lang/rustfmt#readme) - A tool for formatting Rust code according to style guidelines.

All setting in `.rustfmt.toml`

Each project contains a Makefile with `fmt` command so you can do `make fmt`.

If you need to format only one package use: `SKIP_WASM_BUILD=1 cargo +nightly fmt -p name_of_package`

### Clippy Lints

[Clippy](https://github.com/rust-lang/rust-clippy#readme) - lint, or a linter, is a static code analysis tool used to flag programming errors, bugs, stylistic errors and suspicious constructs.

Each project contains a Makefile with `lint` command so you can do `make lint`.

### UDEPS

[Udeps](https://crates.io/crates/cargo-udeps) - Find unused dependencies in Cargo.toml.

Each project contains a Makefile with `udeps` command so you can do `make udeps`.
