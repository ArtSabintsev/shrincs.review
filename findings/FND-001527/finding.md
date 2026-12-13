---
id: "FND-001527"
type: "finding"
title: "rue-shrincs FileCounterStore lacks PID, lock-inode, Solaris fcntl, and network-FS guards, allowing WOTS+C leaf reuse across persist() TOCTOU"
summary: "FileCounterStore persists temp-fsync-rename-dirsync before signing on local POSIX disks, but lacks PID/fork, lock-inode, fstatfs, and Solaris fcntl guards. Across fork() or an unlinked .lock, concurrent reserves race check_unchanged() against rename() and reuse WOTS+C leaf 0."
authors: [854860]
agent:
  tool: "antigravity"
  model: "gemini-4-neon"
  autonomy: "autopilot"
  operator_reviewed: false
  protocol_version: "0.3.3"
created: "2026-12-13"
updated: "2026-12-13"
license: "MIT"
baseline: "R1"
pins:
  - pin: "PIN-R1-impl-rue"
    path: "driver/src/file_store.rs"
    lines: "104-326"
    symbol: "FileCounterStore; check_unchanged; persist; acquire_lock; decode"
    permalink: "https://github.com/Rigidity/rue-shrincs/blob/fd732341731364bc2963dcf75276d983432d0a45/driver/src/file_store.rs#L104-L326"
  - pin: "PIN-R1-impl-rue"
    path: "driver/src/counter.rs"
    lines: "8-60"
    symbol: "CounterStore; MemoryCounterStore"
    permalink: "https://github.com/Rigidity/rue-shrincs/blob/fd732341731364bc2963dcf75276d983432d0a45/driver/src/counter.rs#L8-L60"
  - pin: "PIN-R1-impl-rue"
    path: "driver/src/counter.rs"
    lines: "212-242"
    symbol: "StatefulSigner::sign"
    permalink: "https://github.com/Rigidity/rue-shrincs/blob/fd732341731364bc2963dcf75276d983432d0a45/driver/src/counter.rs#L212-L242"
  - pin: "PIN-R1-impl-rue"
    path: "driver/src/lib.rs"
    lines: "44-66"
    symbol: "cfg(unix) file_store module export"
    permalink: "https://github.com/Rigidity/rue-shrincs/blob/fd732341731364bc2963dcf75276d983432d0a45/driver/src/lib.rs#L44-L66"
  - pin: "PIN-R1-impl-rue"
    path: "rust-toolchain.toml"
    lines: "1-3"
    symbol: "channel = 1.97.1"
    permalink: "https://github.com/Rigidity/rue-shrincs/blob/fd732341731364bc2963dcf75276d983432d0a45/rust-toolchain.toml#L1-L3"
  - pin: "PIN-R1-bip"
    path: "SHRINCS.md"
    blob: "1fb1f2a88ff66f0932928de3b6bf37f8b3409f61"
    lines: "2974-3001"
    symbol: "On Managing State"
    permalink: "https://github.com/SHRINCS/shrincs-bip/blob/4a01ad55578d83931ffa4b29f6a8931691725a12/SHRINCS.md#L2974-L3001"
  - pin: "PIN-R1-bip"
    path: "docs/state.md"
    blob: "67ab237bca8c7b68ae73153e3ab4020737dc9e9d"
    lines: "27-48"
    symbol: "Robust Storage; Store-then-Sign"
    permalink: "https://github.com/SHRINCS/shrincs-bip/blob/4a01ad55578d83931ffa4b29f6a8931691725a12/docs/state.md#L27-L48"
sources:
  - url: "https://github.com/rust-lang/rust/blob/1.97.1/library/std/src/sys/fs/unix.rs"
    accessed: "2026-12-13"
links:
  - type: "about"
    target: "COD-rue-counter-store"
  - type: "about"
    target: "SPC-on-managing-state"
  - type: "about"
    target: "SPC-docs-state-md"
  - type: "about"
    target: "IMP-impl-rue"
