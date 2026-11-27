# Low-level bindings to BoringSSL

[BoringSSL](https://boringssl.googlesource.com/boringssl) is Google's fork of OpenSSL for Chrome/Chromium and Android.

This crate builds the BoringSSL library (or optionally links a pre-built version) and generates FFI bindings for it.
It supports [FIPS-compatible builds of BoringSSL](https://boringssl.googlesource.com/boringssl/+/master/crypto/fipsmodule/FIPS.md),
as well as [Post-Quantum crypto](https://datatracker.ietf.org/doc/draft-ietf-tls-ecdhe-mlkem/)
and [Raw Public Key](https://docs.rs/btls/latest/btls/ssl/struct.SslRef.html#method.peer_pubkey) extensions.

To use BoringSSL from Rust, prefer the [higher-level safe API](https://docs.rs/btls).

## Contribution

Unless you explicitly state otherwise, any contribution intentionally
submitted for inclusion in the work by you, as defined in the Apache-2.0
license, shall be dual licensed under the terms of both the Apache License,
Version 2.0 and the MIT license without any additional terms or conditions.

## Diting fork provenance

This repository is the extracted `crates/diting_btls_sys` history from
`yinnho/diting`. It remains a minimal-divergence fork of upstream
[`btls-sys` 0.5.6](https://github.com/0x676e67/btls): the Diting-specific
Delta is the ML-DSA signature-algorithm patch and its build integration needed
for the Chrome 156+ persona. BoringSSL itself is upstream third-party source;
see `deps/boringssl/LICENSE` and the patch files under `patches/`.
