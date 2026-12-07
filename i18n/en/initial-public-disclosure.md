# Initial Public Disclosure

> Version v2.1-en · 2026-12-07 · Status: **P0 public minimum set** (desensitization review passed; open-source arrangements finalized; main site published)
> v1.8 added the hardware probe form factor and figure to the introduction, with a collaboration invitation as the closing; the public package grew to four files, with no change to any boundary.
> v1.9 changed the document license to CC BY 4.0 (attribution is enough; commercial use and adaptation allowed); both licenses permit commercial use; this project currently asserts no patent rights, with any future patent published separately; marks are not covered by any license grant.
> v2.0 added a figure of the probe form factors themselves, separate from the networking figure; the public package grew to five files, with no change to any boundary.
> v2.1 added a figure of the connection positions, showing where four attachment methods sit on the internet path; the public package grew to six files, with internal labels and interface implementation kept private.
> This file only covers "what we are willing to disclose at the start". It is not a product description, a user manual, or a release announcement.
> There are no real keys, real authorization records, real addresses, real node identities, or real topologies here; topic names are used instead of internal labels.

Between local broadband access and the carrier network, we are building network service infrastructure that we can control ourselves: first use probes to make network problems visible, then gradually take on business logic. It is also the infrastructure for peer-to-peer Mesh networking and distributed intelligence — nodes cooperate as peers, inference runs outside, and the edge only performs lightweight sampling.

What is public now is the common language: the four-domain model (observation / contract / inference / execution), the field structure of the nine message contract types, and the staged path and rules for progressive opening. We do not publish anything that would allow direct networking or bypassing of authorization.

If you are working on local network autonomy, peer-to-peer networking, edge sampling, or distributed intelligence, you are welcome to discuss by topic and contribute under the rules.

We also have a hardware probe form factor: lightweight sampling capability made into a directly deployable hardware carrier, so trusted nodes have a real place to land. The three figures below cover only the form factors, the networking relationship, and the connection positions; they give no internal labels, interface implementation, keys, authorization records, or real node information.

<!--FIG:hardware-->

The project has taken initial shape: through the hardware multifunction probe carrier, a local LLM, and a front-end cloud server, we have built a self-service and decentralized distributed networking model across multiple trusted nodes. There are many possible business models ahead. If you are interested in distributed Mesh networks, in building cross-center multi-node networks, or in exploring the next steps of distributed intelligence, please get in touch with us!

## 1. What this file is, and is not

| Is | Is not |
|---|---|
| A first entry point for peers: what the project does, and what rules it follows for integration | A replacement for the full specification |
| Publicizes the interface and language only, not anything that enables direct networking or bypassing of authorization | An operational manual that can be followed to connect to a public network |
| The P0 public version, past O-01, signed off, and published on the main site | A claim of enablement or of passed real-board tests |

## 2. The three-tier opening path

<!--FIG:route-->

First the interface and the language, not the entry point or the running state. A tier is not opened until the one before it passes; "all public content" does not mean "all secrets".

| Tier | Who can see it | In one sentence |
|---|---|---|
| **P0 public minimum set** | Everyone | Gives the common language, to attract peers |
| **P1 controlled contributor tier** | Those who sign the contributor agreement | Gives full documents and a skeleton, so people can verify and contribute |
| **P2 full opening tier** | Everyone | Gates passed; all desensitized content is released |

## 3. What P0 publishes now

| Category | Published | Not published |
|---|---|---|
| Positioning | A network service under our own control between local broadband access and the carrier network; first sense problems, then gradually take on business logic | Any real network location or online node |
| Four-domain model | Observation / contract / inference / execution; M1–M4 forms; DEP-L / S / H tiers | Which nodes are running, and where |
| Contracts | Fields and enumerations of the nine structured message types | Real keys, real authorization records, real values |
| Field dictionary | Labels, types, value ranges, the "no free text" rule | Implementation code that could connect directly |
| Figures | Non-sensitive figures: metric system, four-domain split, heartbeat and messaging, three-tier opening path | Real topology and addresses |
| Governance | Contributing guide, code of conduct, security disclosure channel, licenses | Repository entry is written to the settled rules: GitHub main site, other platforms read-only mirrors |