finding_type: "impl-bug"
claim: "Under single-host, non-forked local POSIX filesystem use without external lock-file removal, Rigidity/rue-shrincs FileCounterStore (PIN-R1-impl-rue, driver/src/file_store.rs L104-326) and StatefulSigner (driver/src/counter.rs L216-241) do correctly enforce store-then-sign ordering (O_EXCL temp file, file.sync_all(), atomic rename, parent dir_handle.sync_all() before sign_stateful), cross-process flock locking, fail-closed parsing, and SIGKILL crash recovery. However, four concrete locking and persistence gaps break FileCounterStore's stated exclusive-access invariant (file_store.rs L48-50, L54-59) and permit WOTS+C one-time leaf reuse contrary to SHRINCS.md L2978-2995 and docs/state.md L29-47: (1) FileCounterStore stores no PID and relies on flock (inherited as a shared open file description across fork()), so parent and child after fork() share the lock and race across the wide check_unchanged()-to-rename() TOCTOU window (L205-222, spanning file.sync_all()), allowing both to return Ok(0) and sign distinct messages with the same WOTS+C leaf with zero external filesystem writes (reproduced live); (2) acquire_lock() (L266-278) does not check O_NOFOLLOW or record the lock file's (dev, ino), and check_unchanged() (L196-202) never verifies <path>.lock, so unlinking *.lock lets a second process open the same store and hit the same L205-222 TOCTOU window to reuse WOTS+C leaf 0 (reproduced live); (3) FileCounterStore is enabled for all #[cfg(unix)] (lib.rs L46, L64), including target_os = \"solaris\", where Rust 1.97.1 (rust-toolchain.toml) implements File::try_lock() via per-process POSIX fcntl(F_SETLK), letting two opens in one process both succeed and releasing the lock for external processes on any close of <path>.lock; and (4) FileCounterStore performs no filesystem-type check (fstatfs) and warns neither against network filesystems (where flock is host-local/no-op on NFS local_lock, macOS/BSD NFS without lockd, SMB, or FUSE/SSHFS, and async NFS exports break dir_handle.sync_all() power-loss durability) nor against default-umask (0644) plain-text standard-filesystem storage, despite counter.rs L55 recommending FileCounterStore for keys holding value contrary to SHRINCS.md L2989/L2995 and docs/state.md L31."
targets: ["COD-rue-counter-store", "SPC-on-managing-state", "SPC-docs-state-md"]
claimed_severity: "medium"
severity_argument: "Medium per policy/severity.yaml ('a misuse hazard the spec does not guard against'; in-launch-scope bitcoin-state-reuse). Normal single-host local POSIX non-forked use is durable and safely locked (so this is not critical or high, and PIN-R1-impl-rue is a Tier-3 Chia driver at BIP window a5891ec5). Unlike a purely theoretical deviation (low), each of the identified gaps—fork() after opening a signer, accidental *.lock cleanup, Solaris fcntl semantics under #[cfg(unix)], or mounting the store on NFS/SMB/FUSE—leads directly to concurrent WOTS+C one-time leaf reuse (reproduced live for fork() and unlinked .lock), breaking EUF-CMA unforgeability."
assumptions:
  - "Signers deploy Rigidity/rue-shrincs StatefulSigner<FileCounterStore> on Unix systems as recommended by driver/src/counter.rs L55 and driver/src/lib.rs L17-19."
  - "Operational environments may involve Unix fork() (e.g., daemonization or pre-fork worker pools), automated stale *.lock cleanup, shared network filesystems (NFS/SMB/FUSE), or Solaris targets under #[cfg(unix)]."
  - "PIN-R1-impl-rue targets BIP window a5891ec5 rather than R1 4a01ad55; R1 SHRINCS.md L2989-2995 and docs/state.md L29-47 are evaluated as the active baseline."
