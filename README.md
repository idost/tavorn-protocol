# TAVORN Protocol — An Open Provenance Layer for Reality

TAVORN Protocol is an open, interoperable provenance and verification layer for live digital video. Its goal is to let journalists, newsrooms, human rights researchers, civil society organizations, independent developers, and the public inspect how a live recording was captured—without having to trust a single closed platform or proprietary server.

## The Problem

As synthetic media and silent editing become easier, live video is increasingly doubted. Most authenticity tools today live inside closed apps or rely on one company's server to vouch for a recording. That turns verification into a walled-garden badge rather than shared public infrastructure.

TAVORN Protocol focuses on separating live-video provenance from any single commercial product so the specification, verification rules, threat model, and tests can be examined, critiqued, and implemented independently.

## Relationship to DeepReal (Formerly Allsee)

This work extends the engineering foundation of **DeepReal** (formerly Allsee), a live-only verified video platform and mobile capture pipeline. DeepReal's main application repository remains private because it contains internal development and filing materials; this public repository (`idost/tavorn-protocol`) is dedicated strictly to the open protocol specification, threat model, reference implementation, and reproducible test suites as they are developed.

- **Public iOS Beta (TestFlight):** https://testflight.apple.com/join/7ambvgGZ

## Current Verified Prototype State

The underlying DeepReal prototype currently includes:
- A working **iOS capture app** and **browser verification pipeline** validated on iPhone
- A production **PostgreSQL + PostGIS** backend
- **Frame-level SHA-256 hashing** and **PostGIS spatial sealing**
- Active **TestFlight beta builds** (up to build 131), iterating on playback, audio synchronization, and verification workflows

## Known Limitations & Open Research Questions

The current prototype is **not yet independently verifiable**. These limitations are documented explicitly as open research problems:
- Verification still relies on centralized, **API-backed hash verification** rather than decentralized cryptographic signatures or independent hardware/device attestation
- Edge cases in **sensor-data precision** across capture conditions
- **API caching effects** on verification state
- **Audio/video synchronization** constraints during live capture

This repository does not claim external audits, production-scale adoption, or cryptographic guarantees beyond what is documented and reproducible.

## Planned Public Outputs (6)

1. **Open verification protocol and specification**
2. **Open reference implementation** decoupled from any single server or API
3. **Reproducible verification test suites**
4. **Technical documentation and threat model** (including explicit trust assumptions and non-goals)
5. **Public demonstration**
6. **Interoperability and external-testing findings**

## Planned 4-Quarter Roadmap (June 2027 – May 2028)

- **Q1 (Jun–Aug 2027) — Architecture & Specification:** Document the threat model and trust assumptions, draft the open provenance protocol specification, and map interoperability with existing media-authenticity formats and workflows.
- **Q2 (Sep–Nov 2027) — Reference Implementation:** Build an open prototype that decouples verification from a single server or API, formalize cryptographic and spatial/temporal sealing rules, and create reproducible test cases.
- **Q3 (Dec 2027–Feb 2028) — Independent Testing:** Stress-test against manipulation, incomplete evidence, metadata stripping, sensor precision drift, and API caching effects; invite external peer review and publish failures openly.
- **Q4 (Mar–May 2028) — Public Release:** Publish the open protocol specification, reference implementation, test suites, documentation and threat model, public demonstration, and a report on interoperability, limitations, and adoption pathways.

## License

License to be selected alongside the initial open protocol specification.

## Author

**Abdullah Khodadad**
Journalist, former diplomat, and builder
LinkedIn: https://www.linkedin.com/in/khodadad/
