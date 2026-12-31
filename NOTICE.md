# NOTICE

`ssh_config` (`Blood-Libs/ssh-config`) is an independent, clean-room pure Blood
implementation of the OpenSSH `ssh_config(5)` client configuration format: zero-allocation
line/directive scanner, non-backtracking wildcard & negation pattern matcher, strict
first-match-wins query engine, OpenSSH `%`-token expander, zero-allocation streaming query,
and canonical `~/.ssh/config` writer.

## Upstream Reference Studied

- **Project:** `veeso/ssh2-config` (crate `ssh2-config` `0.10.0`)
  - **Repository:** <https://github.com/veeso/ssh2-config>
  - **Commit SHA studied:** `b38f02921fe5e4744f1c56f4afffa5ef4e8adb7b` (`0.10.0`)
  - **Original Author:** Christian Visintin (`<christian.visintin@veeso.dev>`) and contributors
  - **Original License:** MIT License (`Copyright (c) 2021-2025 Christian Visintin`)

## Specifications Implemented

- **OpenSSH `ssh_config(5)` (`readconf.c` tag `V_10_6_P2`):**
  - Lexical syntax: blank lines, `#` comments (full-line and quote-aware inline), `key value`,
    `key=value`, `key = value`, double-quoted `"..."` arguments with `\"` / `\\` / `\'` escapes,
    and case-insensitive directive keywords & aliases.
  - Pattern matching: `*` (0+ chars), `?` (1 char/byte), whitespace and comma-separated lists,
    `!pattern` negation, `Host *` catch-all, and 1022-byte subpattern limit for `Match` lists.
  - Parameter resolution: global pre-`Host` directives, strict top-down `first-match-wins`
    precedence for scalar and algorithm options, order-preserving accumulation for
    `IdentityFile`, `CertificateFile`, `LocalForward`, `RemoteForward`, `DynamicForward`,
    `SendEnv` (with `-pattern` removal), and `SetEnv`, plus OpenSSH `V_10_6_P2` default
    algorithm sets and `+` / `-` / `^` modifiers.
  - `Match` criteria (`all`, `host`, `originalhost`, `user`, `localuser`, `canonical`, `final`
    two-pass evaluation) and OpenSSH `TOKENS` expansion (`%%`, `%h`, `%n`, `%p`, `%r`, `%u`,
    `%d`, `%l`, `%L`).

This repository contains no code copied verbatim from any upstream Rust crate; all Blood
source files are original implementations written in Blood `v0.0.26` and licensed under the
MIT License (see `LICENSE`).