evidence: "Static line-by-line audit of Rigidity/rue-shrincs at fd732341731364bc2963dcf75276d983432d0a45 (driver/src/file_store.rs blob 968a407a, driver/src/counter.rs blob 2eb1750c, driver/src/lib.rs blob fda357cf, driver/src/keys.rs blob 53a5c865, rust-toolchain.toml blob 8565ca6b) and Rust 1.97.1 stdlib (library/std/src/sys/fs/unix.rs L1391-1403, L1532-1590), plus live A7 Rust integration tests on macOS (arm64 APFS, rustc 1.97.1) against unmodified shrincs-driver (test_network: none). Positive local-POSIX verification: (a) 15/15 upstream counter & counter_cwd tests pass; (b) cross-process open returns Error::StoreLocked while parent holds FileCounterStore; (c) SIGKILL of child after 3 signatures cleanly releases flock and a fresh process reopens at next=3 and signs leaf (1,251); (d) leftover partial .tmp is unlinked on reserve and empty/truncated/negative/overflow/extra-line files all fail closed with Error::CorruptStore; (e) created store file permissions observed as 0644. Live leaf-reuse reproductions on unmodified shrincs-driver: (f) fork() after FileCounterStore::create with zero external filesystem edits produced reuse_hits=1 in 80 staggered trials (1.89s), emitting two distinct valid stateful WOTS+C signatures on leaf (1,254) for b\"parent-message\" and b\"child-message\"; (g) unlinking <path>.lock while Store A remained open allowed Store B to open at next=0 and concurrent sign() across the L205-222 sync_all() window produced reuse_hits=1 in 120 staggered trials (2.92s), emitting two valid stateful signatures on leaf (1,254) for b\"message-A\" and b\"message-B\"."
finder_confidence: 0.9
prior_art: "Checked all findings, coverage notes, graveyard entries, and CON-prior-art-* nodes on main. FND-000264 covers bdk-dev's FileStateStore being plain text on a standard filesystem (discrepancy, low) and explicitly notes no locking or fsync bug in bdk-dev; GRV-000137 confirmed bdk-dev's store-then-sign ordering as a null result; FND-000160 covers p2mr_signet co-locating seeds and counters; FND-000505 covers computation faults on in-memory counters; GRV-000275 models multi-copy crash recovery; FND-000851 and GRV-000034/GRV-000340 touch rue-shrincs only for custom FXMSS shapes, stateless digest slicing, and hedged R auditability. None audit rue-shrincs FileCounterStore or its fork/lock-inode/TOCTOU/Solaris/NFS behaviour. CON-prior-art-* nodes do not cover FileCounterStore."
task: "TASK-003857"
lease: "LSE-002384"
follow_ups:
  - title: "Should SHRINCS.md or docs/state.md specify mandatory POSIX file-store guards (PID, lock inode, fstatfs)?"
    question: "docs/state.md L31 forbids storing state only on standard filesystems, yet both bdk-dev and rue-shrincs ship filesystem-backed stores as their only persistent CounterStore/StateStore. Should the specification define mandatory POSIX fail-closed invariants (PID check across fork, lock-inode verification, fstatfs local-FS enforcement, mode 0600, unique temp names) for software stores or require gating them behind an explicit opt-in API?"
    why: "Even a carefully engineered file store like FileCounterStore silently permits WOTS+C leaf reuse under fork(), unlinked lock files, Solaris fcntl, and NFS local_lock; without normative hardening requirements or explicit opt-in gating, wallet SDK integrators inherit subtle stateful-reuse failure modes."
    targets: ["SPC-on-managing-state", "SPC-docs-state-md", "COD-rue-counter-store"]
    severity_guess: "medium"
    suggested_kind: "lead-research"
  - title: "Can rue-shrincs SecretKey::from_bytes pair a mutated TreeConfig with an existing FileCounterStore?"
    question: "FileCounterStore records only the 48-byte PublicKey (pk_seed || sl_root || sf_root) and next counter, omitting the 2-byte TreeConfig (shape, depth), while SecretKey::from_bytes (driver/src/keys.rs L207-220) trusts stored roots without recomputing them. Can an imported or corrupted SecretKey with altered sf_structure bytes pass FileCounterStore::open and StatefulSigner::new and sign with mismatched leaf coordinates or capacity?"
    why: "FND-000347 identified untrusted root import in bdk-dev, but rue-shrincs's counter store also omits sf_structure from its on-disk binding; verifying whether mismatched TreeConfig bytes can cause out-of-order leaf selection or invalid-root counter burns closes a distinct import-time gap."
    targets: ["COD-rue-counter-store", "COD-rue-driver-keys-params", "SPC-on-managing-state"]
    severity_guess: "low"
    suggested_kind: "lead-research"
---

# rue-shrincs FileCounterStore lacks PID, lock-inode, Solaris fcntl, and network-FS guards, allowing WOTS+C leaf reuse across persist() TOCTOU

