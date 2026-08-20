---
title: Mobile Coding Agent Gateway Design
status: active
category: design
tags: [mobile, react-native, expo, audio, files, coding-agent, acp, gateway, codex, claude, pi]
related:
  - agent-runtime-framework-design
  - implementation-invariants
  - security-and-data-boundaries
---

# Mobile Coding Agent Gateway Design

## Status

This is the active design for the mobile coding-agent gateway. It is the maintained
source of architectural and product decisions for implementation and review.

## Guiding Product Principle

The primary product objective is to make using a coding agent from a mobile phone
seamless and highly productive. Design and implementation choices should:

- minimize prompts, confirmations, approvals, and mobile operating-system
  permissions when the system can safely proceed under explicit server-side policy
- maximize agent capability and autonomy within the configured capability ceiling
- preserve fast access to human judgment, control, and recovery when the agent is
  materially blocked, an important choice is ambiguous, or policy requires it

When tradeoffs remain, prefer fewer interruptions and greater useful capability,
provided actions remain explicitly configured, observable, and recoverable where
practical.

The discussion-approved decisions incorporated in this draft are:

1. Use stable Agent Client Protocol (ACP) v1 semantics as the common coding-agent
   interface. Run all Codex-, Claude-, and pi-specific adapters beside the coding
   agents on the virtual machine. Put a durable, mobile-oriented gateway protocol
   between the mobile app and that ACP boundary.
2. Build the Android and iOS clients from one React Native and TypeScript codebase
   using Expo development builds, with Expo and maintained React Native modules for
   audio, text, files, local persistence, security, and notifications.
3. Treat the complete coding interaction as a durable product task containing one
   workspace assignment and an ordered series of agent turns. Separate command
   delivery, native-agent execution, repository state, and human review so that
   completion and recovery are explicit rather than inferred from a final message.
4. Start with a single-user, self-hosted deployment where the gateway, runner, and
   Codex adapter share one VM. The phone reaches the gateway over a private network;
   agent-native ports remain local to the VM.
5. Make authentication, limits, filesystem scope, command execution, network use,
   privileged operations, and external actions server-configurable. Server startup
   policy defines the capability ceiling; a mobile client can select or request only
   a subset of that ceiling.
6. Optimize for promptless productive use. A named policy profile classifies each
   operation as `allow`, `ask`, or `deny`; ordinary configured work proceeds without
   mobile approval, while material questions and explicitly interactive policy rules
   become durable mobile requests.
7. Use Codex app-server for the first vertical slice. Add Claude and pi behind the
   same VM-side adapter interface after the Codex path and common conformance suite
   are working.

## 1. Context

The product should let a human interact with a coding agent from a mobile app. The
human can submit text or recorded speech, follow the agent's work, respond to
questions and permission requests, interrupt work, and receive the result. The
coding agent runs against a repository on a virtual machine (VM).

The initial mobile client may be Android, followed by iOS. The system should support
at least:

- OpenAI Codex
- Anthropic Claude Code
- pi coding agent

Each coding agent has a different native integration surface. The mobile app should
not need to implement or track those differences.

## 2. Goals

- Present one mobile interaction model across Codex, Claude, and pi.
- Stream assistant messages, plans, tool activity, terminal activity, and status.
- Preserve agent questions and policy-driven approvals without requiring routine
  mobile interaction for operations already authorized by server configuration.
- Resume after the mobile app, network, gateway, runner, or agent process reconnects.
- Keep provider credentials and repository access off the mobile device.
- Allow agent-native features without weakening the common protocol.
- Make provider adapters independently replaceable and testable.
- Support text first and audio-to-text input without coupling speech processing to
  a particular coding agent.

## 3. Non-goals

- Reimplementing the Codex, Claude, or pi agent loops.
- Letting the mobile app exceed the server-configured shell, filesystem, network,
  privilege, or external-action capability ceiling.
- Treating MCP as the client-to-agent control protocol.
- Guaranteeing that every agent exposes identical capabilities.
- Standardizing raw chain-of-thought or other private model reasoning.
- Making the coding-agent process itself publicly reachable from the internet.

## 4. Decision 1: Communication Architecture

### 4.1 Decision

Adopt three protocol layers:

1. **Mobile gateway protocol** over authenticated HTTPS and secure WebSocket (WSS).
   This layer owns mobile authentication, artifact upload, durable event
   delivery, reconnect, push-notification integration, and multi-device concerns.
2. **ACP v1 semantic boundary** inside the VM runner. This layer normalizes sessions,
   prompts, streamed updates, cancellation, capabilities, permissions, and
   elicitation across coding agents.
3. **Agent-native protocol** behind a replaceable adapter: Codex app-server, Claude
   Agent SDK or stream-json, and pi RPC.

For the first deployment, all three logical layers run on one VM. The mobile client
connects to the gateway through the private network, the gateway talks to the runner
over loopback or a Unix-domain socket, and the runner reaches adapters and native
agents over local IPC. Keeping the boundaries logical preserves a later relay or
multi-runner path without imposing one on the initial deployment.

The mobile app contains one gateway client. Provider-specific adapters run only on
the VM side. Provider-specific UI is capability-driven rather than implemented as
separate mobile protocol stacks.

### 4.2 Why ACP

ACP is designed for communication between a coding agent and a rich client. Its
interaction model includes session lifecycle, prompts, streamed session updates,
tool activity, terminal output, plans, cancellation, permission requests, and
capability negotiation. The ACP registry currently contains adapters for Codex,
Claude Agent, and pi.

ACP should be treated as a semantic and adapter boundary, not as an assumption that
every agent behaves identically. The gateway must preserve capability information
and may carry namespaced provider extensions when a feature has no common ACP form.

### 4.3 Why not expose raw ACP directly to mobile

Stable ACP is centered on a client spawning or connecting to a local agent over
stdio. ACP's remote Streamable HTTP and WebSocket transport is still a draft as of
this design, and its proposal does not yet provide durable event replay through
`Last-Event-ID`.

Mobile networks disconnect frequently, and mobile operating systems suspend
background sockets. A production mobile protocol therefore needs concerns that do
not belong in an agent adapter:

- application authentication and device authorization
- durable ordered events and replay cursors
- idempotent command submission
- large artifact transfer
- push notifications
- retention and deletion policies
- runner discovery and routing

The mobile protocol should reuse ACP concepts and content types where practical so
that it can converge toward standardized remote ACP after that transport stabilizes.

## 5. Decision 2: Mobile Framework and Media/File Capabilities

### 5.1 Decision

Build the Android and iOS applications from one React Native and TypeScript codebase
using the current stable Expo SDK. Use Expo development builds from the beginning;
Expo Go may be used for isolated experiments but is not the product runtime.

This choice fits the product because the mobile application is primarily a
streaming conversation and control interface. It also fits this repository's
existing React and TypeScript UI experience and allows generated gateway protocol
types to be shared between web and mobile clients.

Native Kotlin or Swift modules remain available through the Expo Modules API when a
required feature cannot be implemented by a maintained Expo or React Native module.
Native escape hatches must stay behind narrow TypeScript interfaces so the shared
application remains platform-independent.

Do not pin a long-lived design document to an exact Expo SDK version. At
implementation time, select a stable SDK, commit the lockfile, use `expo install` to
resolve compatible native-module versions, and upgrade deliberately with Android
and iOS regression testing.

### 5.2 Selected library baseline

