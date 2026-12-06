# Branching Version History: Implementation Plan

## Objective

Extend TuxGuitar's existing document versioning system to support branching history.

The goal is a lightweight, local version-control system with:

- Immutable document snapshots.
- Ancestry tracking between versions.
- Non-destructive branching when restoring older versions.
- Monotonically increasing version IDs.
- A graphical history browser similar to `gitk`.

This is not intended to implement Git. Initially, there will be no named branches, merge commits, or merge operations.

## Existing functionality

TuxGuitar already supports:
- Creating versions when saving.
- Restoring previous versions.
- Creating a version of the current document before overwriting it during a restore, so that the overwritten state is preserved.

Preserve this functionality. Do not unnecessarily redesign or replace the existing versioning mechanism.

## Phase 1: Investigation and architecture

**Goal:** Understand the existing implementation and establish a design for branching.

Tasks:
1. Identify the versioning implementation, storage format, and relevant classes.
2. Trace save, restore, and version enumeration operations.
3. Understand how document identities and version histories are associated.
4. Identify how the current implementation handles version numbering and timestamps.
5. Determine how existing linear histories can be represented in the new model.
6. Identify existing TuxGuitar UI components and drawing facilities suitable for a history graph.

Produce a design proposal named VERSIONING_DESIGN.md, covering:
- Version data model.
- Parent-child relationships.
- Working-version (HEAD) tracking.
- Persistence changes.
- Existing history migration.
- Proposed history browser architecture.

Do not modify code in this phase.

**Review gate:** Approve the data model and migration strategy before implementation.

## Phase 2: Branch-aware version storage

**Goal:** Introduce ancestry tracking without changing the user-facing interface.

Tasks:
1. Add a parent-version reference to each version.
2. Preserve monotonically increasing version IDs.
3. Ensure version records remain immutable.
4. Introduce an explicit working-version reference for each document history.
5. Update persistence to store ancestry and working-version information.
6. Ensure existing linear histories are migrated appropriately.
7. Preserve compatibility with existing version data.

The fundamental model should be a directed acyclic graph (DAG) in which each version has at most one parent.

A root version has no parent.

Example:

    v1 -- v2 -- v3 -- v4

The working-version reference identifies the version from which the next save will derive.

**Tests:**
- Parent-child relationships persist correctly.
- Version IDs remain unique and monotonically increasing.
- Root versions are handled correctly.
- Existing linear histories migrate without losing data.
- Reloading a document preserves its working-version reference.

**Review gate:** Verify persistence and migration before proceeding.

## Phase 3: Branch-aware save and restore

**Goal:** Make the existing versioning operations branch-aware.

Tasks:

1. Saving creates a new version whose parent is the current working version.
2. The working-version reference advances to the new version.
3. Restoring an older version updates the working-version reference to the restored version.
4. Preserve the existing behavior of creating a version for the document state being overwritten during restore.
5. Subsequent saves after restoring create descendants of the restored version.
6. Never delete or rewrite versions that are no longer on the active ancestry path.

Example:

Before restore:

    v1 -- v2 -- v3 -- v4

Restore v2, then save twice:

    v1 -- v2 -- v3 -- v4
          \
           v5 -- v6

The original v3 and v4 remain accessible.

**Tests:**
- Normal sequential saves.
- Restoring the latest version.
- Restoring an older version.
- Saving after restoring.
- Multiple independent branches.
- Switching repeatedly between branches.
- Restoring while the document has unsaved modifications.
- Saving without meaningful changes, according to existing duplicate-snapshot behavior.

**Review gate:** Verify all branching and restore semantics before UI work.

## Phase 4: Version history graph

**Goal:** Provide a graphical representation of version ancestry.

Implement a history browser using existing TuxGuitar UI conventions.

Requirements:
- Display all versions belonging to the current document.
- Draw connecting lines between parents and children.
- Make branching visually apparent.
- Display version IDs and timestamps.
- Clearly identify the current working version.
- Allow selecting a version.
- Allow restoring a selected version.

The graph should communicate ancestry rather than merely sorting versions chronologically.

A simple layout is sufficient. Do not introduce a heavyweight graph library.

Keep graph construction and layout logic independent of the version storage implementation wherever practical.

**Tests:**
- Linear histories render correctly.
- Histories with multiple branches render correctly.
- Version ordering is stable and understandable.
- The working-version indicator is correct.
- Restoring through the UI updates the graph appropriately.
- Large histories remain usable.

**Review gate:** Review usability and graph correctness.

## Phase 5: Integration and hardening

**Goal:** Ensure the complete feature is reliable.

Tasks:
1. Review persistence failure handling.
2. Ensure interrupted operations cannot leave inconsistent history.
3. Verify migration behavior on representative existing histories.
4. Verify document save/load and version history interactions.
5. Check that switching documents does not mix histories.
6. Review performance with larger histories.
7. Remove obsolete code paths only when safe and necessary.
8. Document the version storage format and relevant invariants.

**Final acceptance criteria:**
- Existing users retain their version histories.
- Version IDs are monotonically increasing.
- Every non-root version has a valid parent.
- Parent relationships never form cycles.
- Restoring never destroys historical versions.
- Saving after restoring creates a new branch.
- The graph accurately represents the underlying history.
- The working-version reference survives application restarts.

## Agent execution instructions

Work through these phases in order.

At the beginning of each phase:
- Inspect the current implementation and relevant tests.
- Treat VERSIONING_DESIGN.md as the architectural reference for subsequent phases. If implementation reveals that the design needs to change, update the document and explain the reason for the change before proceeding.
- Identify the exact changes needed.
- Explain any assumptions or design decisions.

At the end of each phase:
- Summarize implemented changes.
- List modified files.
- Report tests executed and their results.
- Identify outstanding issues.

Stop at each review gate and wait for approval before proceeding to the next phase.

Do not implement future phases prematurely.

Avoid unrelated refactoring and preserve existing functionality throughout.