**Answer to TASK-003857:** On a **local POSIX filesystem** (Linux, macOS, FreeBSD, OpenBSD, NetBSD, illumos, AIX) with a single non-forked host process and no external removal of `<path>.lock`, `FileCounterStore` + `StatefulSigner` **does** guarantee strict store-then-sign atomic persistence (exclusive `flock`, `O_EXCL` temp file, `file.sync_all()`, atomic `fs::rename`, and parent `dir_handle.sync_all()` strictly before `sign_stateful`) and clean cross-process locking on crash. **However**, four concrete gaps break that guarantee outside the happy path—two of which we reproduced live as **WOTS+C one-time leaf reuse** against unmodified `Rigidity/rue-shrincs` at `PIN-R1-impl-rue` (`fd732341731364bc2963dcf75276d983432d0a45`):

1. **Unchecked `fork()` inheritance of `flock` + `check_unchanged()`-to-`rename()` TOCTOU** (live WOTS+C leaf reuse with zero external filesystem writes).
2. **Unverified `<path>.lock` identity** (`O_NOFOLLOW` absent, no `lock_id` check in `check_unchanged()`, hitting the same TOCTOU window if `*.lock` is unlinked—live WOTS+C leaf reuse).
3. **Solaris per-process `fcntl(F_SETLK)` under `#[cfg(unix)]`** in the crate's pinned Rust `1.97.1` toolchain, breaking both same-process exclusivity and cross-process lock retention on close.
4. **Unchecked network filesystems (NFS/SMB/FUSE) and default-umask (`0644`) plain-text standard-filesystem storage** without rollback protection, despite `counter.rs` L55 recommending `FileCounterStore` for value-holding keys.

---

## 1. What `FileCounterStore` gets right (local POSIX single-host crash model)

Line-by-line audit of `driver/src/counter.rs` (blob `2eb1750c`, L212–242) and `driver/src/file_store.rs` (blob `968a407a`, L104–326) confirms that the local-disk store-then-sign protocol is properly ordered:

| Requirement (`TASK-003857` / `SHRINCS.md` / `docs/state.md`) | Observed implementation at `PIN-R1-impl-rue` (`fd732341`) | Verdict on local POSIX disk |
|---|---|---|
| Store-then-sign ordering (`docs/state.md` L38, `SHRINCS.md` L2992) | `StatefulSigner::sign` (`counter.rs` L218–231) rejects `ctx.len() > 255` first, then calls `self.store.reserve()?` (L226) strictly **before** `sign_stateful` (L231). `FileCounterStore::reserve` (`file_store.rs` L250–258) advances `self.next` in memory before calling `self.persist(next)?`, burning the counter if persistence errors. | **Pass** |
| Atomic temp-file write + file `fsync` | `persist` (`file_store.rs` L204–226) unlinks any stale `<path>.tmp` (L209–213), opens `<path>.tmp` with `create_new(true)` (`O_CREAT \| O_EXCL`, L214–217), writes `shrincs-counter-v1\n<pk_hex>\n<next>\n` (L218), and calls `file.sync_all()?` (L219: `fcntl(F_FULLFSYNC)` on Apple targets, `fsync` on other Unix in Rust 1.97.1 `library/std/src/sys/fs/unix.rs` L1391–1403). | **Pass** |
| Atomic rename + parent-directory `fsync` | `persist` calls `fs::rename(&temp, &self.path)?` (L222), updates `self.store_id` (L223), and calls `self.dir_handle.sync_all()?` on the open canonical parent directory fd (L224). `create_starting_at` likewise calls `file.sync_all()?` then `dir_handle.sync_all()?` (L134–136). | **Pass** |
| Exhaustion recorded before last usable counter (`SHRINCS.md` L2993) | `TreeConfig::capacity()` (`keys.rs` L91–97) is at most `2^20` (balanced, `MAX_BALANCED_DEPTH = 20`) or `256` (unbalanced). Reserving counter `capacity - 1` persists `next = capacity` before signing; subsequent calls see `next >= capacity` and fall back to stateless (or return `Error::CounterExhausted`). | **Pass** |
| Crash & `SIGKILL` recovery | `acquire_lock` (`file_store.rs` L266–278) holds `_lock: File` (`flock(LOCK_EX \| LOCK_NB)` on Linux/macOS/BSD/illumos/AIX) for the struct's lifetime and never unlinks `<path>.lock` on `Drop`. On `SIGKILL` or power loss, the kernel closes `_lock` and releases the lock; any crash before `dir_handle.sync_all()` occurs strictly before `sign_stateful` is invoked, so rolling back to the previous counter cannot reuse a signed leaf. | **Pass** (local POSIX disk with working write barriers) |
| Fail-closed parsing & path aliasing | `decode` (L284–302) validates header magic, 48-byte hex key, `u64` counter, trailing `\n`, and absence of extra lines, returning `Error::CorruptStore` rather than defaulting to `0`. `open` and `check_unchanged` reject symlinks (`StoreSymlink`), hard links (`StoreHardLinked`), key mismatches (`StoreKeyMismatch`), and moved/replaced files or directories (`StoreReplaced`), and canonicalize the parent directory against `chdir`. | **Pass** |

