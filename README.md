# `ssh_config` — Pure Blood Zero-Alloc OpenSSH `ssh_config(5)` Parser, Matcher & Query Engine

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/ssh-config/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/ssh-config/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/ssh-config@v0.1.0 --name ssh_config`
> **Docs & Benchmarks:** [blood-libs.github.io/ssh-config/](https://blood-libs.github.io/ssh-config/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Security & Crypto

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 2.123 ms | 25.023 ms | **Blood 11.79× faster** |
| WASM32 `Oz` gz | 32.9 KiB | N/A (bindgen) | Blood only |
| Native ELF / RSS | 256.5 KiB / 2680 KiB | 549.1 KiB / 3824 KiB | -53% ELF |
| LLVM Tests | 31/31 passed (1.09s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, sans-I/O OpenSSH `ssh_config(5)` parser, wildcard/negation pattern matcher,
first-match-wins query engine, `%`-token expander, zero-allocation streaming resolver, and
canonical `~/.ssh/config` writer in pure **Blood `v0.0.26`**, with behavioral parity against
[`veeso/ssh2-config`](https://github.com/veeso/ssh2-config) (`0.10.0`) and OpenSSH
`readconf.c` (`V_10_6_P2`).

## Capabilities & Scope

- **Zero-Allocation Line & Directive Scanner (`lexer.blood`):**
  - `@derive(Copy)` `SshConfigLineIter` and `ArgIter` over `[u8]` (`@budget(max_heap_allocs: 0)`
    proven): skips blank lines and `#` comments, strips quote-aware inline comments, handles
    UTF-8 BOM and CRLF/LF, parses `key value`, `key=value`, `key = value`, double-quoted
    `"..."` arguments with `\"` / `\\` / `\'` escapes, and case-insensitive OpenSSH keywords.
- **OpenSSH `Host` & `Match` Pattern Matcher (`pattern.blood`):**
  - Full `ssh_config(5)` wildcards (`*` = 0+ chars, `?` = 1 char/byte), whitespace and
    comma-separated pattern lists, `!pattern` negation (any matching `!pattern` rejects the
    entire block; at least one positive pattern must match), O(1) `Host *` catch-all and
    literal anchor fast paths, immune to exponential backtracking, and proven 0 heap
    allocations (`@budget(max_heap_allocs: 0)`).
- **Full `ssh_config(5)` Directives & Parser (`types.blood`, `parser.blood`):**
  - Connection & Auth: `HostName`, `User`, `Port`, `IdentityFile` (accumulative),
    `IdentitiesOnly`, `PreferredAuthentications`, `PubkeyAuthentication`,
    `PasswordAuthentication`, `KbdInteractiveAuthentication`, `CertificateFile` (accumulative),
    `AddKeysToAgent`, `IdentityAgent`, `BatchMode`, `GSSAPIAuthentication`, etc.
  - Proxy & Forwarding: `ProxyJump`, `ProxyCommand`, `ForwardAgent` (`yes`/`no`/socket/`$ENV`),
    `ForwardX11`, `LocalForward`, `RemoteForward`, `DynamicForward`, `ControlMaster`,
    `ControlPath`, `ControlPersist`.
  - Security & Algorithms: `Ciphers`, `MACs`, `KexAlgorithms`, `HostKeyAlgorithms`,
    `PubkeyAcceptedAlgorithms`, `CASignatureAlgorithms`, `HostbasedAcceptedAlgorithms` with
    complete OpenSSH `V_10_6_P2` defaults and `+` (append), `-` (exclude), `^` (head), and
    replace modifiers; `StrictHostKeyChecking` (`yes`/`no`/`ask`/`accept-new`),
    `UserKnownHostsFile`, `Compression`, `HashKnownHosts`.
  - Network & Session: `BindAddress`, `BindInterface`, `AddressFamily`, `ConnectTimeout`,
    `ConnectionAttempts`, `ServerAliveInterval`, `ServerAliveCountMax`, `TCPKeepAlive`,
    `IPQoS`, `SetEnv`, `SendEnv` (including `-pattern` removal), `RequestTTY`,
    `RemoteCommand`, `Include` (recorded sans-I/O), `IgnoreUnknown`, `LogLevel`,
    `SyslogFacility`, `Match` blocks (`all`, `host`, `originalhost`, `user`, `localuser`,
    `canonical`, `final`), plus `ignored_fields` & `unsupported_fields` preservation.
