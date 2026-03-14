<!--
Sync Impact Report
- Version change: N/A → 1.0.0 (initial ratification)
- Added principles: Native-First, Simplicity, Security, Test-Driven Development, Clean Architecture, Accessibility, Privacy by Design, Real-Time Voice Quality
- Added sections: Technology Stack, Development Workflow, Governance
- Templates status:
  - .specify/templates/plan-template.md — ✅ compatible (Constitution Check section will reference these principles)
  - .specify/templates/spec-template.md — ✅ compatible (scope/requirements align)
  - .specify/templates/tasks-template.md — ✅ compatible (task types cover TDD and security)
- Follow-up TODOs: none
-->

# Voice Agent Constitution

## Core Principles

### I. Native-First

Swift and SwiftUI are the only permitted UI and application frameworks.
No cross-platform layers (React Native, Flutter, Kotlin Multiplatform)
are allowed. The app MUST leverage native iOS APIs directly:

- **AVAudioEngine** for audio capture and processing
- **URLSessionWebSocketTask** for WebSocket connections
- **WebRTC via native bindings** for real-time streaming
- **Keychain Services** for secure credential storage
- **Combine / async-await** for reactive and concurrent flows

Rationale: A voice-first app demands the lowest possible audio latency
and tightest OS integration. Native frameworks eliminate abstraction
overhead and guarantee access to the latest platform capabilities.

### II. Simplicity Over Complexity

Every feature MUST start with the simplest viable implementation.
Additional abstraction layers, frameworks, or indirection are permitted
only when a measurable need is demonstrated (latency, maintainability,
testability). YAGNI applies: do not build for hypothetical future
requirements.

- Prefer standard library solutions over third-party dependencies
- Each new dependency MUST be justified in the PR description
- If a feature can be achieved with fewer moving parts, choose that path

Rationale: Complexity is the primary enemy of shipping. A lean codebase
is easier to audit, debug, and extend.

### III. Security

No secrets (API keys, tokens, certificates) are permitted in source
code, configuration files committed to git, or build artifacts.

- All secrets MUST be stored in iOS Keychain or injected via
  environment/build configuration at compile time
- Network communication MUST use TLS (HTTPS / WSS)
- Authentication tokens MUST have expiration and refresh mechanisms
- User input MUST be validated before transmission to any API
- Third-party dependencies MUST be audited for known vulnerabilities
  before adoption

Rationale: The app handles real-time voice data and communicates with
external AI services. A single leaked credential can compromise the
entire pipeline.

### IV. Test-Driven Development (NON-NEGOTIABLE)

TDD is mandatory for all business logic and service layers:

1. Write failing tests first (Red)
2. Implement the minimum code to pass (Green)
3. Refactor while keeping tests green (Refactor)

Coverage requirements:
- Unit tests for all models, view models, and service classes
- Integration tests for API client ↔ server communication
- UI tests for critical user flows (start conversation, end conversation,
  error recovery)

XCTest is the primary testing framework. Third-party test utilities
(e.g., ViewInspector for SwiftUI) are allowed when they reduce
boilerplate without adding fragility.

Rationale: Voice interactions are stateful and timing-sensitive. Bugs in
audio routing or API sequencing are hard to catch manually. Automated
tests are the safety net.

### V. Clean Architecture

The project MUST follow MVVM (Model–View–ViewModel) with clear
separation of concerns:

- **Models**: Data structures, codable types, domain entities
- **Views**: SwiftUI views — presentation only, no business logic
- **ViewModels**: State management, business logic, API orchestration
- **Services**: Network clients, audio engine wrappers, persistence

Dependencies flow inward: Views → ViewModels → Services → Models.
No layer may reference a layer above it. Protocol-based abstractions
MUST be used at service boundaries to enable testability and
substitution.

Rationale: A clean separation makes the codebase navigable, testable,
and safe to refactor as the product evolves.

### VI. Accessibility

