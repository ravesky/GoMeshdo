# GoMeshdo

[中文](../../README.md) · **English** · [Public entry](index.html)

Between local broadband access and the carrier network, we are building network service infrastructure that we can control ourselves: first use probes to make network problems visible, then gradually take on business logic. It is also the infrastructure for peer-to-peer Mesh networking and distributed intelligence — nodes cooperate as peers, inference runs outside, and the edge only performs lightweight sampling.

What is public now is the common language: the four-domain model (observation / contract / inference / execution), the field structure of the nine message contract types, and the staged path and rules for progressive opening. We do not publish anything that would allow direct networking or bypassing of authorization.

If you are working on local network autonomy, peer-to-peer networking, edge sampling, or distributed intelligence, you are welcome to discuss by topic and contribute under the rules.

We also have a hardware probe form factor: lightweight sampling capability made into a directly deployable hardware carrier, so trusted nodes have a real place to land. The three figures below cover only the form factors, the networking relationship, and the connection positions; they give no internal labels, interface implementation, keys, authorization records, or real node information.

![Three probe hardware form factors (public illustration)](fig-probe-form-factor.svg)

![Hardware multifunction probe carrier and networking relationship (public illustration)](fig-probe-hardware-public.svg)

![Probe connection positions in the network (public illustration)](fig-probe-topology.svg)

The project has taken initial shape: through the hardware multifunction probe carrier, a local LLM, and a front-end cloud server, we have built a self-service and decentralized distributed networking model across multiple trusted nodes. There are many possible business models ahead. If you are interested in distributed Mesh networks, in building cross-center multi-node networks, or in exploring the next steps of distributed intelligence, please get in touch with us!

---

## What is public now

What this repository publishes at present is the P0 minimum set — a first entry point for peers to see what the project does and what rules it follows. It is not a substitute for the full specification, nor an operational manual for connecting to a public network.

The public package (at the repository root) contains:

| File | Purpose |
|---|---|
| `initial-public-disclosure.html` | Web version of the disclosure |
| `initial-public-disclosure.md` | Same source in Markdown, for review and citation |
| `fig-three-layer-open.svg` | Three-tier opening path and gate diagram |
| `fig-probe-hardware-public.svg` | Networking: how the three forms become trusted nodes in a multi-node network (public illustration) |
| `fig-probe-form-factor.svg` | Probe form factors themselves: wireless / ethernet / USB NIC hardware forms (public illustration) |
| `fig-probe-topology.svg` | Connection positions: where four attachment methods sit on the internet path (public illustration) |

First the interface and the language, not the entry point or the running state. A tier is not opened until the one before it passes; "all public content" does not mean "all secrets".

## Three-tier opening path

| Tier | Who can see it | In one sentence |
|---|---|---|
| **P0 public minimum set** | Everyone | Gives the common language, to attract peers |
| **P1 controlled contributor tier** | Those who sign the contributor agreement | Gives full documents and a skeleton, so people can verify and contribute |
| **P2 full opening tier** | Everyone | Gates passed; all desensitized content is released |

## Never published

- Real authorization records, real keys, any "enabled for external use" status.
- Real node identities, real topology, real addresses.
- Any statement that turns "capability verification" into "formally enabled".

See the disclosure for the full rules.

## Participate

- **Contributing guide**: The platform and maintenance rights are settled — pull requests on the GitHub main site, reviewed one by one, other platforms are read-only mirrors. Two things are agreed for now: discuss by topic, and do not paste real network values into public material.
- **Code of conduct**: Focus on issues, not people; do not use this for unauthorized access; do not publish other people's real node information.
- **Security disclosure**: Use the repository's security disclosure entry; this repository contains no real email address or contact.

## Language versions

The Chinese version at the repository root is the original. This English version is a translation for readability. Where the two differ, the Chinese original governs.

## License

This repository uses a dual license, applied by file type:

- **Code** (source, scripts, configuration, contracts, etc.) is under the Apache License, Version 2.0, see `LICENSE`.
- **Documents** (design notes, specifications, disclosures, SVG figures, etc.) are under Creative Commons Attribution 4.0 International (CC BY 4.0), see `LICENSE-DOCS`.

Both permit commercial use and adaptation. For documents, attribution is enough; adaptations may be released under other licenses or privately.

This project currently asserts no patent rights; any future patent will be published separately. The GoMeshdo name and marks are not covered by any license grant. Attribution and ownership are set out in `NOTICE`.
