# Credentials

Credentials manages the issue, presentation, controlled sharing, verification and lifecycle of credentials representing authoritative awards and other claims. It offers a framework-independent service and an optional Nuxt workspace for holders, issuers, verifiers and operators. It does not determine underlying awards, own sign-in credentials or establish legal authority.

## Status

Documentation target only. No package manifest, implementation or release is established on the reviewed master branch. The intended package is `@nuxt-layers/credentials`. Implementers and consumers use [CONTRACT.md](CONTRACT.md) to build or substitute the target interface. A supported install is possible only after acceptance of compatible versions and the selected infrastructure/provider bindings. Compose once on the server; opt into the Nuxt contribution only where required and after its unchanged Theme Manager dependency is accepted. The coordinated architecture and source-provider target contracts referenced in §9 have been accepted; operational use requires conforming implementations and qualified selected bindings.

The core requires scoped transactional persistence, IAM Integration, Clock, UUID Generator, Cryptographic, Error Normalisation, Configuration, applicable Policy, Privacy, Legal Compliance and Audit. Issuance requires an approved source decision provider; signed, remote, reporting, delivery and unattended features require their selected providers. No provider is assumed operational.

- [Public contract](CONTRACT.md)
- [Capability declaration](capability.json)
- [Infrastructure requirements](infrastructure-requirements.json)
- [Toolchain](toolchain.json)
- [Resources](RESOURCES.md)
- [Contributing](CONTRIBUTING.md)
- [Change history](CHANGELOG.md)
