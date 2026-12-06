# swift-networking

A small async/await HTTP client for Apple platforms, built on `URLSession`: an
injectable transport, a middleware chain (retry with backoff, ETag and 304 handling,
request ids, redacted logging), and RFC 9457 problem details decoded into typed errors.
No outside dependencies.

Products: `LuxLadNetworking` and `LuxLadNetworkingTesting`. Not yet released.

## Licence

Apache-2.0. See [LICENSE](LICENSE).
