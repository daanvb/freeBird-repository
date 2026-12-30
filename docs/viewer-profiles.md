# Viewer profiles — 1.8.117

Profiles are optional. Devices can be updated separately, but older clients
retain their shared Stremio behaviour and do not understand viewer isolation.
Changes on older clients may not appear in viewer profiles. For consistent
watch/list state across devices, update each device before using profiles on it.

## Setup

Open Settings > Account & Stremio > Viewer profiles. Enable profiles to retain
your current data as Main, then rename it if desired. Add a profile to start with
an empty library. Selecting a profile offers Switch, Rename and Delete.

The picker blocks switching during playback/native startup and while an outgoing
progress checkpoint is pending. After a switch the app rebuilds Home, with no
old collection or search navigation restored. Each device remembers its own
selection. The settings row displays the current name.

Continue Watching, episode watched bits, resume points, history, favourites,
Watch Later, saved collections, recommendations and upcoming/reminder rows are
separate. Recent searches and remembered successful sources are local to each
viewer. API keys, addon/provider configuration, subtitle/output/remote settings,
device setup and metadata/format caches remain shared.

## Data ownership and migration

IDs are immutable UUIDs, except the initial `main` ID. Renaming changes only the
display name. There can be up to twelve live profiles. Deleting the selected
profile chooses a surviving profile; deleting the last profile is refused.
Deletion is a permanent tombstone for that ID. Re-adding a person creates a new
ID. Local data and migration originals are retained, not recursively removed.

The original account/library file is retained. Main's library and selected small
side stores are copied to a separate viewer directory; SQLite backup includes
committed WAL data and closes both connections. The registry is committed after
the copy. An interrupted first activation retries the copy from the originals.

Viewer libraries live under `viewers/<local-account-hash>/<viewer-id>/`. The
library wrapper reads shared credentials/configuration but writes viewer progress
and membership only to that viewer's store. Explicit account actions still use
the existing compare-and-set account store. Viewer library writes merge per
title and retain newer timestamps, preserving independent title updates.

Playback payloads capture the viewer ID. Delayed playback events and outbox
workers stay bound to that ID. The service drains queues for inactive live
viewers as well as the selected viewer. A pre-profile event belongs to Main if
profiles were enabled before its final callback was saved.

## Private sync

Use the existing private GitHub saved-list sync option and token. No additional
API key is required. The roster is `viewers.json`; each viewer's data is a bounded
compressed `viewers/<id>.json.gz`. This uses the existing private sync repository.
Credentials, provider configuration and playable URLs are excluded. Library
artwork URLs are excluded; the normal metadata/artwork pipeline supplies them.
Saved collection cards retain only their existing public-artwork allowlist.

Sync runs in a worker about every minute while native playback/startup is idle.
A profile switch requests the next idle sync immediately, with the selected
viewer first. A malformed individual viewer file does not block the other
viewers, and inactive viewers retain their own queued playback updates.
It checks repository privacy, uses SHA conditional writes, merges competing
updates, verifies uploads, and re-merges newer local actions after network I/O.
It checks account ownership and profile deletion before committing. The current
viewer is local and is never exported. Different Stremio login tokens on devices
do not create separate remote viewers: the private repository is the sync scope.

Once viewer mode is active, the older shared saved-list/Home sync jobs are
disabled and S4K watch/list mutations do not write to Stremio. Other Stremio
applications do not acquire these profiles. With sync off or unavailable, local
profiles continue to work and unsynced data is retained. These are convenience
profiles, not access-control or parental-control boundaries.

Each device compares a title with its last synced snapshot. If only one side
changed, that version wins regardless of clock skew. Timestamp-only
and default-field differences, compatible forward checkpoints, independent
list/history edits and proven playback completions reconcile automatically.
Overlapping watch counters use their maximum rather than adding sessions.
A durable upload journal identifies exactly confirmed local writes after
lost responses or restarts.

Genuine competing changes, such as ambiguous episode transitions or intentional
resets, retain the local and synced versions in a conflict journal. Settings >
Account & Stremio > Viewer profiles offers Review sync conflicts. An explicit
choice syncs with a bounded fingerprint of the exact reviewed versions, so
another updated device with the same conflict can accept it automatically.
A fresh local edit or independent review remains protected. Older app versions
can still read the viewer file, but may omit the optional choice markers when
writing; update all devices to benefit from shared review decisions.

Queued playback checkpoints use the same reconciliation and remain durable
until saved or journaled. Daily diagnostics include bounded, allowlisted
viewer-sync events without title or viewer identifiers. Different viewers can
always hold different play times for the same title.
The device clocks should still be kept reasonably accurate for display times
and other local features. Concurrent deletion of every remaining profile on
different offline devices fails closed; create a new profile to restore a live
roster.

## Validation and device acceptance

Focused tests cover legacy migration, SQLite handle cleanup, separate libraries
and side stores, delayed/outbox writes, manual watched flags, concurrent title
updates, deletion tombstones, different client login tokens, a 5,000-title
compressed payload, invalid/oversized data, account switches during sync,
retry/idempotence and the picker controls. Full regression and package checks
must pass before publication.

After publication test on two devices: rename Main, create a second profile,
save different titles and partial episodes in each, switch back and forth, then
confirm the same viewer on the other device receives the right data. Each device
must retain its own selected viewer. Rename and delete a spare profile while the
other device is offline, then reconnect and confirm it does not reappear.