## 4. The nine contract types and field dictionary

Only structure and purpose are given below, never real values. All fields are structured; there are no free-text fields.

| Contract | Purpose | Main fields (structure) |
|---|---|---|
| `ProbeSample` | One observation reported by a probe | `site_id`, `ts_ms`, `metric_id`, `value`, `schema_ver` |
| `MeasureTask` | A measurement task sent by the backend | `task_id`, `target_id`, `kind`, `deadline_ms`, `schema_ver` |
| `DomainEnvelope` | Envelope for messages between the four domains | `src_domain`, `dst_domain`, `msg_type`, `body_ref`, `schema_ver` |
| `Heartbeat` | Probe liveness and status | `site_id`, `seq`, `state_ms`, `status`, `schema_ver` |
| `AsyncEnvelope` | Bidirectional frame over a single asynchronous connection | `stream_id`, `msg_id`, `kind`, `payload_ref`, `schema_ver` |
| `SourceWindow` | Authorized time window of a source | `source_id`, `window_start_ms`, `window_end_ms`, `scope`, `schema_ver` |
| `SourceSample` | One content summary retrieved from a source | `source_id`, `content_id`, `ts_ms`, `status`, `schema_ver` |
| `SourceContentMeta` | Content metadata | `content_id`, `mime`, `length`, `hash`, `schema_ver` |
| `AccessGrant` | The one access a user authorizes, per occurrence | `grant_id`, `source_id`, `action`, `valid_until_ms`, `revoked`, `schema_ver` |

> `AccessGrant` publishes only the field shape; real authorization records, real keys, and real identities are never published.

## 5. Contributing, conduct, and security disclosure

- **Contributing guide**: The platform and maintenance rights are settled — pull requests on the GitHub main site, reviewed one by one, other platforms are read-only mirrors. Two things are agreed for now: discuss by topic, and do not paste real network values into public material.
- **Code of conduct**: Focus on issues, not people; do not use this for unauthorized access; do not publish other people's real node information.
- **Security disclosure**: Use the repository's security disclosure entry; this file contains no real email address or contact.
- **Licenses settled**: Code is under Apache-2.0 (attribution and NOTICE retention under §4(c)(d)); documents are under CC BY 4.0 (attribution is enough; commercial use, adaptation, and release under other licenses allowed). Both permit commercial use.
- **Patents and marks**: This project currently asserts no patent rights; any future patent will be published separately. The GoMeshdo name and marks are not covered by any license grant.

## 6. The opening gates, in plain language

| Gate | In plain language | If it is not passed |
|---|---|---|
| **O-01 minimum set may be published** | Run a sieve over the small package intended for publication: no real keys, authorization records, addresses, or node identities. Only when there are none may it be released; if there is one, hold it back. | Do not publish; return to internal review |
| **O-02 contributor tier** | An outsider who wants access to the next tier first states the purpose and agrees to follow the rules; the skeleton given can compile but contains no switch for reaching the internet or authorizing access. Only when both hold are full documents and the skeleton given. | Keep only P0 |
| **O-03 full opening** | Core code is released only after real-board runs are complete, threats have been thought through, key management is settled, and key acceptance has genuinely passed. Passing a run does not equal authorization; real values are never published. | Core modules stay in P2 |

O-01–O-03 are **opening gates**: they govern which tier can be disclosed now. The pre-open-source arrangements are settled: platform, licenses, L0 timing, scope of hardware files, maintenance and release rights all have conclusions. Internal labels are not used for them here.

## 7. Never published

- Real `AccessGrant` authorization records, real keys, any "enabled for external use" status.
- Real node identities, real topology, real addresses.
- Any statement that turns "capability verification" into "formally enabled", and any claim of a passed V item.
- The upstream wording on N / A probes regarding "no default route / zero public inbound": what is published is a copy, not a license to change it.

