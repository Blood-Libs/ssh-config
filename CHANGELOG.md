# Changelog

All notable changes to `ssh_config` (`Blood-Libs/ssh-config`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Core Spans, Errors & Helpers (`error.blood`):**
  - Compact `@derive(Copy, Eq, Show)` `Range`, `ParseRule` (`strict()`, `allow_unknown_fields()`),
    and `SshConfigError` (exact line/offset diagnostics with zero heap allocations).
  - Zero-allocation ASCII/UTF-8 helpers, C-style integer parser, and OpenSSH `convtime()`
    parser (`parse_openssh_time_secs`, supporting `s`/`m`/`h`/`d`/`w` compound durations and
    `i32::MAX` saturation cap).
- **Zero-Allocation Directive Scanner (`lexer.blood`):**
  - `@derive(Copy)` `SshConfigLineIter` and `ArgIter` over `[u8]` (`@budget(max_heap_allocs: 0)`
    proven): handles UTF-8 BOM, CRLF/LF, blank lines, quote-aware `#` comment stripping,
    `key value` / `key=value` / `key = value` separators, `"..."` quoting with `\"` / `\\` / `\'`
    escapes, retry-safe `next_into` rollback on `BufferTooSmall`, and `single_arg_clean_range`
    fast path.
- **OpenSSH Pattern Matcher (`pattern.blood`):**
  - Non-recursive, single-star two-pointer wildcard engine (`pattern_matches`,
    `pattern_matches_ignore_case`, `pattern_matches_bytes`, `match_pattern_list`,
    `host_patterns_match_bytes`) with O(1) `*` catch-all and first/last-byte literal anchor
    fast paths, `!pattern` negation, 1022-byte OpenSSH subpattern limit, immune to exponential
    backtracking, and proven 0 heap allocations (`@budget(max_heap_allocs: 0)`).
- **Complete `ssh_config(5)` Model & Parser (`types.blood`, `parser.blood`):**
  - Full OpenSSH `readconf.c` (`V_10_6_P2`) directive table, aliases (`KeepAlive`,
    `IdentityFile2`, `PubkeyAcceptedKeyTypes`, `HostbasedKeyTypes`,
    `ChallengeResponseAuthentication`, `DSAAuthentication`, `SmartcardDevice`, etc.), typed
    multistate enums (`StrictHostKeyChecking`, `TcpKeepAlive`, `ForwardAgent`, `AddKeysToAgent`,
    `ControlMaster`, `ControlPersist`, `PubkeyAuthentication`, `RequestTty`, `AddressFamily`,
    `LogLevel`, `LogFacility`, `FingerprintHash`, `Tunnel`, `SessionType`, `YesNoAsk`,
    `WarnWeakCrypto`, `IpQos`), forwarding endpoints (`LocalForward`, `RemoteForward`,
    `DynamicForward`), `Algorithms` (`+` / `-` / `^` / set) with exact OpenSSH `V_10_6_P2`
    default algorithm lists, `Match` criteria, `Include` path recording, `IgnoreUnknown`
    propagation, sans-I/O `~` home expansion, and preservation of unknown/deprecated directives
    (`ignored_fields`, `unsupported_fields`).
  - Zero-`Vec<str>` single-argument fast path inside `SshConfig.parse_into` eliminating
    temporary allocations across common scalar and algorithm directives.
- **Query Engine, Zero-Alloc Streaming Query & Token Expander (`query.blood`):**
  - Strict `first-match-wins` `SshConfig.query` / `SshConfig.query_with` (including `Match`
    evaluation and automatic two-pass `Match final` resolution).
  - Zero-allocation borrowed resolution handle `SshConfig.resolve(host)` returning
    `QueryResolution` (`@budget(max_heap_allocs: 0)` proven per query).
  - Zero-allocation AST-free `query_streaming(config_bytes, host)` resolving core scalar
    directives directly over `[u8]` (`@budget(max_heap_allocs: 0)` proven).
  - OpenSSH token expander `expand_tokens` and zero-allocation `expand_tokens_into` supporting
    `%%`, `%h`, `%n`, `%p`, `%r`, `%u`, `%d`, `%l`, and `%L`.
- **Canonical Writer (`writer.blood`):**
  - `SshConfigWriter` builder and full AST serializer `write_config` emitting canonical
    OpenSSH `~/.ssh/config` syntax 100% parseable by OpenSSH and `veeso/ssh2-config 0.10.0`.
- **Verification Suite (`lexer_pattern_tests.blood`, `parser_query_tests.blood`, `property_tests.blood`):**
  - 31 BIR VM tests covering lexing, pattern matching, upstream `assets/ssh.config` parity,
    first-match-wins, accumulative directives, algorithm modifiers, `Match` blocks, token
    expansion, canonical writer round-trips, `@budget(max_heap_allocs: 0)` proofs, `std.Tape`
    round-trip properties, and arbitrary-byte zero-trap fuzzing.
