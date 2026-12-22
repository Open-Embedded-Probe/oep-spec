# OEP versions and stability

[日本語](versioning.ja.md) - until OEP v1 is released the Japanese text is authoritative.

Status: **guide** (not normative). It collects the promises about what does not change. The rules themselves are in [OEP core](oep-core.md) (core §2.3, §2.5, §2.8, §7.1, §12) and at the head of the core and of `registry/oep-v1.toml`;
where this page disagrees with them, they are right.


## 1. Things that have a version

| Thing | Where it is carried | When it changes |
|---|---|---|
| **Protocol revision** | The revision in confirm (u8; v1 = 1). Agreed per transport (core §7.1) | When the shape of the core changes, or behaviour that breaks an existing contract changes (core §2.8). Confirm itself, its magic and the 64 byte rule do not change |
| **Interface revision** | The per-fn revision in list (u8) and the per-interface `revision` in the registry | When an existing contract breaks: the fixed parts, mandatory functions, state transitions, resource lifetimes and so on (core §2.8) |
| **Interface name** | list | When the meaning of the interface changes (a different name is a different interface) |
| **Registry schema** | `[registry] schema` (1) | When the layout of the registry file changes (not on the wire) |
| **REGISTRY_HASH** | The generated files | When any byte of the registry changes. It only shows whether the generated code matches the registry and says nothing about compatibility on the wire |
| **Text of the specification** | The commit of this repository (§6) | When normative text or the registry changes |

## 2. The release of OEP v1

OEP v1 is released with version 1.0.0 of `oep-client-python`, which holds the conformance tests. The compatibility promises of §3 to §7 apply from the commit of the
specification that release follows (`tests/vectors/SPEC_COMMIT`) on.

Commits before it are intermediate versions.

- Breaking changes go in **without raising any revision**. Revision 1 alone cannot decide compatibility: two implementations made from
  different commits may both say revision 1 and still not work together. So an implementation of an intermediate version states its commit.
- Numbers removed in an intermediate version may be reused. The specification keeps no migration steps between intermediate versions.
- The existing contracts of the core and transports (messages and frames, the operations of fn 0, discovery and identification, TLVs and unknown
  values, resending, session and lease, the general rules for channels and resources, the common contract of notifications and extensions, and the
  registry numbers, widths and time conditions they use) are the basis for implementations in intermediate versions too. No mandatory operation,
  declaration or state table is added to them; functions are defined in optional interfaces. An existing contract changes only when a
  contradiction is shown, or a counterexample where independent implementations cannot work.

**Language of the documents**: every Japanese document (`.ja.md`) has an English document (`.md`) with the same name without `.ja`, and the two are
maintained together (a change to one is made to the other in the same change). From the release of OEP v1 English is normative and Japanese is the translation.
Before it the Japanese text is authoritative, and each English document says so at its top.

## 3. What does not change after the release

After the release, the following change only by raising a revision:

- The shape of frames: COBS + CRC-16, `length(u16)`, the HID report, the order and length of the header, the 64 bytes before confirm (core §3);
- The shape of messages: the fixed parts of request / answer / event / data, the shape of TLVs and the critical rule, the reject reasons, outcome, the order of refusal (core §2, §4);
- The payloads of interfaces whose names begin with `oep.`: the op tables, fixed parts, TLV tags, events, status, resource lifetimes (`interfaces/oep-if-*.md`);
- **Every number in `registry/oep-v1.toml`**: op, tag, reason, status, enum, `timing`, `limits`, `usb`, interface names and revisions,
  retirements (a value removed after the release stays as retired and is not used for another meaning). The reference firmware's values (max_op_ms, wire times and counts) are outside the specification;
- The normative text of the core, of the `oep-if-*` documents and of dmseq.

An interface change that breaks an existing contract raises the interface revision; a change to the shape of the core or to behaviour that breaks an existing contract raises the protocol revision (core §2.8). Changing something from optional to mandatory is also a breaking change and is not treated as a mere functional addition.

Free even after the release: the guides and the reference numbers in them, tests before an implementation's release, the behaviour of the virtual bench where the specification leaves the choice to the probe,
and each implementation's policy and declared values.

### 3.1 What is fixed on purpose, and why

This shows the boundaries that keep the existing contracts, and where to extend. The rules and reasons for specific operations are in each interface.

| Boundary | Reason | Where to extend |
|---|---|---|
| One lock and one resend ordering state | Keeps the owner and resource lifetimes small | Sharing among several hosts is a broker. Several independent sessions are a new protocol revision |
| list / describe fixed within a boot | Keeps caching and paging consistent | Connections and free capacity are state query ops. Changing the set of offered functions is a restart |
| The shapes of fixed parts and array elements are not extended | The length and meaning are decided from the revision | Optional TLVs, TLVs with an element index, or a new revision |
| Finite number spaces such as op / tag | Each name can be handled by a small parser | Optional additions by the owner, an interface with another name |
| The 64 bytes before confirm and the per-transport frame | Discovery works even before the capabilities are known | A function that needs it uses a larger max_frame. A new list that can be split uses a dedicated query op |
| Authentication and firmware update methods are not made mandatory in the core | Product-specific state is not imposed on the minimal implementation | Authenticated transports, optional policy refusal, dedicated interfaces |

