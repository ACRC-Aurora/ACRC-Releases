# ACRC Architecture

ACRC follows a modular, local-first architectural direction.

The objective is to integrate independently governed systems without
creating a single point of operational failure.

## System Domains

### Aurora
Experimental cognitive architecture investigating conversation,
continuity, supervised memory, learning and environmental interaction.

Inference backends are designed to be replaceable without owning
Aurora's persistent identity or memory.

### Mission Control
A unified interface for accessing and observing ACRC systems.
Mission Control is not intended to own every subsystem.

### INIGMA
Hardware and operational telemetry, including resource consumption
and observation freshness.

### ADIS
An engineering laboratory focused on controlled development,
source inspection, verification, experimentation and recovery.

### Habitat
A persistent digital environment for exploration, interaction
and environmental cause and effect.

### Observatory
Research observation, experimental evidence and evaluation.
Observation failure must be distinguishable from subsystem failure.

## Architectural Principles

- Explicit ownership of persistent state.
- Bounded communication between domains.
- Replaceable inference and infrastructure.
- Independent failure containment and recovery.
- Minimal disclosure of private information.
- Evidence-based operational reporting.

These principles guide development. Their complete implementation
and verification remain ongoing.