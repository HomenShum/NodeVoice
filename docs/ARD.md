# NodeVoice | Agent Requirement Document (ARD)

**Status:** Code-backed requirements and architecture review, 2026-12-09. Baseline source: [`70de9ab1`](https://github.com/HomenShum/NodeVoice/tree/70de9ab179aa71b9fa76074c60f21e4dbdc54e50). Existing evidence is not a fresh test, release approval, or production health assertion. Proposed controls are explicitly marked.

## 1. Problem, value and current user workflow
Transcript-only peers answering each other can acknowledge indefinitely instead of coordinating. A person opens /demo and runs both rooms; the deterministic baseline compares a transcript-only room with a room whose state, task progress and next speaker are shared. The repository's counting demonstration is a fixture, not evidence that arbitrary meeting tasks complete. Measure completion rate, repeated/missed turns, human correction time, and recovery after interruption.

## 2. Scope, systems, authority
The zero-key path is a scripted comparison, not a model. The browser displays room state and receives the comparison from the local server. Live device and hosted Convex/voice paths are separate boundaries; an actor's utterance is a candidate action, not state authority. The state/reducer commits validated counting actions, advances the speaker, and demands a task action after detecting acknowledgment loops. Do not claim ambient mic use, transcript retention, push-to-talk reliability, arbitrary model success, or security from crawler/noindex settings. Human organizer owns room access and high-impact decisions; capture, provider use and specific retention are separate explicit review items.

```mermaid
flowchart LR
 U[Human selects a task] --> B[Browser room UI]
 B --> D[Local comparison API]
 D --> T[Transcript-only baseline]
 D --> S[Shared-state room]
 S --> R[Reducer and next speaker]
 R --> Q[Inspectable state and completion]
 T --> Q
 B -. separate hosted path .-> C[Convex state and voice]
```

```mermaid
stateDiagram-v2
 [*] --> AwaitTurn
 AwaitTurn --> ApplyAction: Valid task action
 AwaitTurn --> RequireAction: Acknowledgment loop detected
 RequireAction --> ApplyAction: Valid task action
 ApplyAction --> AwaitTurn: Advance speaker
 ApplyAction --> Completed: Task target reached
 Completed --> [*]
```

## 3. Evaluation, rollout and ownership
- Existing [walkthrough](START_HERE.md), [handoff](../HANDOFF.md), [server](../src/server.ts), [reducer tests](../tests/roomReducer.test.ts) and [scripts](../package.json) show the deterministic comparison, next-speaker progression and loop detection. The handoff distinguishes hosted route readiness from provider execution.
- Proposed paired checks: deterministic transcript-only and shared-state scenarios on identical tasks, then an opt-in two-device live shadow run including human interrupt, participant loss/rejoin, duplicate turns and conflicting proposals. Require no unauthorized state advance or microphone/data sharing, no duplicate completion, honest status for fallback, and replayable traces with mode clearly visible. Record latency from speaker turn to committed state and completion, interruption recovery, correct next speaker, and human intervention counts; thresholds for arbitrary task types remain unapproved.
- Rollout: no-key demo → opt-in internal sessions → staged hosted access after QA and owner sign-off. On privacy/authority fault stop live capture, preserve applicable authorized local evidence, keep scripted demo available and revert affected hosted version only through normal release controls. Suggested owners: room-state maintainer, voice/privacy reviewer, release QA; named owner and production retention policy not established in this review.

Method: [Anthropic FDE workflow](https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents). Revisit this ARD when input or write authority, artifact format, evaluation gates, or rollout policy change.
