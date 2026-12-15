# Syncron

**Syncron shows what a set of recordings reliably establishes: the order of events, and where evidence is missing. It does not decide fault.**

Phones in the same place record the same moment. Syncron lets them pool their footage with each person's consent, proves the footage was not altered afterward, and aligns the clips on one timeline with stated uncertainty.

---

## The problem

In a public dispute, the account that wins is usually the one with the best-timed clip.

- Footage often starts late.
- Phone clocks drift.
- Trimmed clips sit on separate phones, and nobody can see what was cut.

Investigators currently line clips up by hand. A person who is wrongly blamed has no way to show that a clip is incomplete or out of order.

## Who it's for

- **People who have been wrongly blamed**, who need footage that holds up.
- **Police and investigators**, who align clips by hand today.
- **Insurers**, who face the same problem with claims.
- **Event security**, who collect clips from many angles after an incident.

## What Syncron does and does not claim

| Syncron establishes | Syncron does not |
|---|---|
| The order of events, where the recordings support one | Decide who was at fault |
| That a clip was not edited, reordered or deleted after capture | Prove that a clip is authentic |
| That a given hash existed by a given time | Score how trustworthy a clip is |
| Where evidence is missing, and why | Fill gaps with guesses |

When two events' time estimates overlap, Syncron reports the order as **undetermined**. Corroboration between clips is shown as a relationship, not a score.

---

## How it works

### Sessions and consent

- One person starts a session. Nearby adults join with no codes or QR scans.
- Four permissions are kept separate: **joining**, **contributing**, **replicating** and **investigator access**.
- If someone declines to upload, that shows up as a gap in the record.

### Integrity and time

- **Hash chain.** Each phone chains the hash of every video chunk to the one before it. Any edit, reorder or deletion breaks the chain and is detected.
- **Checkpoint swaps.** Phones exchange checkpoints every few seconds. This gives independent evidence of *when* hashes existed. It is not evidence of authenticity.
- **Registration and inventories.** Phones register on joining and sign periodic inventories of what they hold, so a dropout is recorded when it happens.
- **Shared-sound alignment.** Clips are aligned using sounds that several phones heard. Each alignment carries a confidence interval. Overlapping intervals mean the order cannot be determined.

### Server and portal

- Phones share **manifests, fingerprints and thumbnails** first.
- Low-bitrate video segments are copied only if they are needed and permitted. They are sealed with revocable session keys.
- The server issues **signed receipts** and keeps an **append-only log**, which is anchored externally.
- Investigators review a **timeline**, a **camera map** and a **coverage table**, then export a **verifiable bundle**.

```mermaid
flowchart LR
    A[Phones record video and audio] --> B[Hash chain per phone]
    B --> C[Checkpoint swaps between phones<br/>over Bluetooth LE / Wi-Fi Direct]
    C --> D[Manifests, fingerprints, thumbnails<br/>shared with server]
    D --> E[Low-bitrate segments<br/>only if needed and permitted]
    D --> F[Signed receipts and<br/>append-only log]
    E --> F
    F --> G[External anchor]
    F --> H[Investigator portal<br/>timeline, camera map, coverage table]
    H --> I[Verifiable export bundle]
```

---

## Labels

Every item in a session carries one of these labels.

| Label | Meaning |
|---|---|
| **Local integrity-verified** | The phone's hash chain checks out. |
| **Externally anchored** | The record appears in the server's append-only log, which is anchored outside the system. |
| **Incomplete** | Some footage is missing, from a declined upload or a dropout. |

---

## What the phone does

| Component | Role |
|---|---|
| **Camera** | Records the scene. |
| **Microphone** | Fingerprints shouts, impacts and horns so phones can share timing. |
| **Sensors** | GPS, compass heading and motion context. |
| **On-device AI** | Detects audio events and estimates time offsets between clips. |
| **Peer radio** | Bluetooth LE and Wi-Fi Direct for discovery, checkpoints and transfer. Works offline. |

---

## Principles

1. **Order, not fault.** Syncron reports what the recordings support and stops there.
2. **Consent is granular.** Joining a session does not grant upload, replication or investigator access.
3. **Gaps are evidence.** A declined upload or a dropout is recorded, not hidden.
4. **Uncertainty is stated.** Alignments carry confidence intervals, and overlaps are reported as undetermined.
5. **Time evidence is not authenticity evidence.** Checkpoints show when a hash existed, nothing more.