All interactive UI elements MUST have meaningful accessibility labels
and traits. VoiceOver navigation MUST work for every screen. Dynamic
Type MUST be supported for all text elements.

- Accessibility is validated in UI tests
- New screens MUST include an accessibility review in the PR checklist

Rationale: Accessibility is a first-class requirement, not a retrofit.
A voice-first app serves users who may rely heavily on assistive
technology.

### VII. Privacy by Design

The app MUST NOT collect, store, or transmit user data beyond what is
strictly necessary for the current conversation.

- Audio data is streamed in real-time and MUST NOT be persisted locally
  unless the user explicitly opts in
- Conversation history storage (if implemented) MUST be encrypted at
  rest and deletable by the user
- No analytics or tracking SDKs without explicit user consent
- The privacy policy MUST be accessible from within the app

Rationale: Voice data is inherently sensitive. Users must trust that
their conversations are not recorded or shared without consent.

### VIII. Real-Time Voice Quality

Audio latency from user speech to AI response MUST be minimised at
every layer:

- Audio capture MUST use low-latency buffer sizes (≤ 20ms frames)
- WebRTC/WebSocket connections MUST be pre-established before the user
  starts speaking
- Interrupt handling: the user MUST be able to interrupt the AI
  mid-response (barge-in support)
- Graceful degradation: network drops MUST be communicated to the user
  within 2 seconds, with automatic reconnection attempts

Rationale: This is a voice conversation app. Perceptible delay or
failure to handle interrupts breaks the conversational illusion.

## Technology Stack

| Layer | Technology | Version / Target |
|-------|-----------|-----------------|
| Language | Swift | 5.9+ |
| UI Framework | SwiftUI | iOS 17+ |
| Audio | AVAudioEngine | Native |
| Real-Time API | OpenAI Realtime API | WebRTC + WebSocket |
| Function Calling | OpenClaw Gateway | REST / WebSocket |
| Networking | URLSession | Native |
| Auth / Secrets | Keychain Services | Native |
| Testing | XCTest | Native |
| CI/CD | GitHub Actions + Xcode Cloud | — |
| Distribution | TestFlight | Private (no App Store) |
| Min iOS | 17.0 | — |

## Development Workflow

### Branching

- All work happens on feature branches off `main`
- Branch naming: `{type}/{short-description}` (e.g., `feat/audio-capture`,
  `fix/reconnect-logic`, `constitution/voice-agent`)
- One feature or fix per branch — keep PRs focused

### Commits

Conventional Commits are mandatory:

- `feat:` — new feature
- `fix:` — bug fix
- `refactor:` — code restructuring (no behaviour change)
- `test:` — adding or updating tests
- `docs:` — documentation only
- `chore:` — tooling, CI, dependencies

### Pull Requests

- Every change goes through a PR — no direct commits to `main`
- PR description MUST explain what and why
- PR checklist MUST include: tests pass, accessibility reviewed,
  no secrets committed, dependency justification (if new)
- Oscar NEVER merges his own PRs — Emerson approves all merges

### Code Review

- All PRs require at least one approval before merge
- Review focus: correctness, security, performance, accessibility,
  adherence to this constitution

## Governance

This constitution is the highest authority for development decisions
in the Voice Agent project. All PRs and code reviews MUST verify
compliance with these principles.

### Amendment Process

1. Propose amendment via PR with rationale
2. Emerson reviews and approves
3. Update version number following semver:
   - **MAJOR**: Principle removed or fundamentally redefined
   - **MINOR**: New principle added or existing one materially expanded
   - **PATCH**: Clarifications, wording, non-semantic changes
4. Update `Last Amended` date

### Compliance

- Every PR review MUST include a constitution compliance check
- Violations MUST be resolved before merge
- Justified exceptions MUST be documented in the PR description
  with explicit approval from Emerson

**Version**: 1.0.0 | **Ratified**: 2026-03-14 | **Last Amended**: 2026-03-14
