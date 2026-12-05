<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/logo-dark.svg">
    <img src="./assets/logo-light.svg" alt="EnvelopeQ" width="340">
  </picture>
</p>

<h3 align="center">Security for the Quantum Era.</h3>

<p align="center">
  Hybrid post-quantum encryption for the data your apps send to their backends.<br>
  Readable at both ends, not at the gateway in between.
</p>

<p align="center">
  <a href="https://envelopeq.com">Website</a> ·
  <a href="https://docs.envelopeq.com">Documentation</a> ·
  <a href="mailto:info@envelopeq.com">info@envelopeq.com</a>
</p>

---

### What we're building

EnvelopeQ wraps sensitive request and response bodies (PINs, OTPs, IBANs, payment amounts) in an encrypted envelope above TLS. API gateways, load balancers and logs see only ciphertext, while your backend controllers still receive plain JSON.

- **Hybrid post-quantum:** X-Wing (X25519 + ML-KEM-768) over HPKE, with AES-256-GCM
- **Beyond TLS termination:** payloads stay encrypted across intermediary infrastructure
- **Drop-in integration:** a client interceptor and a server middleware; existing API calls stay the same
- **Crypto-agile:** keys and algorithms rotate from a signed server manifest, without an app release

### Projects

| Repository | What it is | Status |
| --- | --- | --- |
| `envelopeq` | One Rust core with native packages for Kotlin, Swift, Flutter, TypeScript, .NET and Java | In development |
| `envelopeq-swift` | Swift Package distribution, published by CI | Planned |

### How we work

- Open specification and shared test vectors that every language must pass
- Signed commits, reviewed pull requests, signed releases with build provenance
- Honest status: EnvelopeQ is pre-1.0 and has not yet been independently audited

### Security

Found a vulnerability? Please report it privately to **security@envelopeq.com** or through GitHub's private vulnerability reporting, not in a public issue.

### Team

<!-- Replace USERNAME with each maintainer's GitHub handle. -->
[Dušan Perić](https://github.com/pericdusan) · [Marko Milidragović](https://github.com/mili286)