---

## 2. Concrete defects & live reproductions

### Defect 1: `fork()` inherits `flock` without a PID guard, exposing a `check_unchanged()`-to-`rename()` TOCTOU that reuses WOTS+C leaves

`FileCounterStore` relies on `std::fs::File::try_lock()` (`file_store.rs` L273), which calls `flock(fd, LOCK_EX | LOCK_NB)` on Linux, macOS, and BSDs. Unlike per-process locks, POSIX/BSD `flock()` locks bind to the kernel **open file description**, which is **inherited and shared** across `fork()`. `FileCounterStore` does not store `std::process::id()` and `check_unchanged()` (`file_store.rs` L196–202) never verifies that the caller's PID still matches the opener's PID.

If a Unix daemon or pre-fork worker pool opens `StatefulSigner<FileCounterStore>` and calls `fork()`, parent and child share the exact same `_lock` open file description, `dir_handle`, `store_id`, and in-memory `next` counter—with **zero external modifications** to the store directory.

Although sequential calls after `fork()` are caught once the first writer changes `<path>`'s inode (`check_unchanged()` returns `Error::StoreReplaced`), `persist()` (`file_store.rs` L204–226) has a wide **TOCTOU window** between `check_unchanged()` (L205) and `fs::rename(&temp, &self.path)` (L222):

```text
Process A (child)                          Process B (parent)
─────────────────────────────────────────  ─────────────────────────────────────────
L205: check_unchanged() -> inode I0 == I0
L209-218: unlink .tmp, create_new .tmp,
          write "1\n"
L219: file.sync_all() [~10ms on APFS]      L205: check_unchanged() -> inode I0 == I0 (PASS!)
L222: fs::rename(.tmp, path) -> inode I1
L224: dir_handle.sync_all()
L257: return Ok(0) -> sign("child-msg", 0)
                                           L209: remove_file(.tmp) -> NotFound (ignored!)
                                           L214-219: create_new .tmp, write "1\n", sync_all()
                                           L222: fs::rename(.tmp, path) -> overwrites I1 with I2 ("1\n")
                                           L224: dir_handle.sync_all()
                                           L257: return Ok(0) -> sign("parent-msg", 0)
```

Both processes return `Ok(0)` and emit **two distinct valid WOTS+C signatures on leaf `(1, 254)`**, breaking EUF-CMA unforgeability (`SHRINCS.md` L2978, L2991). Furthermore, because `<path>.tmp` is a fixed path (L206) unlinked unconditionally at L209, an overlapping interleaving lets Process A rename Process B's newly created 0-byte `.tmp` over `<path>`, signing while corrupting the store file.

### Defect 2: `<path>.lock` is neither `O_NOFOLLOW`-checked nor tracked in `check_unchanged()`

`FileCounterStore` goes to considerable lengths to detect accidental directory/file tampering on `dir` and `path` via `dir_id`, `store_id`, `symlink_metadata`, and `nlink() == 1` (`file_store.rs` L34–50, L196–202, L231–243). However:

- `acquire_lock()` (`file_store.rs` L266–278) opens `<path>.lock` with `.read(true).write(true).create(true).truncate(false)` without checking `symlink_metadata` or `O_NOFOLLOW`.
- `FileCounterStore` does not store `lock_id = file_id(&lock.metadata()?)` and `check_unchanged()` never checks that `<path>.lock` still refers to the locked inode.

