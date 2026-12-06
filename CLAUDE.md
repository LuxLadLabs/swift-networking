# swift-networking — working agreement

A generic LuxLad Labs package. **This repository is public**: it must not name any
product, club or person, and nothing about a specific API belongs here.

Maintainers: the design (ADR 0018, "The networking package") lives in
`luxladlabs/flock-end-docs`. Open it as a second working directory. Design doc before
code; stop for review.

## Commands

make lint · make test · make fmt (WP01 defines them; they wrap `swift test`,
`swift format` and `swiftlint`.)

## Rules

- Foundation only. No SwiftUI, UIKit or AppKit. Declares `.macOS` and `.iOS`; every test
  runs with `swift test` on macOS, no simulator.
- Zero outside dependencies in the core product. An OpenAPI adapter, if added, is a
  separate product (`LuxLadNetworkingOpenAPI`). Every dependency is listed in
  `DEPENDENCIES.md`.
- Swift 6 language mode, strict concurrency complete; public types are `Sendable`.
- The base URL is injected, never hardcoded. No singletons. No knowledge of any schema.
- Tests use Swift Testing; `URLSession` is exercised through a stubbing `URLProtocol`.
- Format with Apple's `swift-format`; lint with SwiftLint.
- Released with semver tags. A breaking change is a major version.
