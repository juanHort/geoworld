# GeoWorld — A Learning Project in Rust, Vulkan and Networking

**Plan version:** 1.0 · December 22, 2026  
**Format:** self-directed learning, with AI-assisted review.  
**Project goal:** build a 2D geometric world in which two players, connected to an authoritative server, can move and see each other's movement.  
**Current milestone:** M1 — World modeling and movement without graphics (not started). M0 is approved.

> The main goal is not to ship a commercial game. It is to gain real knowledge of Rust, systems programming, computer graphics, simulation and networking. The student writes the code; AI agents act as tutors and reviewers.

---

## 1. What we are building (and where we stop)

When the first prototype is finished, on a Linux PC we will be able to run **one server and two independent client instances**, and:

- [ ] Open one 2D window per client, using a custom renderer written in Rust on top of Vulkan.
- [ ] See two distinguishable players (for example, a blue triangle and a red square).
- [ ] Control your own player with WASD or the arrow keys.
- [ ] See your own movement and the other player's movement, synchronized through the server.
- [ ] Observe that the server decides the real state of the world, without trusting arbitrary positions sent by clients.
- [ ] Close one client and keep the other running without blocking the server.
- [ ] Build and run the prototype by following reproducible instructions in the README.

**Out of scope for this cycle:** combat, player-to-player collisions, complex maps, sprites, audio, inventories, accounts, databases, the public internet, mobile, client-side prediction, advanced interpolation, ECS, microservices, distributed simulation or general-purpose physics engines. None of these are needed for a valid project.

The prototype can run entirely on localhost; two separate processes are enough to demonstrate real communication between clients and server.

### Why we are doing it

| Area | Knowledge we will practice |
|---|---|
| Rust | Ownership, borrowing, algebraic data types, traits where they add value, Result, resource management, safety, concurrency |
| Computer graphics | CPU/GPU, vertices, shaders, pipeline, GPU memory and synchronization |
| Systems | Event loop, timing, game loop, separation of concerns, I/O |
| Networking | Client-server, persistent connections, messages, serialization, sessions |
| Math and physics | 2D vectors, coordinates, velocity, time step, basic integration |
| Professional engineering | Git, testing, documentation, code review and justified decisions |

The project can serve as a portfolio piece for backend, systems or graphics roles in Rust, without presenting it as production experience or as a distributed engine that does not yet exist.

---

## 2. Environment and initial stack

### Reference development environment

| Component | Value |
|---|---|
| OS | Linux (rolling-release distribution) |
| GPU | Integrated AMD Radeon (Vega-class) |
| Vulkan | Instance and device API 1.4 |
| Driver | Mesa RADV |
| Windowing | Wayland |
| Smoke test | `vkcube` renders correctly |

A dedicated GPU is not required. The smoke test shows that Vulkan can present an image on this machine; it does not guarantee that every future use of Vulkan will be correct.

**Verified in M0:** `VK_LAYER_KHRONOS_validation` is installed and enumerated on the reference machine. It is required before any Vulkan work. On another machine, install the validation tools if missing and verify that the layer is listed, for example on Arch-based systems:

```bash
sudo pacman -Syu vulkan-validation-layers
vulkaninfo --summary
```

Do not run installations or change system configuration from an agent without explicit authorization.

### Technologies

| Component | Choice |
|---|---|
| Language | Rust (2024 edition, stable toolchain) |
| Repository | GitHub, monorepo |
| Organization | Cargo workspace |
| Window and input | Winit |
| Graphics client | Vulkan via Ash |
| Shaders | GLSL compiled to SPIR-V |
| Server | Rust; Tokio starting from the networking milestone |
| Initial transport | WebSocket over TCP, on localhost |
| Messages | Serde + JSON (one JSON message per WebSocket text message) |
| Testing | Cargo test, manual and integration tests |
| Target platform | Linux/Wayland first; other systems are out of the initial scope |

**Provisional decisions:** Vulkan 1.3 as the renderer baseline (even though the machine advertises 1.4); the world size, tick rate and port proposed below. Check the Vulkan features we actually use when creating the device. Pick compatible crate versions when they are needed; consult the docs for those exact versions and keep Cargo.lock. Do not install a huge list of dependencies up front.

Ash is a low-level layer, so there will be `unsafe` calls. We must isolate them on the renderer side, document their critical preconditions and use the validation layers. Rust does not, by itself, guarantee correct synchronization of GPU resources.

---

## 3. Agreed architecture

One monorepo, three packages. Two binaries run and deploy independently. `protocol` is a shared library, not a third service.

