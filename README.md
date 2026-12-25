# asdf-arinsal

An [asdf](https://asdf-vm.com) and [mise](https://mise.jdx.dev) plugin for
[Arinsal](https://github.com/arinsal-io/arinsal), an experimental drop-in
replacement for the Erlang Run-Time System (ERTS). The installation includes the
Erlang/OTP 29.1.1 libraries.

## Install

```sh
asdf plugin add arinsal https://github.com/arinsal-io/asdf-arinsal.git
asdf install arinsal latest
```

## Use

Put Arinsal in `.tool-versions` in place of Erlang:

```text
arinsal 29.1.1-2
elixir 1.20.4-otp-29
```

Arinsal provides `erl`, `erlc` and `escript`, so Erlang and Elixir tools use it
as is. To go back to ERTS, replace the `arinsal` line with `erlang 29.1.1`.

Each release has two builds. The default build is for servers. The `-wx` build
(for example `29.1.1-2-wx`) also includes wx and observer for desktop use; it needs
the wxWidgets libraries on Linux.

## Platforms

- Linux on x86-64
- Linux on arm64
- macOS on Apple Silicon

## GitHub API limits

The plugin reads the release list from the GitHub API. If you hit the API rate
limit, set `GITHUB_API_TOKEN` or `GITHUB_TOKEN`.