## 8. Relation to the six-tier plan

| Tier | How P0 handles it |
|---|---|
| L0 documents first | P0 publishes only this small package; full documents stay in P1 |
| L1 contracts and fields | P0 publishes field shapes, not real values |
| L2 toolchain | Stays in P1 |
| L3 reference implementation skeleton | Stays in P1; security modules stay in P2 |
| L4 real-board bench data | Only desensitized results; raw records handled after O-03 |
| L5 running services | Stays in P2; real values never published |

## 9. Conclusion

1. P0 gives peers only the language needed to integrate, not anything that enables direct networking or bypassing of authorization.
2. The three tiers open step by step from O-01 → O-02 → O-03; a tier is not opened until the one before it passes.
3. Real keys, authorization records, node identities and topology, and any "enabled for external use" status are never published at any tier.
4. This file is the **P0 public version**; O-01 review has passed and sign-off is complete, the main site is published, and the Gitee mirror awaits synchronization.

## 10. The six files in this public package

Only the six files below are linked here; all are P0 minimum set. No full specification, review material, or real value is linked.

| File | Purpose |
|---|---|
| [initial-public-disclosure.html](initial-public-disclosure.html) | This page, the web version of the disclosure |
| [initial-public-disclosure.md](initial-public-disclosure.md) | The same disclosure as a source file, for review and citation |
| [fig-three-layer-open.svg](fig-three-layer-open.svg) | Three-tier opening path and the O-01–O-03 gate diagram |
| [fig-probe-hardware-public.svg](fig-probe-hardware-public.svg) | Networking: how the three forms become trusted nodes in a multi-node network (public illustration) |
| [fig-probe-form-factor.svg](fig-probe-form-factor.svg) | Probe form factors themselves: wireless / ethernet / USB NIC hardware forms (public illustration) |
| [fig-probe-topology.svg](fig-probe-topology.svg) | Connection positions: where four attachment methods sit on the internet path (public illustration) |

The public entry is `index.html`, which likewise links only these six files; the desensitization review is closed and the open-source arrangements are finalized.

## Appendix A · Version record

| Version | Date | Content |
|---|---|---|
| v1.0 | 2026-12-06 | First draft: P0 public minimum set, field shapes of nine contracts, three-tier diagram, plain-language O-01–O-03, never-published list |
| v1.1 | 2026-12-06 | Added three files to §10 package: this page links only P0 MD / HTML / SVG; no specification, ruling, or boundary changed |
| v1.2 | 2026-12-06 | Synced settled platform / license / release rights: GitHub main site + read-only mirrors, licenses settled, single publisher with per-PR review; no specification or conclusion changed |
| v1.3 | 2026-12-06 | Added project introduction (positioning / four domains / contracts / invitation), word-for-word consistent with the entry page; no specification or boundary changed |
| v1.4 | 2026-12-06 | Simplified numbering on the public surface: bare numbers in text replaced by topic names; no specification, ruling, or boundary changed |
| v1.5 | 2026-12-06 | Synced two settled open-source arrangements; package still links three files, no boundary changed |
| v1.6 | 2026-12-06 | Removed all S labels from the public surface, replaced by topic names; package still links three files, no boundary changed |
| v1.7 | 2026-12-06 | Public surface keeps only the label families actually used; each section explains itself; package still links three files, no boundary changed |
| v1.8 | 2026-12-06 | Introduction added hardware probe form factor and figure, with a collaboration invitation as closing; package grew to four files; no model / price / internal label / real value |
| v1.9-en | 2026-12-07 | English translation of the Chinese original; same content and boundaries; the Chinese original governs where the two differ |
| v2.0-en | 2026-12-07 | Added a figure of the probe form factors themselves, separate from the networking figure; package grew to five files; no specification, ruling, or boundary changed |
| v2.1-en | 2026-12-07 | Added a figure of the connection positions; package grew to six files; internal labels, interface implementation, and real nodes kept private |
