# Airgap Notebooks: Development Plan

An extension for the reMarkable Paper Pro that lets the user create notebooks
that are never synced to the reMarkable cloud or to any other service. These
notebooks get their own "airgapped" icon in the main library UI.

Status: planning. Nothing in this document has been verified on a device yet.
Each assumption is marked **[verify]**, and Milestone 0 exists to settle those
assumptions before any feature code is written.

---

## 1. Goals and non-goals

### Goals

1. **Create airgapped notebooks.** The user can create a new notebook from the
   standard library UI and mark it as airgapped when it is created.
2. **Never leave the device.** No content, thumbnail, metadata, name, or UUID
   of an airgapped notebook ever reaches reMarkable's cloud or any other remote
   service. This includes the first sync after creation, a reboot without
   XOVI, power loss, and an OS update.
3. **Visible status.** In grid view, list view, search results, and the
   notebook's own title bar, an airgapped notebook shows a distinct icon in
   place of the normal notebook and sync-status icons.
4. **Fail closed.** If any component is missing, outdated, or can't verify its
   environment, airgapped notebooks become *invisible*, not *exposed*. They
   are never handed to an unprotected xochitl.
5. **Normal notebooks keep working.** Sync of every other document is
   unaffected.
6. **Strict mode (v1).** While an airgapped notebook is open, Wi-Fi is off.
   It's a setting, on by default (§4.7).

### Non-goals for v1

- Converting an existing synced notebook to airgapped in place. It is already
  in the cloud, so the guarantee can't be met. v1 offers "Make an airgapped
  copy" with an explicit warning instead (Milestone 4).
- Protection against someone with root/SSH access or physical possession of
  the device. Other on-device apps, such as Chromium and PaperTerm, can read
  any file as root.
- Encrypting notebooks at rest beyond the Paper Pro's own `/home`
  encryption. This could be a later addition; see §9.
- A true radio-level air gap at all times. Outside strict mode the device
  stays online; "airgapped" here means "excluded from every cloud path".

---

## 2. Starting point: your device

| Component | Role in this project |
|---|---|
| XOVI bundle v19-23052026 (`/home/root/xovi`) | Loads our native extension into xochitl via `LD_PRELOAD`. Not persistent across reboots. That's a useful safety property (see §4.3). |
| qt-resource-rebuilder + hashtab | Applies our `.qmd` QML patches: the new-notebook menu entry, icons, and hidden share/export actions. The hashtab must be rebuilt after every OS update (`xovi/rebuild_hashtable`). |
| xovi-message-broker | Carries messages between QML and our native extension (registry lookups, "arm airgap creation", status). |
| AppLoad v0.6.0 | Hosts the "Airgap" manager app (status, list, backup, verify). |
| xovi-tripletap v1.1.1 | Starts XOVI after boot. The plan relies on "XOVI not started" being a safe state. |
| PaperTerm 0.1.0 | Runs the `airgapctl` CLI on the device during development and for power users. |
| Vellum (`/home/root/.vellum`) | Distribution channel for the finished extension and its dependencies. |
| Store 0.1.1, Chromium 0.5.0 + engine | Not used, but Chromium runs as root and can read the vault. It's listed in the threat model. |

**Firmware pinning:** QML patches and any hooks are tied to the exact xochitl
build. Record `cat /etc/version` and `sha256sum /usr/bin/xochitl` at the start
of Milestone 0. Your Chromium `libquill.so` patch targets 3.29 **[verify]**.
Every release of this extension carries an allowlist of xochitl hashes it
supports.

---

## 3. Leak surface

The design has to cover every path by which a notebook can leave the device,
not only sync:

