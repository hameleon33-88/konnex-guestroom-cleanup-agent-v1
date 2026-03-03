# Clean-up the Guestroom – Robotics AI Task

This repository defines a Robotics AI agent
for executing a structured guestroom cleanup task
within the Konnex simulation environment.

## Task
Clean-up the guestroom.

## Objective
Enable an autonomous robotic agent to detect,
classify, and organize misplaced objects inside
a guestroom environment.

## Scenario Overview
The robot operates inside a simulated guestroom
containing furniture, personal items, and random clutter.

The agent must:
- Identify misplaced objects
- Detect trash and removable items
- Reposition objects to predefined locations
- Restore room readiness state

## Core Capabilities

### 1. Perception Layer
- Object detection
- Object classification
- Surface recognition
- Spatial mapping

### 2. Planning Layer
- Task decomposition
- Priority ranking (trash > misplaced > alignment)
- Path optimization

### 3. Execution Layer
- Pick-and-place operations
- Surface cleaning interactions
- State validation

## Evaluation Metrics
- Task completion accuracy
- Object classification precision
- Cleanup efficiency (time)
- Final room state validation

## Environment
Konnex AI Miner Testnet – Simulation Layer
