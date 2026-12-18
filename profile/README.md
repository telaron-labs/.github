<div align="center">

<img src="https://raw.githubusercontent.com/telaron-labs/.github/main/profile/assets/banner.png" alt="Telaron Labs — from orbit to backyard" width="100%" />

<br /><br />

**Independent venture lab.** Small, serious ventures — each built
production-grade and held to the same bar.

</div>

---

## About

Telaron Labs is an independent Australian venture lab building software for two
problems: pets left alone at home with nobody noticing, and the cost and
complexity of connecting networks across clouds. It serves pet-owning
households (Mokii) and cloud platform and infrastructure teams (Telaron Fabric).

## Products

### 🐾 [Mokii](https://mokii.au) — pet-safety app for households

<img src="https://raw.githubusercontent.com/telaron-labs/.github/main/brand/mokii-guardian.svg" alt="Mokii Guardian mark" width="64" align="right" />

When everyone has left home and pets are alone, Mokii notices and escalates to
a circle of people the household chooses (push, SMS, then a call) so someone
checks on them.

- **Platform:** Android; iOS planned next, targeting early 2027
- **Stage:** private alpha on Google Play's internal track; open testing and
  public launch planned for late 2026
- **Built on:** Google Cloud (Cloud Run, Firestore, Firebase)
- **Business model:** household subscription via Google Play, with a free tier
  during alpha

### 🛰️ Telaron Fabric — multi-cloud networking

A multi-cloud networking platform for engineering teams running workloads
across disparate environments (Phase 1: AWS + GCP, Phase 2: OCI, Azure, OVA/Onprem). 
Connecting clouds today usually means stitching
together each provider's managed transit services, paying per-gigabyte
processing fees, and managing routing and security policy separately in every
cloud. Telaron replaces that with a single fabric of lightweight gateways,
deployed and run by an orchestrator, that connects landing zones, routes
traffic between them and enforces network policy written as code.

- **Stage:** pre-alpha. Gateway-to-gateway transit, automated failover and
  policy delivery are working in our Google Cloud development environment.
- **Next:** AWS landing-zone support and cross-cloud routing, then an alpha
  with design partners, including observe-only segmentation analysis.
- **Model:** an open-source gateway with a hosted control plane, plus
  enterprise flow analytics and agentic remediation.

> **🛡️ Telaron Fabric security: stop lateral movement**
>
> AI-assisted attackers move fast and sideways. Telaron's gateways already sit
> on every path between landing zones, so the fabric sees that movement and can
> stop it.
>
> - **Identity-aware policy:** workload identity travels with every packet
>   across clouds, and policy is enforced in eBPF at the edge. It follows the
>   workload, not its IP address.
> - **Observe:** live flows are checked against your firewall rules and ranked
>   by real exposure.
> - **Remediate:** an AI agent traces each risky rule to the
>   infrastructure-as-code that owns it and opens a pull request in your
>   repository. You review it; nothing changes behind your back.
> - **Defend:** active, proactive controls build on that foundation next.
>
> *In design. Observe-only analysis lands first, with the alpha.*

## Team

| Member | Role | Location |
| --- | --- | --- |
| [Julien Bonastre](https://www.linkedin.com/in/julien-bonastre) | Founder; architect and engineer | Melbourne, Australia |

Julien is a hands-on architect and engineer who works across the whole
lifecycle, from architecture and solution design through engineering,
operations and support to deep fault diagnosis. His career spans critical
infrastructure and enterprise IT:

- **Critical infrastructure:** real-time fire and life-safety systems, SCADA,
  controls and industrial automation, and Intelligent Transport Systems,
  including distributed motorway networking and control systems.
- **Distributed systems:** multi-site, containerised real-time monitoring
  platforms built with polyglot services, log analytics and metrics pipelines.
- **Cloud and security:** multi-cloud platforms, network engineering across
  industrial and enterprise environments, zero-trust security and
  everything-as-code.

## Contact

- Mokii support: [support@mokii.au](mailto:support@mokii.au)
- Telaron Fabric: [hi@telaron.io](mailto:hi@telaron.io)

---

<div align="center">

<img src="https://raw.githubusercontent.com/telaron-labs/.github/main/profile/assets/mission-patch.png" alt="Telaron Labs mission patch" width="180" />

<br />

**From orbit to backyard.**

<sub>🇦🇺 Australian made · one crew · Brand assets in [`.github/brand`](https://github.com/telaron-labs/.github/tree/main/brand)</sub>

</div>
