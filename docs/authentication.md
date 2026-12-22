# OEP authentication and authorization (draft of the overall design)

[日本語](authentication.ja.md) - until OEP v1 is released the Japanese text is authoritative.

Status: **draft** (not normative). It is not yet in the normative documents. The whole is decided first, then how much of it goes into the normative text.

## 0. Why it is needed

- OEP has no authentication now (transports §1: TCP is used only on a trusted local connection or inside an authenticated tunnel).
  session_id, owner and force only prevent mix-ups; they prove neither identity nor permission (core §6).
- core §4.3 has the opening of an "optional policy decision". A probe MAY refuse requests by a policy such as the transport, the
  authenticated party or a physical presence check, answering unavailable cause 7 (not allowed by policy). fn 0's confirm / list /
  describe / clock / lock_state are never refused. The authentication method, its operations and declarations are not mandatory
  features of the core; a transport or an extension defines them. This design sits on that opening.
- A setting's secret (a Wi-Fi passphrase) is readable over no transport (core §13.5). An exported file keeps only that it is
  there, and on import the host gives it separately. With authentication, who may rewrite it can be decided by transport and party.

## 1. What is protected, from whom, and what is not

| Protected | If lost |
|---|---|
| The target (the debug wire) | Reading (firmware leaked), writing (firmware tampered with, bricked), reset |
| The target's electrical side (gpio, uart, output idle) | Wrong driving breaks the target or the fixture |
| The probe's settings | Wi-Fi credentials leaked, disable lifted (pins that must not be touched driven), the pass-through's destination changed |
| Captured data (capture, console) | Secret signals or logs leaked |
| The probe itself (restart, firmware update) | Stopped, taken over |

| Party | Transport | In this design |
|---|---|---|
| A third party on the same LAN | TCP | Protected (the main party) |
| A legitimate user's mix-up or slip | Any | Protected (permissions are separated) |
| Another program on the same PC | USB, serial | Separated by permission (OS permissions are separate) |
| A person who can touch it | USB, buttons, flash | **Not protected**: they can rewrite the firmware (DFU, BOOTSEL) or read the flash. That needs the chip's secure boot and flash encryption, outside OEP |

## 2. Levels of permission

The levels are in three layers. A lower layer is reached only through the one above.

### 2.1 The transport layer (connection)

- For each transport the probe holds "what is allowed without authentication" (the policy of §5).
  Example: USB is trusted (everything without authentication); TCP allows only discovery without authentication.
- Authentication is done over the transport, and that transport (for TCP, one connection) has "who" (a principal). It goes when
  the transport closes.
