# Branching Version History: Design Proposal

## Current implementation

Version history is implemented in `common/TuxGuitar-lib` by `TGSongVersionStore`
and `TGSongVersion`. It is a plain Java file store shared by desktop code. For a
song such as `song.tg`, the store uses the hidden sibling directory
`.song.tg.versions/`, containing numbered full-file snapshots (`0001.tg`,
`0002.tg`, ...) and `manifest.properties`.

The manifest currently records `currentVersion`, the next number to allocate,
and `v.N` timestamp properties. Snapshot files are the source of readable
history entries; a missing or corrupt manifest can be reconstructed from their
file names and modification times. IDs are allocated above both the manifest's
counter and the highest snapshot number. Timestamps are UTC strings in
`yyyy-MM-dd'T'HH:mm:ss` format.

`TGWriteFileAction` snapshots the on-disk song immediately before a native-format
save truncates it. The first save has no old file to snapshot. Restore is called
by `TGVersionHistoryDialog`: the store first snapshots the current file, then
copies the requested old snapshot over it. The dialog presents versions in
descending numeric order in a two-column table. The menu action only offers the
dialog for a local file with at least one snapshot. Thus this is currently a
linear sequence of prior disk states, and the current live file is not itself
assigned a version ID.

The history is associated with the song by its local file path and basename,
through the adjacent sidecar directory. It is not stored in the song document,
and the application-wide `TGFileHistory` is a separate recent-file list.

Existing automated coverage is in
`common/TuxGuitar-lib/src/test/java/app/tuxguitar/io/history/TestTGSongVersionStore.java`.
It covers numbering, snapshots, restore preservation, manifest recovery, and
corrupt/missing snapshot cases.

## Proposed model

Keep full-file snapshots and the existing sidecar location. Extend each
version record to contain:

| Field | Meaning |
| --- | --- |
| `id` | Positive, history-local integer; never reused and allocated above every existing ID. |
| `parentId` | Optional ID of the version from which this version was saved. Missing only for a root. |
| `timestamp` | UTC creation time, retaining the existing timestamp representation. |
| `snapshot` | Existing numbered full-file snapshot for the version's complete song content. |

Each history is a DAG with at most one parent per version. Parent references
must name a version in the same sidecar. A root has no parent. Records and
snapshot contents are immutable after creation; restoring changes the working
pointer, not any existing record. Integer IDs remain monotonic even when a new
save branches from an older version.

Persist history-level metadata in `manifest.properties`, preserving the
existing `v.N` timestamp keys and `currentVersion` key for backwards
compatibility. Add `v.N.parent` for a parent ID (omit for roots) and `head` for
the working version ID. `currentVersion` remains the next ID to allocate, not
the working version. The manifest stays the index; numbered snapshot filenames
stay unchanged. Continue to recover readable legacy entries from snapshot files
when metadata is absent or damaged. Validate references when loading; malformed
parent/head metadata should be repaired or safely ignored without making
existing snapshots inaccessible.

`head` always identifies the saved version from which a subsequent save
derives. The live document can have unsaved edits; those are not a history node
until saved or preserved as part of a restore operation. A first successful
save establishes a root for a history that does not yet have one. A normal
successful save records the resulting saved content as a new immutable child of
`head`, then advances `head` to it. If no head exists, the first version is a
root. No-op save behavior should continue to follow the existing application's
save behavior; phase 3 must decide whether to compare snapshot bytes before
creating a duplicate node.

When restoring a selected version, preserve the current on-disk content first
as a new node whose parent is the current `head` (if one exists), then replace
the live file with the selected snapshot and set `head` to the selected ID.
This keeps the overwritten state reachable and ensures later saves descend
from the restored version. Restoring the current head follows the same
preservation rule if the existing behavior requires a pre-restore snapshot.

## Save and restore flow

1. For native saves, if the history has no head yet, migrate the existing live
   file before it can be overwritten so that the pre-save state is retained.
   Then write the save and commit a snapshot of the resulting song together
   with its metadata. A storage error must prevent advancing `head`; preserve
   the current pre-overwrite failure safety, either by staging the new output
   before replacing the song or by retaining a rollback copy until the new
   snapshot and manifest are committed.
2. Allocate `id = max(currentVersion, highestExistingId + 1)`, store the
   resulting saved file as the immutable snapshot, set its parent to `head`,
   advance `head` to `id`, and set `currentVersion = id + 1`.
3. For restore, verify the target snapshot exists; snapshot the current live
   file as a new child of the old head; replace the live file from the target;
   then set `head` to the target. Keep all nodes and IDs.
4. Keep the editor's current reload and unsaved-change confirmation behavior.
   The existing save action's snapshot-before-truncate sequence will need to
   change carefully: its safety purpose must remain while successful saves
   record the resulting saved content as the version node.

## Migration of existing histories

Treat a legacy history as a single linear chain, ordered by ascending snapshot
ID. Preserve every existing snapshot and ID, set the first available snapshot's
parent to none, and each later snapshot's parent to the preceding snapshot ID.
Do not renumber or rewrite snapshot content.

The legacy live song is newer than all saved snapshot files but has no ID. On
the first history mutation, add its content as a new terminal child of the
highest existing snapshot (or as a root when there are no snapshots), using an
ID at least `max(currentVersion, highestExistingId + 1)`. Use the file
modification time when usable, otherwise the current UTC time. Set `head` to
that node and advance the allocator. This makes the existing current state
available as an immutable version while retaining every previous ID. Migration
should be idempotent: publish the upgraded manifest atomically, and do not add
another terminal snapshot once a valid `head` exists.

If snapshot IDs contain gaps, link existing snapshots in numeric order and
leave the IDs unchanged. Missing snapshot files do not become nodes. If the
manifest is missing/corrupt, derive the legacy chain from snapshot files, then
perform the same current-file migration. If a manifest contains newer IDs than
the files, retain the allocator floor so those IDs are not reused.

## History browser direction

Retain `TGVersionHistoryDialog` as the entry point and action/controller wiring.
Replace or augment its version table with a graph pane plus a details/list
area. The shared UI toolkit already provides `UICanvas`, `UIPaintListener`,
`UIPaintEvent`, and `UIPainter` (`common/TuxGuitar-lib`), and the chord editor
and chord list dialogs demonstrate drawing paths and handling pointer input.
Use those toolkit abstractions so the browser is not tied to SWT, JavaFX, or Qt.

Keep graph preparation independent of storage: pass a list of version IDs,
parent IDs, timestamps, and head ID into a small layout/model component. Lay out
nodes in stable topological order (ID as a tie breaker), draw parent-child
connectors before nodes, and visually mark the working version. Selecting a
node should update the selected-version details and enable the existing restore
action. For large histories, use the toolkit's scrollable canvas support and
avoid rebuilding layout for every paint event. Exact layout and interaction
details can be finalized during phase 4.

## Decisions required at the phase 1 review gate

1. Approve the manifest additions and the rule that migration creates a
   version node for the current live file while preserving all existing IDs.
2. Approve interpreting each restore-preservation snapshot as a child of the
   pre-restore head, then moving `head` to the selected version.
3. Confirm that version IDs are local to each song history and that native
   saves continue to create history while exports in other formats do not.

No implementation changes are included in this phase.
