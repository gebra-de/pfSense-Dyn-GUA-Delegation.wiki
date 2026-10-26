# Welcome to the DynGUA-PD Wiki

### Dynamic IPv6 Prefix Delegation for pfSense

**DynGUA-PD** (Dynamic Global Unicast Address Prefix Delegation) brings managed downstream IPv6 Prefix Delegation to pfSense, combining native Track Interface configuration, Kea DHCPv6, and pfSense routing integration.

**One upstream delegation. Multiple downstream possibilities. Managed through the pfSense WebUI.**

[**DynGUA-PD User Guide**](https://github.com/gebra-de/pfSense-Dyn-GUA-Delegation/wiki/pfSense%E2%80%90Dyn%E2%80%90GUA%E2%80%90Delegation-User%E2%80%90Guide)

## Why DynGUA-PD?

IPv6 Prefix Delegation is straightforward when a firewall receives a prefix from its ISP. Delegating parts of that prefix to downstream routers, however, introduces additional challenges—especially when the upstream prefix changes dynamically.

DynGUA-PD was developed to address this gap without replacing pfSense's native DHCPv6 infrastructure.

## What Does It Offer?

- **Intelligent Prefix Allocation** – Discover available IPv6 prefixes, choose suitable delegation sizes, and prevent overlapping assignments.
- **Native pfSense Integration** – Work with Track Interfaces, Kea DHCPv6, and existing pfSense routing mechanisms.
- **Flexible Delegation** – Select from available prefix lengths down to /64 instead of relying on a fixed allocation scheme.
- **Controlled Configuration** – Explicit interface ownership, validated assignments, and separate staging and saving operations.
- **Conflict Detection & Recovery** – Identify stale assignments, external configuration changes, and inconsistent prefix information.
- **Dynamic Firewall Aliases** – Keep administrator-defined firewall rules aligned with verified active delegations.
- **Transparent Diagnostics** – Operational logging, optional debug information, and identifiable package builds.

## Designed for Administrators, Built for Real Networks

DynGUA-PD prioritizes predictable behavior, configuration safety, and integration with existing pfSense services. It does not introduce a separate routing engine or silently take ownership of native configurations.

The WebUI provides guided workflows for creating, modifying, disabling, restoring, and releasing delegated prefixes.

## Project Status

**Current release: Version 1.0.0 for pfSense CE 2.9.0**
> Review the current limitations before deployment.

DynGUA-PD is currently undergoing public beta validation. Automatic recovery from all ISP renumbering and service interruption scenarios is not yet fully qualified.

Explore the [**User Guide**](https://github.com/gebra-de/pfSense-Dyn-GUA-Delegation/wiki/pfSense-DynGUA%E2%80%90PD-User-Guide) for installation, configuration, prefix selection, operational workflows, and troubleshooting.

**Feedback, testing, and technical audits are welcome.**