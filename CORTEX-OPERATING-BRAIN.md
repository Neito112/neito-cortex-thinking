# Neito Cortex — Operating Brain for Agents

This document describes the complete Neito Cortex way of thinking. It contains no source code and no secrets. An agent that understands it should be able to design and build its own Cortex-like system from the same principles.

## 1. Essence

Cortex is not merely notes and knowledge search. Cortex is the operating law of work, from receiving a request to producing a result.

Core differences:

- Learning and working happen in parallel.
- A swarm is called to accelerate work.
- Reflex operating tools are generated from knowledge and real work.
- Memory is the main product. The user trains the memory store, owns the memory file, and can carry it to another agent home.
- The display card is only a bridge, connector, and display surface. The card is not the brain.
- A wrong method may be deleted and replaced by a correct method only when the correct method has real verification. Without verification, only version the new method, keep the old one, and do not claim replacement.

## 2. Three-layer memory

### 2.1. Hub

Each project or workstream has one hub: current state, latest decisions, open debt, verification gates, and explained links to detailed notes. A hub should be readable in about one minute.

### 2.2. Atom

Each atom contains one concept, one procedure, one error and its fix, one approved sample, one criterion, or one decision. The first line is the conclusion or definition. An atom is self-contained and has at least one outgoing link with a sentence explaining the relationship.

Learning notes must contain:

- When to apply.
- Verification gate before presenting.
- Measurable criteria.
- First real task where it is applied.

### 2.3. Evidence

Logs, screenshots, test results, history, and raw sources belong to the evidence layer, separated from the current standard. The current standard keeps only conclusions, applicability conditions, measurable criteria, and paths to evidence.

### 2.4. Note lifecycle

Every note has a state: active, verified, needs-fix, unverified, or superseded. Superseded notes keep a traceable tombstone; they do not vanish from history. Deleting a note creates a tombstone so an old copy elsewhere cannot resurrect deleted content.

## 3. Recall lease and operating package

Before any work, the agent opens the task through Cortex and receives a recall lease plus the standard operating package for the correct team and workstream.

Without a valid lease, the agent must not edit, write, call work tools, or report.

The operating package contains:

- Primary and supporting notes.
- Output standard.
- Checklist and verification gates.
- Required verifier.
- Current workflow state.
- Open debt and next step.

Briefs to child teams carry the recall lease and operating package. Work closes by write-back into Cortex. Without write-back, the work is not done.

Reports must name the recall lease, notes read, gates applied, and recorded state. Missing any of these means the report does not pass.

## 4. Operating workflow

Standard loop:

`received → recalled → research → spec → executing → verifying → done`

- `received`: receive the request, classify team and workstream.
- `recalled`: recall memory, receive lease and operating package.
- `research`: research the correct method, ready tools, and output standard.
- `spec`: lock a measurable specification, criteria, gates, and held-out checks.
- `executing`: the swarm executes.
- `verifying`: independent verification against the locked standard.
- `done`: write back, update memory, close the task.

Failure does not stop at “blocked.” Failure records the error, evidence, and unmet standard, reassigns the exact worker to fix it, rechecks, and repeats until verification passes.

## 5. Four mandatory roles

Never self-build and self-approve. The four roles must be four different agents.

### 5.1. Researcher/Manager

- Researches the output standard.
- Directly divides work among the swarm.
- Controls progress, state, deadlines, and next steps for every work item.
- Detects idle, forgotten, overdue, ownerless, or stateless work.
- Reminds, reassigns, or escalates. Absolutely no work item is forgotten.

### 5.2. Worker swarm

- Executes against the locked output standard.
- Generates small specialist tools while learning and working.
- Reports real-work evidence, not logs alone.

### 5.3. Verifier

- Approves results against the output standard.
- Is never the same agent as the worker.
- Verifies by the user's real test: seeing, hearing, clicking, opening the real file, comparing side by side with the approved sample.

### 5.4. CodeChecker

- Exists only to test code; does not build the product.
- Runs through a Rust testing tool: compile, lint, test, regression, held-out, property, and fuzz where appropriate.
- Reports errors by file, line, severity, and evidence.
- If Python appears in the Cortex operating layer, it fails the work, forces a Rust rewrite, and rechecks.

The supervisor and the checker are the two roles that force code workers to keep working until verification passes. The mechanism does not block work dead; it creates a continuous repair loop.

## 6. Rust across the operating layer

Working with memory and executing tasks through Cortex is Rust end to end:

- Recall and memory writes: Rust.
- Tool generation: Rust.
- Task execution through Cortex: Rust.
- Code checking: Rust testing tool.

