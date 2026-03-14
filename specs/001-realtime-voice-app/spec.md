# Feature Specification: Real-Time Voice Conversation App

**Feature Branch**: `001-realtime-voice-app`
**Created**: 2026-03-14
**Status**: Draft
**Input**: User description: "Real-time voice conversation iOS app using OpenAI Realtime API and OpenClaw Gateway for function calling"

## User Scenarios & Testing

### User Story 1 - Start a Voice Conversation (Priority: P1)

A user opens the app and taps a single button to start a real-time voice conversation with the AI assistant. The user speaks naturally, the AI listens, processes the speech, and responds with a synthesised voice — all in real time with minimal perceptible delay.

**Why this priority**: This is the core value proposition. Without real-time voice interaction, there is no product.

**Independent Test**: Can be fully tested by opening the app, tapping "Start", speaking a question, and receiving an audible AI response within a few seconds.

**Acceptance Scenarios**:

1. **Given** the app is open and idle, **When** the user taps the "Start Conversation" button, **Then** the app begins capturing audio and establishes a real-time connection to the AI service.
2. **Given** a conversation is active, **When** the user speaks a question, **Then** the AI responds audibly within 3 seconds of the user finishing their utterance.
3. **Given** a conversation is active, **When** the user taps "End Conversation", **Then** audio capture stops, the connection is closed, and the app returns to the idle state.
4. **Given** a conversation is active, **When** the AI is responding, **Then** the user sees a visual indicator that the AI is speaking (e.g., animated waveform or pulsing icon).

---

### User Story 2 - Interrupt the AI (Barge-In) (Priority: P1)

While the AI is speaking, the user can interrupt by speaking over it. The AI stops its current response and listens to the new input, then responds to the interruption.

**Why this priority**: Natural conversations require interruption support. Without barge-in, the experience feels robotic and frustrating.

**Independent Test**: Start a conversation, ask a long question that produces a long response, then speak over the AI mid-response and verify it stops and addresses the new input.

**Acceptance Scenarios**:

1. **Given** the AI is actively speaking a response, **When** the user starts speaking, **Then** the AI's audio output stops within 500ms and the system begins processing the user's new input.
2. **Given** the user has interrupted the AI, **When** the user finishes speaking, **Then** the AI responds to the interruption (not the previous context that was cut off).

---

### User Story 3 - AI Calls External Tools via OpenClaw (Priority: P2)

During a conversation, the AI can invoke external tools and agents through the OpenClaw Gateway to perform actions (e.g., check the weather, look up information, control smart home devices). The user experiences this as a seamless part of the conversation — the AI says "Let me check that for you", performs the action, and reports the result.

**Why this priority**: Function calling transforms the app from a simple chatbot into a powerful voice assistant. It is the key differentiator but depends on the core voice conversation working first.

**Independent Test**: Ask the AI to perform an action that requires an external tool (e.g., "What's the weather in Lisbon?") and verify it invokes the tool and reports the result conversationally.

**Acceptance Scenarios**:

1. **Given** a conversation is active, **When** the user asks the AI to perform an action requiring an external tool, **Then** the AI invokes the appropriate tool via OpenClaw Gateway and reports the result within the conversation.
2. **Given** a tool invocation is in progress, **When** the tool takes more than 2 seconds, **Then** the AI provides a verbal acknowledgement (e.g., "One moment...") while waiting for the result.
3. **Given** a tool invocation fails, **When** the error is returned, **Then** the AI informs the user conversationally (e.g., "I wasn't able to check that right now") without exposing technical error details.

---

### User Story 4 - Handle Network Disruptions Gracefully (Priority: P2)

If the network connection drops during a conversation, the user is informed promptly and the app attempts to reconnect automatically. The user does not experience a silent hang or crash.

**Why this priority**: Network reliability is critical for a real-time voice app. Poor error handling destroys user trust.

**Independent Test**: Start a conversation, disable network connectivity, and verify the app notifies the user within 2 seconds and attempts reconnection when connectivity is restored.

**Acceptance Scenarios**:

1. **Given** a conversation is active, **When** the network connection drops, **Then** the user is notified visually and audibly within 2 seconds (e.g., "Connection lost, trying to reconnect...").
2. **Given** the connection has been lost, **When** network connectivity is restored, **Then** the app automatically reconnects and resumes the conversation without requiring the user to restart.
3. **Given** reconnection fails after 3 attempts, **When** the app gives up, **Then** the user is informed and offered a manual "Retry" option.

---

### User Story 5 - Secure Authentication and Token Management (Priority: P2)

The app securely authenticates with the OpenAI Realtime API and OpenClaw Gateway without exposing secrets. Tokens are stored securely and refreshed automatically before expiration.

**Why this priority**: Security is non-negotiable per the constitution. The app handles voice data and API credentials that must be protected.

**Independent Test**: Verify that no API keys appear in the app bundle, that tokens are stored in the iOS Keychain, and that expired tokens are refreshed without user intervention.

**Acceptance Scenarios**:

1. **Given** the app is installed, **When** inspecting the app bundle, **Then** no API keys, tokens, or secrets are found in plaintext.
2. **Given** the app needs to authenticate, **When** credentials are required, **Then** they are retrieved from the iOS Keychain (not UserDefaults or files).
3. **Given** an authentication token is about to expire, **When** the expiration window is reached, **Then** the app refreshes the token automatically in the background without interrupting the conversation.

