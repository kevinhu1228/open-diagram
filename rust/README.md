# open-diagram in Rust

This folder holds the Rust version of open-diagram: the `open-diagram` library crate, the `open-diagram` command and the `open-diagram-mcp` server. It reads the same JSON and Mermaid as the Python package and draws the same SVG, byte for byte. TJ Challstrom wrote it, first in [Orrae-Labs/open-diagram-rs](https://github.com/Orrae-Labs/open-diagram-rs).

How to install and use it: [docs/rust.md](../docs/rust.md).

## Build and test

Run these in this folder. They need Rust 1.100 or later; `rust-toolchain.toml` selects it for you.

```bash
cargo test --workspace --all-features --locked
cargo clippy --workspace --all-targets --all-features --locked -- -D warnings
cargo fmt --all --check
```

The tests draw every example and compare it, byte for byte, with the committed SVG in the root `docs/images/` folder. A change that alters a picture must change the Python package and this folder together. [AGENTS.md](AGENTS.md) lists the rules the Rust code keeps.

## License

The code is MIT, like the rest of the repository. The library crate also carries the licenses of the files bundled with it, so its license field is `MIT AND OFL-1.1 AND Apache-2.0 AND CC-BY-ND-2.0`: the Inter fonts are under the SIL Open Font License 1.1, the Google Cloud icons are Apache-2.0, and the AWS icons are CC BY-ND 2.0. The Azure icons also come with Microsoft's icon terms. [crates/open-diagram/templates/assets/README.md](crates/open-diagram/templates/assets/README.md) gives the source and terms of each icon set.
