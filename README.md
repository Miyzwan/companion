# Companion

[![Tests](https://github.com/Miyzwan/companion/actions/workflows/tests.yml/badge.svg)](https://github.com/Miyzwan/companion/actions/workflows/tests.yml)
![macOS](https://img.shields.io/badge/macOS-26.5%2B-black?logo=apple)
![Swift 6.2](https://img.shields.io/badge/Swift-6.2-F05138?logo=swift&logoColor=white)

A floating desktop companion for **Hermes Agent** on macOS. A small character sits on your screen and shows what your agent is doing: *working*, *needs you* or *done*. When the agent asks for approval or a clarification, you can answer from the companion without going back to the terminal.

> **Status:** prototype. Milestones M0–M3 are done: a protocol proof, the floating window, and a live task state driven by a real Hermes session.

## What's inside

| Part | Description |
| :-- | :-- |
| `Packages/CompanionCore` | Pure Swift logic, with no UI. It covers a JSON-RPC client for the Hermes gateway, an event decoder, the task state machine, an exactly-once approval gate, Hermes version detection and gateway lifecycle (attach or spawn). |
| `Packages/CompanionCore/Sources/companion-m0` | A command-line proof runner for the human-in-the-loop round trip (approval and clarify). |
| `companion/` | The macOS app: an `NSPanel` that floats above other windows, can be dragged, lets clicks pass through, and stays on screen when monitors change. A `TaskController` binds it to a managed Hermes session. |

### Task states

`idle → starting → working ⇄ needsYou(approval | clarification | sudo | secret) → success | error`, plus `stopping` and `disconnected`. Illegal transitions are rejected by the state machine, not by the UI.

## Tests

CompanionCore has **74 tests** (Swift Testing). They include contract tests against recorded Hermes event fixtures (`Tests/CompanionCoreTests/Fixtures/*.jsonl`), so a protocol change shows up as a failing test. They run on every push through GitHub Actions.

```sh
cd Packages/CompanionCore
swift test
```

## Build the app

Requirements: macOS 26.5+, a current Xcode, and Hermes Agent installed locally.

```sh
xcodebuild -project companion.xcodeproj -scheme companion -configuration Debug build
```

`./verify.sh` runs the package tests and the app build in one go.

---

Made by [Dimas Dwi Ismaunnizam](https://miyzwanporto.vercel.app).
