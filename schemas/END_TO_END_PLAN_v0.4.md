# Q Weave — End-to-End Defense-in-Depth, Failover & `v0.4` Plan

**Status:** Architecture Roadmap (`v0.4` target) — builds directly on the live **`v0.3.3`** daemon (`schemas/RATCHET_v0.2.md`).  
**Design Principle:** *Protect the wire against harvest-now-decrypt-later AND assume any intermediate VPN router can be compromised with `root`.*

```text
[ source-app ] ── AES-256-GCM E2E payload ──► [ router-primary ]  ══ Q Weave PQ WireGuard ══► [ dest-app ]
       │                                              │                                              ▲
       └── Independent pre-paired standby ────────► [ router-standby ] ══ Q Weave PQ WireGuard ──────┘
```

*(Decryption keys for application payloads live exclusively on `dest-app`, never on `router-primary` or `router-standby`. SHA-384 is used strictly for one-way integrity fingerprints — never encryption.)*

---

## 1. Inner Layer — End-to-End Payload Blindness ("Option B")

Q Weave secures the **wire between peers** against passive recording and future quantum decryption (harvest-now-decrypt-later). Because no VPN can hide plaintext from `root` on the machine that performs encryption, sensitive workloads apply **end-to-end payload encryption**:

- **Encrypt at the source (`source-app`):** Lock application payloads with authenticated two-way encryption (**`AES-256-GCM`**) and sign provenance on the originating device *before* data ever reaches a VPN router.
- **Keep decryption keys off intermediate routers:** Only `dest-app` holds the payload decryption key. Placing the application and VPN on separate hosts prevents a single `root` compromise on a router from exposing plaintext or signing keys.
- **Honest threat boundary on a `root`-compromised intermediate router:**
  - **What `root` *can* still see or disrupt:** Routing metadata ("outside of the envelope" — source, destination, packet size, timing), plus availability disruption (dropping, delaying, or blocking packets).
  - **What `root` *cannot* do:** Read application plaintext, forge authentic source messages, or silently alter encrypted bytes (`AES-256-GCM` rejects any modification at `dest-app`).

---

## 2. Outer Layer — Pre-Paired Standby Failover & In-Band Control (`v0.4`)

- **Independent pre-paired paths:** Both `source-app` and `dest-app` maintain separate, independent WireGuard + Q Weave pairings for `router-primary` and `router-standby`. The standby path never borrows keys, certificates, or `root_secret` from the primary router.
- **Make-before-break switchover:** Triggered by payload authentication failure, stale `wg show <iface> latest-handshakes`, dropped heartbeats, or off-box monitor/attestation alerts. Both endpoints pivot cleanly onto `router-standby` before isolating `router-primary`.
- **In-band steady-state control (`v0.4`):**
  - Run Q Weave control frames *inside* the WireGuard tunnel during normal operation to eliminate selective control-port blocking and reduce ISP fingerprinting.
  - **Dual-gated resync-only OOB fallback:** Fall back to the out-of-band TLS 1.3 mTLS listener *only* when both (a) kernel `wg show <iface> latest-handshakes` is stale **and** (b) consecutive in-band frames fail. Restrict the OOB listener strictly to `RESYNC` frames — never steady-state rotations or public `/status` endpoints.
  - Keep monitoring strictly on local permissioned `status.sock` (`0660`) or over the authenticated in-band tunnel.

---

## 3. Containment, Revocation & Clean Re-Pair Workflow

When a router suffers a confirmed or suspected `root` compromise, file restoration alone is insufficient because kernel or RAM persistence hooks can hide from on-host file monitors and intercept newly generated keys.

1. **Immediate peer revocation (planned `qweave-wg revoke-peer`):**
   - At switchover, all surviving peers immediately delete the compromised router's WireGuard peer key, pinned mTLS certificate, `ML-DSA-65` identity key, shared `root_secret`, and persisted `QWEAVE_STATE_V2` state.
   - Any stolen copy of the old keys becomes useless immediately.
2. **Full clean OS rebuild:**
   - Isolate the compromised host from the network and reinstall a clean OS from trusted boot media before putting it back into service.
3. **Local-only private key generation:**
   - The freshly rebuilt router generates **all of its own private keys locally**. Private keys never leave the host that owns them — no peer router ever generates or stores another router's private key (preventing a single later compromise from owning both routers).
4. **Out-of-band admin verification:**
   - Surviving peers never auto-accept new keys over the network.
   - An administrator verifies the rebuilt router's new **public key fingerprint** directly through a trusted out-of-band console, pairs it fresh with surviving peers, brings it back online as **standby** first, and confirms a clean rotation (`tick` advance + matching `psk_fingerprint`) plus live tunnel ping before restoring full redundancy.

---

## 4. Post-Lattice Crypto Agility (CNSA 2.0 / AI-Assisted Cryptanalysis Readiness)

- **Key exchange (already live in `v0.3.3`):** Q Weave avoids a lattice-only single point of failure by interleaving lattice-based **`ML-KEM-768` / `ML-KEM-1024` (FIPS 203)** with code-based **`X25519+HQC-128`** across every cycle.
- **Signatures & authentication (`v0.4` planned):** Add hash-based **`SLH-DSA` (FIPS 205)** as a non-lattice signing suite alongside `ML-DSA-65` (FIPS 204), so neither key agreement nor inner authentication relies exclusively on lattice math.
- **Optional Hardware QKD / HSM Entropy (`ETSI GS QKD 014`, `v0.4` plugin):** Because Q Weave's Layer B uses a pluggable provider interface, regulated or critical-infrastructure operators who already deploy dedicated fiber QKD appliances or HSMs can mix ETSI GS QKD 014 keys directly into Q Weave's `HKDF-SHA-384` ratchet alongside `ML-KEM` and `HQC-128` — while standard deployments get zero-hardware, zero-data-plane-overhead multi-family PQC on any two Linux hosts.
- **Ongoing crypto inventory:** Track and rotate classical host boundaries (SSH keys, outer mTLS `P-384` certificates, Secure Boot / firmware signatures) as post-quantum OS tooling matures.

---

## Operational Rollout Rule (Verified Live on `v0.3.3`)

- **Responder first, Initiator second:** Always upgrade the listener (`responder`) first so a mixed-version rotation runs cleanly without interrupting the initiator's schedule.
- **Understand what `psk_fingerprint` proves:** `psk_fingerprint` (`HMAC-SHA-384` inside the daemon) proves both Q Weave daemons derived the same PSK. `onBeforeCommit` refuses to advance `tick` if `wg set` fails, and `qweave-monitor` confirms the live Linux WireGuard kernel via `wg show <iface> latest-handshakes` and active tunnel pings.
