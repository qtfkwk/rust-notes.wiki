# Create GitHub account

1. Go to <https://github.com>
2. Create an account

# Create repository

# Clone the repository

```bash
git clone git@github.com:username/repo.git
```

# Install Rust

See <https://rustup.rs>.

# Create a new Rust project

```bash
cd repo

# For a library crate
cargo init --lib

# For a binary crate
cargo init
```

If you don't know whether it'll be a library or binary crate, just pick one and don't worry too much... it's easy to [modify it later](#converting-crate-types) as needed.

# Library crate

The `cargo init --lib` command creates a couple files to get started with a library crate:

- `Cargo.toml`: Project metadata
- `src/lib.rs`: Source code file

The first thing you can do is take a look at the contents of these files in your favorite text editor.

Without modifying anything, you can run `cargo test` to compile it, run the default test, and prove that the code is working.

From here, you can add all the custom public and private constants, functions, structs, enums, methods, etc you want.
You can also add any 3rd party dependency crates from <https://crates.io> you want/need.

# Binary crate

The `cargo init` command creates a couple file to get started with a binary crate:

- `Cargo.toml`: Project metadata
- `src/main.rs`: Source code file (Basic "hello world" example)

The first thing you can do is take a look at the contents of these files in your favorite text editor.

Without modifying anything, you can run `cargo run` to compile it and then run it.

From here, you can add all the custom constants, functions, structs, enums, methods, etc you want.
You can also add any 3rd party dependency crates from <https://crates.io> you want/need.

# Converting crate types

## Binary to library

You made a binary crate that now has items that you want to reuse or make reusable.

1. Move all such items to `src/lib.rs`; keep your main function(s) in `src/main.rs` or `src/bin/whatever.rs`.
2. Ensure reusable items are appropriately made public.
   Your binary should use the items (`use cratename::...`) and should compile and run fine.
3. Add documentation, doctests, unit tests, and/or integration tests.
4. Consider adding a feature flag to make your binary optional OR splitting the `src/lib.rs` and tests over to a completely new library crate.

Now you have either a combination binary/library crate or separate binary and library crates.

## Library to binary crates

You made a library crate and now you want to use it for something.

1. Decide if you want it to be a combination library/binary crate or create a separate binary crate.
   Generally recommend a separate crate because it makes isolation easier.
2. For a combo crate, just create a `src/main.rs` or a `src/bin/whatever.rs`, add a main function and put your client code there.
   Consider adding a feature flag to make your binary optional.
3. For a separate binary crate, change to the parent directory and create a new binary crate adjacent to your library crate via `cd .. && cargo new binary-crate-name` (replace `binary-crate-name` with the actual name you want).
