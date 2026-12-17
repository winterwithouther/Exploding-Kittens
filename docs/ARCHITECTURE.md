
# Project Architecture

## 1. Project Overview

Exploding Kittens is a private multiplayer Roblox card
game that preserves the original game's core mechanics
while introducing exclusive cards and unique abilities.

## 2. Technology Stack

- Roblox Studio
- Luau (strict type checking)
- Rojo
- Rokit
- Git and GitHub
- Visual Studio Code
- WSL Ubuntu

## 3. Architecture Principles

- Server-authoritative gameplay.
- Modular and extensible components.
- Separation of gameplay logic and presentation.
- Explicit match and turn state management.
- Secure client-server communication.
- Independent and testable gameplay systems.

## 4. Application Layers

### Server

Responsible for:

- Match state
- Turn management
- Deck generation and shuffling
- Player hands
- Card effect resolution
- Action validation
- Player elimination
- Victory detection

### Client

Responsible for:

- User interface
- Player input
- Card selection
- Animations
- Audio and visual feedback
- Rendering public and private player state

### Shared

Responsible for:

- Type definitions
- Configuration
- Public card metadata
- Networking contracts
- Utility functions

Sensitive gameplay state must never be stored
in the shared layer.

## 5. Architecture Decision Records

### ADR-001: Expanded Recreation

Status: Accepted

Preserve the original core gameplay mechanics while
introducing exclusive cards with unique abilities.

The project is intended for private, non-commercial use.

### ADR-002: Server-Authoritative Architecture

Status: Accepted

The server owns all authoritative gameplay state.
Clients submit requests but cannot directly modify
the deck, hands, turns, or match outcomes.

### ADR-003: Modular Card Effect System

Status: Accepted

Card definitions and effect implementations will
be separated to simplify the introduction of
exclusive cards and future expansions.

### ADR-004: Rojo-Based Development Workflow

Status: Accepted

Source code is maintained in Git and synchronized
with Roblox Studio using Rojo.

## 6. Pending Decisions

- Deck composition
- Match configuration
- Reaction window duration
- Turn timeout behavior
- Disconnect handling
- Exclusive card abilities
- Testing framework
- Lobby architecture
- Persistence and progression