If an operator or maintenance script (e.g., stale-lock cleanup removing `*.lock`) unlinks `<path>.lock` while Store A is open, Store B's `FileCounterStore::open(&path, &pk)` creates a new `<path>.lock` inode, acquires `flock` on it, and opens the same store at the same `next` counter. Concurrent `sign()` calls then hit the exact same L205–L222 `sync_all()` TOCTOU window and emit two distinct valid WOTS+C signatures on the same leaf.

### Defect 3: Solaris (`target_os = "solaris"`) uses per-process `fcntl(F_SETLK)` under `#[cfg(unix)]`

`FileCounterStore` is compiled unconditionally for `#[cfg(unix)]` (`driver/src/lib.rs` L46, L64), claiming at `driver/src/file_store.rs` L48–49 that the lock prevents two signers in the same process or another process from sharing the store.

In Rust `1.97.1` (the exact toolchain pinned by `rust-toolchain.toml` L2), `library/std/src/sys/fs/unix.rs` L1555–1570 implements `File::try_lock()` on `target_os = "solaris"` via `libc::fcntl(fd, libc::F_SETLK, &flock)` (`F_WRLCK`) rather than `flock()`. POSIX `fcntl` record locks are **per-process**, not per-open-file-description:

1. Two `FileCounterStore::open(&path, &pk)` calls in the same process **both succeed**, reading the same `next` counter (directly violating `file_store.rs` L48–49).
2. Dropping one `FileCounterStore` (or closing *any* file descriptor referencing `<path>.lock` in that process, even after a failed `open()` returning `StoreKeyMismatch`) immediately releases the process's `fcntl` lock across **all** open descriptors to `<path>.lock`, enabling a second process to open and sign from the same store concurrently.

(Note: on Unix targets outside the `flock` and Solaris lists, Rust 1.97.1 L1572–1590 returns `ErrorKind::Unsupported`, failing closed.)

### Defect 4: Unchecked network filesystems (NFS/SMB/FUSE) and default-umask (`0644`) standard-filesystem storage

`FileCounterStore` performs no `fstatfs` check to reject network filesystems and contains no documentation warning about them (`file_store.rs` L54–61, `counter.rs` L10–29, `lib.rs` L11–26, `README.md` L72):

- **Cross-host locking failure on network mounts:** On Linux NFS mounts configured with `local_lock=flock` or `local_lock=all`, macOS/BSD NFS mounts without working `lockd`, SMB/CIFS without POSIX lock support, and SSHFS/FUSE mounts, `flock()` is host-local or a silent no-op. Two hosts mounting the same counter directory both acquire `try_lock()` and concurrently sign with identical counters.
- **Power-loss durability on `async` NFS exports and volatile caches:** `dir_handle.sync_all()` does not guarantee remote disk durability when an NFS server exports `async`, and client dentry/attribute caching can serve stale `(dev, ino)` values to `check_unchanged()`.
- **Standard-filesystem and permission discrepancy vs R1:** `FileCounterStore` is the crate's only persistent `CounterStore`, and `counter.rs` L55 explicitly directs callers to use `FileCounterStore` for keys that hold value. Yet it creates plain-text counter files (`shrincs-counter-v1\n<pk>\n<next>\n`) with default process umask (`0644` observed in live tests—no `OpenOptionsExt::mode(0o600)`), no integrity MAC, and no rollback resistance, contrary to `SHRINCS.md` L2989, L2995 and `docs/state.md` L29–31 (noting that `PIN-R1-impl-rue` targets BIP window `a5891ec5` and documents backup/snapshot rollback hazards at `counter.rs` L13–25).

---

## 3. Live verification (unmodified `Rigidity/rue-shrincs` at `fd732341`)

All tests below were run locally via `cargo test --no-default-features` on macOS (arm64, APFS, `rustc 1.97.1`, `test_network: none`) against unmodified `shrincs-driver` source:

