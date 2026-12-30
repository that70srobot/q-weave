# Q Weave (`v0.3.3`) — Universal Post-Quantum WireGuard PSK Ratchet

**A standalone, perpetual staggered-offset post-quantum `PresharedKey` (256-bit) ratchet for WireGuard — zero hard reset dips, zero data-plane packet overhead, and out-of-band TLS 1.3 mTLS control.**

- **Portal & Architecture:** https://superstack.solutions/qweave
- **Wire & Security Spec:** [schemas/RATCHET_v0.2.md](schemas/RATCHET_v0.2.md)
- **End-to-End Defense-in-Depth & `v0.4` Plan:** [schemas/END_TO_END_PLAN_v0.4.md](schemas/END_TO_END_PLAN_v0.4.md)
- **GitHub Releases:** https://github.com/that70srobot/q-weave/releases
- **StackChain Sovereign Git Mirror:** https://stackchain.net/#repos (`https://stackchain.net/repos/q-weave.git`)

*(Q Weave is standalone and protocol-agnostic; it can be paired with any WireGuard tunnel, overlay network, or companion protocol such as [`tptp-protocol`](https://github.com/that70srobot/tptp-protocol).)*

## Why Q Weave

- **Zero WireGuard data-plane overhead:** Rotates WireGuard's standard 32-byte `PresharedKey` out of band over pinned TLS 1.3 mTLS.
- **Perpetual staggered layering:** Interleaves **Layer A (`ML-KEM-768`)** with **Layer B** allowlisted dynamic-tier hopping across:
  - `X25519+ML-KEM-1024` (hybrid classical + FIPS 203 Level 5)
  - **`X25519+HQC-128`** (optional non-lattice **code-based** NIST backup KEM via `@oqs/liboqs-js@0.15.1` WASM)
  - `ML-KEM-1024` (FIPS 203 Level 5)
  - `ML-KEM-768` (FIPS 203 Level 3)
  - Pluggable adapter interface for Rosenpass, Classic McEliece, or custom KEMs
- **Traffic-analysis blinding:** Single unified `POST /qweave/v1/frame` endpoint carrying uniform **`20,480`-byte** (`24,576`-byte with `--with-hqc`) salted `AES-256-GCM` envelopes, driven by a memoryless Poisson scheduler (`50%` A / `20%` B / `30%` asymmetric `RATCHET_DECOY`) with constant-deadline response pacing and `2,048`-byte padded redacted `/status`.
- **Fail-closed cryptography & self-healing:** `ML-DSA-65` authenticated two-phase commits with FIPS 203 §7.2 `< 3329` modulus validation, canonical RFC 8410 `X25519` SPKI & low-order point rejection, direction-separated `proposeMac`/`ackMac`, `QWEAVE_STATE_V2` encrypted persistence, and clock-free deferred 3-message framed PQ resync.
- **Least-privilege operations:** Runs unprivileged (`User=qweave`, `CAP_NET_ADMIN` only, `systemd-analyze security`: **`1.8 OK`**), isolated `/etc/wireguard/qweave-psk`, split read-only **`status.sock` (`0660`)** and privileged **`admin.sock` (`0600`)**, and optional read-only monitor client certificates (`403` on `/frame`).

## Lean Footprint (Measured Live)

| Metric | Lattice-only (`--omit=optional`) | Diverse Pool (`+ X25519+HQC-128`) |
| :--- | :--- | :--- |
| `node_modules` on disk | **`976 KB`** (`@noble/post-quantum`) | `~18 MB` (loads `64 KB` HQC WASM at runtime) |
| Live daemon RAM | `~29 MB` | `~31–33 MB` |
| CPU usage | `~0.1%` of 1 core | `~0.1%` of 1 core |
| Average control traffic | `~1.0 KB/s` | `~1.2 KB/s` |
| WireGuard packet overhead | **`0 bytes`** | **`0 bytes`** |

## Quickstart (4-Step Bootstrap, Zero Secrets on CLI Argv)

Requires **Node.js 22+**, `openssl`, and WireGuard (`wg`).

```bash
# Lattice-only (976 KB deps):
npm install --omit=optional

# Full 4-suite diversity including code-based X25519+HQC-128:
npm install

npm test
```

```bash
# On each host (swap initiator/responder and OOB hostnames):
qweave-wg setup init --signer node:peer-a --role initiator --listen-host <oob-host-a> --with-monitor --with-hqc
qweave-wg setup pair --peer-invite <peer-b-invite.pub.json> --session-id wg-pq-01 --generate-root-secret /etc/qweave/shared.root
qweave-wg setup install-systemd --peer-tunnel-host <tunnel-host-b> --apply
qweave-wg setup doctor --live
```

## End-to-End Defense-in-Depth & `v0.4` Plan

Q Weave protects the wire; full system resilience pairs it with four architectural pillars documented in [schemas/END_TO_END_PLAN_v0.4.md](schemas/END_TO_END_PLAN_v0.4.md):

1. **Inner Payload Blindness (`AES-256-GCM`):** Encrypt at `source-app`, decrypt exclusively at `dest-app` — intermediate VPN routers never hold payload decryption keys.
2. **Pre-Paired Standby Failover & In-Band Control (`v0.4`):** Independent primary/standby router pairings, make-before-break switchover, and steady-state in-band control with a dual-gated, resync-only OOB fallback.
3. **Revoke → Clean OS Rebuild → Local-Only Keygen → OOB Verify:** Immediately delete compromised peer credentials everywhere, wipe/reinstall the OS, generate fresh private keys locally on the rebuilt host, and verify its public key fingerprint out-of-band before re-adding as standby.
4. **Post-Lattice Crypto Agility:** Already pairs lattice `ML-KEM` with code-based `X25519+HQC-128`; `v0.4` adds hash-based `SLH-DSA` (FIPS 205) alongside `ML-DSA-65`.

## License

Apache License 2.0 — Copyright 2026 Phemister LLC. See [LICENSE](LICENSE).
