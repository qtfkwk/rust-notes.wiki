# About

There are two primary types of Rust projects (crates): library and binary.

## Library

A library crate provides one or more public items (constants, functions, structs, enums, methods, ...) that are reusable for some purpose.
The library's API documentation, typically hosted at <https://docs.rs> for public crates, should describe how to use these items.
The library may/should have various tests:

- Unit tests
    - Internal sanity tests that run in same scope as the library and can access all private items
    - Usually contained in a `mod test` in `src/*.rs` or in a `src/tests.rs` or `src/tests/../*.rs` included via `#[cfg(test)]\nmod tests;` in `src/lib.rs`
- Integration tests
    - External usage tests that run in their own scope and access the crate's public items
    - Usually found in a `tests` directory adjacent to `src`
- Doctests
    - Same scope/access as Integration tests, but show in documentation as examples

A library crate may also contain zero or more binaries, that use the library directly (via external access), but it is recommended to put binaries in separate crates or at the very least behind feature flags, so downstream library users don't compile binaries unnecessarily.

## Binary

The simplest binary crate is a command line utility, but it could also provide a graphical user interface, or be compiled to a web assembly module that runs in a browser or WASM runtime.
Binaries may also provide networking client and/or server functionality, access to files, operating system, etc.