## 4. What can be added without changing a revision

After the release, these are the only ways OEP grows (core §12.1). Adding them changes no revision. Hosts and probes that do not know them keep working (core §2.8):

| Way | Rule |
|---|---|
| Optional request / answer / event TLVs | A new tag in the context of the op. A host skips unknown non-critical tags, and a probe refuses unknown critical tags with unsupported (core §2.2, §2.3) |
| Optional ops and events | Interface ops 0x10 to 0xFF, event kinds 0x01 to 0x7F. Whether they exist is declared in describe (core §2.5, §2.8) |
| New enum values and reserved bits | In requests: a value the definition did not use is refused with unsupported by a probe that does not know it (core §2.5, §4.3). In answers, events and data: it can be added only when the presence, length and position of every field do not depend on that value, the handling of unknown values in core §2.4 is safe, and every field whose meaning depends on that value is ignored or shown raw by a reader that does not know the value (core §2.5). Otherwise a new TLV, revision or interface |
| An interface's reject reasons, unavailable causes and status values | 0x40 to 0x7F (core §2.5, common §3) |
| describe tags | Common 0x01 to 0x3F, interface 0x40 to 0x7E. Like every fixed shape, describe values are not extended (core §2.3, §7.4) |
| Named extension TLVs | Tag 0x7F in any context, `name_len, name, data`. Others can add them under their own reverse-DNS names. They take no number (core §2.2, §12 rule 7) |
| Name lists | Console mechanisms, network ports. Standard names are in the registry, others use reverse-DNS names. The number is the position in the probe's list (core §7.7) |
| Settings items and line names | New items of the core and of `oep.` interfaces (registry settings; the meaning and shape of a name do not change, core §13.1). Others put items in an interface under their own name. Standard line names are in the registry and in the host guide §5.3 (a host convention) |
| New interfaces | `oep.` names go through this repository. Reverse-DNS names by anyone, without registration (core §12) |
| New common operations | The core assigns them to the unassigned 0x03 to 0x0F, and each fn that supports one declares it in ops (core §12.1) |
| New transports | A new transport kind together with its frame scheme (transports §1) |

A probe that raises an interface revision should, where it can, keep offering the old revision under another fn as well (core §2.8), so that old hosts keep working.

## 5. Promises of the registry

- After the release, **keys are not renamed and not removed**. New keys are added (head of the registry). The generated identifiers are made from the keys,
  so code that uses them keeps compiling.
- The value of a key does not change (§3). A value removed after the release stays as retired and is not used for another meaning. To try something, use an interface under your own reverse-DNS name (core §12).
- New table kinds, and new keys of interfaces or ops, are registry changes by pull request (CONTRIBUTING).

## 6. Versions of the specification and the conformance tests

- This repository has neither release versions nor tags. A version of the specification is named by its **commit**.
- **The criterion of conformance to OEP v1 is the conformance tests of `oep-client-python`**
  ([entry point](https://github.com/Open-Embedded-Probe/oep-client-python/blob/main/docs/conformance-checks.md)).
  Their [rule-by-rule table](https://github.com/Open-Embedded-Probe/oep-client-python/blob/main/docs/trace/README.md) ties each normative rule to the
  tests that check it, or to the reason it cannot be tested. The tests pin the reviewed text of the specification by its hash.
- Expected values are made from the clauses of the specification, not from the behaviour of an implementation. After the release, existing expected
  values do not change. An addition of §4 comes with its tests.
- Where a document and the tests disagree after the release, the tests are right and the document is corrected as errata (§7). For a rule without a
  test, the document is right.
- A passing test shows only the items that were run ([conformance](conformance.md)).
- An implementation follows a commit where `python3 tools/oepgen1.py --check` and `python3 tools/oepvectors1.py --check` pass and
  `cd tests && uv run pytest` passes.
- The root **CHANGELOG.md** lists the changes to normative text and the registry, newest first. Wording-only changes may be grouped.
- An implementation writes the commit of the specification it follows (in its README, for example), together with the protocol and interface
  revisions it handles. A probe may also put the commit in the free text `firmware` (0x40) of the fn 0 describe, so that a host can show it when it
  investigates a mismatch.

## 7. Errata after the release

Errata that only fix wording raise no revision. Those that change behaviour are rule changes and follow the revision rules above and [CONTRIBUTING](../CONTRIBUTING.md).