| # | Path | Handling |
|---|---|---|
| L1 | Cloud sync (sync15 / sync v3–v4 protocol) | Core problem. Sync exclusion plus a network tripwire (§4). |
| L2 | Vanilla xochitl at boot (XOVI not yet started) syncs everything in its data directory | At-rest vault outside xochitl's directory (§4.3). |
| L3 | OS update reboots into a new rootfs without our hooks | Same as L2, and the version allowlist keeps us inert on unknown builds. |
| L4 | Share / export / send by email / Google Drive / Dropbox / OneDrive integrations | **Decision:** local USB export stays available. Cloud-backed actions (email, integrations, anything that uploads) are hidden by a QML patch, and the tripwire backs this up. |
| L5 | Handwriting-to-text conversion and other cloud-backed features (including any AI features in the current firmware) | QML patch hides or disables them; tripwire **[verify which endpoints are used]**. |
| L6 | Screen Share to the desktop app | Optional: block or warn while an airgapped doc is open. |
| L7 | "Duplicate" creates a new UUID that would sync | The duplicate inherits airgapped status via the creation hook, or the action is hidden. |
| L8 | Copy/paste or move pages into a synced notebook | User intent. Show a one-time warning; don't block. |
| L9 | USB web interface (`10.11.99.1`) | Local only. **Decision:** airgapped docs stay visible and downloadable there, like any other notebook. |
| L10 | Crash reports / log upload to reMarkable support | **[verify]** whether xochitl uploads crash dumps or logs that may contain names or page data. Document the residual risk or block the endpoint. |

---

## 4. Architecture

```
                      ┌─────────────────────────── xochitl process (XOVI-loaded) ──────────────────────────┐
                      │                                                                                     │
  QML (patched via    │  library delegates ─┐      new-notebook menu ─┐     share/export menus             │
  qt-resource-        │  airgap icon/badge  │      "New airgapped"    │     hidden for airgapped           │
  rebuilder .qmd)     │                     ▼                         ▼                                    │
                      │            xovi-message-broker  ◄──────────────►  airgap-core.so (XOVI extension)   │
                      │                                                    ├─ registry (UUID set)           │
                      │                                                    ├─ storage redirect (vault view) │
                      │  xochitl file I/O  ───────────────────────────────►├─ sync exclusion (S1 or S2)     │
                      │  xochitl network   ───────────────────────────────►└─ tripwire (fail-closed)        │
                      └─────────────────────────────────────────────────────────────────────────────────────┘
       disk:  /home/root/.local/share/remarkable/xochitl/   ← normal docs only (what vanilla xochitl sees)
              /home/root/.local/share/airgap/vault/         ← airgapped docs at rest
              /home/root/.local/share/airgap/registry.json  ← UUIDs + creation info
```

### 4.1 Components

1. **`airgap-core.so`**: native XOVI extension in C, cross-compiled for
   aarch64. It does four jobs:
   - **Registry**: the set of airgapped UUIDs, persisted in
     `/home/root/.local/share/airgap/registry.json` (written atomically and
     fsynced).
   - **Storage redirect**: an in-process view that makes vault files appear
     inside xochitl's data directory (§4.3).
   - **Sync exclusion**: keeps airgapped UUIDs out of the sync engine's view
     (§4.4).
   - **Tripwire**: inspects every outbound request xochitl makes. Any request
     that references an airgapped UUID, a hash of an airgapped file, or a
     doc index containing one is aborted (§4.5).
2. **`airgap.qmd`**: qt-resource-rebuilder patches for the UI (§5).
3. **Icon assets**: SVGs loaded from
   `/home/root/xovi/exthome/airgap/icons/` by `file://` URL. This avoids
   needing to add files to Qt's resource tree; if qt-resource-rebuilder's
   add-file support turns out to be reliable, bundling them is an option.
4. **Airgap manager**: an AppLoad app showing guard status, the airgapped
   notebook list, tripwire log, backup/restore, and "verify against cloud".
5. **`airgapctl`**: a CLI for PaperTerm/SSH: `status`, `list`, `verify`,
   `backup`, `restore`, `release <uuid>` (un-airgap, with confirmation).
6. **Vellum package**: installs all of the above and depends on xovi,
   qt-resource-rebuilder, xovi-message-broker, and appload.

### 4.2 Registry and identity