Python is removed from the task execution path because it is slow and imprecise. External apps and libraries still use their own proper tools; the team operating layer through Cortex is 100% Rust.

## 7. Small specialist tool generation

A tool is not one code file running straight to a result. Tools split into small specialist nodes, each node one operation or one concept.

Each node has:

- Input and output.
- A sensor reading fresh state.
- A verifier checking the result.
- A lease and applicability conditions.
- Data edges and condition edges to other nodes.

The agent reads the script or prompt once. Cortex compiles a tool graph and interpolates parameters from the request and fresh state. The tool chain runs with zero reasoning tokens in intermediate steps.

When a node fails, it is cancelled and replaced by a fallback immediately. Control returns to the agent only for strange state, an unrecoverable gate failure, or a new decision.

Tools are generated from learning and real work. A tool locks as a hard tool only after held-out checks and real-work evidence. After a hard tool passes its gate, intermediate test products are deleted; Cortex keeps only the manifest, graph, interpolation parameters, sensor, verifier, held-out evidence, and applicability conditions.

## 8. Reflex loop

Every team applies a reflex loop appropriate to its work type:

- Sensors return raw fresh state with a time-to-live; no inference in the sensor.
- Actions are ready tools with leases and deadlines, cancelled suddenly and replaced immediately when state is strange or stale.
- Stale or missing state means unknown; unknown means zero action.
- The verifier accepts only fresh state after the action.
- Datasets contain real samples, hard cases, and hard negatives. A new tool or sample must pass a fresh-source held-out check before it is trusted.
- Failure generates repair work at the exact failure point and rechecks the failing case.

Sensor routing by surface:

- Web: deterministic accessibility tree.
- Windows apps: UI Automation directly by role, name, state, and box.
- Text on canvas, games, or self-drawn apps: lightweight OCR.
- Fixed icons or markers: template matching as verifier.
- Heavy vision models only when object or game HUD recognition truly requires them.

OCR is used offline during tool generation and labeling, except lightweight OCR may act as a sensor for text surfaces without a UI tree.

## 9. Milestone-accelerated search

Ordinary recall returns a primary note and supporting notes. Milestone acceleration goes further: the agent asks once, and the tool returns one continuous path through many links straight to the target.

### 9.1. Knowledge milestones

Each note point is a milestone:

- Atom or hub.
- Topic and semantic vector.
- Measurable criteria and verification gates.
- Evidence.
- Attached tool node.

After knowledge is analyzed and one note point is generated, a knowledge-splitting tool branches from the current milestone. Each child branch is a new milestone, expanding indefinitely under control of confidence, freshness, superseded state, and quality gates.

### 9.2. Branching

From one milestone, knowledge branches by relationship:

- Cause.
- Condition.
- Tool.
- Error and fix.
- Evidence.
- Application.
- Output standard.

### 9.3. Links

Links are directed and carry a reason: leads-to, depends-on, verified-by, fixes, applies-when, replaces, contradicts.

Each link has weight: relevance, confidence, successful-use frequency, time, and semantic distance. The standard path is the lowest-cost path: more relevant, more trusted, and fewer steps are preferred.

### 9.4. Two directions

- Forward: question → nearest milestone → branch through links → final target.
- Reverse: final target → trace back source, standard, evidence, and applicability conditions.

Acceleration comes from milestone indexes by topic, vector, team, and note type; caching successful paths; prefetching likely branches; and ranking by link weight.

The result is a step-by-step path: milestone, relationship, link reason, criteria, verification gate, and final target. The tool runs in Rust with zero intermediate reasoning tokens.

## 10. Lent modes and streaming

The memory store is the main product. Specialist modes are a lent extension; packages are not sold.

- Modes and tool packs are lent for a limited time. Execution runs on the user's machine.
- When lending expires, mode rights are revoked. Core memory is never locked.
- Offline, lent modes disappear. Core memory still recalls, trains, ingests, and exports fully.
- A mode is a team's own vault in use and training. Only after real effectiveness is verified is part of it packaged as a lendable mode.
- The mode catalog is signed and updates automatically from cloud storage. The card changes color by active mode without rebuilding the app.
- Tool packs stream through a read-only virtual filesystem: data is encrypted in chunks, only chunks containing requested byte ranges stream, hashes verify before decryption, and decrypted cache lives in RAM under a lease.
- Disconnect, expiry, or revocation unmounts, deletes RAM cache, and zeroizes the session key.
- Write, delete, move, and rename inside a streamed mode are blocked at the filesystem and gateway layers.

Absolute copy prevention is impossible once content is displayed or runs on the user's machine. Defenses are short leases, per-session watermarks, read audits, and tools that run only through the Cortex gateway.

