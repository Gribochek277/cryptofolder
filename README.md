> Sanitized mirror of Forgejo `serhii/cryptofolder`. Source code is not published here.
>
> Commit texts: `commits/`. Need the code? Email: sergeyalpatov1@gmail.com
> Source: Forgejo `serhii/cryptofolder` | Synced: 2026-12-29T01:05:15Z

---

# cf

`cf` stores one directory in one encrypted container file. The container opens as a normal folder through FUSE. The first content access shows a password dialog. The vault locks on an idle deadline, on screen lock, and on sleep preparation.

The architecture is in `docs/ARCH.md`. The domain model is in `CONTEXT.md`. The decisions are in `docs/adr/`. The technical terms are in `docs/GLOSSARY.md`. The tickets are in `docs/tasks/`.

## Protection

`cf` protects stored data from other local users while the vault is locked. It does not protect against these conditions:

- **Root and privileged processes.** Root can read process memory, change kernel state, and inspect the open mount. Root is outside the protection boundary.
- **Processes of the owner while the vault is open.** An open vault is a normal folder for its owner. Same-user processes can read the data and can use the open mount or the password dialog. Malware that runs as the vault owner is outside the protection boundary.
- **A weak password.** The password slot uses Argon2id with 1 GiB of memory, 3 passes, and 1 lane by default. This makes offline guessing expensive. It does not protect a weak or reused password.
- **Hibernation and forced sleep.** The key and cached plaintext live in locked, non-dumpable memory and the process is non-dumpable. A normal logind suspend triggers a flush and a lock before sleep. The daemon takes a delay inhibitor during that flush. A forced hibernation, a crash, or a sleep without logind can still copy live memory to an unencrypted swap file or hibernation image.

## Container format v1

The container is a log with two superblock copies and a fixed record format:

```text
[superblock A: 4 KiB][superblock B: 4 KiB][records ...]
record: type (1) | flags (1) | seq (8) | len (4) | nonce (24) | ciphertext | tag (16)
superblock: magic CFVT | version | required/optional features |
            KDF parameters | salt | slots[] | head seq | head offset |
            live bytes | garbage bytes | zero padding | CRC32C
```

- The password slot holds the DEK wrapped with a KEK derived by Argon2id. Each record uses XChaCha20-Poly1305 with a random 192-bit nonce and a subkey from HKDF over the DEK.
- A live vault appends data chunks and one metadata snapshot, then switches the other superblock copy. Recovery picks the newest usable superblock and ignores the tail after its head.
- A portable container has the same format. Its commits rewrite the file through a temporary sibling and an atomic exchange.
- Garbage counters in the superblock count replaced and deleted chunks. A locked status reads these counters without the key.
- Compaction writes a live-only temporary container and exchanges it atomically over the old file. A crash before the exchange keeps the old container.

The superblock version is `1`. Unknown required feature bits cause an `Unsupported` error. Unknown optional feature bits are preserved on write.

## Integrity and storage limits

- Each data record and each slot has an AEAD tag. The superblock header has CRC32C, not a keyed MAC. A party with write access to the container can change non-keyed header fields, recompute the CRC32C, or install an older valid container. The mode `0600` file and OS ownership are part of the integrity boundary.
- The format has no anti-rollback counter.
- A password change wraps the same DEK again. It does not rotate the DEK. An old container copy can still open with the old password.
- Compaction removes garbage from the current container. It cannot erase old copies, backups, or deleted temporary files from the storage device.
- KEK, DEK, subkeys, and cached chunks live in locked memory. The password, the metadata tree, and some temporary plaintext buffers use ordinary heap or stack memory. These buffers are cleared only where a zeroizing wrapper owns them. A crash, swap, or hibernation image during an open session can contain those bytes.
- `cf init`, `cf adopt`, and `cf repack` create containers with mode `0600`. `compact` keeps the existing mode. `portable` and `import` create mode `0600` files.

## Commands

```text
cf init [--adopt DIR] <container>
cf extract <container> <dest>
cf repack <dir> <out>
cf portable <container> <out>
cf import <portable> --name <vault-id>
cf passwd <container>
cf compact [target]
cf status [target]
cf mount <container> <dir>
cf remount [--mountpoint DIR] [target]
cf lock [target]
cf flush [target]
cf install [--vault CONTAINER] [--name NAME] [--mountpoint DIR]
cf uninstall
```

`cf --help` lists the commands and options. `cf --version` prints the build version. The hidden `daemon` and `askpass` subcommands are started by the systemd user units.