- **Query Engine, Streaming Resolver & Token Expander (`query.blood`):**
  - Strict top-down `first-match-wins` `SshConfig.query(host)` / `SshConfig.query_with(query)`
    (honoring global directives preceding the first `Host`, accumulative lists, and two-pass
    `Match final`).
  - Zero-allocation borrowed resolution handle `SshConfig.resolve(host) -> QueryResolution`
    (`@budget(max_heap_allocs: 0)` proven per query).
  - Zero-allocation AST-free `query_streaming(config_bytes, host)` (`@budget(max_heap_allocs: 0)`
    proven) resolving the core scalar directives directly over `[u8]`.
  - OpenSSH token expander `expand_tokens` & zero-alloc `expand_tokens_into` (`%%`, `%h`,
    `%n`, `%p`, `%r`, `%u`, `%d`, `%l`, `%L`).
- **Canonical Writer (`writer.blood`):**
  - `SshConfigWriter` builder and `write_config` full AST serializer emitting canonical
    OpenSSH syntax 100% parseable by OpenSSH and `ssh2-config 0.10.0`.

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external
  dependencies (`std` only), zero filesystem or OS calls — compiles cleanly for native LLVM,
  the Blood BIR VM, and freestanding `wasm32-unknown-unknown` (**0 host imports**).
- **Proven zero-allocation hot paths:** `SshConfigLineIter`, `ArgIter.next_into`,
  `pattern_matches`, `host_patterns_match_bytes`, `match_pattern_list`, `query_streaming`,
  `SshConfig.resolve`, and `expand_tokens_into` are all proven 0-heap-alloc via
  `@budget(max_heap_allocs: 0)` in the Blood BIR VM.
- **Zero lint findings:** Passes `blood check` and `blood lint` with `0 lint findings` and no
  suppression file required.

## Installation

Add `ssh_config` to your `package.blood`:

```blood
Package {
    name: "my_ssh_tool"
    src: "."
    deps: [
        Dep { name: "ssh_config", git: "https://github.com/Blood-Libs/ssh-config", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Parse & First-Match-Wins Query

```blood
let cfg: ssh_config.SshConfig = ssh_config.parse("""
Host *.prod.internal !bastion.prod.internal
    User deploy
    Port 2222
    IdentityFile /opt/ssh/keys/id_ed25519_prod
    Ciphers +aes256-cbc

Host *
    User ops
    Port 22
    IdentityFile /opt/ssh/keys/id_ed25519_default
""")?

let prod: ssh_config.HostParams = cfg.query("api-01.prod.internal")
// prod.user == .Some("deploy"), prod.port == .Some(2222)
// prod.identity_file == ["/opt/ssh/keys/id_ed25519_prod", "/opt/ssh/keys/id_ed25519_default"]
```

### Zero-Allocation Streaming Query (`@budget(max_heap_allocs: 0)`)

```blood
let p: ssh_config.StreamingHostParams = ssh_config.query_streaming(cfg_bytes, "api-01.prod.internal")?
if p.user is .Some(r) {
    let user_bytes: [u8] = r.slice(cfg_bytes)
    let _ = user_bytes
}
```

### OpenSSH Token Expansion & Canonical Writer

```blood
let ctx: ssh_config.TokenContext = ssh_config.TokenContext {
    remote_host: "10.42.1.15",
    original_host: "api-01",
    port: 2222u16,
    remote_user: "deploy",
    local_user: "alice",
    home_dir: "/home/alice",
    local_host: "laptop.corp.local",
    short_local_host: "",
}
let mux: str = ssh_config.expand_tokens("%d/.ssh/cm-%r@%h:%p-%L", ctx)
// "/home/alice/.ssh/cm-deploy@10.42.1.15:2222-laptop"

