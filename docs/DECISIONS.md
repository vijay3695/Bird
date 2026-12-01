# Architecture Decision Log

Record decisions that affect implementation. Change a decision only with an explicit rationale and update affected documents.

## Accepted

### ADR-001: Flutter application
Status: Accepted. Use Flutter and Dart for Android-first development with a shared future iOS codebase.

### ADR-002: No game engine
Status: Accepted. Do not use Unity, Godot, Three.js, Flame or another game engine. Build rendering/animation with Flutter APIs.

### ADR-003: Custom Canvas renderer
Status: Accepted. Use CustomPainter/Canvas for gameplay; ordinary Flutter widgets for menus and controls.

### ADR-004: Layered 2.5D bird art
Status: Accepted. Compose birds from independently transformed transparent image layers. Side view creates depth through shading, overlap and layered scenery.

### ADR-005: Side-view portrait gameplay
Status: Accepted. Fixed side-view presentation and portrait orientation.

### ADR-006: Puzzle/animation separation
Status: Accepted. Pure Dart puzzle logic is authoritative. Animation receives domain events and never decides validity, clearing or victory.

### ADR-007: Constructive solvability
Status: Accepted. Generate by reversing valid operations and replay the known solution through production rules. Independent solver is an additional audit.

### ADR-008: Offline-first
Status: Accepted. Gameplay, generation and progression require no network or backend.

## Open decisions

- **OPEN-001 Flutter version:** choose and pin an exact stable version at Phase 0.
- **OPEN-002 Android SDK targets:** select against current Flutter/Android requirements and intended device support.
- **OPEN-003 Application ID:** choose stable reverse-domain ID before distributable builds.
- **OPEN-004 Repository license:** not selected. Owner must decide before public source distribution. Do not assume MIT or add a license automatically.
- **OPEN-005 Asset license policy:** define approved source/commission/AI-art policy and retain provenance.
- **OPEN-006 Final art palette/species:** initial identities are blue, red and brown; final look needs approved concepts.
- **OPEN-007 Hint feature:** decide whether it belongs in first playable prototype.
- **OPEN-008 Release signing:** Android signing later; iOS requires Apple credentials and provisioning.

## Change process
Give each new decision an ADR number, record context/options/chosen option/reason, update affected docs and note migration consequences.