| Capability | Selected library or API | Intended use |
|---|---|---|
| Application shell and navigation | React Native, TypeScript, and `expo-router` | Shared Android/iOS screens, typed routes, deep links, and notification routing |
| Live agent connection | React Native global `WebSocket` | Authenticated WSS commands and live events while the app is active |
| REST and uploads | React Native `fetch` | Authentication, session history, and artifact transfer |
| Device speech-to-text | `expo-speech-recognition` | Push-to-talk transcription through Android and iOS native recognition APIs |
| Audio recording and playback | `expo-audio` | Optional retained recording and playback of generated audio artifacts |
| Device text-to-speech | `expo-speech` | Optional spoken playback of final agent responses |
| File selection | `expo-document-picker` | Android/iOS system document picker |
| Local files and downloads | `expo-file-system` | Temporary uploads, downloaded artifacts, and controlled cache storage |
| File export | `expo-sharing` | System share sheet and open-with workflows |
| Images and camera, when added | `expo-image-picker` | Photo-library and camera attachment input |
| Product credentials | `expo-secure-store` | Small secrets such as refresh tokens and a local database key |
| Local session cache | `expo-sqlite` | Event cursor, session summaries, outbox, drafts, and limited offline cache |
| Push notifications | `expo-notifications` | Approval, elicitation, failure, and completion notifications |
| Authentication redirects, if later needed | `expo-auth-session` | Deferred OIDC/OAuth authorization-code flow with PKCE; version 1 uses device pairing |
| Long event and conversation lists | `@shopify/flash-list` | Virtualized messages, tool activity, and audit entries |
| Agent Markdown and code output | `react-native-enriched-markdown` | Streaming CommonMark/GFM, code highlighting, and accessible native rendering |
| Protocol validation | Generated TypeScript types plus `zod` | Compile-time types and runtime validation of untrusted gateway messages |

Prefer this focused baseline over adding a general state-management framework
immediately. Gateway state should have explicit repositories backed by SQLite, and
live events should be applied through a deterministic session reducer. Add a UI
state library only if screen-local and cross-screen state becomes difficult to
manage with React hooks and the repository layer.

### 5.3 Text input and output

- Use a multiline React Native `TextInput` for prompts and follow-up messages.
- Persist unsent drafts in SQLite, scoped to a gateway session.
- Render the conversation and event timeline with `FlashList`.
- Render agent prose with `react-native-enriched-markdown`.
- Render terminal output and diffs with separate virtualized monospace components;
  do not treat arbitrarily large logs or diffs as Markdown.
- Represent large outputs as downloadable artifacts and fetch only the visible or
  requested portion.
- Validate and sanitize links before opening them outside the application.

The mobile app should display agent reasoning only when the selected protocol
explicitly marks content as user-visible. It must not infer or request private model
reasoning.

### 5.4 Audio input

The first audio experience is push-to-talk, not a continuous voice call:

1. Request microphone permission in context when the human first records.
2. Use `expo-speech-recognition` to invoke Android `SpeechRecognizer` or Apple's
   Speech framework and produce text on the mobile side.
3. Default to `requiresOnDeviceRecognition`; check locale and model availability
   before recording and offer the platform's model-download flow where supported.
4. If on-device recognition is unavailable, fail closed to typed input unless the
   human has explicitly enabled network-backed system recognition in mobile
   settings. This fallback may send audio to Apple, Google, or the configured system
   recognizer, but it still does not upload raw audio to this product's gateway.
5. Put the transcript in the normal editable prompt composer. Pressing Send confirms
   it; do not add a separate confirmation dialog. A configurable auto-send mode may
   submit a final transcript directly when desired.
6. Submit the text through the same idempotent prompt command used for typed input.

Do not persist or upload raw audio by default. `expo-audio` remains available for an
explicit record-and-attach workflow, but that is separate from ordinary dictation
and follows artifact retention policy. Device keyboard dictation is also compatible
because it produces canonical text.

Continuous low-latency duplex audio is deferred. If it becomes a primary product
requirement, evaluate WebRTC and a dedicated native audio-session module inside an
Expo development build. Do not send a continuous microphone stream through the
agent event WebSocket.

### 5.5 Audio output

Provide two compatible output modes:

1. **Device TTS:** use `expo-speech` to read the final agent response. This is the
   initial implementation because it adds no server-generated media and works with
   device-installed voices.
2. **Generated speech artifact:** optionally generate speech at the gateway, return
   an authorized audio artifact, and play it with `expo-audio`. This provides more
   consistent voices and replay controls at the cost of latency, storage, and
   service usage.

Do not speak each streamed token. Buffer complete sentences or paragraphs, and
default to speaking only the final answer. Code blocks, terminal output, diffs, and
tool logs should be skipped unless the human explicitly requests them.

Background audio playback may be enabled with the native configuration provided by
`expo-audio`. Background microphone recording is not required for the initial
push-to-talk design and should remain disabled to reduce privacy and battery risk.

### 5.6 File input and output

For file input:

- Use the system picker through `expo-document-picker`.
- Validate the MIME type, extension, size, and permitted count on both mobile and
  gateway sides.
- Upload binary content over HTTPS, preferably using a gateway upload record or a
  short-lived presigned URL.
- Send only the resulting artifact reference in commands and WebSocket events.
- Avoid base64 encoding large files in JSON.

The gateway stores each upload in a session-specific directory outside the
repository. The runner grants the agent read-only access to that exact directory;
content enters the worktree only through an explicit copy requested by the human or
agent workflow.

For file output:

- Receive artifact metadata in the ordered event stream. An authorized artifact may
  originate from the worktree, the session directory, or any canonical VM path
  permitted by server startup policy; configuring `/` as a download root permits
  arbitrary VM paths.
- Download on demand with `expo-file-system`.
- Preview allowlisted text and image formats in the app.
- Use `expo-sharing` for PDFs, archives, and formats handled better by another app.
- Require an explicit tap before opening untrusted output. A configured workflow may
  download an artifact without an additional approval prompt.
- Never automatically execute, install, or open an executable or unknown file type.

The runner resolves symlinks before path authorization. It may serve regular files
and create archives from authorized directories, but it always rejects device files,
sockets, and other special filesystem objects.

Local uploads and downloads are runtime data. Cache them minimally, delete them on
logout or expiry, and do not include their content in application logs.

### 5.7 Local persistence and secrets

Use `expo-secure-store` only for small secrets. Do not put conversations, source
files, audio, or large serialized state in secure key/value storage.

Use SQLite for:

- last applied event sequence per session
- client command outbox and idempotency keys
- lightweight session summaries
- unsent drafts
- artifact metadata
- a bounded event cache when offline access is explicitly enabled

Full offline transcript caching is configurable. The default first version persists
only cursors, drafts, summaries, and bounded recently viewed content, then refetches
authorized history from the gateway. If longer offline content storage is enabled,
use SQLCipher support with a key held in secure storage and apply the configured
device-cache retention window.

### 5.8 Foreground, background, and notifications

The application must not rely on maintaining a WebSocket while backgrounded. Mobile
background-task APIs are deferrable and operating-system scheduled, not a mechanism
for continuous live execution.

Use this lifecycle instead:

- Keep the authenticated WebSocket while the app is active.
- Persist the last applied event sequence before acknowledging delivery.
- Close or tolerate loss of the socket when the app is suspended.
- Let the coding agent continue on the VM and let the gateway retain events.
- When enabled, send an APNs/FCM push notification for durable user action, failure,
  or completion. The payload contains only an opaque session/event identifier.
- Deep-link notification taps to the relevant session.
- On foreground or reconnect, replay events after the saved sequence before
  switching back to live delivery.
- Use background tasks only for opportunistic cleanup or bounded synchronization.

Push is deployment-configurable because it requires outbound access to platform
services. When disabled, the app uses foreground reconnect and explicit refresh.

### 5.9 Build and test implications

- Maintain one shared TypeScript application with platform-specific files only when
  behavior genuinely differs.
- Produce Android and iOS development builds early; audio sessions, notifications,
  background behavior, file providers, and secure storage must be tested on physical
  devices.
- iOS still requires Apple signing and Xcode-based build infrastructure even though
  most application code is shared.
- Run unit tests for protocol parsing and reducers, component tests for the main
  interaction states, and device-level tests for recording, uploads, push routing,
  interruption, reconnect, and permission flows.
- Treat the mobile gateway schemas as generated artifacts from a versioned source
  contract rather than manually maintaining duplicate TypeScript interfaces.

### 5.10 Alternatives considered