let w: ssh_config.SshConfigWriter = ssh_config.SshConfigWriter.new()
w.host(["*.prod.internal", "!bastion.prod.internal"])
w.user("deploy")
w.port(2222u16)
let rendered: str = w.finish()
```

## Parity & Coverage vs `veeso/ssh2-config 0.10.0`

| Feature | `ssh2-config 0.10.0` (Rust) | `ssh_config 0.1.0` (Blood) |
|---|---|---|
| `key val`, `key=val`, `key = val`, `"..."`, `#` comments | Yes | Yes (zero-alloc `SshConfigLineIter`) |
| `Host` wildcards `*`, `?`, `!negation`, multi-pattern | Yes | Yes (zero-alloc, O(1) anchors) |
| Global pre-`Host` directives & `first-match-wins` | Yes | Yes |
| Accumulative `IdentityFile`, `CertificateFile`, forwards, `SendEnv` (`-pat`) | Yes | Yes (plus key-dedup `SetEnv`) |
| OpenSSH `V_10_6_P2` default algorithms & `+` / `-` / `^` / set | Yes | Yes (lazy 0-alloc defaults) |
| `Match` (`all`, `host`, `originalhost`, `user`, `localuser`, `canonical`, `final`) | Yes | Yes (including 2-pass `Match final`) |
| `ParseRule.strict()` vs `allow_unknown_fields()` & `IgnoreUnknown` | Yes | Yes |
| OpenSSH `%`-token expander (`%%`, `%h`, `%n`, `%p`, `%r`, `%u`, `%d`, `%l`, `%L`) | `%h`/`%%` internal | Full public API + zero-alloc `_into` |
| AST-free zero-alloc `query_streaming` & borrowed `resolve` | No | Yes (`@budget(max_heap_allocs: 0)`) |
| Canonical `~/.ssh/config` writer / serializer | Yes (`Display`) | Yes (`SshConfigWriter` + `write_config`) |
| Filesystem `Include` globbing / `dirs::home_dir` / `Match exec` | Yes (OS I/O) | Sans-I/O: records `Include` paths; explicit `home_dir` option |
| Freestanding `wasm32-unknown-unknown` (`0` host imports) | Fails (`PATH_SEPARATOR` cfg + `dirs`/`glob`) | **Yes (`caps: []`, 0 host imports)** |

### Known Limitations (By Design — Sans-I/O Purity)
- Because `ssh_config` enforces `caps: []` and zero I/O, `Include` directives are parsed and
  recorded in `HostParams.include_paths` rather than opening files from disk; callers owning
  filesystem access can resolve and parse included files via `SshConfig.parse_into`.
- Tilde (`~`/`~/`) expansion uses an explicitly supplied `home_dir` parameter rather than
  querying OS environment variables.
- Runtime `Match` criteria (`exec`, `localnetwork`, `tagged`, `command`, `version`,
  `sessiontype`) are parsed and serialized verbatim, and evaluate as non-matching during pure
  in-memory queries (no commands are executed and no DNS/network calls are made).

## Verification

```bash
blood check
blood lint
blood test --engine vm
blood test --engine native
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `ssh2-config` 0.10.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`3132184568375326850`), ABBA interleaving, and `5×` liveness gates. Full harness and all 220 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 219-ssh-config Benchmark Workload (OpenSSH `ssh_config(5)` Parse & Multi-Host Query)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 2.123 ms/call | 25.023 ms/call | **Blood 11.79× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2680 KiB | 3824 KiB | -30% |
| **Native ELF binary** (stripped release) | 256.5 KiB | 549.1 KiB | -53% |
| **Release build time** (cold) | 3.6s | 8.5s | 2.4× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 3.077 ms/call | N/A (not freestanding) | Only Blood runs freestanding |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 146.6 KiB / **41.4 KiB** | N/A | Freestanding Blood only |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 88.3 KiB / **32.9 KiB** | N/A | Freestanding Blood only |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=31 executed=31 passed=31 failed=0 skipped=0 refused=0` (1.09s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 11.79× faster natively** (`2.123 ms` vs `25.023 ms`) and Blood runs **100% freestanding in WASM32** (`3.077 ms`, `32.9 KiB` `Oz` gz, `0` host imports), whereas `ssh2-config` 0.10.0 fails freestanding `wasm32-unknown-unknown`, with `0 unsafe`, `caps: []`, -53% native ELF, and -30% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Credits

MIT License — see [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md).
Independent clean-room Blood implementation inspired by `veeso/ssh2-config` (`0.10.0`, MIT)
and the OpenSSH `ssh_config(5)` specification.