- The UUID is the identity. The registry stores
  `{uuid, created, visibleName (local only), sourceUuid?}`.
- No marker is written into the doc's `.metadata` or `.content`. Those files
  are xochitl's, and a marker would be useless anyway if they synced.
- The registry lives outside xochitl's data directory, so it can't be synced.

### 4.3 At-rest isolation: the vault

**Problem:** XOVI is started by triple-tap *after* boot. On every boot, after
power loss, and after every OS update, a vanilla xochitl starts first and
syncs whatever sits in its data directory. If airgapped files ever live there,
they leak on the next vanilla boot.

**Design:** airgapped files *physically* live only in
`/home/root/.local/share/airgap/vault/`. `airgap-core.so` hooks xochitl's file
I/O and redirects any path of the form `…/xochitl/<airgapped-uuid>*` into the
vault. It also merges vault entries into directory listings of the xochitl
directory.

- Vanilla xochitl never sees the vault, so there's nothing for it to sync.
- If the extension refuses to load (unknown firmware, corrupt registry), the
  notebooks just aren't shown. This is the fail-closed behaviour from §1.
- Hook surface **[verify in M0 with strace]**: `open/openat/open64`,
  `stat/lstat/fstatat/statx`, `opendir/readdir/readdir64` (or `getdents64`),
  `rename/renameat2`, `unlink/unlinkat`, `mkdir/mkdirat`, `rmdir`,
  `access/faccessat`, and `realpath`. Qt usually saves through `QSaveFile`
  (write temp file, then rename), so rename has to be handled *across* the
  boundary. A temp file for an airgapped UUID must be created in the vault so
  the rename stays on one side.
- Newly created UUIDs are routed to the vault only after the creation flow has
  armed them (§4.6), so they're redirected from the first byte.

**Fallback if libc-level redirection proves unworkable:** keep the files in
xochitl's directory and add a systemd drop-in for `xochitl.service` with an
`ExecStartPre` that evacuates airgapped files into the vault whenever XOVI
isn't in the environment. This is weaker: the drop-in lives on the system
partition and is wiped by OS updates, which reopens L3. Use it only as a
documented degraded mode.

### 4.4 Sync exclusion: the decision point of Milestone 0

Because the redirect makes airgapped docs visible to the whole xochitl
process, the sync engine sees them too. Something must keep them out of sync
without breaking it. These are the candidates, in order of preference:

**S1: Filter the sync engine's local view (preferred).**
Find where the sync engine gathers the local document set and filter out
airgapped UUIDs there. The engine then computes its root hash and doc index
without them. Server and client stay consistent, and nothing ever tries to
upload them.
- Discovery methods: introspect `QMetaObject` on sync-related QObjects at
  runtime (xochitl is stripped, but Qt meta-objects survive); strace/ltrace
  the sync thread; Ghidra on `/usr/bin/xochitl` (Qt string references to
  `sync`, `root`, `.metadata`, and so on).
- Key question: does sync read docs from the same in-memory model as the
  library UI, or scan disk separately, or keep its own local tree/state file
  **[verify]**? If it scans disk on its own thread, a thread-aware variant of
  the §4.3 redirect could hide vault entries from that thread only.

**S2: Protocol shim (fallback).**
Hook Qt Network inside the process (`QNetworkAccessManager` request methods
are exported from `libQt6Network`, so no TLS MITM is needed) and rewrite sync
traffic in both directions:
- Outbound: drop blob uploads for airgapped files, remove airgapped entries
  from the root doc index, and recompute the index hash and the root pointer.
- Inbound: re-insert airgapped entries into the server's index before xochitl
  sees it, and map server root hashes back to local ones.
- If this is done wrong, xochitl may decide the doc was "deleted remotely" and
  delete it locally, so it needs heavy testing (see §8 for doing this safely
  on your main account). It's
  also tied to protocol details that reMarkable changes (v3 → v4 and so on).

