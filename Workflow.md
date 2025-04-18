# Create GitHub account

1. Go to <https://github.com>
2. Create an account

# Create repository

1. Go to <https://github.com/new>
2. Enter a repository name
3. Click `Create repository`

# Clone the repository

```bash
git clone git@github.com:username/repo.git
```

# Install Rust

1. Go to <https://rustup.rs>
2. Run the appropriate command or installer for your operating system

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

## Library to binary

You made a library crate and now you want to use it for something.

1. Decide if you want it to be a combination library/binary crate or create a separate binary crate.
   Generally recommend a separate crate because it makes isolation easier.
2. For a combo crate, just create a `src/main.rs` or a `src/bin/whatever.rs`, add a main function and put your client code there.
   Consider adding a feature flag to make your binary optional.
3. For a separate binary crate, change to the parent directory and create a new binary crate adjacent to your library crate via `cd .. && cargo new binary-crate-name` (replace `binary-crate-name` with the actual name you want).

# Iterate

1. Write a test, any test.
   It can be a doctest, integration test, unit test, ... hell, even just write some client code.
   Don't worry that the code you're calling doesn't even exist yet.
2. Run it via either `cargo test` (or `cargo run`).
   Yes it's going to fail.
   The compiler tells you it can't compile because the function or whatever doesn't exist yet.
3. Cool, now go write the most minimal bit of code you can write to make it compile and pass the test (or run correctly).
4. Rinse, wash, repeat.
5. Once the code is at a particular point (tests pass, at a release point, etc), add the changes via `git add` and commit via `git commit`.
   Consider using another branch if you're just experimenting or working locally.
   You can always edit your commits later via `git rebase` before you push.
6. If you're [publishing](#ready-to-publish), be sure to update your crate's version in `Cargo.toml` according to [semantic versioning](https://semver.org/).

# Other checks and tests

## cargo clippy

This is a built-in linter that gives recommendations for your code that aren't preventing compilation, but are probably good ideas.
Run it via `cargo clippy`.

## cargo audit

Run `cargo audit` (requires installing via `cargo install cargo-audit`) once it a while, especially after adding/updating dependencies.
It checks if your dependencies have known potential or actual security issues.
If so, it provides links to pages where the issue is discussed and usually provides suggestions, like be sure to use it in a certain way, or use a more up-to-date version, or use a different better newer crate.

## cargo outdated

Run `cargo outdated` (requires installing via `cargo install cargo-outdated`) once in a while, especially before releasing a new version of your crate.
It check if your dependencies are up-to-date.
If you're about to release a new version, chances are you want to not depend on older versions of upstream crates unless you have a good reason.
If it reports any outdated crates, run `cargo update` to update them.
Also consider installing `cargo-edit` and running `cargo upgrade` or `cargo update -i` to update top-level dependencies.
If this breaks your crate (i.e. it fails to compile), it is likely that the update had a breaking change and you should update your code accordingly.

# Use your editor well

- Use rust-analyzer / LSP to provide IDE-like feedback in the editor
- Use rustfmt to automatically format your code on save according to the default standard (or custom standard in `rustfmt.toml`)

Recommend [Helix Editor](https://helix-editor.com) if you like terminal-mode editors like Vi, Vim, Neovim; otherwise [Visual Studio Code](https://code.visualstudio.com/) also works fairly well.

# Commit to git repository

```bash
git add .
git commit -m 'Commit message'
```

# Ready to publish

If you want to share your crate, whether a library, binary, or combination... head over to <https://crates.io>, log in via your GitHub account, create a token, run `cargo login`, paste the token, and then run `cargo publish`.

# Push to GitHub

```bash
git push
```

# Versioning

The default initial version is `0.1.0`, which means major version `0`, minor version `1`, patch version `0`.

Going forward, in summary:

> Given a version number MAJOR.MINOR.PATCH, increment the:
>
> 1. MAJOR version when you *make incompatible API changes*
> 2. MINOR version when you *add functionality in a backward compatible manner*
> 3. PATCH version when you *make backward compatible bug fixes*

See <https://semver.org> for more information.

# Changelog

Recommend keeping a log of changes in a `CHANGELOG.md` file with the following format:

```md
# Changelog

* 0.1.0 (YYYY-MM-DD): Initial release
    * 0.1.1 (YYYY-MM-DD): Fix bug #1
* 0.2.0 (YYYY-MM-DD): Add feature #2
* 1.0.0 (YYYY-MM-DD): Release version 1.0
    * 1.1.0 (YYYY-MM-DD): Add feature #3
        * 1.1.1 (YYYY-MM-DD): Fix bug #4
```