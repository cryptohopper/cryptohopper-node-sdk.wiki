# Cryptohopper Node.js SDK — Wiki

Welcome. This wiki hosts deeper-dive material that doesn't belong in the README: auth flows, error taxonomy, rate-limit strategy, recipes, and design notes. The same content also ships as `docs/` in the [main repo](https://github.com/cryptohopper/cryptohopper-node-sdk/tree/main/docs) — wiki pages are kept in sync with each SDK release.

## Quick links

- [[Getting Started|Getting-Started]] — install, first call, common pitfalls
- [[Authentication]] — bearer tokens, `x-api-app-key`, env vars
- [[Error Handling|Error-Handling]] — every error code, when you'll see it, how to recover
- [[Rate Limits|Rate-Limits]] — 429 retry logic, how to disable, custom back-off
- [[Recipes]] — copyable patterns: backtest polling, fill detection, custom fetch, serverless tuning
- [[Comparison]] — same operations side-by-side across all 9 SDKs (Node, Python, Go, Ruby, Rust, PHP, Dart, Swift, CLI)

## Other resources

- [Package on npm](https://www.npmjs.com/package/@cryptohopper/sdk)
- [Source code](https://github.com/cryptohopper/cryptohopper-node-sdk)
- [Public API docs](https://docs.cryptohopper.com)
- [Shared SDK versioning policy](https://github.com/cryptohopper/cryptohopper-resources/blob/main/VERSIONING.md)
- [Overview of all official SDKs](https://github.com/cryptohopper/cryptohopper-resources/blob/main/docs/sdks.md)

## Sibling SDKs

Every official SDK (Node, Python, Go, Ruby, Rust, PHP, Dart, Swift) covers the same 18 API domains with the same error taxonomy and retry model. If you need the same thing in another language, you can port the shape 1:1.

| Language | Package |
|---|---|
| Python | [`cryptohopper`](https://pypi.org/project/cryptohopper/) |
| Go | [`github.com/cryptohopper/cryptohopper-go-sdk`](https://pkg.go.dev/github.com/cryptohopper/cryptohopper-go-sdk) |
| Ruby | [`cryptohopper`](https://rubygems.org/gems/cryptohopper) |
| Rust | [`cryptohopper`](https://crates.io/crates/cryptohopper) |
| PHP | [`cryptohopper/sdk`](https://packagist.org/packages/cryptohopper/sdk) |
| Dart / Flutter | [`cryptohopper`](https://pub.dev/packages/cryptohopper) |
| Swift | [SwiftPM](https://github.com/cryptohopper/cryptohopper-swift-sdk) |
| CLI | [`@cryptohopper/cli`](https://www.npmjs.com/package/@cryptohopper/cli) + [binaries](https://github.com/cryptohopper/cryptohopper-cli/releases) |
