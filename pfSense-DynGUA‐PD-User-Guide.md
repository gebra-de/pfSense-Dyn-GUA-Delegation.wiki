# DynGUA-PD — User Guide

**Release:** 0.8.1_9 Beta RC3 · **Platform:** pfSense CE 2.9.0

DynGUA-PD manages downstream IPv6 prefix delegation on pfSense using native Track Interface configuration, Kea DHCPv6 and pfSense lease routing. This guide covers initial configuration, pool selection, assignment management and troubleshooting.

> [!WARNING]
> This is pfSense third-party software. Back up your pfSense configuration before installation or changes, and validate the setup in a test environment first. Automatic recovery from all ISP renumbering, WAN failures, reboots and service reload sequences is fully tested but not verified in many setups.

## Contents

- [Prerequisites and installation](#prerequisites-and-installation)
- [Open the WebUI](#open-the-webui)
- [Understand available prefixes](#understand-available-prefixes)
- [Choose a prefix manually](#choose-a-prefix-manually)
- [Create an assignment](#create-an-assignment)
- [Manage existing assignments](#manage-existing-assignments)
- [Resolve conflicts](#resolve-conflicts)
- [Firewall and routing](#firewall-and-routing)
- [Diagnostics and limitations](#diagnostics-and-limitations)

## Prerequisites and installation

Required:

- pfSense CE 2.9.0 or a compatible later version.
- WAN DHCPv6 client receiving an upstream **IA_PD**.
- At least one enabled downstream **Track Interface** with active Kea DHCPv6 and one usable live Kea subnet.
- Reachable Kea DHCPv6 UNIX control socket and Kea Lease Commands support.
- Native pfSense `kea2fib6` integration.
- `socat` (package dependency).

Router Advertisements are optional comparison evidence; they are **not** the authoritative source of the complete upstream IA_PD.

DynGUA-PD is not yet in the official pfSense package repository. Obtain the package and its SHA256 checksum from the **signed beta-rc3 release assets**. Verify the checksum **against the separately published trusted value** before installation:

```sh
sha256 pfSense-pkg-dgpd-0.8.1_9.pkg
pkg add -f ./pfSense-pkg-dgpd-0.8.1_9.pkg
```

The first command computes a hash; it does not by itself establish authenticity. Back up the pfSense configuration before installation.

Configure WAN DHCPv6, the downstream Track Interface and native Kea DHCPv6 first. DynGUA-PD does not replace those services.

## Open the WebUI

Navigate to **Services → Dynamic GUA-PD**.

<img width="1190" height="768" alt="dyngua-pd_dashboard" src="https://github.com/user-attachments/assets/1dc85bc6-e76d-4a77-be57-7ac4d1b25c1a" />


The page has these key fields:

| Field | Meaning |
| --- | --- |
| **Available Prefixes** | Unreserved proposal and expandable candidate lists by prefix length |
| **Current Assignment** | DGPD ownership, status, assigned pool and native DHCPv6 link |
| **Interface for Delegation** | Eligible downstream Track Interface, e.g. `OPT2` |
| **Upstream Pool** | Detected upstream IA_PD; read-only |
| **PD Pool Prefix** | IPv6 network address for the pool, without `/length` |
| **Pool LEN** | Length of the complete pool delegated by Kea to one downstream router |
| **Allow Interface Management** | Explicit authorization for DGPD to manage the selected interface |

Only eligible interfaces appear in the selector. Changing the selected interface clears management consent.

## Understand available prefixes

<img width="1020" height="379" alt="prefix_len_selection" src="https://github.com/user-attachments/assets/268c7027-c33b-409d-95f0-1a26e3226146" />

**Available Prefixes** is an inventory of allocator-approved free candidates, not a mandatory choice. The first line, **Proposal (not reserved)**, is only a suggested starting point.

For example, the screenshot shows an upstream `2003:e3:719:4900::/56`, a proposed `2003:e3:719:4980::/58`, and free candidates grouped under `/58`, `/59`, `/60`, `/61`, `/62`, `/63` and `/64`.

The number in parentheses is the **number of available candidate pools of that length**, not the number of downstream clients. Expanding a length shows the individual prefixes. The list is constrained by existing interface networks, address pools, PD pools, leases and other DGPD assignments; consequently the number of free prefixes is not simply `2^(selected_length - upstream_length)`.

> [!IMPORTANT]
> A pool length describes the **entire prefix delegated to one downstream router**, not the prefix size of each LAN behind that router. Plan the size according to the downstream router's network requirements. A `/64` is one subnet; a `/60` contains 16 distinct `/64` subnets.

## Choose a prefix manually

You are **not required to accept the automatic proposal**. You may choose another suitable free candidate or enter a valid prefix yourself:

1. Select the intended downstream interface under **Interface for Delegation**.
2. Expand the desired prefix length in **Available Prefixes** to inspect the currently free candidates.
3. Set **PD Pool Prefix** to the desired network address **without** `/length`.
4. Select its prefix length separately in **Pool LEN**.
5. Check that the network is aligned to the selected prefix length, lies entirely within the current upstream IA_PD, and does not overlap any occupied or reserved space.
6. Authorize interface management and use **Apply Assignment** to request validation; do not assume that a visually plausible address is available.

**Worked example (using the displayed upstream pool):**

| Setting | Example |
| --- | --- |
| Upstream IA_PD | `2003:e3:719:4900::/56` |
| Downstream interface | `OPT2` |
| PD Pool Prefix | `2003:e3:719:4980::` |
| Pool LEN | `/61` |
| Full downstream pool | `2003:e3:719:4980::/61` |

This is the **existing ACTIVE assignment** visible in the screenshot, not a claim that it is a free candidate for a second assignment. The example `/61` provides eight `/64` subnet blocks within the delegated pool. A different free, aligned prefix may be selected instead. All selections are revalidated when applied.

## Create an assignment

<img width="1032" height="336" alt="allow_interface_management" src="https://github.com/user-attachments/assets/732e0dcb-b92c-4efe-bf00-0b8365392eeb" />

1. Confirm the correct downstream interface and the current upstream pool.
2. Optionally click **Propose** to copy a free candidate into the editor. **This does not save or reserve it.** Alternatively choose a pool manually as described above.
3. Check **Allow Interface Management** to explicitly grant DGPD ownership of this interface. Existing native PD assignments are protected until authorization.
4. Click **Apply Assignment**. DGPD revalidates the pool and **stages** the native configuration change; this is **not** the final save.
5. Click **Save Settings**. This runs the native pfSense DHCPv6 save routine, verifies the live Kea pool and finalizes DGPD state.
6. Confirm that **Current Assignment** shows **ACTIVE**, and test the downstream router's IA_PD lease, route and actual IPv6 connectivity.

If an existing delegation will change, acknowledge the **Downstream Impact** warning when presented. Changes may interrupt active downstream clients.

### Assignment states

| State | Meaning |
| --- | --- |
| `UNMANAGED` | No DGPD-owned assignment |
| `PENDING` | Validated operation awaits native save or verification |
| `ACTIVE` | Saved ownership, native configuration and live Kea pool agree |
| `DISABLED` | Native PD pool absent; DGPD reservation retained |
| `STALE` | Saved pool no longer fits the upstream delegation; disabled |
| `CONFLICT` | External native change or another validation conflict blocks safe operation |

## Manage existing assignments

| Action | Effect |
| --- | --- |
| **Enable** | Revalidate and restore a disabled reservation |
| **Disable** | Remove the native PD pool but **retain** the DGPD reservation |
| **Delete** | Remove the native pool and **release** the DGPD reservation after verification |

**Disable** and **Delete** can interrupt downstream connectivity. When an active IA_PD lease belongs to the managed pool, DGPD requires an additional warning confirmation and revokes only leases belonging to that pool. Native pfSense routing integration removes their routes.

## Resolve conflicts

| Action | Use when |
| --- | --- |
| **Recover** | A staged native save was interrupted; correct the cause first |
| **Restore Assignment** | Replace an external native change with the last saved DGPD assignment |
| **Accept Native Change** | Adopt a complete, upstream-contained, aligned, collision-free native assignment |
| **Release Ownership** | Stop DGPD management **without changing** the current native DHCPv6 configuration |
| **Acknowledge Notice** | Confirm review of a persistent downstream-impact warning |

Do not choose a conflict action blindly. First inspect **Current Assignment**, the upstream pool, the native DHCPv6 settings and the log. Native changes can be adopted only after validation, including agreement with the live Kea configuration.

**ISP renumbering:** If the upstream IA_PD changes, a previous downstream pool may become `STALE`. Confirm the new upstream delegation, inspect the available candidates, and plan a valid replacement. Automatic handling of every renumbering and recovery sequence remains under beta validation. A downstream router may need a DHCPv6-PD renewal or manual reconfiguration.

## Firewall and routing

DynGUA-PD **does not create, modify or remove firewall rules**. A delegated lease and installed route do not themselves authorize traffic. Review relevant interface rules for intended DHCPv6, ICMPv6 and forwarded IPv6 traffic.

DynGUA-PD maintains native aliases for administrator-defined rules:

- `DGPD_<INTERFACE>_PD` — verified active delegated prefix for the managed interface.
- `DGPD_ALL_PD` — all verified active delegated prefixes managed by DGPD.

Aliases may contain prefixes of different lengths. When an assignment is disabled or stale, its interface alias remains but is empty. A deleted assignment's alias can remain empty if referenced by a rule or another alias. Check for obsolete hard-coded prefixes after any renumbering.

Routes for active IA_PD leases use the **native** pfSense chain:

```text
Kea libdhcp_run_script → kea_run6 → kea2fib6.sh → kea2fib6
```

DGPD does not implement a separate route manager.

## Diagnostics and limitations

The native package log is `/var/log/dgpd.log` and can be found **Logging -> Packages** in the WebUI. Enable **Debug Logging** only when collecting diagnostic evidence; disable it during normal operation. Include the installed version, build timestamp and source commit in a bug report.

Before reporting a failure, collect the current assignment state, observed upstream IA_PD, chosen pool and length, whether native save completed, the live Kea pool status and relevant DGPD log messages. Avoid sharing sensitive network configuration publicly without review.

**Beta RC3 limitations:** full automatic handling of every ISP renumber, WAN failure, reboot and service reload remains under validation; historical Kea leases may block reuse; downstream routers may require renewal after prefix changes; external native changes may require explicit conflict resolution.

---

*Guide scope: DynGUA-PD 0.8.1_9 Beta RC3. Screenshots reflect the supplied RC3 WebUI. Validate procedures against the installed build before production deployment.*