```text
geoworld/
├── Cargo.toml               # Workspace
├── Cargo.lock
├── .gitignore
├── README.md
├── ROADMAP.md               # This document
├── docs/                    # Learning notes and evidence (as needed)
├── client/
│   ├── Cargo.toml
│   └── src/
│       └── main.rs
├── server/
│   ├── Cargo.toml
│   └── src/
│       └── main.rs
└── protocol/
    ├── Cargo.toml
    └── src/
        └── lib.rs
```

Directories and modules are created incrementally. This structure does NOT prescribe a module hierarchy, nor does it require renderer/, engine/, domain/, infrastructure/, one crate per concept, or traits before the problem is understood.

```mermaid
flowchart TB
    A[Client A: Rust + Vulkan] <-->|WebSocket| S[Rust Server]
    B[Client B: Rust + Vulkan] <-->|WebSocket| S
    A -. depends on .-> P[Protocol: shared crate]
    B -. depends on .-> P
    S -. depends on .-> P
```

### Responsibilities

- **Client:** window, rendering, keyboard, presenting snapshots and connecting to the server. It is not the source of truth for the world.
- **Server:** player sessions, world state, validation of intents, advancing the simulation and publishing snapshots. It does not use Vulkan.
- **Protocol:** types and the client-server message contract, independent of graphics libraries and of the async runtime.

### Mental model

The world evolves in discrete steps through a conceptual function:

```text
next_state = simulate(current_state, inputs, delta_t)
```

An input is an **intent** (for example, a movement direction), not a trusted position. The server decides the new position. The client renders the result.

To start, we will use a simple position-and-velocity simulation. State may evolve through pure functions or through exclusive, controlled mutability. We will not clone the whole world out of dogma, nor optimize before measuring.

Simulation logic, I/O infrastructure and presentation will be kept separate. The simulation must not depend on a real clock, a socket or a graphics API in order to be tested.

### Initial prototype parameters

| Parameter | Working proposal |
|---|---|
| Logical world | 800 × 600 units, X axis to the right, Y axis downward |
| Speed | 100 units/second |
| Simulation time | 20 ticks/s (fixed delta_t of 50 ms) |
| Rendering | Client's own frame rate; independent of the tick |
| Network | 127.0.0.1:9000 (configurable) |
| Replication | Full snapshot after every tick, initially |
| Controls | WASD or arrows; no player-to-player collisions |

Do not confuse world coordinates with framebuffer pixels or Vulkan clip coordinates. The client is responsible for transforming logical space into render space. Speed must not depend on FPS or on how many messages the user sends.

World bounds and diagonal movement normalization must be defined and tested. As an initial rule, each player's center stays within bounds, and diagonal speed does not exceed cardinal speed. Physical collision of shape edges against the bounds is not required.

---

## 4. Working method

Each milestone is a learning unit. **You do not advance because a date passed, but because the acceptance criteria are demonstrated.**

1. Read the unit's goal and readings; do not jump ahead through the whole stack.
2. Write down in a few lines: what I want to achieve, which concepts I need to understand, and what questions I have.
3. Write a small first solution myself.
4. Build, run and test it.
5. Ask Codex CLI or Claude Code for a review **without editing files**.
6. Analyze the findings, fix them myself, and ask for another review if there were blockers.
7. Explain in my own words what I learned, what failed, and why it works now.
8. Save evidence, commit, and mark the milestone as approved.

A milestone may contain several small commits. A perfect solution is not required: if it meets the scope, passes the tests and I understand the code, I can move on. Do not turn style advice or future-architecture concerns into artificial blockers.

### General checklist before closing a milestone

- [ ] I can explain the responsibility and flow of the new code.
- [ ] Relevant tests pass (automated or manual, as appropriate).
- [ ] The Git state contains only the expected changes.
- [ ] Every added dependency is justified.
- [ ] Known bugs and limitations are documented.
- [ ] The agent review finds no functional, security or correctness blockers.
- [ ] No out-of-scope functionality was added without a conscious decision.

Review commands applicable from M0 onward:

```bash
git status --short
git diff
git diff --cached
cargo fmt --all -- --check
cargo check --workspace --locked
cargo test --workspace --locked
cargo clippy --workspace --all-targets --locked
```

Once Cargo.lock is created in M0, the `--locked` commands prevent Cargo from changing the locked resolution. An agent may run these checks when authorized; generating build files in target/ is not the same as modifying source code. If it needs to download dependencies or modify the lockfile, it must ask for authorization first. If a tool is missing or there is a network/driver/permissions problem, it must report it instead of inventing a result. Do not demand zero warnings unrelated to our code, and do not use Clippy as a substitute for reasoning.