**S3: Degraded mode (last resort).**
The tripwire alone, plus pausing cloud sync automatically while any airgapped
doc exists. Safe but costly: no sync at all. The user opts in explicitly.

**Gate:** at the end of Milestone 0, pick S1 or S2 based on evidence. If
neither is feasible within about 2 weeks of effort, ship S3 and say so
clearly.

### 4.5 Tripwire (always on, independent of S1/S2)

A second, independent line of defence. It catches bugs in the sync exclusion
and cloud features we didn't know about.

- Hook Qt Network request creation (exact symbols **[verify]**: the
  `QNetworkAccessManager::createRequest` virtual, or the public
  `put/post/sendCustomRequest` overloads), plus `connect()` on raw sockets as a
  coarse backstop.
- Before any request leaves, check the URL, headers (for example a filename
  header naming `<uuid>.<ext>` **[verify]**), and body against:
  - airgapped UUIDs,
  - SHA-256 hashes of every airgapped file (cached, updated on write), and
  - doc-index bodies that list an airgapped UUID.
- On a match: abort the request with a network error and log a
  `BLOCKED` event (time, host, path, matched UUID). Count blocks, and show a
  notice in the manager app and a toast via QML.
- **Fail closed:** if the tripwire can't inspect a body (streamed
  `QIODevice`, compressed), it buffers the body. If buffering fails, it blocks.
- Debug builds have an "audit" mode that logs and doesn't block. Because
  development runs on your main account (§8), audit mode is used only with
  dummy-content notebooks, and never with S2's rewriting turned on.

### 4.6 Creation flow (no leak window)

1. The user picks **New airgapped notebook** (§5).
2. QML sends `arm_create` through the broker. `airgap-core` enters the armed
   state with a 10-second timeout.
3. QML calls xochitl's *own* "create notebook" function, the same one the
   normal menu uses. This keeps the file format, templates, and model
   insertion correct.
4. The first new `<uuid>.metadata` created while armed is registered at the
   *open()* syscall. That's before any byte is written, so every file of that
   UUID goes to the vault from the start.
5. The tripwire is already active for that UUID before xochitl can schedule a
   sync.
6. The core sends `created {uuid}` back to QML. The library refreshes, and the
   icon appears.

"Duplicate" of an airgapped doc goes through the same arming, so the copy is
airgapped too (L7).

### 4.7 Strict mode (radio off while an airgapped notebook is open)

- Setting in the manager app: **on by default**.
- On opening an airgapped notebook: remember the current Wi-Fi state, then
  turn Wi-Fi off. Prefer xochitl's own Wi-Fi toggle, driven from QML, so the
  status bar and settings stay consistent. Fall back to `rfkill` or the
  network service if the QML route isn't reachable **[verify which network
  stack the Paper Pro uses]**.
- On closing it: restore Wi-Fi only if it was on before *and* no other
  airgapped notebook is open.
- While it's open: block turning Wi-Fi back on from quick settings, or show
  "Close the airgapped notebook to reconnect". Pick one in M3 depending on
  what the QML allows.
- Crash or power loss while open: Wi-Fi simply stays off, which is the safe
  side. The manager app shows "Wi-Fi was left off by strict mode".
- The tripwire stays active the whole time. Strict mode is an extra layer,
  not a replacement.
- Side effect: normal notebooks don't sync while an airgapped one is open.
  They catch up when it closes.

---

## 5. UI work (qt-resource-rebuilder `.qmd` patches)

Milestone 0 dumps xochitl's QML and maps these targets **[verify each]**:

