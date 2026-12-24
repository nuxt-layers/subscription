# Resources

The external documents this repository relies on. Other documents name these entries instead of linking outside the repository (ADR-0010). *Normative* entries bind the implementation; *Informative* entries do not.

## Governing architecture

Normative. Links follow the latest accepted revision on each default branch; no revision or release is pinned.

| Entry | Governs | Verified reference |
|---|---|---|
| Architecture instructions | Machine-assisted development entry point | [AGENTS.md](https://github.com/nuxt-layers/architecture/blob/master/AGENTS.md) |
| Development protocol | Development method and acceptance gates | [CONTRIBUTING.md](https://github.com/nuxt-layers/architecture/blob/master/CONTRIBUTING.md) |
| Declaration schemas | Manifest, infrastructure and toolchain shapes | [README.md](https://github.com/nuxt-layers/architecture/blob/master/schemas/README.md) |
| ADR-0010 | Documentation rules | [ADR-0010-documentation-style.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0010-documentation-style.md) |
| ADR-0012 | Composition, contract and dependencies | [ADR-0012-trivial-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0012-trivial-composition.md) |
| ADR-0013 | Toolchain | [ADR-0013-development-toolchain-baseline.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0013-development-toolchain-baseline.md) |

| Subscription conceptual design | Approved purpose, lifecycle, interface, evidence and acceptance requirements | [capability-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/subscription/capability-record.md) |
| Subscription conceptual descriptor | Provided and consumed interface identifiers | [artefact.json](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/subscription/artefact.json) |
| Architecture Standard | Ownership and platform invariants | [architecture-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/architecture-standard.md) |
| Capability Standard | Contract, ownership and native interrogation | [capability-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/capability-standard.md) |
| Engineering Standard | Implementation and verification | [engineering-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/engineering-standard.md) |
| Security Standard | Security baseline and data-store controls | [security-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/security-standard.md) |
| Identity and Access Standard | Trusted scope, assurance, access boundaries | [identity-and-access-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/identity-and-access-standard.md) |
| Privacy Standard | Lawful disclosure, retention and rights | [privacy-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/privacy-standard.md) |
| Presentation Standard | WCAG, semantic themes and internationalisation | [presentation-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/presentation-standard.md) |
| Composition Standard | Declarative composition and independent acceptance | [composition-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/composition-standard.md) |
| Nuxt Layer Standard | Optional Nuxt contribution | [nuxt-layer-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/nuxt-layer-standard.md) |
| TypeScript Package Standard | Independent core and exports | [typescript-package-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/typescript-package-standard.md) |
| Information architecture | Common models and interoperable semantics | [information.md](https://github.com/nuxt-layers/architecture/blob/master/docs/architecture/information.md) |
| ADR-0021 | Outcome-directed engineering | [ADR-0021](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0021-outcome-directed-machine-assisted-development.md) |
| Infrastructure contract | Scoped application PostgreSQL, qualified UTC, resources and acceptance | [CONTRACT.md](https://github.com/nuxt-layers/infrastructure/blob/master/CONTRACT.md) |
| Infrastructure catalogue | Selected deployment resources and connection/acceptance manifests | [infrastructure.json](https://github.com/nuxt-layers/infrastructure/blob/master/infrastructure.json) |
| Adopted external specifications | Approved editions and applicability of ASVS 5, WCAG 2.2 AA, RFC 9457, RFC 3339, ISO 4217, BCP 47 and applicable legal references | [Architecture resources](https://github.com/nuxt-layers/architecture/blob/master/RESOURCES.md) |

The approved design and Legal Compliance's qualified constraints govern applicable UK/EU consumer-law, notice, cooling-off, consent and remedy requirements; the repository does not assert legal compliance, invent legal deadlines or determine applicability. Provider public contracts are identified in CONTRACT.md's provider register. Membership has no published repository; its approved conceptual record defines the qualified standing projection. The registry specifies bounded owner-side interfaces for the Subscription use case; other consumers use their own owning contracts. Help resource compatibility is pinned to a reviewed revision where no numeric version is published.

## Shared repository resources

| Entry | Provides | Verified reference |
|---|---|---|
| Shared repository resources | Common instructions, Git, editor and Node configuration and the toolchain catalogue | [docs](https://github.com/nuxt-layers-test/development-tools/tree/master/docs) |

## Informative framework references

Use the approved platform toolchain; Nuxt framework and PostgreSQL references are indexed in Architecture resources. No third-party payment SDK, SMTP, Temporal or object-store runtime is a direct Subscription dependency.