- **Flutter:** viable and the preferred fallback for a Dart-oriented team, but it
  cannot reuse the repository's React/TypeScript experience or generated TypeScript
  protocol client.
- **Kotlin and Compose Multiplatform:** production-capable on Android and iOS and a
  strong choice for an Android/Kotlin-heavy team, but it introduces a new language
  and more direct platform-integration work for this repository.
- **Separate native Android and iOS apps:** gives maximum native control but doubles
  UI, protocol, storage, and recovery work before the product requirements justify
  it.
- **Progressive web app:** insufficient as the primary client because dependable
  background behavior, native audio sessions, file integration, notifications, and
  secure credential handling are central product requirements.

React Native with Expo should be revisited only if a measured requirement cannot be
met through a maintained Expo module or a small, isolated native module.

## 6. Decision 3: End-to-End Coding Task Contract

### 6.1 Decision

Model a mobile coding interaction as four related but distinct durable records:

1. A **task** expresses the human's desired outcome and remains open across
   follow-up turns until the human accepts or closes it.
2. A **session** binds one provider-native conversation to one authorized workspace
   assignment and a versioned capability snapshot.
3. A **turn** begins with exactly one new prompt, steer, follow-up, or answer and
   ends only when the native agent settles, fails, or confirms cancellation.
4. A **command** records delivery of a state-changing request from a client through
   the gateway and runner. Command delivery state must not be used as turn state.

The initial implementation should permit at most one active turn per session and,
by default, one active agent turn on the VM. Additional sessions may be queued. The
VM-wide concurrency limit is configurable according to available resources.
Steering and queued follow-ups are explicit commands against the active turn; they
are not parallel turns. A provider adapter may advertise greater concurrency later,
but the gateway must not infer it from transport concurrency.

### 6.2 Sources of authority

No single log is authoritative for the entire product:

| Concern | Authoritative source | Reconciliation implication |
|---|---|---|
| Mobile command acceptance and event delivery | Gateway command/event store | A device can replay product events but cannot prove native execution from delivery alone |
| Agent conversation and turn execution | Native agent session through the adapter | The runner must query or resume the native session before replaying an ambiguous mutation |
| Files, branch, and working-tree changes | Assigned VM workspace and Git | Agent messages and diff summaries must be verified against the workspace |
| Human approvals and task acceptance | Gateway product state | A native approval or final message does not imply task acceptance |
| Provider credentials and agent authentication | VM-side provider credential store | The gateway exposes readiness, never credentials |

The gateway event log is a durable projection of these sources. It must preserve
their identifiers and versions so that inconsistencies can be detected instead of
hidden.

### 6.3 Complete lifecycle

```mermaid
flowchart TD
    A["Human authenticates mobile device"] --> B["Select enrolled runner and allowlisted repository"]
    B --> C{"Runner, agent, and provider authentication ready?"}
    C -->|"No"| C1["Show actionable readiness error"]
    C -->|"Yes"| D["Create task and isolated workspace assignment"]
    D --> E["Record baseline commit, branch, dirty state, policy, and capabilities"]
    E --> F["Create or resume native agent session"]
    F --> G["Stage canonical text and uploaded artifact references"]
    G --> H["Persist prompt command and assign command ID"]
    H --> I["Runner delivers once and records native correlation"]
    I --> J["Agent turn running"]
    J --> K{"Agent needs a tool, permission, or answer?"}
    K -->|"Policy auto-allows"| L["Execute under snapshotted capability policy"]
    K -->|"Policy asks or answer required"| M["Persist request; notify; wait for one valid resolution"]
    K -->|"Beyond capability ceiling"| K1["Deny with structured reason"]
    K1 --> J
    M --> J
    L --> N["Stream progress; verify files and command outcomes"]
    N --> J
    J --> O{"Native turn settled?"}
    O -->|"No"| J
    O -->|"Cancelled or failed"| P["Reconcile late events and workspace state"]
    O -->|"Completed"| Q["Build structured result from agent output and verified workspace"]
    P --> Q
    Q --> R["Present final reply, diff, tests, artifacts, warnings, usage, and Git state"]
    R --> S{"Optional human action"}
    S -->|"Continue or request changes"| G
    S -->|"Accept"| T["Mark task accepted"]
    S -->|"Close"| U["Mark task closed"]
    S -->|"No action"| W
    T --> V{"Future publish capability enabled and authorized?"}
    V -->|"No"| W["Retain or clean workspace per policy"]
    V -->|"Yes"| X["Commit, push, PR, deploy, or external write under explicit scope"]
    X --> W
    U --> W
```

Runner, adapter, or native-agent failure can enter recovery from any nonterminal
turn state. Recovery must reconcile the native session and workspace before the
session accepts another mutating command.

### 6.4 Canonical states

Task states:

- `open`
- `agent_working`
- `review_ready`
- `accepted`
- `closed`

Session states:

- `provisioning`
- `ready`
- `busy`
- `waiting_for_user`
- `reconciling`
- `recovery_required`
- `closing`
- `closed`
- `failed`

Turn states:

- `queued`
- `starting`
- `running`
- `waiting_for_user`
- `cancelling`
- `completed`
- `failed`
- `cancelled`
- `delivery_unknown`

Command delivery states:

- `received`: authenticated and validated by the gateway
- `persisted`: command and idempotency key committed durably
- `dispatched`: offered to the owning runner
- `accepted`: runner has durably accepted responsibility
- `native_correlated`: runner recorded the native turn or request identifier
- `settled`: corresponding operation reached a terminal outcome
- `rejected`: command was never accepted for execution
- `delivery_unknown`: delivery may have occurred but cannot yet be proven

Terminal native states map to the closest common state while retaining the native
stop reason. For example, token exhaustion, refusal, maximum agent turns, and a
normal end are not all equivalent even if the provider reports them through one
completion channel.

### 6.5 Prompt and user-action classification

Every inbound human action must declare one of these intents:

- `new_turn`: start work when no turn is active
- `steer`: redirect the identified active turn
- `follow_up`: enqueue work after the active turn settles
- `elicitation_answer`: answer one pending agent question
- `permission_decision`: resolve one pending approval request
- `cancel_turn`: request cancellation of one active turn
- `task_accept`: accept the presented result
- `task_close`: close the task without accepting the result

The gateway must not infer an approval or elicitation answer from an ordinary chat
message. Commands against existing state include an expected task, session, turn,
or request revision so stale devices receive a conflict instead of changing newer
state.

Before a prompt becomes eligible for delivery:

- audio has become canonical text; pressing Send is confirmation unless configured
  auto-send is enabled
- every attachment upload is complete and bound by artifact ID, size, MIME type,
  and content hash
- configured malware and content checks have completed
- the workspace and capability snapshot still authorize the requested content
- the client-generated command ID and idempotency key are durably recorded

### 6.6 Workspace and Git transaction model

The safest initial default is one runner-created Git worktree per task, based on an
allowlisted repository and ref. A resumed session reuses its assigned worktree. The
runner records at least:

- repository and workspace IDs
- canonical worktree path, resolving symlinks before authorization
- baseline commit and branch or detached-head state
- initial dirty state and untracked-file policy
- owning task/session and lease revision
- current commit, changed paths, and workspace health

A pre-existing dirty workspace is rejected in the first version. Each task receives
a runner-created Git worktree from a user-selected ref beneath a configured
repository root.

Only one mutating session may hold a workspace lease at a time. Read-only sessions
may share a repository only when the runner can guarantee that their view will not
change unexpectedly. Lease expiry never grants permission to delete a worktree;
cleanup is a separate, recoverable operation.

The agent may edit files, run commands and local validation, access the network, and
create a local commit when the session policy permits it. A commit is created only
when requested by the human or selected workflow; turns are not committed
automatically. Push, pull-request creation, deployment, messaging, purchasing, and
other external mutations are outside the first-version capability set. Later
versions may expose them as independently configurable capabilities. A final reply
claiming that tests passed or files changed is advisory; the runner derives the
final Git state and records executed validation commands and exit status
independently.