---

# 5. Milestones

## M0 — Bootstrap and tooling

**Suggested release:** v0.0.1  
**Status:** APPROVED on December 28, 2026 · evidence in [docs/m0.md](docs/m0.md)

### Goal

Personally create the repository and a minimal reproducible workspace, without introducing Vulkan or Tokio into the code yet.

### Study first

- Cargo: package, crate, binary target, library target and workspace.
- Git: small commits, tags, and the differences between repository, branch and release.
- Rust Book: the introduction, common concepts and project organization chapters.
- Cargo Book: [Workspaces](https://doc.rust-lang.org/cargo/reference/workspaces.html).

### Work

- [x] Confirm Rust and Cargo with `rustc --version` and `cargo --version`.
- [x] Verify that the rustfmt and clippy components are available.
- [x] Confirm `vkcube` and the validation layers on the machine.
- [x] Create a local Git repository and push it to GitHub when ready to publish.
- [x] Create the `client`, `server` and `protocol` packages inside the workspace; the first two as binaries, the third as a library.
- [x] Write an initial README with the goal and run commands.
- [x] Add Cargo.lock to version control and ignore target/ and generated artifacts.
- [x] Add this roadmap to the repository.

### Acceptance criteria

- [x] Cargo recognizes the three packages; `cargo metadata --no-deps --format-version 1` proves it.
- [x] `cargo check --workspace` and `cargo test --workspace` complete successfully.
- [x] `cargo run -p client` and `cargo run -p server` are distinct executables.
- [x] There are no premature networking or graphics dependencies.
- [x] The README lets another person reproduce these steps.

**Evidence:** command output, first commit and a tooling log.  
**Checkpoint question:** how does a package differ from a crate? Why does sharing a workspace not mean sharing a process?

---

## M1 — World modeling and movement without graphics

**Suggested release:** v0.0.2

### Goal

Understand how to represent and evolve the world state; develop the first simulation inside the server package with a testable API and no I/O.

### Study first

- 2D vectors and uniform linear motion: position, direction, velocity and units.
- Rust Book: ownership, references, borrowing, structs, enums, pattern matching, Option, Result and tests.
- Scott Wlaschin: *Domain Modeling Made Functional* (modeling with types and valid states; concepts we will adapt to Rust).
- Gary Bernhardt: [Boundaries](https://www.destroyallsoftware.com/talks/boundaries).

### Work

- [ ] Represent identities, players, positions and movement intents with simple types.
- [ ] Represent a world with two test players.
- [ ] Design a simulation step function that receives an explicit delta_t.
- [ ] Update positions according to velocity and time.
- [ ] Define what happens with no input, with a non-existent identity, with a diagonal direction, and when reaching a world bound.
- [ ] Write unit tests that check known results, using a reasonable tolerance for floating-point values.

### Acceptance criteria

- [ ] A player at rest does not change position.
- [ ] At 100 units/s, a cardinal direction and a delta_t of 0.05 s advance 5 units if there is no bound.
- [ ] Twenty valid 0.05 s steps yield approximately 100 units of displacement without bounds.
- [ ] Diagonally, the magnitude of the velocity does not exceed 100 units/s.
- [ ] A movement of A does not accidentally alter B.
- [ ] Bounds are respected and an invalid identity is handled with an explicit policy.
- [ ] `cargo test -p server` passes, and the tests do not depend on sleeping, networking or drawing.

**Evidence:** tests and a short explanation of the state before and after a tick.  
**Questions:** which data are inputs and which are state? What happens with a mutable reference? Why doesn't the whole application need to be purely functional?

---

## M2 — Window, Vulkan and resource initialization

**Suggested release:** v0.0.3

### Goal

Open and close a window with Winit, initialize Vulkan through Ash and understand the resource flow, still without drawing triangles.

### Study first

- Event loop, system events, window and surface.
- CPU/GPU model, Vulkan loader, instance, physical device, logical device and queues.
- Physical device features, extensions, surface and presentation.
- RAII and Drop; safety contracts of unsafe functions.
- [The Rustonomicon](https://doc.rust-lang.org/nomicon/) (introduction to unsafe; do not read all of it now).
- [Khronos Vulkan Tutorial](https://docs.vulkan.org/tutorial/latest/): setup, instance, validation layers and device selection/creation.
- [Ash](https://docs.rs/ash/) and [Winit](https://docs.rs/winit/).

### Work

- [ ] Create a Winit window compatible with the current Wayland environment; respond to the close event.
- [ ] Load Vulkan and create a suitable instance.
- [ ] Enable validation layers in development, with usable diagnostic messages.
- [ ] Create a surface associated with the window through the correct extensions (for example, with ash-window).
- [ ] Enumerate devices; verify graphics and presentation support.
- [ ] Select a suitable device and create the logical device and required queues.
- [ ] Implement a resource destruction strategy that respects dependencies, and document the unsafe blocks.

### Acceptance criteria

- [ ] A window appears and responds to a normal close.
- [ ] The program logs the selected physical device, its version and relevant queue families.
- [ ] The program does not assume the first GPU is always valid.
- [ ] Validation layers are enabled for the test run and show no initialization/destruction errors.
- [ ] If an essential requirement is not found, the failure is clearly reported.
- [ ] The server has not acquired any graphics dependencies.

**Evidence:** window, device selection log and shutdown.  
**Questions:** why does Vulkan separate instance, physical device and device? What is a surface? What can Rust guarantee, and what must the programmer guarantee?

### Intermediate checkpoint

If M2 becomes difficult, split it into M2a (window), M2b (instance and debug) and M2c (surface/device). Do not wait until everything is done to ask for a focused review.

---

## M3 — First triangle with Vulkan

**Suggested release:** v0.1.0

### Goal

Draw and present a static triangle using our own renderer, without depending on a high-level game library.

### Study first

- Vertices, coordinate systems, clip space, viewport and rasterization.
- Vertex shader, fragment shader, GLSL and SPIR-V.
- Swapchain, images, image views, command buffers and pipeline.
- Synchronization: semaphores, fences, acquisition, execution and presentation.
- Vulkan Tutorial: [Drawing a triangle](https://docs.vulkan.org/tutorial/latest/) and the [Vulkan Guide](https://docs.vulkan.org/guide/latest/).

### Work

- [ ] Choose a valid format, extent and present mode; create the swapchain.
- [ ] First show a cleared background as a mini-milestone.
- [ ] Prepare minimal shaders; document how to compile them reproducibly to SPIR-V (for example, with glslangValidator).
- [ ] Create the graphics pipeline and the commands to draw a triangle.
- [ ] Complete the acquire → submit → present cycle with explicit synchronization.
- [ ] Handle resizing or swapchain changes correctly, including temporarily minimized windows.
- [ ] Release resources once the GPU is no longer using them.

**Recommended approach:** Vulkan 1.3 dynamic rendering if the device advertises and enables the required features; follow a consistent path if traditional render passes are chosen instead. Do not mix fragments from incompatible tutorials.

### Acceptance criteria

- [ ] A recognizable triangle is presented over a background.
- [ ] The window can be opened, closed and resized repeatedly without crashing.
- [ ] No validation errors are detected on the tested path (including synchronization and lifecycle).
- [ ] I understand the order of acquire, render and present, including what each semaphore/fence waits for.
- [ ] Shaders can be regenerated from the repository.
- [ ] There is a screenshot or short capture and a reproducible run procedure.

**Evidence:** screenshot, validation log, build steps.  
**Question:** what does the GPU do with the data, and why can two individually correct Vulkan operations be wrong if executed in the wrong order?

---

## M4 — 2D geometry, controls and local movement

**Suggested release:** v0.2.0

### Goal

Render two distinguishable geometric shapes and control one of them locally, still without a network connection. Learn how to turn numeric state into an image.

### Study first

- 2D transformations, vectors, logical coordinates versus clip coordinates and viewport.
- Vertex buffers and GPU memory; push constants or buffers for values that change every frame.
- Game loop and fixed timestep:
  - [Game Programming Patterns: Game Loop](https://gameprogrammingpatterns.com/game-loop.html).
  - [Fix Your Timestep!](https://gafferongames.com/post/fix_your_timestep/).
- Keyboard event handling in Winit.

### Work

- [ ] Draw a triangle and a square at given positions.
- [ ] Transform the 800 × 600 logical world to the window and explain the axis orientation.
- [ ] Separate visual state and rendering code from event handling.
- [ ] Track key state rather than relying on OS key repeat.
- [ ] Use elapsed time for a local demo movement, without tying speed to FPS.
- [ ] Handle focus loss to avoid stuck keys.
- [ ] Keep the local demo clearly separate from the future authoritative simulation.

### Acceptance criteria

- [ ] Two different shapes appear at the expected logical positions.
- [ ] One shape moves with the keys; the other stays still.
- [ ] Releasing the key (or losing focus) stops it.
- [ ] Speed stays roughly constant when the render rate changes.
- [ ] Diagonal movement respects the chosen speed limit.
- [ ] The window can be resized while keeping the defined coordinate mapping; no validation errors in the demo.
- [ ] No networking dependencies yet.

**Evidence:** video/screenshots and an explanation of the coordinate mapping.  
**Question:** why is moving a literal GPU vertex not the same as changing an entity's state? Why must the render loop not define the server's time?

---

## M5 — Bidirectional communication and protocol

**Suggested release:** v0.3.0

### Goal

Establish a real connection between separate processes and understand the protocol, initially with test messages and no remote movement.

### Study first

- TCP, latency, persistent connections and WebSocket; the difference between transport and application messages.
- JSON serialization, invalid messages, reasonable size limits and disconnection.
- Rust Book: concurrency; async, await, Send/Sync at a conceptual level.
- [Tokio Tutorial](https://tokio.rs/tokio/tutorial): tasks, I/O, channels.
- [Serde](https://serde.rs/) and [tokio-tungstenite](https://docs.rs/tokio-tungstenite/) (a WebSocket library option; decide when implementing).
- [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/) (fundamentals; no need to install all the C tooling).

### Work

- [ ] Introduce Tokio into the server.
- [ ] Initially listen on 127.0.0.1:9000, not on a public interface.
- [ ] Agree on request/response message types in protocol; define an error strategy.
- [ ] Create a test client that connects, sends a message and receives a reply. It can temporarily be a console app inside the workspace.
- [ ] Process JSON with Serde and test serialization/deserialization round trips.
- [ ] Verify multiple independent connections.
- [ ] Explain how async networking will coexist with the graphics event loop (do not block the window waiting on a socket).
- [ ] Set a maximum message size and a simple policy for unknown or invalid input.

### Acceptance criteria

- [ ] Two test clients can connect to the same listener and receive correct replies without sessions getting mixed up.
- [ ] A valid JSON message is interpreted according to the contract; an invalid one does not bring down the server.
- [ ] A client disconnection is handled and another client can be accepted.
- [ ] The contract is defined exactly once in protocol and validated with tests.
- [ ] Networking works as an experiment independent of rendering (no Vulkan in server).
- [ ] The steps can be reproduced with documented commands.

**Evidence:** logs of both connections, valid/invalid results and protocol tests.  
**Question:** what does WebSocket/TCP guarantee, and what must we still decide ourselves as an application protocol? What is the difference between an async task and a thread?

---

## M6 — Authoritative server with a game loop

**Suggested release:** v0.4.0

### Goal

Connect the M1 simulation to the M5 networking layer. The server keeps the world in memory, advances at 20 ticks/s and publishes snapshots to its clients.

### Study first

- [Client-Server Game Architecture — Gabriel Gambetta](https://www.gabrielgambetta.com/client-server-game-architecture.html).
- [Entity Interpolation — Gabriel Gambetta](https://www.gabrielgambetta.com/entity-interpolation.html) (understand snapshots and ticks; do not implement interpolation yet).
- Tokio: [Channels](https://tokio.rs/tokio/tutorial/channels) and [Shared state](https://tokio.rs/tokio/tutorial/shared-state).
- Game loop, monotonic clock, fixed delta_t and the consequences of a late tick.
- Exclusive world ownership / message-passing pattern.

### Work

- [ ] Assign each player's identity on the server when accepting their session.
- [ ] Create a valid starting position and track who controls each entity.
- [ ] A single task or component owns the WorldState and mutates it serially.
- [ ] Network tasks deliver intents; they do not modify positions directly.
- [ ] Define conceptual messages: welcome/identity, movement intent (direction or key state), world snapshot, and an error response where appropriate.
- [ ] Keep the last valid intent per player; also send the stop intent.
- [ ] Advance with a fixed delta_t of 0.05 s and tag snapshots with a tick counter.
- [ ] Define what happens when the simulation clock falls behind (do not confuse an execution delay with the world's delta_t).
- [ ] Send snapshots with IDs, positions and the essential presentation data.
- [ ] Define a policy for bounds and invalid messages; do not trust identities, positions or deltas sent by the client.
- [ ] Avoid unbounded queues and prevent a slow socket write from blocking the simulation; choose a simple bounded-queue or snapshot-replacement policy.
- [ ] Remove the player when their session disconnects.

### Acceptance criteria

- [ ] Two test clients receive distinct identities and snapshots containing both entities.
- [ ] A's intent moves A, not B; a rest intent stops A.
- [ ] Sending more identical messages does not increase the authorized speed.
- [ ] No client can move another using a forged identity or set its coordinates arbitrarily through the protocol.
- [ ] Ticks advance with no active input, and the game keeps running if only one client remains.
- [ ] Snapshots reflect the M1 simulation; the M1 tests keep passing.
- [ ] A slow or invalid client must not block the game loop indefinitely; test this condition with the chosen mechanism.
- [ ] No real player state lives in a database, and the server does not depend on the renderer.

**Evidence:** an integration test or reproducible run with two connections, plus logs of ticks, snapshots and disconnection.  
**Question:** why does a single owner of the world simplify concurrency? Why does the server need to advance even if no player presses a key?

---

## M7 — Final integration: 2D multiplayer world

**Suggested release:** v0.5.0 · first prototype

### Goal

Connect the Vulkan client to the authoritative server. Both players have their own view of the same world and control only their own entity.

### Study first

- State replication, local identity and snapshots.
- Separating the graphics event loop from network I/O; message passing between components.
- Perceptible latency and the difference between real state and rendered state.
- [Fast-Paced Multiplayer: Live Demo](https://www.gabrielgambetta.com/client-side-prediction-live-demo.html): experiment with the options to understand future improvements, without copying or implementing them yet.

### Work

- [ ] Connect the graphics client to the server and receive its identity.
- [ ] Make local input send valid intents, including rest.
- [ ] Receive snapshots without blocking the graphics event loop.
- [ ] Keep the last valid world state received and turn it into visible shapes.
- [ ] Remove or isolate the M4 local control in connected mode; displayed positions come from the server.
- [ ] Visually distinguish local and remote players (ID, color or a subtle marker).
- [ ] Remove an on-screen entity when it no longer appears in valid snapshots.
- [ ] Show failure/disconnection explicitly and keep the client from freezing.
- [ ] Update the README with architecture, dependencies, how to run, limitations and a demo of the result.

### Acceptance criteria and final demo

- [ ] Run `cargo run -p server`.
- [ ] Run `cargo run -p client` in two terminals; this must open two windows from different processes.
- [ ] Both windows show the same two IDs and world positions, allowing for the small network delay.
- [ ] Move A: both windows show A moving; B stays still.
- [ ] Move B: both windows show B moving; A stays still.
- [ ] Hold and release a key, and confirm that movement starts and stops correctly.
- [ ] Verify simultaneous movement with controlled input from two clients (two people on test machines or an automated test client, since normally only one window has focus).
- [ ] Send an invalid input and confirm the server stays up.
- [ ] Close A: B stays connected, its view removes A and the server keeps running.
- [ ] Connect a new client and confirm it receives a valid snapshot.
- [ ] Run the general Cargo checks and document any limitations.
- [ ] Verify that no Vulkan errors appear during the local demo.

**Evidence:** a video of both windows or a reproducible demo, logs, tests and README.  
**Question:** can I follow, end to end, the path of a key press from the client, through the server, until the other client draws the result?

**This is the end of the initial scope.** Remote movement looking somewhat stepped at 20 Hz, or delay in your own movement, is an acceptable learning limitation. Do not jump to prediction/interpolation before M7 is approved.

---

## 6. Tracking and versioning

Tags are suggested milestone markers, not mandatory versions for every crate.

| Milestone | Suggested tag | Status |
|---|---|---|
| M0 · Bootstrap | v0.0.1 | APPROVED |
| M1 · World and movement | v0.0.2 | PENDING |
| M2 · Window and Vulkan | v0.0.3 | PENDING |
| M3 · Triangle | v0.1.0 | PENDING |
| M4 · Local movement | v0.2.0 | PENDING |
| M5 · Network and protocol | v0.3.0 | PENDING |
| M6 · Authoritative server | v0.4.0 | PENDING |
| M7 · Multiplayer | v0.5.0 | PENDING |

Statuses: PENDING, IN PROGRESS, IN REVIEW, BLOCKED, APPROVED. M0 was approved on December 28, 2026; M1 is next.

### Progress log (copy per milestone into docs/progress.md or keep below)

```markdown
## Mx — Name

- Status:
- Start / end date:
- Commit or tag:
- Readings done:
- What I tried and what failed:
- What decision I made and why:
- Evidence (commands, tests, screenshots):
- Review findings:
- Known limitations:
- What I can explain without help:
- Next step:
```

### Git policy

- One repository with a main branch that always builds.
- Optional per-milestone working branches if they help me practice Git.
- Small, descriptive commits in English.
- Create the tag manually once the milestone is approved.
- Record relevant architecture changes with a short note (problem, options, decision, consequences). Do not write an ADR for every trivial choice.
- Do not store tokens, keys, memory dumps or build artifacts in Git. Do not push private information.
- No CI or automated releases in M0. Add a basic CI for Cargo checks after the first prototype, if it adds value and does not require a GPU on a generic runner.

---

## 7. Working agreement with Codex CLI and Claude Code

The student implements and decides. The agent explains, reviews, questions and proposes alternatives. It may run authorized tests and read repository files. By default it does not write code.

### Rules for the agent

1. Read this roadmap and the active milestone before evaluating changes.
2. Inspect the tree, manifests, relevant code, tests and Git diff; do not rely only on file names.
3. Review functional compliance first, then Rust correctness, and finally design/performance.
4. Do not edit files, generate source code, add dependencies, install packages, or create commits, tags, branches or pushes, unless explicitly asked outside of review mode.
5. If a test requires external services, an inaccessible graphics device, or actions beyond what is authorized, mark it PENDING MANUAL TEST. Do not fake evidence.
6. Do not get ahead of milestones. Do not demand ECS, patterns, generics, abstractions, benchmarks or automation that do not solve the current problem.
7. In unsafe code, examine preconditions, resource lifetimes, destruction order, Vulkan results and synchronization. Do not accept an unsafe block just because it compiles.
8. In networking, check that the server is authoritative, that invalid messages are handled, and that sockets do not block the simulation or the window.
9. Distinguish demonstrable problems from style opinions. Reference file/line and the affected acceptance criterion.
10. Teach before solving: give hints and questions that let me fix things myself. Show a complete solution only if I ask for it.
11. Consult official references matching the code's versions when in doubt; do not invent APIs or assume an old example is still valid.
12. Do not claim something is approved if essential criteria or tests are missing. An automated review does not replace a real demonstration.

### Unit kickoff prompt (paste into the CLI)

```text
Act as my tutor for Rust, systems programming and computer graphics.
Read ROADMAP.md in this repository. I am going to work on milestone M<X>.

DO NOT implement the milestone. Do not edit files or produce a complete solution.
Explain only:
1. What problem we are solving.
2. Which concepts and readings I need, in order.
3. How I can split the work into small steps.
4. Which questions I should be able to answer and how I can check my progress.

Adapt the explanation to my background and to the fact that I am
learning Rust, Vulkan and networking. If my design is ambiguous, ask me questions.
```

### Review prompt (use after coding)

```text
Act as a technical reviewer and tutor, not as an implementer.
Read ROADMAP.md and review only milestone M<X>.

Read-only mode on source files, manifests, configuration and Git.
Do not modify files, download/install dependencies, or commit/push without my authorization.
Inspect the structure, the diff, the code and the relevant tests.
You may run the relevant local checks (cargo fmt --check,
cargo check --locked, cargo test --locked, cargo clippy --locked) if available; do not claim
to have run other tests without evidence. Tell me what I must run manually
on my Vulkan machine or with the clients.

Deliver:
- Verdict: APPROVED, CHANGES REQUIRED or PENDING VALIDATION.
- Acceptance criteria table: met / not met / not verified, with evidence.
- Findings: BLOCKER / IMPORTANT / SUGGESTION, with file and line.
- For each finding: the problem, why it matters, and a hint so I can fix it.
- Commands run and actual results; missing tests.
- Up to three questions to verify that I understand my decisions.
- Minimal next step.

Do not include a reimplementation. Do not skip to the next milestone.
If there is uncertainty, separate it from demonstrated defects.
```

### Prompt for when I get stuck

```text
I am working on M<X> and the specific problem is: <description>.
My hypothesis is: <hypothesis>.
I already tried: <commands/changes/results>.

Review only the affected area. Explain the error and give me a progressive hint.
First tell me which observation or test would distinguish the possible causes.
Do not write the fix unless I ask for it.
```

### Suggested review format

| Criterion | Status | Evidence |
|---|---|---|
| Concrete Mx requirement | MET / NOT MET / NOT VERIFIED | Test, file/line or manual check |

- **BLOCKER:** an essential criterion is not met, an execution/correctness failure, a loss of safety, or behavior that invalidates the goal.
- **IMPORTANT:** a relevant risk or defect worth addressing; decide whether it blocks the milestone according to scope.
- **SUGGESTION:** an optional improvement; it does not prevent moving on.

If Codex and Claude disagree, do not automatically pick the one that says everything is fine. Ask for a minimal reproducible test or the official reference that justifies each position. Make the decision as the author of the code.

> These prompts express our methodology, but they are not a technical permission barrier. Use the review/read-only modes and approval controls available in each CLI, and review the diff before accepting any edit or sensitive command. If both agents are used, keep a single writer at a time.

To avoid duplicating instructions, keep this file at the root and explicitly ask agents to read it at the start of a session. Later, if useful, create short AGENTS.md and CLAUDE.md files that point to this document.

---

## 8. Consolidated bibliography

Do not read every book before starting. The readings assigned in each milestone are the priority order. For API topics, the documentation for the version pinned in Cargo is more reliable than copying an old tutorial.

### Rust and systems

1. **The Rust Programming Language** — Steve Klabnik, Carol Nichols and contributors. [Free official book](https://doc.rust-lang.org/book/).
2. **The Cargo Book** — [Workspaces](https://doc.rust-lang.org/cargo/reference/workspaces.html).
3. **Rust for Rustaceans** — Jon Gjengset. For ownership, interface design and advanced fundamentals.
4. **The Rustonomicon** — [Free guide](https://doc.rust-lang.org/nomicon/). Selective reading when starting with Ash and unsafe.
5. **Rust Atomics and Locks** — Mara Bos. [Free book](https://marabos.nl/atomics/). Later reference for low-level concurrency; not required for the first prototype.
6. Scott Wlaschin, **Domain Modeling Made Functional** — [Publisher](https://www.pragprog.com/titles/swdddf/). Use its type-driven modeling concepts; do not mechanically translate F# to Rust.

### Graphics

1. **Khronos Vulkan Tutorial** — [Official tutorial](https://docs.vulkan.org/tutorial/latest/). Main conceptual guide, even if its examples use other languages.
2. **Vulkan Guide** — [Official guide](https://docs.vulkan.org/guide/latest/). Especially for synchronization, layers, memory and presentation.
3. **Ash** — [Crate documentation](https://docs.rs/ash/).
4. **Winit** — [Crate documentation](https://docs.rs/winit/).
5. **Fundamentals of Computer Graphics** — Steve Marschner and Peter Shirley (editors/authors depending on edition). For general fundamentals; read the transformation and rasterization parts as needed.

### Games, networking and simulation

1. Robert Nystrom, **Game Programming Patterns** — [Free book](https://gameprogrammingpatterns.com/).
2. Josh Glazer and Sanjay Madhav, **Multiplayer Game Programming: Architecting Networked Games** — [Publisher](https://www.informit.com/store/multiplayer-game-programming-architecting-networked-9780134034539). Reference for architecture, transport, serialization and replication.
3. Gabriel Gambetta, **Fast-Paced Multiplayer** — [Article series](https://www.gabrielgambetta.com/client-server-game-architecture.html).
4. Glenn Fiedler, **Gaffer on Games: Game Networking** — [Articles](https://gafferongames.com/categories/game-networking/) and [Fix Your Timestep!](https://gafferongames.com/post/fix_your_timestep/).
5. Beej, **Guide to Network Programming** — [Free guide](https://beej.us/guide/bgnet/).
6. **Tokio Tutorial** — [Tutorial](https://tokio.rs/tokio/tutorial).
7. **Serde** — [Documentation](https://serde.rs/).
8. Mark Newman, **Computational Physics** — Complementary reference for a future computational physics extension. For this prototype, studying vectors, velocity and discrete time is enough.

---

## 9. After M7 (ideas, not commitments)

If we finish the prototype, we may pick **a single** next topic: interpolation and prediction, binary protocols/raw TCP or UDP, performance measurement, collisions and Newtonian dynamics, or portability. Each extension will need its own goal and criteria. None of them is a requirement of this roadmap.

---

## 10. Start here

1. Keep this document at the root of the repository.
2. Open Codex or Claude Code in the project directory.
3. Check the current milestone at the top of this document (now M1) and use the kickoff prompt from section 7 for it. Do not ask the agent to implement it.
4. Do the readings, then write the code and tests yourself.
5. Use the review prompt for that milestone. Save your evidence in `docs/` and fix the findings.

**Golden rule:** if I can explain, reproduce and verify what I built, I am learning. If the AI wrote a solution I do not understand, the milestone is not finished yet.
