---
title: "AI Harness"
translationKey: "ai-harness"
summary: "A reusable harness for AI agents: my architecture and craftsmanship principles written once, packaged as Claude Code plugins, verified in CI and measured with katas. Version 1.0.0, tested by adopting it in a real backend."
kind: lab
status: open-source
year: 2026
stack: ["Claude Code", "Python", "Rust", "Astro", "TypeScript", "GitHub Actions"]
links:
  repo: "https://github.com/kumelemuel/ai-harness"
order: 3
---

## Context

When an AI agent writes code, a team's conventions usually live in someone's head or are scattered across prompts that contradict each other. AI Harness gathers mine (hexagonal architecture, error handling, TDD, verification and website quality) in one place, without tying them to any tool, and hands them to the agent only when it needs them. On December 2, 2026, I released version 1.0.0, after testing it on real code: a full adoption in the Kumenity backend.

## What I built

- **Principles as the source of truth** in `core/`, one file per topic, with stable identifiers (`HEX-4`, `ERR-2`, `WEB-7`). Each principle has a rule, a rationale, typical violations and how it is verified.
- **Two Claude Code plugins** published as a marketplace: `craft-backend` (hexagonal, errors, TDD and Rust) and `craft-web` (web principles, Astro and client delivery). They include skills, reviewer subagents and hooks.
- **Runnable templates** for Rust (a layered Cargo workspace with architecture tests) and for Astro on Cloudflare Workers, with Playwright e2e tests and Lighthouse budgets in CI.
- **Hooks that enforce the rules**: after each edit they format the file, run the architecture tests and send every violation back to the agent with its ID. Before the agent finishes, they require `clippy` and the full test suite to pass.
- **An adoption skill** for bringing the harness into an existing backend: audit, status document, baseline, slices and syncing with each new release.
- **A consistency checker** in Python that fails when a cited ID does not exist, a link or symlink is broken, a test cited as a guarantee does not exist, or a plugin changed without bumping its version.
- **Evaluation katas** that run real agent sessions on typical tasks and measure whether it solves them correctly and how much they cost. The acceptance tests are hidden and copied in once the agent finishes, so the result does not depend on the tests it wrote itself.

## Decisions

- **One copy of each principle**: skills link the documents in `core/` through symlinks instead of copying them, so they never drift apart.
- **A baseline that only shrinks**: when the harness is adopted in an existing codebase, known violations go into a baseline, and a hook blocks any edit that makes it grow. In Kumenity it went from 55 entries to zero.
- **Real code corrects the harness**: the Kumenity adoption produced 13 improvement proposals for the Rust template, the architecture tests and the katas. Version 1.0.0 closed all of them, and every sync documents what changes in the baseline.
- **Measure before recommending**: the katas showed that implementing with Sonnet and reviewing with Opus costs 24% less than using Opus alone, with comparable findings. As a reviewer, Opus caught the planted violations in 3 of 3 runs, against 1 of 3 for Sonnet. That is why the architecture reviewer pins its model. A "blind" kata plants five violations that pass `clippy` and every test, and the reviewer finds them in all 3 runs.
- **Every rule states how it is verified**: an inventory assigns each principle a mechanism (test, tool or reviewer), and CI checks that the promise holds.
- **Per-project installation**: each plugin activates only in the kind of repository where it applies, so the agent does not load backend rules in a website.
