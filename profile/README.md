<p align="center"><img src="https://raw.githubusercontent.com/go-ruby-prime/brand/main/social/go-ruby-prime.png" alt="go-ruby-prime" width="640"></p>

<h1 align="center">go-ruby-prime</h1>
<p align="center"><strong>Ruby's Prime generation, primality testing & factorisation in pure Go — MRI-compatible, no cgo.</strong></p>

<p align="center">
  🌐 <a href="https://go-ruby-prime.github.io">Website</a> ·
  📚 <a href="https://go-ruby-prime.github.io/docs/">Documentation</a>
</p>

<p align="center">
  <a href="https://go-ruby-prime.github.io/docs/"><img alt="Docs" src="https://img.shields.io/badge/docs-mkdocs--material-9B1C2E?style=flat-square"></a>
  <a href="https://github.com/go-ruby-prime/prime/blob/main/LICENSE"><img alt="License: BSD-3-Clause" src="https://img.shields.io/badge/license-BSD--3--Clause-blue?style=flat-square"></a>
  <img alt="Go 1.26.4+" src="https://img.shields.io/badge/go-1.26.4%2B-00ADD8?style=flat-square&logo=go&logoColor=white">
  <img alt="Coverage 100%" src="https://img.shields.io/badge/coverage-100%25-1a7f37?style=flat-square">
</p>

---

go-ruby-prime is a pure-Go (no cgo) reimplementation of Ruby's **`prime`** standard library — the deterministic, interpreter-independent core of MRI 4.0.5's `Prime` class and the `Integer#prime?` / `Integer#prime_division` refinements. It generates the primes, tests primality, factorises an integer and reconstructs it — matching MRI byte-for-byte on the integer value model, **without any Ruby runtime**. Primality is **exact, not probabilistic**: small inputs use trial division; everything larger uses a **deterministic Baillie–PSW** test (strong base-2 Miller–Rabin + strong Lucas), which has no counterexample below 2⁶⁴, so every Carmichael number and strong pseudoprime is correctly rejected. Factorisation strips small primes then splits the cofactor with **Pollard's rho** (Brent's variant). It is the `prime` backend for [go-embedded-ruby](https://github.com/go-embedded-ruby/ruby), bound by `rbgo` as a native module just like go-ruby-regexp, go-ruby-yaml and go-ruby-marshal — differential-tested against MRI, 100% coverage, CI green across 6 arches.

## Repositories

| Repo | What it is |
|------|------------|
| [**prime**](https://github.com/go-ruby-prime/prime) | the library: Ruby's `Prime` in pure Go |
| [**docs**](https://github.com/go-ruby-prime/docs) | MkDocs Material documentation, versioned with [mike], served at [/docs/](https://go-ruby-prime.github.io/docs/) |
| [**go-ruby-prime.github.io**](https://github.com/go-ruby-prime/go-ruby-prime.github.io) | the Hugo landing page |
| [**brand**](https://github.com/go-ruby-prime/brand) | logos and brand assets |

## Principles

- **Pure Go, zero cgo.** Only `math/big`; cross-compiles and embeds anywhere; a
  static binary by default.
- **Extracted from rbgo, reusable by anyone.** A standalone library; `rbgo` binds
  it as a native module, the same pattern as go-ruby-regexp, go-ruby-yaml and
  go-ruby-marshal.
- **Exact, not probabilistic.** Primality is settled by deterministic Baillie–PSW,
  exact across the whole 64-bit range; validated by a differential oracle against
  the `ruby` binary.
- **Standalone & reusable.** No dependency on the Ruby runtime; the dependency
  runs the other way.
- **100% test coverage** is the target, enforced as a CI gate.

## Status

**Complete — MRI byte-exact.** Faithful port of Ruby's `prime`: the **generator** (`Take` / `First` / `Each` / `EachPrime`), exact **primality** (`IsPrime`, rejecting every Carmichael number and strong pseudoprime), **factorisation** (`PrimeDivision`, with a leading `[-1, 1]` for negatives and a `ZeroError` panic for 0), **reconstruction** (`Int`), and the **cursor** (`Next` / `Prev`). Validated by a **differential oracle** against the system `ruby` / `Prime` — compared on the integer value model — at 100% coverage, `gofmt` + `go vet` clean, CI green across the six 64-bit Go targets (amd64, arm64, riscv64, loong64, ppc64le, s390x). It is bound into the [go-embedded-ruby](https://github.com/go-embedded-ruby/ruby) (`rbgo`) ecosystem as a native module.

BSD-3-Clause.

[mike]: https://github.com/jimporter/mike