- `cf init` creates an empty live vault with mode `0600`. `--adopt DIR` encrypts an existing directory, verifies the container, and removes the source. When DIR is the current directory, run the command from its parent directory and change to another directory afterwards.
- `cf extract` restores the tree into a plain directory. It needs no FUSE and no daemon.
- `cf repack DIR OUT` packs a plain directory into a compact portable file. `cf portable CONTAINER OUT` writes a compacted copy of an existing container. Both ask for the new password or unlock the source.
- `cf import PORTABLE --name ID` copies a validated portable file to `$XDG_DATA_HOME/cryptofolder/<ID>.cf` and adds a registry entry. The imported file uses mode `0600`. The default mount point is `~/Vault`. A later import uses `~/Vault-<ID>`.
- `cf mount` runs a foreground FUSE mount. A registered container uses live append commits. An unregistered container or portable file uses whole-file rewrites.
- `cf remount [--mountpoint DIR] [target]` runs `systemctl --user restart cf-daemon@<id>.service` for a registered vault. It unmounts and remounts the vault at its registry mount point in the locked state. Use it after a manual unmount or when the mount point is missing. With `--mountpoint DIR`, cf updates the registry entry before the restart; a hidden path such as `~/.Vault` is allowed. The old mount point directory stays in place and can be removed when empty. A foreground mount from `cf mount` has no daemon unit; unmount it and run `cf mount` again.
- `cf install` copies the binary to `~/.local/bin/cf`. It writes the user units `cf-daemon@.service` and `cf-askpass.service`. It enables the askpass agent and the automatic vault units. Then it runs `systemctl --user daemon-reload`, `try-restart`, and `start` for the askpass agent and each automatic vault unit.
- `cf install --vault CONTAINER` first validates the container header and adds its registry entry. The vault id comes from `--name` or the container file stem. The mount point comes from `--mountpoint`, `~/Vault`, or `~/Vault-<NAME>` when the first path is taken. The same command then installs the binary and starts the new daemon.
- `cf uninstall` disables the units, removes the binary and unit files, and removes an empty registry.

### Exit codes

| Code | Meaning |
|---|---|
| `0` | Success, `--help`, or `--version`. |
| `1` | Runtime error, command refusal, or process hardening failure. The message is printed to standard error as `cf: ...`. |
| `2` | Invalid command line usage from argument parsing. |

## Upgrade policy and future slots

The format version and required feature bits decide compatibility. A binary refuses an unknown required bit or a newer required format version. Optional bits stay intact when an older binary rewrites a superblock. A v1 container remains readable and writable across releases. The golden v1 fixture in `tests/` guards this rule.

A slot has a 16-bit type. Slot type `1`, `password`, always opens the vault and is always present. Reserved slot types wrap the same DEK and keep data chunks unchanged when added or removed.

A future YubiKey unlock uses a separate reserved slot type and one touch per unlock. The password slot stays present and still opens the vault when the YubiKey is absent. YubiKey support is not implemented in this build. The slot operations and wrapping format are present for that extension.

## Prompt path

The daemon and CLI ask through one prompt module:

- A caller with a terminal gets an echo-off prompt in that terminal. The locked root lists only `LOCKED`. A lookup of other names in the locked root opens the gate. The folder and trash metadata names `.hidden`, `.directory`, `.Trash`, and `.Trash-<uid>` give `NotFound` without a dialog. Opening or reading `LOCKED` (for example `cd LOCKED`, `cat LOCKED`, or a file-manager open) opens the gate. The placeholder disappears after a successful unlock. A terminal in raw or no-echo mode (for example a TUI file manager or an editor) falls back to the graphical agent. A vanished terminal also falls back to the graphical agent when a display exists.
- Without a terminal, `systemd-ask-password --user` reaches the user agent `cf askpass`. The agent shows a masked rofi dialog.
- A missing display or agent gives `Unavailable`. A silent agent at the timeout gives `TimedOut`. A user cancel gives `Cancelled`.
- `Session` treats cancellation, unavailability, and timeout as a denied gate attempt. Three failed gate attempts cause a 30 second pause.

## Development

These commands check, test, and assemble the project:

```text
cargo check
cargo test
cargo musl
cargo arm
```

`cargo musl` and `cargo arm` assemble static binaries for Linux x86_64 and Linux aarch64 with the aliases in `.cargo/config.toml`.

The 10 GiB benchmark is an ignored test. It needs about 22 GiB of free space and several minutes. The unlock measurement uses the default Argon2id parameters.

```text
cargo test --release --test ticket11 bench_10gb -- --ignored --nocapture
```

Set `CF_BENCH_DIR` to choose the filesystem for the benchmark files. The default is `target/bench-10g`. The benchmark reports unlock latency, append commit time, compaction time, inode stability, and appended file delta. The acceptance suite also runs a complete cycle: adopt, mount, edits, lock, unlock, compact, portable export, import, and extract.

## Source layout

| Path | Task |
|---|---|
| `src/vault` | Container format, cryptography, inode tree, log, cache, compaction, portable export, directory import and export |
| `src/session` | Unlock gate, locked view, idempotency, and lock state |
| `src/fuse` | Kernel FUSE adapter |
| `src/prompt` | TTY prompt, `systemd-ask-password` client, and rofi askpass agent |
| `src/target` | Target resolution, runtime claim, and control command route |
| `src/daemon` | Vault daemon: control socket, idle timer, logind |
| `src/config` | Vault registry and settings |
| `src/install` | Binary installation and systemd user units |
| `src/sys` | OS paths, `/proc` lookup, memory locking, process hardening |
| `src/cli` | Commands, output, and exit codes |

## Development notes

- `Cargo.toml` sets `debug = 0` and `incremental = false` for the two Cargo profiles. The repository stays small.
- The `target/` directory is not part of the repository. Use `cargo clean` to remove it.
- The chunk cache is limited to 256 MiB and capped at half of `RLIMIT_MEMLOCK` when that limit is smaller. This keeps locked-memory headroom for key derivation and the next chunk read.