| Target | Change |
|---|---|
| New-item menu / "Create notebook" dialog | Add **New airgapped notebook**, or an "Airgapped" toggle in the create dialog. The toggle is less intrusive and probably easier to keep working across firmware updates. |
| Library grid delegate (cover thumbnail) | Overlay an airgap badge in a corner of the cover, with high contrast on the Gallery 3 colour display. |
| Library list delegate | Replace the notebook-type icon with the airgap icon. |
| Per-document sync status indicator | Hide "not synced / pending" for airgapped docs and show the airgap icon. Otherwise the doc looks permanently out of sync. |
| Notebook toolbar / title area | Small airgap glyph while the notebook is open. |
| Share / export / email / integrations menus | Local USB export stays. Cloud-backed entries (email, integrations) are hidden or disabled, with the label "Airgapped – cloud sharing disabled". |
| Wi-Fi toggle in quick settings | Strict mode (§4.7): locked or warned while an airgapped notebook is open. |
| Convert handwriting / other cloud features | Hidden or disabled for airgapped docs. |
| Document context menu | Add "Airgap info…", which opens the manager app at that doc. |
| Search results, folder views, Favourites, Tags | Same badge as grid and list views. |

**Icon design:**
- A notebook glyph with a gap: two halves separated by a clear vertical gap,
  or a notebook with a struck-through cloud.
- It must read clearly at the smallest list-view size and in monochrome. Use
  colour only as an accent.
- Deliverables: `airgap-notebook.svg` (list icon), `airgap-badge.svg` (grid
  overlay), `airgap-glyph.svg` (toolbar), with light/dark variants if the UI
  has them.

**QML ↔ core interface (xovi-message-broker messages):**

| Direction | Message | Purpose |
|---|---|---|
| QML → core | `is_airgapped {uuid}` / `list` | Delegates check status. Cache the set in QML; refresh on `changed`. |
| QML → core | `arm_create`, `arm_duplicate {sourceUuid}` | Creation flow (§4.6). |
| core → QML | `created {uuid}`, `changed`, `blocked {uuid, host}` | Refresh and notify. |
| QML → core | `status` | Health: version allowlist hit, hooks installed, tripwire count. |

---

## 6. Milestones

Effort estimates assume one developer working part-time. M0 and M2 carry the
most uncertainty.

### M0: Reconnaissance and go/no-go (3–5 days)

- [ ] **Decision:** development and testing run on your current reMarkable
      account. Safety rules for this are in §8.
- [ ] Record the firmware version and xochitl hash. Take a full backup of
      `/home/root/.local/share/remarkable/xochitl/`.
- [ ] Dump xochitl's QML and locate every target in §5.
- [ ] Use strace/inotifywait while creating, editing, duplicating, deleting,
      and syncing a notebook. Map the file I/O calls (decides the §4.3 hook
      surface) and the order in which files are created (validates §4.6).
- [ ] Write a logging-only XOVI extension that records every Qt Network
      request (method, URL, headers, body size, first bytes). Map the sync
      protocol and every cloud feature endpoint (L1, L4, L5, L10).
- [ ] Find how the sync engine enumerates local docs (S1 feasibility). Check
      for a local sync-state or tree file.
- [ ] Confirm XOVI can hook libc symbols and Qt Network symbols in xochitl,
      including calls from worker threads.
- [ ] Confirm the xovi-message-broker QML API and whether it can carry
      request/response pairs.
- [ ] **Deliverable:** `airgap-notebook/RECON.md` with findings and an S1/S2/S3
      decision.

### M1: Safety foundation (5–8 days)

