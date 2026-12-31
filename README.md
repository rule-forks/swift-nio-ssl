# swift-nio-ssl

A fork of [apple/swift-nio-ssl](https://github.com/apple/swift-nio-ssl) 2.39.1: its API over rule.codes' packages. Not affiliated with apple.

The original is the work of apple, under the Apache 2.0 licence, and is available at the link above. Its code in this fork keeps that licence and its notice (`LICENSE-APACHE`, `LICENSE-BORINGSSL`, `LICENSE-FIAT` and `NOTICE`). rule.codes' own code is under the AGPL 3.0 only, so the package as a whole is under the AGPL 3.0 (`LICENSE`), or under the [commercial licence](https://rule.codes/licence), which is not on sale yet.

TLS for [SwiftNIO](https://github.com/rule-forks/swift-nio) over BoringSSL: the API of Apple's [swift-nio-ssl](https://github.com/apple/swift-nio-ssl) 2.39.1, with the original's code, over rule.codes' fork of swift-nio. `ByteBuffer` is in that API, so a program that takes the fork of swift-nio takes this one.

The `NIOSSL` module's sources and tests are the original's. What this fork changes is the manifest: it names [rule-forks/swift-nio](https://github.com/rule-forks/swift-nio). Its tests take Apple's own swift-certificates and swift-crypto.

This package declares version 27 for each Apple platform, because the packages below it do. A package that uses it on Apple's platforms must declare them too, or SwiftPM refuses the build:

```swift
platforms: [.macOS(.v27), .iOS(.v27), .tvOS(.v27), .watchOS(.v27), .visionOS(.v27)],
```

## Use it in place of the original

```swift
// The original
.package(url: "https://github.com/apple/swift-nio-ssl", from: "2.39.1")
.product(name: "NIOSSL", package: "swift-nio-ssl")

// This fork
.package(url: "https://github.com/rule-forks/swift-nio-ssl", branch: "main")
.product(name: "NIOSSL", package: "swift-nio-ssl")
```

The `package:` names stay. Where another dependency still takes the original, the root package also sets a mirror, for the address as that dependency writes it:

```sh
swift package config set-mirror --original https://github.com/apple/swift-nio-ssl --mirror https://github.com/rule-forks/swift-nio-ssl
swift package config set-mirror --original https://github.com/apple/swift-nio-ssl.git --mirror https://github.com/rule-forks/swift-nio-ssl
```

## What is kept from swift-nio-ssl 2.39.1

- `Sources/CNIOBoringSSL`: Apple's copy of BoringSSL at revision `f4fa657`, the TLS and cryptography itself, which this fork keeps by decision
- `Sources/CNIOBoringSSLShims`: C functions over BoringSSL's macros, so that Swift can call them
- `Sources/NIOSSL`: the channel handlers, contexts, keys and certificates that join BoringSSL to NIO's model; rule.codes has no TLS engine, and no certificate host name check (RFC 9525) that could take the place of `IdentityVerification.swift`
- `Sources/NIOSSL/PosixPort.swift`: the calls on files and locked memory. BoringSSL reads keys and certificates from a C `FILE`, which no rule.codes package gives, and rule.codes has no `mlock`
- `Sources/NIOSSLHTTP1Client`: the original's example HTTPS client
- `Sources/NIOTLSServer`: the original's example TLS server
- `Sources/NIOSSLPerformanceTester`: the original's measuring program

## Licences of the code inside BoringSSL

Apple's copy of BoringSSL leaves its licence files out. They are here: `LICENSE-BORINGSSL` and `AUTHORS-BORINGSSL` for BoringSSL, and `LICENSE-FIAT` and `AUTHORS-FIAT` for the code of fiat-crypto in it, each taken from BoringSSL at revision `f4fa657fc07c4a3741fc0bfd03905d7c84d147af`.

## License

- rule.codes' own code: the AGPL 3.0 only (`LICENSE`), or the [commercial licence](https://rule.codes/licence), which is not on sale yet.
- The original's code: the Apache 2.0 licence (`LICENSE-APACHE`, `LICENSE-BORINGSSL`, `LICENSE-FIAT` and `NOTICE`).