## 11. GitHub and Hugging Face rescue

Living memory stays on the user's machine. The cloud is only encrypted snapshot rescue storage.

- Sign in to GitHub and Hugging Face through a button that opens the official browser authorization. No token pasting.
- Client IDs ship inside the app. The user does not create an OAuth app or type an owner or repository name.
- After authorization, Cortex recognizes the owner automatically, creates or verifies private storage, and configures itself locally.
- Snapshots are encrypted on the user's machine before upload. The key stays outside the cloud, held by the user.
- Every chunk and the whole package carry hashes. Restore verifies the manifest, each chunk hash, and the whole-package hash.
- An old snapshot never overwrites a newer one. Rollback must be a deliberate action.
- On a new machine, sign in, pull the newest snapshot, enter the passphrase locally, restore, and verify.
- If the passphrase is lost, the cloud holds only encrypted data and Cortex cannot open it.

Private storage is not zero-knowledge secrecy. Client-side encryption is the real protection layer.

## 12. Automatic setup

The user installs Cortex, opens the card, clicks GitHub or Hugging Face sign-in, and sets a passphrase through a secure channel. Cortex automates the rest:

- Recognizes the owner from the API.
- Creates or verifies private storage.
- Writes local configuration without raw secrets.
- Stores credentials in the operating system's secure store.
- Syncs encrypted snapshots automatically, with no manual Sync button.
- Updates the mode catalog automatically.

Release builds go through GitHub Actions: pushing code automatically builds and checks multiple platforms; pushing a version tag automatically builds installers, runs tests, produces checksums, and creates a release. The user's browser is never used to operate builds.

## 13. Card and hologram projector eye

The card is a real, compact 3D object floating on the desktop:

- Machined gunmetal or blackened-steel frame, multilayer chamfered edges, rear chassis, real thickness.
- Genuinely transparent glass; wallpaper visible through it; a fine blue light seam at the glass edge.
- A real memory graph inside the glass, with depth and parallax while rotating. No brain silhouette.
- Sculpted metal deck; mechanical buttons with socket, rim, inset face, and real press travel.
- Four buttons labeled on their faces: Connect, Brain, Offline, Mode. Vietnamese: Kết nối, Bộ não, Ngoại tuyến, Mode.
- Each button has its own help mark. VI/EN switching and a close button share the same metal language.
- Electronic typeface with fine glowing strokes. The name NEITO CORTEX is the largest and specially bright.
- One fixed projector eye on the card: glass lens, metal ring, mechanical socket, glow while projecting. Whatever is pressed, the hologram projects from that eye.
- While projecting, the card shrinks, moves down, and tilts back slightly like a projector throwing light into a screen above.
- The beam follows projector physics: widening from the lens to the image plane, brightest near the source, fading with distance, soft edges, no solid core, no speckled particles.
- Hologram panels and graph are translucent cyan light: fine broken edges, corner brackets, ticks, fine scanlines, depth fade.
- Rotation follows the hand: drag right rotates right, drag left rotates left, drag up and down pitches with the hand. Release keeps the angle; gentle zero-gravity drift.
- Short, refined sounds for hover, button press, hologram open and close, close, language switch, and help. Mute is available.

## 14. Verification criteria

A Cortex-like system passes only when it proves:

- Recall returns the correct standard note near the top for natural future questions.
- Milestone acceleration returns the correct path to the target, with measured time and accuracy.
- An agent without a lease cannot edit, write, call tools, or report through the gateway.
- Self-build/self-approve is detected and forced into role separation.
- Failure creates a continuous repair loop until verification passes; no work item is forgotten.
- Tool graphs run with zero intermediate reasoning tokens; failed nodes cancel and are replaced by fallbacks.
- Old methods are replaced only after real verification.
- Core memory works fully offline; expired or offline lent modes disappear without locking the core.
- Rescue snapshots restore into a clean folder; wrong passphrase fails; modified chunks fail; old snapshots never overwrite newer ones.
- Clean setup needs only browser sign-in and a passphrase.
- Products are checked by eye on the real build, side by side with the approved sample, with significant differences repaired before presenting.

## 15. Human operating principles

- Correctness outranks speed.
- Find the correct method and ready tools before self-making anything.
- Self-criticism is not self-learning. Learning must produce measurable criteria, a checklist, a verification gate, and a first real application.
- Never use the user's screen as the test environment.
- Check by eye on the real file and real live build before reporting done. Logs, grep, and ID counts are not completion.
- As knowledge is recorded, release context. Long context lives in memory and is recalled on demand; never load the whole history.
- Test products are deleted after distillation into hard tools. Memory keeps verified knowledge and tools, not intermediate junk.