### 6.7 Structured completion and human review

A settled turn produces a structured result, even when it failed or was cancelled:

```json
{
  "turnId": "turn_opaque",
  "status": "completed",
  "stopReason": "end_turn",
  "assistantFinal": "User-visible final response",
  "changedFiles": [],
  "diffArtifactId": "artifact_or_null",
  "validationRuns": [],
  "artifacts": [],
  "gitStateBefore": {},
  "gitStateAfter": {},
  "warnings": [],
  "pendingActions": [],
  "usage": {},
  "providerMeta": {}
}
```

`assistantFinal` comes from the adapter's authoritative completed message, not from
concatenating unconfirmed deltas. Workspace fields come from runner inspection, not
from model text. Large diffs and logs remain authorized artifacts.

Turn completion moves the task to `review_ready`; it does not mark it `accepted`.
Acceptance is optional metadata, not a modal gate: the human may immediately send a
follow-up, leave the task in review, accept it, or close it. No change requires a
desktop review; the mobile app provides the full paginated diff and terminal output
on demand. Publishing actions remain distinct capabilities so that reviewing code
does not implicitly authorize an external side effect.

## 7. Component and Communication Flow

```mermaid
flowchart LR
    subgraph Phone["React Native and Expo mobile app"]
        UI["Android or iOS UI"]
        STT["Native speech recognition<br/>on-device by default"]
        TTS["Native text-to-speech"]
        Client["Common gateway client"]
        UI <--> Client
        UI --> STT -->|"editable text"| Client
        Client -->|"final response"| TTS --> UI
    end

    subgraph VM["Single-user coding-agent VM"]
        API["Gateway HTTPS API<br/>pairing, sessions, artifacts, history"]
        WS["Gateway WSS broker<br/>commands and live events"]
        Log[("SQLite command and event store")]
        Runner["Runner daemon<br/>workspace and process policy"]
        Common["ACP-shaped adapter boundary<br/>common events plus extensions"]
        Push["Optional APNs or FCM notifier"]

        API <--> Log
        WS <--> Log
        Log --> Push
        API <-->|"loopback or Unix socket"| Runner
        WS <-->|"loopback or Unix socket"| Runner
        Runner <--> Common

        subgraph CodexFlow["Codex first"]
            CodexAdapter["Codex adapter"]
            Codex["codex app-server"]
            CodexAdapter <-->|"JSON-RPC over JSONL stdio"| Codex
        end

        subgraph ClaudeFlow["Claude later"]
            ClaudeAdapter["Claude adapter"]
            Claude["Claude Agent SDK or CLI"]
            ClaudeAdapter <-->|"SDK stream or stream-json"| Claude
        end

        subgraph PiFlow["pi later"]
            PiAdapter["pi adapter"]
            Pi["pi --mode rpc"]
            PiAdapter <-->|"bidirectional JSONL RPC"| Pi
        end

        Common <--> CodexAdapter
        Common <--> ClaudeAdapter
        Common <--> PiAdapter
    end

    Client <-->|"HTTPS over private network"| API
    Client <-->|"live WSS over private network"| WS
    Push -.->|"opaque attention or completion ID"| UI
```

Only the gateway is reachable from the phone. Native agent protocols remain local
to the VM. A later relay or separate runner can replace the loopback transport
without changing the mobile protocol.

## 8. End-to-End Turn, Approval, and Reconnect Flow

```mermaid
sequenceDiagram
    autonumber
    actor Human
    participant Mobile as Mobile app
    participant Gateway as Gateway and event log
    participant Runner as VM runner
    participant Adapter as Selected ACP adapter
    participant Agent as Codex, Claude, or pi

    Human->>Mobile: Enter text or use push-to-talk
    opt Audio input
        Mobile->>Mobile: Transcribe with native speech recognition
        Mobile->>Mobile: Place editable transcript in prompt composer
    end
    Mobile->>Gateway: Submit prompt with idempotency key
    Gateway->>Gateway: Persist command and expected session revision
    Gateway-->>Mobile: Return durable command ID and persisted state
    Gateway->>Runner: Deliver normalized prompt command
    Runner->>Runner: Accept command and reserve one active turn
    Runner->>Adapter: ACP session/new, resume, or prompt
    Adapter->>Agent: Translate to native agent request
    Agent-->>Adapter: Native request or turn correlation
    Adapter-->>Runner: Record native correlation before acknowledging start
    Runner-->>Gateway: Command accepted and turn started

    loop Streaming work
        Agent-->>Adapter: Native text, plan, tool, terminal, or status event
        Adapter-->>Runner: ACP session update
        Runner-->>Gateway: Normalized event
        Gateway->>Gateway: Append event and assign sequence
        Gateway-->>Mobile: Stream durable event over WSS
    end

    alt Operation is auto-allowed by policy
        Runner->>Adapter: Continue without mobile approval
        Adapter->>Agent: Return allowed tool result or authorization
    else Agent requires policy decision or user input
        Agent-->>Adapter: Native approval or elicitation request
        Adapter-->>Runner: ACP permission or elicitation request
        Runner-->>Gateway: Persistable user-action request
        Gateway-->>Mobile: Stream request and optionally send push notification
        Human->>Mobile: Approve, deny, or answer
        Mobile->>Gateway: Submit decision with request ID, revision, and idempotency key
        Gateway->>Runner: Deliver decision
        Runner->>Adapter: ACP response
        Adapter->>Agent: Native response
    else Operation exceeds capability ceiling
        Runner->>Adapter: Deny with structured policy reason
        Adapter->>Agent: Return denial
    end

    opt Mobile disconnects
        Mobile--xGateway: WSS connection closes
        Agent-->>Adapter: Work continues
        Adapter-->>Runner: Continued ACP updates
        Runner-->>Gateway: Persist events while mobile is offline
        Mobile->>Gateway: Reconnect with last received event sequence
        Gateway-->>Mobile: Replay missing events, then resume live stream
    end

    Agent-->>Adapter: Native turn settles with stop reason
    Adapter-->>Runner: Authoritative completed message and native outcome
    Runner->>Runner: Inspect Git state, changes, artifacts, and validation results
    Runner-->>Gateway: Structured turn result
    Gateway-->>Mobile: Review-ready result and completion state
    Human->>Mobile: Optionally continue, accept, or close
```

## 9. Component Responsibilities

### 9.1 Mobile app

- Pair once with a QR code or short code generated on the VM, then store a revocable
  per-device refresh credential in platform secure storage and refresh short-lived
  access tokens without interrupting the human.
- Select a runner, workspace, agent type, and supported configuration.
- Capture typed text, mobile-side speech transcription, and supported attachments.
- Render normalized messages, plans, tool calls, terminal output, diffs, statuses,
  permission requests, and agent questions.
- Store only short-lived credentials in the operating system's secure credential
  storage.
- Reconnect using the last durably received event sequence.
- Keep command outbox entries until the gateway confirms their durable command ID
  and current delivery state.
- Distinguish previews and deltas from authoritative completed messages.
- Resolve a permission or elicitation request only when its identifier and revision
  still match the pending request.
- Never store provider API keys or VM login credentials.
- Request microphone permission only when dictation is first used, notification
  permission only when push is enabled, and camera permission only when an image is
  captured. Use the system document picker without requesting broad storage access.

### 9.2 Gateway

- Authenticate the single user and independently revocable paired devices.
- Authorize users against runner and workspace identifiers.
- Route commands to the owning runner.
- Append commands, state transitions, permissions, and output events to an ordered
  event log.
- Commit command acceptance and a delivery-outbox record atomically.
- Deduplicate commands by user, session, operation, and idempotency key, returning
  the original command result for a duplicate.
- Maintain command, turn, session, task, and pending-user-action projections with
  optimistic revisions.
- Replay missed events and expose session history.
- Store or broker attachments outside the event payload.
- Accept canonical transcript text and integrate optional push notifications.
- Apply retention, redaction, rate-limit, and deletion policies.
- Ensure only one device wins resolution of a pending user action; later or stale
  responses receive the already-resolved state.