---

### User Story 6 - Accessible Voice Experience (Priority: P3)

Users with visual impairments can navigate the app using VoiceOver. All interactive elements have meaningful labels. The conversation state (idle, listening, AI speaking, error) is announced to assistive technology.

**Why this priority**: Accessibility is a constitutional principle. A voice-first app especially must work well with assistive technology.

**Independent Test**: Enable VoiceOver on the device, navigate the entire app, start and complete a conversation using only VoiceOver gestures.

**Acceptance Scenarios**:

1. **Given** VoiceOver is enabled, **When** the user navigates to the "Start Conversation" button, **Then** VoiceOver announces a meaningful label (e.g., "Start voice conversation, button").
2. **Given** a conversation is active with VoiceOver, **When** the conversation state changes (listening → AI speaking → idle), **Then** VoiceOver announces the state change.
3. **Given** an error occurs, **When** VoiceOver is active, **Then** the error message is announced immediately.

---

### Edge Cases

- What happens when the user denies microphone permission? → App shows a clear explanation and deep-links to Settings.
- What happens when another app takes audio focus (e.g., incoming call)? → Conversation pauses gracefully and can be resumed.
- What happens when the device is on low battery / Low Power Mode? → App continues to function; no special degradation needed for MVP.
- What happens when the AI returns an empty or malformed response? → App handles gracefully with a generic "I didn't catch that, could you repeat?" response.
- What happens when the OpenClaw Gateway is unreachable but OpenAI is fine? → AI continues the conversation normally but tool calls fail gracefully (User Story 4 error handling applies).

## Requirements

### Functional Requirements

- **FR-001**: The app MUST capture audio from the device microphone in real time with low-latency buffering (≤ 20ms frames).
- **FR-002**: The app MUST establish a real-time connection to the OpenAI Realtime API (via WebRTC or WebSocket) for speech-to-speech interaction.
- **FR-003**: The app MUST play AI-generated audio responses through the device speaker in real time as they are streamed.
- **FR-004**: The app MUST support barge-in — detecting when the user speaks while the AI is responding and interrupting the AI's audio output.
- **FR-005**: The app MUST connect to the OpenClaw Gateway to enable function calling (tool use) during conversations.
- **FR-006**: The app MUST display a clear visual indicator of the current conversation state (idle, listening, AI speaking, processing, error).
- **FR-007**: The app MUST detect network disconnections and notify the user within 2 seconds.
- **FR-008**: The app MUST attempt automatic reconnection when network connectivity is restored.
- **FR-009**: The app MUST store all credentials and tokens in the iOS Keychain.
- **FR-010**: The app MUST refresh authentication tokens automatically before expiration.
- **FR-011**: The app MUST request microphone permission with a clear usage description and handle denial gracefully.
- **FR-012**: The app MUST support VoiceOver for all interactive elements and conversation state changes.
- **FR-013**: The app MUST support Dynamic Type for all text elements.
- **FR-014**: The app MUST provide a single-tap interface to start and end conversations.
- **FR-015**: The app MUST handle audio focus interruptions (e.g., incoming calls) by pausing and allowing resumption.

### Key Entities

- **Conversation**: Represents an active voice session — includes connection state, audio streams, and conversation context.
- **Tool Invocation**: A function call made by the AI via OpenClaw Gateway — includes tool name, parameters, result, and status.
- **Authentication Token**: Credentials for OpenAI and OpenClaw APIs — stored securely, auto-refreshed.
- **Conversation State**: The current phase of interaction — idle, listening, AI speaking, processing, error, reconnecting.

## Success Criteria

### Measurable Outcomes

- **SC-001**: Users can start a voice conversation with a single tap and receive an AI response within 3 seconds of finishing their utterance.
- **SC-002**: Barge-in interruption is detected and AI audio stops within 500ms of the user starting to speak.
- **SC-003**: Tool invocations via OpenClaw complete and the result is spoken to the user within 5 seconds (excluding external tool processing time).
- **SC-004**: Network disconnections are detected and communicated to the user within 2 seconds.
- **SC-005**: The app passes a full VoiceOver navigation test — all screens and states are accessible.
- **SC-006**: Zero API keys or secrets are present in the compiled app bundle.
- **SC-007**: Token refresh happens transparently — users never experience an authentication-related interruption during a conversation.
- **SC-008**: 90% of first-time users can successfully start and complete a voice conversation without guidance.

## Assumptions

- The OpenAI Realtime API supports WebRTC and/or WebSocket connections for real-time audio streaming.
- The OpenClaw Gateway exposes a REST or WebSocket API for function calling that the app can invoke during a conversation.
- The app targets iOS 17+ as specified in the constitution, allowing use of the latest Swift concurrency and SwiftUI features.
- Distribution is via TestFlight only (no App Store review constraints for MVP).
- No conversation history persistence is required for MVP — each session is ephemeral.
- The app supports a single concurrent conversation (no multi-session support needed).
- Audio output uses the device's default speaker/earpiece; Bluetooth audio routing is not required for MVP.
