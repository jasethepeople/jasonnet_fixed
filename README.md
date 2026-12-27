# JasonNet (fixed)

A Rust workspace of three communications libraries — comms, radio, and voice cores — built with both Cargo and Bazel, with a Nix flake for the development environment.

## What's inside

- `jasoncomms-core/` — core communications library.
- `jasonradio-core/` — radio layer library.
- `jasonvoice-core/` — voice layer library.
- Each crate carries both a `Cargo.toml` and a `BUILD.bazel`.
- `WORKSPACE`, `BUILD.bazel` — Bazel workspace; `flake.nix` — Nix dev shell; `rust-toolchain.toml` — pinned toolchain.

## Tech

Rust, Bazel, Nix.

## Run

```sh
cargo build        # or: bazel build //...
```

## Status

The "fixed" revision of the JasonNet workspace.