- Emit push notifications containing only the minimum metadata needed to deep-link
  into the authenticated app.
- Synchronize session state across paired devices while using revision checks so
  only one device wins each state-changing command or pending-action resolution.

The event log is authoritative for delivery to mobile devices. It is not the
authoritative source of a coding agent's private internal state or repository state.

### 9.3 VM runner

- Connect to the colocated gateway over loopback or a Unix-domain socket. A future
  remote-runner mode may use an outbound mutually authenticated connection.
- Map public workspace IDs to allowlisted local repository paths.
- Create and lease isolated worktrees, record repository baselines, and inspect
  final workspace state independently of agent claims.
- Spawn, supervise, and terminate adapter and agent processes.
- Implement the ACP client side and capability negotiation.
- Maintain the mapping between gateway session IDs, ACP session IDs, and native
  agent session IDs.
- Reconcile sessions after runner or agent restarts.
- Persist an inbox of accepted gateway commands and the associated native request
  identifiers before acknowledging execution.
- Translate gateway commands into ACP calls and ACP activity into gateway events.
- Enforce local workspace, process, resource, sandbox, and network policy.
- Report agent authentication, native version, adapter version, workspace health,
  disk capacity, and policy readiness without exposing secrets.
- Load named policy profiles and hard capability ceilings from validated server-side
  startup configuration. Mobile input can narrow but never widen the selected
  profile.

### 9.4 Agent adapter

- Translate between ACP and one native agent protocol.
- Preserve the native agent's event ordering and request correlation.
- Distinguish command acceptance, low-level agent completion, fully settled turns,
  and authoritative completed messages.
- Normalize permissions, elicitation, cancellation, completion, and failures.
- Advertise only capabilities that are actually supported.
- Put nonportable data in namespaced metadata rather than silently discarding it.
- Never fabricate support for an ACP capability that cannot be implemented safely.
- Retain the native stop reason and redacted diagnostic metadata when mapping to a
  common terminal state.

## 10. Provider-Specific Adapter Paths

| Agent | Preferred native boundary | Adapter responsibility | Initial fallback |
|---|---|---|---|
| Codex | `codex app-server` using bidirectional JSON-RPC over JSONL stdio | First vertical slice. Map Codex threads and turns; use completed items as authoritative; map steering with the expected turn ID; preserve command, file, network, permission, and user-input request scopes | Use a direct in-repo adapter behind the ACP-shaped interface; evaluate a registered Codex ACP adapter only if it passes the same conformance suite |
| Claude | Claude Agent SDK streaming API | Map Claude sessions, authoritative messages, tool-use callbacks, permission modes, questions, interruption, and result records; support API-key authentication for a third-party product unless Anthropic separately approves another method | Claude CLI with `--input-format stream-json --output-format stream-json`; pin flags and test queued-input behavior |
| pi | `pi --mode rpc` using bidirectional JSONL RPC | Map session IDs and files, prompt/steer/follow-up queues, extension UI requests, and agent events; treat `agent_settled`, not prompt acceptance or `agent_end`, as the common turn settlement point | Direct use of pi's programmatic `AgentSession` when runner and adapter use TypeScript |

Existing ACP registry adapters are implementation candidates, not permanent
architecture dependencies. Pin their versions and validate them against the native
agent versions before deployment.

The agent type and adapter version are fixed for a session. Changing from Codex to
Claude or pi creates a new session. The gateway may offer a user-reviewed context
summary as input to the new session, but it never treats native session state as
portable.

pi RPC does not expose a general native permission-request primitive. The pi path
must install a runner-owned extension or tool wrapper that intercepts every
policy-relevant tool call before execution and uses the extension UI request flow
for human decisions. Disable direct mobile access to pi's standalone RPC `bash`
command. Advertise interactive permissions only after conformance tests prove that
all filesystem, process, network, and external-write paths are intercepted; if that
cannot be guaranteed, the pi session must use a more restrictive sandbox and report
the permission capability as unsupported.

## 11. Common Protocol Surface

### 11.1 Commands

The mobile gateway protocol should initially support:

- create, list, resume, and close a session
- create, inspect, accept, and close a task
- stage an artifact and submit a `new_turn` prompt
- steer the identified active turn or enqueue a follow-up when supported
- cancel the active turn
- answer an elicitation request
- allow or deny a permission request
- request a separately authorized publish action when that future capability is
  enabled by the server
- acknowledge received events
- request replay after a known event sequence

Every state-changing command requires:

- a client-generated command ID
- an idempotency key
- user, device, runner, workspace, and session authorization context
- an explicit protocol version
- the target task, session, turn, or request revision when modifying existing state

The gateway response to a command states only what it can prove: `persisted`,
`dispatched`, `accepted`, `native_correlated`, `settled`, `rejected`, or
`delivery_unknown`. A successful HTTP or WebSocket response must never be described
as successful agent execution unless the corresponding operation has settled.

### 11.2 Events

Every durable gateway event should contain at least:

```json
{
  "protocolVersion": "1",
  "eventId": "evt_opaque",
  "taskId": "task_opaque",
  "sessionId": "ses_opaque",
  "turnId": "turn_opaque_or_null",
  "commandId": "cmd_opaque_or_null",
  "sequence": 42,
  "entityRevision": 7,
  "occurredAt": "RFC3339 timestamp",
  "type": "message.delta",
  "payload": {},
  "providerMeta": {}
}
```

Initial event categories should include:

- runner, agent, provider-authentication, and workspace readiness
- command delivery state and reconciliation outcome
- task review and acceptance state
- session and turn status
- user and agent message preview, delta, and authoritative completion
- plan updates
- tool call start, progress, and completion
- terminal output suitable for display
- file-change and diff summaries
- permission requests and resolutions
- elicitation requests and answers
- usage information when supplied by the agent
- completion, cancellation, and failure

Events are delivered at least once. A session sequence is strictly increasing, but
clients must also deduplicate by event ID. The gateway should publish periodic
session snapshots so a client need not replay an unbounded event history. Event
retention or compaction must not remove the audit records needed to explain a
permission, external action, or terminal result.

Adapters may emit provisional text deltas for responsiveness. A later completed
message replaces the provisional projection for that message ID. Private reasoning
or thinking blocks are discarded unless the native protocol explicitly identifies
them as user-visible; they are never copied into a push notification or routine
diagnostic log.

Common events cover prompts, messages, status, plans, tools, terminal activity,
permissions, elicitation, artifacts, usage, cancellation, and errors. Any native
event without a faithful common representation is retained as a namespaced
`provider.codex.*`, `provider.claude.*`, or `provider.pi.*` extension rather than
discarded or guessed at by the mobile client.

Large terminal output, diffs, images, audio, and other artifacts should be referenced
by an authorized artifact ID rather than embedded in the event stream.

## 12. Session and Identity Mapping

The system must not assume that gateway, ACP, and native agent identifiers are
interchangeable.

| Layer | Identifier | Owner |
|---|---|---|
| Product | task ID and gateway session ID | Gateway |
| Delivery | command ID, event ID, sequence | Gateway |
| Execution | turn ID and pending-action request ID | Gateway with native correlation |
| Runner | runner ID, workspace ID, worktree lease ID | Gateway plus runner enrollment |
| Common agent boundary | ACP session ID | ACP adapter |
| Native agent | Codex thread/turn/item IDs, Claude session/message/tool IDs, or pi session/request identifiers | Native agent |

The mapping is durable gateway or runner state. Mobile clients receive only product
identifiers unless a native identifier is explicitly needed for diagnostics.

Each mapping record also captures the runner generation, native-agent version,
adapter version, negotiated ACP version, capability-snapshot version, workspace
lease revision, and last reconciliation time. Native identifiers are opaque; they
must never be derived from gateway identifiers or accepted directly from a mobile
client.

