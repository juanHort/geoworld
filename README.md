# GeoWorld

A learning project in Rust, Vulkan and networking.

The goal is a small 2D geometric world where two players, connected to an
authoritative server, can move and see each other's movement.

## Status

Early setup (milestone M0). The client and server only print a message for now:
there are no graphics, simulation or networking yet. See
[ROADMAP.md](ROADMAP.md) for the full plan.

## Workspace

| Package | Kind | Planned responsibility |
|---|---|---|
| `client` | binary | Window, rendering and keyboard input |
| `server` | binary | World state and simulation |
| `protocol` | library | Message types shared by client and server |

## Requirements

- Git
- Stable Rust 1.85 or newer (required by the 2024 edition), with Cargo.
  Install it with [rustup](https://rustup.rs).

Vulkan is not needed yet. The target platform is Linux with Wayland.

## Getting started

```bash
git clone https://github.com/juanHort/geoworld.git
cd geoworld
cargo check --workspace --locked
cargo test --workspace --locked
```

Run each program:

```bash
cargo run -p server
cargo run -p client
```

## Code checks

```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --locked
```
