# KERI Dark Factory

> An AI-first approach to building production-grade KERI applications, services, and infrastructure.

## Vision

**KERI Dark Factory** is a composable, AI-driven development system for constructing fully functional, fully tested KERI (Key Event Receipt Infrastructure) services, applications, and infrastructure — with minimal human intervention in the build loop.

The name draws from the manufacturing concept of a "dark factory" — a fully automated production floor that operates without human presence, lights off, running continuously and reliably. Applied to software, a KERI Dark Factory means: given a specification or intent, the system autonomously composes, implements, tests, and deploys KERI-compliant components.

## Goals

- **AI-First Construction:** Claude Code agents compose the necessary skills to build any KERI component — from cryptographic primitives to cloud agents to browser extensions — driven by specification, not manual implementation.
- **Full Coverage:** Every layer of the KERI stack is in scope — protocol, encoding (CESR), key management, signing at the edge, cloud agents, witnesses, watchers, and credential issuance.
- **Fully Tested:** No component ships without comprehensive tests — unit, integration, and cross-implementation validation.
- **Composable Agents:** Skills are modular and composable. An agent that knows how to build a KERI identifier can be composed with one that knows how to issue an ACDC credential, which can be composed with one that deploys to AWS Lambda.
- **Specification-Driven:** The KERI, CESR, and ACDC specifications are the source of truth. Implementations are derived from and validated against those specs.

## KERI Stack Coverage

```
Specifications (ToIP / IETF)
├── KERI Protocol Spec
├── CESR Encoding Spec
└── ACDC Credential Spec
    ↓
Core Implementations
├── Python (keripy) - reference
├── Rust (keriox) - production
└── TypeScript (serious-keri / signify-ts)
    ↓
Cryptographic Encoding (CESR)
├── Primitives: Diger, Verfer, Siger, Cigar, Salter
└── Qualified base-64 type-prefixed encoding
    ↓
Agent Infrastructure
├── KERIA cloud agent (Python)
├── Witness / Watcher nodes (Rust)
└── Serverless KERI (AWS Lambda / DynamoDB)
    ↓
Edge Signing
├── signify-ts (TypeScript)
└── signifypy (Python)
    ↓
Web / Browser
├── polaris-web (extension communication library)
└── signify-browser-extension (Chrome / Firefox)
    ↓
Applications
└── KERI-enabled services, credentials, and identity infrastructure
```

## What Gets Built Here

- **Skill agents** — reusable Claude Code skills for each layer of the KERI stack
- **Scaffolding** — project templates for new KERI services (TypeScript, Python, Rust)
- **Test harnesses** — cross-implementation validation suites
- **Infrastructure as code** — AWS CDK stacks for serverless KERI deployments
- **Reference integrations** — end-to-end flows from identifier inception to credential presentation

## Principles

1. **Specification is law.** All implementations are derived from and validated against the KERI, CESR, and ACDC specifications.
2. **Keys never leave the edge.** Private key material stays in signify-ts/signifypy. Cloud agents see only public identifiers and signed events.
3. **No global ordering required.** KERI provides blockchain-equivalent security without a canonical chain. Designs exploit this.
4. **Test everything.** Unit tests, integration tests, cross-language interop tests. If it isn't tested, it doesn't exist.
5. **Composability over monoliths.** Small, well-defined skills compose into larger capabilities. No single agent does everything.

## Getting Started

This repository is the coordination and scaffolding layer. See the individual project directories in the parent monorepo for runnable implementations:

- [`keripy/`](../keripy) — Python reference implementation
- [`keriox/`](../keriox) — Rust production implementation
- [`keria/`](../keria) — Python cloud agent
- [`signify-ts/`](../signify-ts) — TypeScript edge signing
- [`serious-keri/`](../serious-keri) — Serverless TypeScript KERI
- [`signify-browser-extension/`](../signify-browser-extension) — Browser extension

## Status

Early stage. The factory is being built while it runs.

---

*Built with [Claude Code](https://claude.ai/code) — AI-first, specification-driven, dark by design.*