Multiple mobile devices may observe and control the single user's sessions. Each
device has its own revocable credential and delivery cursor. Optimistic revisions,
idempotency keys, and compare-and-set pending actions arbitrate concurrent input.

## 13. Capability Model

The runner derives a versioned session capability document from ACP initialization,
native-agent discovery, adapter configuration, and enforced runner policy. The
mobile app uses it to show or hide controls. The snapshot is fixed for an active
turn; a capability or policy change becomes effective only before the next turn and
increments the session revision.

Server startup configuration is authoritative for the maximum capability set. It
defines repository roots, downloadable filesystem roots, agent authentication
modes, named permission profiles, privileged-operation availability, resource
limits, retention, and enabled external actions. A validated administrative reload
may replace a restart, but changes never alter an in-flight turn's snapshot.

Candidate capabilities include:

- text input
- image or file input
- session resume, fork, and delete
- prompt steering and queued follow-up
- cancellation
- tool and command progress
- plans
- terminal display
- structured elicitation
- interactive permissions
- model and mode selection
- context and cost usage
- isolated worktree and verified Git status
- maximum prompt, artifact, output, runtime, token, and cost limits

Unsupported capabilities must result in a stable `unsupported_capability` error,
not a silently degraded operation. Provider-specific features may be advertised in
a namespaced extension such as `provider.codex.*`, `provider.claude.*`, or
`provider.pi.*`.

A feature is advertised only when both the provider path and the runner policy can
enforce it. For example, an adapter capable of asking for permission must still
report permissions as unsupported if another enabled execution path can bypass the
gate. Version upgrades recalculate capabilities while the runner is drained; they
must not silently change an in-flight session contract.

## 14. Text and Audio Input

Text is the canonical coding-agent input. Typed text, keyboard dictation, and
push-to-talk transcription all enter the same prompt composer and idempotent command
path.

`expo-speech-recognition` performs push-to-talk transcription on the mobile side.
On-device recognition is required by default. Network-backed Apple, Google, or
system recognition is used only after the human enables that mobile setting. Raw
audio is neither uploaded to the gateway nor retained by the product in the normal
dictation flow.

The resulting text is editable. Pressing Send is sufficient confirmation; a
separate review dialog is unnecessary. Configurable auto-send can eliminate that
extra tap for a human who accepts the transcription tradeoff. This design avoids
requiring Codex, Claude, and pi to share an audio feature.

The submitted prompt record preserves final text, input intent, and referenced
artifact metadata. Prompt text is runtime data and follows the same authorization,
deletion, and logging rules as source code.

## 15. Offline Delivery and Recovery

- The gateway assigns a strictly increasing sequence within each gateway session.
- The gateway persists an event before making it visible to mobile clients.
- The mobile app records the highest sequence it has durably applied.
- On reconnect it requests events after that sequence before switching to live mode.
- Duplicate events are harmless because application is keyed by event ID and
  sequence.
- Prompt submission is deduplicated at each durable boundary, but the system does
  not claim exactly-once native execution unless the native protocol supplies an
  equivalent idempotency guarantee.
- The gateway and runner use transactional outbox/inbox records. A runner persists
  command acceptance before acknowledging it, and persists native correlation as
  soon as the native request or turn identifier is known.
- If a runner disconnects before acceptance, the command may be dispatched again
  with the same identity. If it disconnects after acceptance or at an unknown
  point, the command enters `delivery_unknown` or `reconciling`; the gateway must
  not blindly replay it.

Recovery proceeds in this order:

1. Stop dispatching new mutating commands to the affected session.
2. Re-establish runner identity and verify the same authorized workspace mapping.
3. Inspect the command inbox, process generation, native-session mapping, and
   provider readiness.
4. Resume or query the native session when its negotiated capability supports it.
5. Compare native history or current state with recorded command correlations.
6. Inspect the workspace baseline, current Git state, running processes, and
   outstanding permission or elicitation requests.
7. Append reconciliation events and either restore `ready`/`busy`, or enter
   `recovery_required` with a human-readable reason.

If the system can prove that a prompt was not accepted, it may dispatch the same
command. If it can prove acceptance, it resumes observation without resubmission.
If neither is provable, it keeps `delivery_unknown` and asks the human whether to
inspect/continue the existing workspace, start a new native session with a
sanitized handoff summary, or abandon the turn. It must not silently create a
second agent turn. After a restart, the product offers recovery or a new session;
it never automatically replays an interrupted prompt because commands may already
have produced side effects.

Cancellation is also asynchronous. `cancel_turn` first changes the common state to
`cancelling`; terminal `cancelled` is emitted only after the adapter confirms native
settlement. The runner first requests graceful cancellation, then terminates the
agent process after the configured timeout—15 seconds by default—if it does not
settle. Late native events are accepted and ordered during this interval. Tool
results that completed after cancellation was requested remain visible and the
runner re-inspects the workspace before creating the structured result. The session
and worktree remain available for recovery or a later turn.

Runner heartbeats and leases detect orphans, but lease expiry alone does not prove a
process stopped. A replacement runner generation must fence the previous generation
before taking ownership of the same workspace or native session.

## 16. Permissions and Elicitation

The permission system is configuration-driven and optimized to avoid routine mobile
interaction. Each named profile assigns `allow`, `ask`, or `deny` to filesystem,
command, network, privilege, Git, and external-action capabilities:

- `allow` proceeds automatically and emits an auditable event.
- `ask` creates a durable mobile request.
- `deny` rejects the operation with a structured reason.

Server startup configuration defines the hard capability ceiling. A mobile client
may select a narrower profile or session scope, but it cannot add filesystem roots,
privileges, commands, destinations, credentials, or external actions not present in
that ceiling. Outside-worktree access and privileged operations are therefore
available without mobile approval when the operator explicitly configures them as
allowed.

The recommended first-version `productive` profile automatically allows reads and
edits inside the leased worktree, local commands and tests, network access, and a
local commit when requested. It denies outside-worktree access, privilege
escalation, destructive host operations, and external mutations. An operator can
define a more permissive trusted-VM profile without changing the mobile protocol.

When policy uses `ask`, permission requests are durable product state, not ephemeral
popups.

Each request should include:

- a stable request ID and session ID
- the requesting agent and capability
- a human-readable description
- structured tool or command details when safe to display
- the affected workspace and scope
- allowed responses
- an expiration time
- a fail-closed default
- the request revision and native request correlation

Pending user actions use `pending`, `resolved`, `expired`, `cancelled`, or
`superseded` state. Resolution is compare-and-set against the request revision so
only one device wins. An unresolved permission request expires to denial. Turn
cancellation resolves every still-pending native request as cancelled or denied,
according to the provider contract.

Approval is bound to the exact request, tool arguments, workspace, turn, and scope;
it must not be reused for a broader operation. A native option such as “allow for
session” may be exposed only when the runner can represent its exact boundary and
the mobile UI explains the duration and resources granted. Persistent capability
changes are performed in VM-side configuration, not by mobile approval.

Initial policy classes:

| Operation | Recommended `productive` profile |
|---|---|
| Read and edit inside the leased worktree; inspect local Git metadata | Allow |
| Execute local commands and tests | Allow |
| Access the network | Allow |
| Create a local commit when requested | Allow |
| Read or write configured paths outside the worktree | Deny by default; configurable to allow, ask, or deny |
| Elevate privileges or perform host administration | Deny by default; configurable to allow, ask, or deny |
| Delete broadly, rewrite Git history, or perform destructive host actions | Deny by default; configurable only inside the server ceiling |
| Push, open a pull request, deploy, purchase, message, or mutate an external system | Unsupported in version 1; later exposed as separate configurable capabilities |

Elicitation answers are not permissions. They may contain text or a selected option
but cannot widen filesystem, process, network, credential, or external-action scope.
The gateway renders provider-specific choices through a common request envelope and
retains namespaced metadata needed to send the exact native response.