- Discovery (confirm, list, describe, clock, lock_state) is answered without authentication (core §4.3 as it is). The information
  describe shows (model, unit_id, interfaces, settings' names) is treated as information that may leak (§9 issue 1).

### 2.2 The session layer (lock)

- open (taking the lock) needs the transport's principal to have `operate` or more.
- A session remembers the principal that opened it. A request with that session's id is accepted only from a transport of the same
  principal (a session_id seen on the wire cannot be used from another transport).
- force (taking the lock away) needs a stronger permission than the side it is taken from, or `admin`.
- The rules of lease expiry and end stay as they are.

### 2.3 The operation layer (inside an interface)

The kind of permission each operation needs is decided in the registry. The kinds (capabilities):

| Kind | Examples |
|---|---|
| `observe` | Lock-free read-only ops (status, streams, marks, network, the non-secret part of get), receiving notifications |
| `operate` | open, plan, gpio input, uart receive, capture, reading the console, debug attach and reads |
| `drive` | gpio output, uart send, output idle, writing to the console, target reset |
| `write-target` | Writing the target's memory and flash, running abstract commands, dmi / ADI writes |
| `configure` | set / unset / save / erase of the settings (core §13) |
| `admin` | Managing credentials, restart, allowing a firmware update, returning to the factory state, forcing someone else's lock |

- Within one interface they differ by op (example: riscv-dm's read_block is operate, write_block is write-target). Those that change
  with the arguments (example: a raw dmi request's reads and writes) have the decision rule written in the interface's document.
- The kinds do not include each other (having drive gives no write-target). A role (§3) is a set of kinds.
- When one is missing: rejected unavailable cause 7, with a TLV giving the missing kind (a new tag).

## 3. Roles and credentials

- A role is a named set of kinds. The standard roles:
  - `viewer` = observe
  - `operator` = observe + operate + drive
  - `engineer` = operator + write-target
  - `owner` = everything (configure and admin included)
- A credential has one role. A probe can hold several credentials (the probe declares how many).
- **A credential is a key** (32 random bytes), not a password a person remembers. The reason: a key cannot be found by brute force
  from recorded traffic (a password can be found by a dictionary from a challenge-response record). A person's password is used on
  the host side to wrap the key (the OS keyring, a file encrypted with the password).
- Registering a key (pairing) is done only over a trusted transport (USB) and needs `admin` (the first one under the initial
  state of §6).
- The probe keeps not the key but a verifier derived from it (reading its flash does not leak another probe's key. Impersonating
  the same probe cannot be prevented against a party that can read its flash: §1).

## 4. The authentication procedure, and protecting the requests after it

### 4.1 Authentication (per transport)

1. host: auth_begin (the credential's id)
2. probe: a random nonce_p
3. host: nonce_h and HMAC(key, "OEP-auth" | nonce_p | nonce_h | the transport's information | unit_id | boot_id)
4. probe: verifies, and returns HMAC(key, "OEP-auth-ok" | ...) (mutual authentication: the host also tells a fake probe apart)
5. Both derive the transport's key: K = HKDF(key, nonce_p | nonce_h)

Failures are counted, and repeated ones are made to wait (§7).

### 4.2 Protecting requests and answers (TCP and other transports where eavesdropping and injection are possible)

- After authentication, every message on that transport carries a MAC (requests, answers and notifications). The MAC is made from K
  and a per-transport sequence number; a number that goes back or skips is dropped (preventing injection and replay).
- Protecting secret contents (a secret's value, captured data) also needs encryption (AEAD, for example ChaCha20-Poly1305).
  A declaration chooses "MAC only" or "encryption too".
- Another option is to wrap TCP in TLS 1.3 (PSK) instead (§9 issue 3).

### 4.3 USB and other trusted transports

- If the policy (§5) says "everything without authentication", nothing is done (as now).
- If the policy asks for authentication, only §4.1 is done and no MAC is added (eavesdropping and injection are treated as a matter
  inside the OS).

## 5. Policy (per probe, set by admin)

- The "role without authentication" per kind of transport (example: USB = owner, a serial port = operator, TCP = none).
- What happens while there is no credential at all (the initial state, §6).
- Operations that need a physical presence check (a button) (example: clearing the credentials).
- The policy and the credentials are kept in a store separate from the settings (core §13) (not part of the settings' export and
  import).

## 6. The initial state, and when it is forgotten

- **As shipped (no credential)**: no authentication on any transport. TCP is not enabled, though (there is no Wi-Fi item either).
  The same behaviour as OEP now.
- When the first credential is registered, the policy's defaults (USB = owner, TCP = none) take effect.
- **When forgotten**: the credentials and the policy are cleared by a physical means (booting with a button held, clearing the store
  by rewriting the firmware, and so on; documented per probe). Whether the settings (core §13) are cleared too can be chosen.

## 7. Failures and records

- Authentication failures are counted per transport, and repeated ones delay the answer (slowing brute force).
- Optional: admin can read the latest authentication successes and failures (time by the probe's clock, which transport).

## 8. Links to the existing specification

| Place | What changes |
|---|---|
| core §4.3 | Policy decision cause 7 gets a TLV with the missing kind. The order of the decisions stays (after the header, before the resend and session decisions) |
| core §6 | A session remembers its principal and refuses requests from another principal's transport |
| core §7.5 | fn 0's describe declares whether there is authentication, its method and a summary of the policy per transport |
| transports §1 | TCP's caution becomes "on a probe that declares authentication and protection ...". How TLS is handled |
| registry | The kind each op needs. The authentication ops and tags |
| core §13 | set / unset / save / erase of the settings need `configure`. A secret is returned to no principal (as now) |
| restart, firmware update | `admin`. USB DFU is outside OEP, so whether DFU is accepted is the probe's policy (§9 issue 4) |
| Broker | The broker connects to the probe with its own credential and authenticates the hosts under it itself |

## 9. What to decide (issues)

1. **Discovery information**: whether describe (unit_id, interfaces, settings' names) may be shown without authentication. core §4.3
   never refuses discovery now.
2. **Granularity of permissions**: whether the 6 kinds of §2.3 are right. Whether the per-op assignment is held in the registry or
   written in the interface documents.
3. **Protecting TCP**: whether OEP itself defines MAC / AEAD, or leaves it to TLS 1.3 PSK. The former fits small MCUs more easily;
   the latter already has implementations (ESP32's mbedTLS) but needs much memory per connection.
4. **Firmware update**: DFU (P4) and BOOTSEL (RP2) are outside OEP. Whether a probe with authentication can open DFU temporarily
   under `admin`, or keeps it always open. Against a party who can touch it, neither protects (§1).
5. **Small models**: a model like the CH32X035 has no authentication (declares none). Whether "then it has no TCP" becomes the rule.
6. **The range for v1**: whether only the declaration and the decision's opening go into v1 and the method is added later, or all
   of it goes into v1.

## 10. Implementation weight (rough, not measured)

| Part | Rough size |
|---|---|
| HMAC-SHA256, HKDF | A few KB (ESP32 / P4 / RP2 have libraries; the CH32X035 has no room) |
| AEAD (ChaCha20-Poly1305) | A few KB |
| TLS 1.3 PSK (mbedTLS) | Tens of KB of code, tens of KB of RAM per connection (3 connections are heavy on an ESP32) |
| Storing credentials and policy | Tens of bytes each |