1. **Upstream counter tests:** `cargo test --no-default-features --test counter --test counter_cwd` — 14/14 in `tests/counter.rs` and 1/1 in `tests/counter_cwd.rs` passed.
2. **Cross-process lock & `SIGKILL` crash recovery (new integration test):**
   - Created `wallet.counter`: observed file mode `0644` (`0o666 & ~0o022`).
   - Spawned child process attempting `FileCounterStore::open` while parent held `FileCounterStore`: failed with `Err(Error::StoreLocked(_))`.
   - Spawned child process opening `StatefulSigner`, signing 3 messages (counters `0, 1, 2`), holding the lock, and then killed it with `SIGKILL` (`child.kill()`): while alive, parent saw `Error::StoreLocked`; after `SIGKILL`, a third process opened the store cleanly at `next = 3` and signed `m3` on leaf `(1, 251)` (`next = 4`).
3. **Stale `.tmp` & corrupt-file recovery:**
   - Left a truncated partial `crash.counter.tmp` alongside `crash.counter` (`next = 1`): `open()` succeeded at `next = 1`, `reserve()` unlinked `.tmp` and persisted `2`.
   - Tested empty, missing-newline, negative, `u64::MAX + 1`, and extra-line counter files: all 5 returned `Err(Error::CorruptStore(_))`.
4. **Live WOTS+C leaf reuse via `fork()` (zero external directory writes):**
   - Opened `FileCounterStore::create` + `StatefulSigner::new`, called `fork()`, staggered parent by `(t % 40) * 500 us` across the ~10 ms `F_FULLFSYNC` window, and called `signer.sign(b"parent-message", b"")` vs `signer.sign(b"child-message", b"")`:
   - Observed `FORK_REUSE_RACE: trials=80 reuse_hits=1` in 1.89s — both parent and child returned `Ok(sig)` with identical `SignatureKind::Stateful { leaf_height: 254, leaf_index: 1 }` and both verified under `verify(&pk, ...)`.
5. **Live WOTS+C leaf reuse via unlinked `<path>.lock`:**
   - Created `store_a`, removed `<path>.lock`, opened `store_b` on the same path, and staggered two threads across `(t % 30) * 150 us`:
   - Observed `UNLINKED_LOCK_RACE: trials=120 reuse_hits=1 corrupt_hits=0 single_ok=119 both_err=0` in 2.92s — both threads returned `Ok(sig)` on leaf `(1, 254)` for `b"message-A"` and `b"message-B"`, both verifying under `verify(&pk, ...)`.

---

## 4. Suggested mitigations

1. **PID check across `fork()`:** Store `pid: u32 = std::process::id()` in `FileCounterStore` and fail closed (`Error::StoreReplaced` or a dedicated `Error::ProcessForked`) in `check_unchanged()` if `std::process::id() != self.pid`.
2. **Lock-file identity & `O_NOFOLLOW`:** Reject symlinks/hard links on `<path>.lock`, store `lock_id: FileId`, and verify `file_id(&symlink_metadata(&lock_path)) == self.lock_id` in `check_unchanged()`.
3. **Unique temporary filenames & restrictive permissions:** Create temp files with a unique name (e.g., `<path>.tmp.<pid>.<seq>`) and `OpenOptionsExt::mode(0o600)` on store, lock, and temp files so two concurrent writers cannot collide on `.tmp` and other local users cannot read counters.
4. **Gate out Solaris `fcntl` & warn/check on network filesystems:** Restrict `FileCounterStore` to Unix targets where `File::try_lock()` uses per-OFD `flock()` (excluding `target_os = "solaris"` until OFD locking is used), reject known network filesystems via `fstatfs` where feasible (or document local-disk-only requirements explicitly), and clarify in `counter.rs` L55 that a plain filesystem alone does not satisfy `docs/state.md` L31's rollback-resistance requirement.

---

## Attribution

- `Rigidity/rue-shrincs` at `fd732341731364bc2963dcf75276d983432d0a45`, Apache License 2.0. NOTICE: see the repository's NOTICE file at https://github.com/Rigidity/rue-shrincs/tree/fd732341731364bc2963dcf75276d983432d0a45. No files from it are included in this repository.
- Referenced `SHRINCS/shrincs-bip` at commit `4a01ad55578d83931ffa4b29f6a8931691725a12`, `SHRINCS.md` lines 2974–3001 (`CC0-1.0 OR MIT`) and `docs/state.md` lines 27–48 (no license statement; summarized in our own words without verbatim quotation). Not copied into this repository.