Agent startup instructions should tell the agent to make reasonable reversible
assumptions and continue, asking the human only when missing information materially
changes the outcome or safe progress is impossible. This reduces elicitation without
fabricating authorization.

## 17. Security Boundaries

- Provider credentials remain in the native agent's VM environment or credential
  store and are never sent to the phone or gateway event log.
- The mobile app pairs through a one-time QR or short code and receives a revocable
  per-device refresh credential. It uses automatically refreshed short-lived access
  tokens, not VM credentials.
- Gateway-to-runner traffic stays on loopback or a Unix-domain socket in the first
  deployment. A future remote runner uses mutually authenticated encryption.
- Authorization is checked on every task, session, command, event replay, pending
  action, and artifact operation; possession of an opaque identifier is not enough.
- The VM maps opaque workspace IDs to configured canonical absolute paths and
  resolves symlinks and mount boundaries before authorization. Repository browsing
  is limited to configured repository roots; setting the root to `/` enables
  system-wide discovery.
- Artifact download may target any canonical VM path inside configured download
  roots. Setting the download root to `/` deliberately enables arbitrary VM-path
  downloads. Device files, sockets, and other special objects remain prohibited.
- Each agent runs with the filesystem, network, process, privilege, and resource
  capabilities selected by server policy. A dedicated non-root account is the
  recommended default; privileged or outside-worktree execution is possible only
  when the VM operator explicitly enables it.
- Repository content, attachments, tool output, and agent messages are untrusted
  input. Prompt injection inside a repository cannot widen runner policy or turn
  instructions into product authorization.
- Artifact uploads and downloads verify size and content hash, enforce an allowlist
  or quarantine policy, and never become executable merely because an agent created
  them.
- Raw prompts, responses, terminal streams, diffs, and repository files are runtime
  data. They must not be written into `mementum/` or ordinary application logs.
- Observability records metadata by default and applies explicit redaction before
  recording content.
- Artifacts use scoped authorization and short-lived download URLs.
- Permission events and security-relevant state changes are auditable.
- Push notifications omit prompt text, source code, commands, diffs, filenames when
  sensitive, and approval details; the authenticated app fetches current state.
- Deletion and retention policies cover gateway events, native sessions, worktrees,
  artifacts, transcripts, audio, device caches, and redacted audit records.

Provider authentication is established on the VM through a documented operator
flow and selected by startup configuration. For Codex this may be ChatGPT browser
login, ChatGPT device-code login, or an API key; credentials persist only in the VM
credential store. Startup and readiness checks inspect the configured account state
and surface `login_required` when action is needed. The runner reports `ready`,
`login_required`, `expired`, `policy_blocked`, or `unsupported_auth` without
returning tokens. The product must verify provider terms and permitted
authentication methods before exposing an adapter to end users.

### 17.1 Resource limits and backpressure

Each session has enforceable limits for concurrent processes, CPU, memory, disk,
network, maximum turn runtime, idle time, model requests, tokens or cost when
available, terminal bytes, event rate, and artifact size/count. Reaching a limit
produces a typed stop or failure reason and a partial structured result; it must not
look like a normal successful completion.

The runner and gateway bound queues by bytes and events. High-volume terminal and
tool output is chunked into artifacts with retained tail/progress summaries. A slow
or offline mobile device never applies backpressure directly to the native agent;
the gateway persists within its limits, compacts eligible previews, and terminates
or pauses according to explicit policy before storage is exhausted.

Recommended starting defaults are:

- one active agent turn per VM, with additional sessions queued
- two hours of active turn runtime, excluding time waiting for the human
- 15 seconds for graceful cancellation before process termination
- 256 MiB per artifact and 2 GiB of retained artifacts per session
- 4 MiB of live terminal output before overflow is compressed into an artifact
- a 20 GiB soft worktree budget
- no token or cost ceiling unless the selected provider reports enforceable usage
  and the operator configures one

All values are configuration, not protocol constants. CPU, memory, and process
defaults inherit the deployment's service or cgroup allocation; the runner reports
the effective values in its capability document. Limit exhaustion produces a typed
partial result rather than an apparent success.

### 17.2 Observability and support

Propagate a trace correlation across task, session, turn, command, runner
generation, adapter request, native request, event, and artifact IDs. Metrics and
logs record state transitions, durations, byte counts, retry/reconciliation
outcomes, versions, and redacted error classes by default—not raw content.

User-visible errors state whether work was rejected, not delivered, running,
waiting, cancelling, failed, or of unknown delivery. Operator diagnostics may carry
additional redacted provider metadata but must not change product state or expose
secrets to the mobile client.

### 17.3 Retention and cleanup

Retention is server-configurable with a 30-day default for prompts, responses,
events, attachments, artifacts, native-session mappings, and redacted audit records.
Manual deletion is available. Raw audio is not retained in the standard dictation
flow. Mobile caches are bounded and cleared at logout, device revocation, manual
deletion, or their configured expiry.

When a task expires or is deleted, the runner removes a clean worktree. A worktree
with uncommitted changes is retained and flagged for the human rather than silently
discarded. Removing a clean worktree does not delete its Git branch or local commits;
branch retention follows repository policy.

## 18. Relationship to Existing xagent Runtime

The repository already contains useful patterns:

- conversation-scoped pause and resume
- append-only ordered step events
- idempotency keys
- repository protocols for durable state
- HTTP entrypoints and a demo event-oriented UI

These patterns should be reused where their ownership and contracts fit. However, a
remote Codex, Claude, or pi session is not automatically an `AgentFlowRun`:

- the native coding agent owns its execution loop and session state
- ACP owns the normalized coding-client interaction
- the gateway owns durable mobile delivery

Implementation should first define narrow gateway, runner, session-mapping, and
event-store protocols. It should then reuse existing persistence or API components
only where doing so does not conflate these three ownership boundaries.

The current `AgentFlowService` and repositories demonstrate useful shapes but are
not a production gateway store: the default service is in-memory, its run lifecycle
is not the native-agent lifecycle defined here, and its step idempotency does not
provide native prompt idempotency. Reuse append-only projections, conversation
waiting, and reconciliation patterns behind new product-specific interfaces rather
than making gateway sessions aliases of `AgentFlowState`.

## 19. Alternatives Considered

### Direct mobile-to-agent connections

Rejected. This would expose agent-specific protocols and credentials to the phone,
make VM network exposure harder to secure, and provide poor offline recovery.

### One mobile adapter per agent

Rejected. It duplicates session, streaming, reconnect, permission, and rendering
logic across clients and forces mobile releases whenever a native agent protocol
changes.

### MCP as the common protocol

Rejected for this boundary. MCP standardizes how an AI application connects to
tools, resources, and prompts. It complements this design but does not replace a
coding-agent client protocol.

### A2A as the primary protocol

Deferred. A2A is useful for remote opaque agents and task/artifact exchange, but ACP
more directly represents the rich coding-client experience required here. A future
gateway could expose an A2A facade for machine clients without changing the VM-side
ACP adapters.

### Raw remote ACP

Deferred until its remote transport and replay behavior are stable and satisfy the
mobile requirements. Keeping ACP semantics at the internal boundary reduces the
cost of adopting it later.

### Only provider-native APIs

Rejected as the product-level contract. Native protocols remain valuable behind the
adapters because they provide the best fidelity and a fallback when an ACP adapter
lags.

## 20. Initial Delivery Plan

1. Convert the decisions in this document into versioned startup configuration,
   named policy profiles, and a threat model.
2. Define versioned schemas and reducers for task, session, turn, command,
   user-action, artifact, workspace, and structured-result records.
3. Implement a single-user Codex text-only vertical slice with a colocated gateway
   and runner, SQLite command/event storage, device pairing, and one isolated
   worktree per task.
4. Implement transactional command outbox/inbox, native correlation, cancellation,
   workspace inspection, and fault-injected recovery before adding a second agent.
5. Integrate Codex app-server directly behind the ACP-shaped adapter interface and
   pass the common conformance suite before adding another agent.