- [ ] Repository skeleton, cross-compile toolchain (aarch64, matching
      xochitl's glibc), XOVI extension build, and host unit tests.
- [ ] Registry: atomic writes, schema version, corruption handling (fail
      closed: hide everything and alert).
- [ ] Storage redirect (§4.3), including rename-across-boundary and directory
      merge.
- [ ] Tripwire (§4.5) in blocking mode, with logging.
- [ ] Version allowlist: if xochitl's hash isn't listed, the extension stays
      inert and the vault stays hidden.
- [ ] `airgapctl status|list` over SSH.
- **Exit criteria:** a manually registered test doc lives only in the vault,
  shows up in the library under XOVI, disappears under vanilla xochitl, and
  any attempt to sync it is blocked and logged.

### M2: Sync exclusion (5–15 days, depending on the M0 decision)

- [ ] Implement S1, S2, or S3 per the M0 decision.
- [ ] Soak test: 50+ sync cycles with airgapped and normal docs being edited
      at the same time; zero tripwire hits; normal docs sync both ways.
- **Exit criteria:** normal sync is fully functional, and the cloud (checked
  with rmapi) never shows an airgapped UUID or file hash.

### M3: UI (3–5 days)

- [ ] Icons designed and checked on the device at every size.
- [ ] `.qmd` patches for every target in §5.
- [ ] Creation flow (§4.6) and the duplicate flow.
- [ ] Cloud sharing and cloud-feature actions hidden for airgapped docs;
      local USB export still works.
- [ ] Strict mode (§4.7): Wi-Fi off on open, restored on close, quick-settings
      toggle locked or warned.
- **Exit criteria:** a user can create, use, duplicate, move to a folder,
  trash, and restore an airgapped notebook entirely from the stock UI, and the
  icon is correct everywhere.

### M4: Manager app, CLI, backup (3–4 days)

- [ ] AppLoad "Airgap" app: status (hooks OK, firmware supported, tripwire
      count), notebook list, tripwire log, backup/restore.
- [ ] Backup: airgapped notebooks exist *only* on the device, so backup is a
      core feature. Export a tarball to a USB-mounted folder or over SSH; an
      encrypted archive (age) is optional.
- [ ] "Make an airgapped copy" of an existing synced notebook, with a warning
      that the original stays in the cloud.
- [ ] `release <uuid>`: un-airgap. Move the notebook from the vault into
      xochitl's directory and let it sync, after explicit confirmation.
- [ ] `verify`: compare the registry against your account's cloud listing,
      using a read-only listing.
- [ ] Strict-mode setting and "Wi-Fi was left off" notice in the manager app.

### M5: Hardening, packaging, docs (3–5 days)

- [ ] OS update procedure: the extension goes inert on an unknown xochitl
      hash. Document the steps: rebuild hashtab, update the allowlist, re-test.
- [ ] Vellum package plus uninstall script. Uninstalling *never* deletes the
      vault, and it prints where the vault is.
- [ ] Optional: block Screen Share while an airgapped notebook is open (L6).
      With strict mode on, Screen Share is already cut off because Wi-Fi is
      down.
- [ ] User README: threat model, what "airgapped" does and doesn't mean,
      backup reminder.

---

## 7. Repository layout

```
airgap-notebook/
  PLAN.md                 this document
  RECON.md                M0 findings
  core/                   airgap-core.so (C, XOVI extension)
    src/registry.c  redirect.c  sync_filter.c  tripwire.c  broker.c
    xovi/                 XOVI extension descriptor / hook list
  qmd/                    qt-resource-rebuilder patches (airgap.qmd, ...)
  assets/icons/           SVG sources
  app/                    AppLoad manager app (manifest + QML)
  cli/                    airgapctl
  packaging/vellum/       package recipe, install/uninstall hooks
  tests/
    host/                 unit tests: path redirection, registry, index parsing, tripwire matcher
    device/               SSH-driven scripts: create/sync/reboot/verify scenarios
```

---

## 8. Test plan

**Host unit tests (CI, x86):**
- Path classification and redirection, including rename across the
  boundary, temp files, and `..`/symlink edge cases.
- Registry: corruption and concurrent writes.
- Tripwire matcher, using captured (sanitised) sync request fixtures from M0.

**Testing on your main account (decision 4).** A bug during development could
upload a test notebook or disturb your real sync state, so:

- Before M0, and before each milestone, take a full copy of
  `/home/root/.local/share/remarkable/xochitl/` off the device.
- Every development airgapped notebook holds dummy content only (for example
  "AIRGAP-TEST-<n>" on each page). Real private notes go into airgapped
  notebooks only after M2's soak test passes.
- If a test notebook ever shows up in the cloud, delete it there and log the
  cause as a failed test. That's the worst case with dummy content.
- S2 (protocol rewriting), if chosen, is the one exception: it can corrupt the
  sync tree or delete local docs. Run its first trials with Wi-Fi only
  briefly on, a fresh backup, and a way to roll back (restore the backup and
  re-sync). If that's not acceptable when we get there, a throwaway account
  can be added just for S2.

**On-device scenarios:**

| # | Scenario | Pass condition |
|---|---|---|
| T1 | Create an airgapped notebook, write 5 pages, sync | Not in the cloud listing; normal docs synced; 0 tripwire hits |
| T2 | Reboot *without* starting XOVI, let vanilla xochitl sync | Airgapped notebook absent from the library *and* from the cloud |
| T3 | Pull power mid-edit, boot vanilla | Same as T2; no partial files in xochitl's directory |
| T4 | Simulated unknown firmware (hash not allowlisted) | Extension inert, notebook hidden, nothing in the cloud |
| T5 | Duplicate the airgapped notebook | Copy is airgapped and badged |
| T6 | Try email/integrations/convert on an airgapped notebook | Cloud actions unavailable; local USB export works; tripwire log empty |
| T6b | Open airgapped notebook with Wi-Fi on, then close it | Wi-Fi off while open, back on after close; quick-settings toggle locked or warned |
| T6c | Kill xochitl while an airgapped notebook is open | Wi-Fi stays off; manager app reports it |
| T7 | Deliberately break the sync filter (debug flag) | Tripwire blocks; cloud stays clean |
| T8 | Move to folder → trash → restore → empty trash | Status preserved; empty trash removes vault files |
| T9 | Backup → wipe vault → restore | Byte-identical notebook |
| T10 | Long soak (S1/S2): 50+ syncs with concurrent edits | No tripwire hits; no local deletions; no sync loops |

**Leak verification oracle:** after each scenario, list the account's cloud
documents (rmapi) and search the server side for the airgapped
UUID *and* for the SHA-256 of each of its files. Any hit fails the test.

---

## 9. Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Sync engine can't be filtered cleanly (S1 fails) | Medium | High | S2 shim; S3 degraded mode; tripwire always on |
| S2 rewrite confuses xochitl and causes local deletion | Medium | **Critical: data loss** (main account in use) | Backups before every trial; dummy-content notebooks only; brief Wi-Fi windows; detect "remote deletion" of airgapped UUIDs and veto it; option to add a throwaway account just for S2 |
| Strict mode leaves Wi-Fi off unexpectedly | Medium | Low | Manager-app notice; restore logic tracks the previous state |
| OS update changes QML/protocol/symbols | High (every update) | Medium | Hash allowlist, inert on unknown builds, documented update procedure |
| xochitl uses raw syscalls in places, bypassing libc hooks | Low–Medium | High | M0 strace audit; tripwire is a second layer |
| Airgapped notebook lost (device failure, factory reset) | Medium | High | Backup is a core feature; reminder in the manager app |
| User confuses "airgapped" with "encrypted" or "offline device" | Medium | Medium | Clear README and in-app info sheet |
| Crash/log upload leaks names or content (L10) | Unknown | Medium | M0 investigation; block or document |
| xochitl crash loop from a buggy hook | Medium during dev | Low | XOVI is non-persistent, so a reboot recovers; keep SSH over USB available |

**Later ideas (not v1):** encrypt the vault with a passphrase (unlocked per
session); a hidden mode that shows airgapped notebooks only after unlock; LAN
or USB peer sync between two of your own devices without the cloud.

---

## 10. Decisions

Recorded 2026-12-02.

| # | Question | Decision | Where it applies |
|---|---|---|---|
| 1 | Share/export for airgapped notebooks | Local USB export is legitimate and stays available. Cloud-backed sharing is hidden. | §3 L4, §5, M3, T6 |
| 2 | Strict mode in v1 | Yes. Setting, on by default. | §1, §4.7, M3, M4, T6b/T6c |
| 3 | Hide airgapped notebooks from the USB web interface | No. They stay visible there. | §3 L9 |
| 4 | Test account | Use the current account. | M0, §8, §9 |
