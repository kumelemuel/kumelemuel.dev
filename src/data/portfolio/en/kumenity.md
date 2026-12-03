---
title: "Kumenity"
translationKey: "kumenity"
summary: "Rust backend for a community platform, with hexagonal architecture verified by tests. It was the first real codebase where I adopted my AI harness: 45 measured slices, from 55 violations down to zero."
kind: lab
status: open-source
year: 2026
stack: ["Rust", "Axum", "Tokio", "JWT", "Argon2", "Claude Code"]
links:
  repo: "https://github.com/kumelemuel/kumenity-backend-rust"
order: 1
---

## Context

Kumenity is the backend of a platform for creating and running communities. It started in 2025 as a lab for **hexagonal architecture** and **domain-driven design (DDD)** in Rust. Between November 19 and December 2, 2026, it became the first real case for **AI Harness**: I adopted its principles in an existing codebase, with an AI agent making the changes while I made the decisions and reviewed every step. It is still in development and has no users yet.

## What I built

- **A Cargo workspace with one crate per layer**: each bounded context is split into `domain`, `application`, `infrastructure` and `api`. A `kernel` holds the shared types, `edge/http` translates to HTTP and `apps/server` wires everything together (the composition root). This way, the compiler prevents the domain from importing Axum.
- **`iam` (identity and access)**: sign-up, account verification with a 6-digit code, identification and authentication, at `/auth/register`, `/auth/verify`, `/auth/identify` and `/auth/authenticate`. Passwords are stored with Argon2 and sessions use JWT.
- **`communities`**: creating communities with a unique name and slug, owned by the authenticated account (`/communities/create`).
- **Two error trees**: expected business failures (`Failure`) are kept apart from exceptional ones (`Fault`). The HTTP edge translates them to Problem Details (RFC 9457), and a panic is caught and answered with a 500 that leaks no details.
- **Architecture tests** in `tools/architecture`: 163 of the 491 tests read the code and the `Cargo.toml` files, and fail if the core imports a framework, a port has the wrong shape or an application error implements `std::error::Error`.

## Decisions

- **Adopt in slices, with a ratchet**: the initial audit found 140 issues and a baseline of 55 known violations that could only shrink (a hook blocks the agent if it tries to add one). After 45 slices and 65 PRs it was empty, and it stays that way: a new violation is fixed in the same PR that introduces it.
- **A core with no dependencies**: the domain knows nothing about Axum, `serde` or `uuid`. IDs come through an `IdGenerator` port, and value objects validate on creation, so an email, a slug or a password can never exist in an invalid state.
- **Delete what had no behavior**: memberships, membership policies and events were unused scaffolding. I removed them instead of maintaining them, and they will come back when a use case needs them.
- **Do not reveal whether an account exists**: authenticating a nonexistent account still verifies a decoy hash, so the response takes as long as one with a wrong password. What is missing before having users (closing enumeration on `identify` and `verify`, limiting code attempts and delivering the code to the user) is recorded as pending work, with its size.
- **Measure the process, not just the result**: tests went from 212 to 491, with 96.6% line coverage, and the adoption cost $205.63 in tokens. A large slice cost, on average, 2.7 times a small one. The friction became 13 proposals for the harness, all of which version 1.0.0 closed.