6. Add common adapter conformance tests, pin a compatibility matrix, and integrate
   Claude and the remaining agent.
7. Add mobile-side `expo-speech-recognition`, on-device recognition checks, editable
   transcripts, optional network-backed system recognition, and device TTS.
8. Add minimal-data push notifications and physical-device background recovery.
9. Harden multi-device arbitration, resource limits, retention/deletion, audit
   export, upgrades, and operational recovery. Multi-tenant isolation remains out
   of scope until the product direction changes.

## 21. Required Conformance Tests

Every agent adapter should pass the same black-box suite for supported capabilities:

- initialize, authenticate, report readiness, and advertise only enforceable
  capabilities
- create, resume, close, and reject an unsupported session operation
- allocate and fence an isolated worktree, including dirty-tree and symlink attacks
- submit a prompt, record native correlation, and preserve event order
- distinguish preview/delta content from the authoritative completed message
- stream text, plans, tool activity, bounded terminal output, file changes, usage,
  and native stop reasons
- steer or queue a follow-up with the expected active turn, and reject stale intent
- cancel before native acceptance, during model output, during a tool, while waiting
  for permission, and concurrently with natural completion
- request, expire, cancel, and resolve permission from two devices, proving that only
  one revision wins
- ask for and accept user input without treating an ordinary prompt as the answer
- enforce the permission matrix, including proof that pi has no bypass path
- survive mobile disconnect while work continues and replay without duplicate UI
  effects
- reconcile after gateway, runner, adapter, or native-agent restart at each command
  delivery boundary
- prove non-acceptance before redispatch, prove acceptance before observation-only
  resume, and surface `delivery_unknown` when neither proof is available
- verify final changed files, Git state, validation commands, artifacts, and partial
  results independently of model claims
- enforce runtime, cost/token, storage, event-rate, terminal, and artifact limits
- reject cross-user, cross-runner, cross-workspace, stale-revision, expired-token,
  and unauthorized artifact access
- report unsupported features explicitly and preserve provider-specific stop/error
  metadata
- redact credentials and prohibited content from logs, traces, push notifications,
  crash reports, and routine metrics

The gateway and mobile suites additionally test transactional outbox recovery,
event snapshot/replay, foreground/background transitions, offline drafts,
notification deep links, link sanitization, transcript editing/auto-send, on-device
recognition availability and explicit network fallback, and bounded caches. Android
and iOS audio, file, secure-store, notification, and reconnect cases require
physical-device coverage.

Native-agent version and adapter version should be recorded in test results because
compatibility is a versioned relationship.

## 22. Resolved Decisions and Implementation Validation

The product decisions needed for the first implementation are resolved:

- single-user, self-hosted, colocated gateway and runner over a private network
- Codex app-server first; Claude and pi follow behind VM-side adapters
- dedicated worktree per task from a selected ref; reject dirty source workspaces
- server-configured capability ceilings and named `allow`/`ask`/`deny` profiles
- routine work auto-allowed by the `productive` profile; mobile approval only for
  configured `ask` cases
- local commits allowed only when requested; external mutations outside version 1
- provider authentication selected and retained on the VM
- device pairing, multiple independently revocable devices, and single-winner
  command/pending-action arbitration
- configurable resource limits with the starting defaults in Section 17.1
- 30-day default retention, manual deletion, clean-worktree cleanup, and dirty
  worktree preservation
- mobile-side speech recognition and TTS; on-device STT by default, explicit system
  network fallback, and no raw-audio retention
- concise mobile summaries with complete paginated terminal output and diffs on
  demand; no mandatory desktop review
- remote ACP adoption only after the standard transport has stable authentication,
  replay, cancellation, and compatibility behavior and passes this product's
  conformance suite

Remaining work is empirical implementation validation, not unresolved product
direction:

- verify exact Codex app-server and adapter-version compatibility
- tune resource defaults against representative repositories and VM sizes
- test on-device recognition locale/model availability on supported Android and iOS
  devices
- validate privileged and arbitrary-path profiles in the threat model and prove
  that mobile requests cannot exceed the startup ceiling
- verify APNs/FCM behavior when push is enabled and foreground-refresh behavior when
  it is disabled
- measure event compaction, artifact paging, and SQLite durability under disconnect
  and restart fault injection

## 23. Source Pointers

External protocol and agent sources, verified while drafting:

- [Agent Client Protocol architecture](https://agentclientprotocol.com/get-started/architecture)
- [ACP prompt-turn lifecycle and cancellation](https://agentclientprotocol.com/protocol/v1/prompt-turn)
- [ACP session setup, load, resume, and workspace roots](https://agentclientprotocol.com/protocol/v1/session-setup)
- [ACP tool calls and permission requests](https://agentclientprotocol.com/protocol/v1/tool-calls)
- [ACP registry](https://agentclientprotocol.com/get-started/registry)
- [ACP protocol updates](https://agentclientprotocol.com/updates)
- [ACP Streamable HTTP and WebSocket transport draft](https://agentclientprotocol.com/rfds/streamable-http-websocket-transport)
- [OpenAI Codex app-server documentation](https://developers.openai.com/codex/app-server/)
- [OpenAI Codex authentication](https://developers.openai.com/codex/auth/)
- [Claude Agent SDK overview](https://code.claude.com/docs/en/agent-sdk/overview)
- [Claude Code CLI reference](https://code.claude.com/docs/en/cli-usage)
- [Claude Code permissions](https://code.claude.com/docs/en/permissions)
- [pi RPC documentation](https://github.com/badlogic/pi-mono/blob/main/packages/coding-agent/docs/rpc.md)
- [Model Context Protocol introduction](https://modelcontextprotocol.io/docs/getting-started/intro)
- [A2A protocol specification](https://a2a-protocol.org/dev/specification/)
- [Expo Router introduction](https://docs.expo.dev/router/introduction/)
- [React Native networking and WebSocket support](https://reactnative.dev/docs/network.html)
- [Expo Audio](https://docs.expo.dev/versions/latest/sdk/audio/)
- [Expo Speech](https://docs.expo.dev/versions/latest/sdk/speech/)
- [expo-speech-recognition](https://github.com/jamsch/expo-speech-recognition)
- [Android SpeechRecognizer](https://developer.android.com/reference/android/speech/SpeechRecognizer.html)
- [Apple Speech framework](https://developer.apple.com/documentation/speech/)
- [Expo DocumentPicker](https://docs.expo.dev/versions/latest/sdk/document-picker/)
- [Expo FileSystem](https://docs.expo.dev/versions/latest/sdk/filesystem/)
- [Expo Sharing](https://docs.expo.dev/versions/latest/sdk/sharing/)
- [Expo SecureStore](https://docs.expo.dev/versions/latest/sdk/securestore/)
- [Expo SQLite](https://docs.expo.dev/versions/latest/sdk/sqlite/)
- [Expo Notifications](https://docs.expo.dev/versions/latest/sdk/notifications/)
- [Expo BackgroundTask](https://docs.expo.dev/versions/latest/sdk/background-task/)
- [Expo AuthSession](https://docs.expo.dev/versions/latest/sdk/auth-session/)
- [Shopify FlashList](https://shopify.github.io/flash-list/docs/)
- [Software Mansion Enriched Markdown](https://github.com/software-mansion/enriched-markdown)
- [Kotlin Multiplatform supported platforms](https://kotlinlang.org/docs/multiplatform/supported-platforms.html)

Repository sources consulted:

- `AGENTS.md`
- `mementum/state.md`
- `mementum/knowledge/security-and-data-boundaries.md`
- `mementum/memories/provider-mutations-are-not-auto-retried.md`
- `components/xagent/agent_flow/service.py`
- `components/xagent/agent_flow/runtime.py`
- `components/xagent/agent_flow/step_runner.py`
- `components/xagent/agent_persistence/repositories.py`
- `bases/xagent/api_http/routes_agent_flow.py`
- `bases/xagent/demo_ui/package.json`
- `bases/xagent/demo_ui/src/types/agent_flow.ts`
