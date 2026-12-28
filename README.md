# Homelab & Infrastructure

A personal infrastructure portfolio documenting virtualization, storage, self-hosted applications, monitoring, remote access, and operational troubleshooting.

**Colin Skidmore** · [GitHub](https://github.com/colskid) · [LinkedIn](https://www.linkedin.com/in/colin-skidmore/)

My homelab gives me hands-on experience maintaining interconnected services beyond my enterprise IT support role. The work includes Proxmox VM administration, Ceph storage troubleshooting, Linux and Docker maintenance, NAS-backed applications, service monitoring, and controlled migrations.

## Documentation scope

This initial edition summarizes work recorded in my homelab project history through December 2026. It is a historical portfolio, not a fresh audit of the running environment. Outcomes below refer to checks made at the time of the work. Exact hardware specifications, current placement of every VM, and a complete backup inventory are not asserted here.

This is personal work, separate from BMW and Computacenter. Internal addresses, public endpoints, credentials, account details, and raw server logs are omitted.

## Explore

- [Architecture overview](#architecture-overview)
- [Technology and service inventory](#technology-and-service-inventory)
- [Proxmox and Ceph](#proxmox-and-ceph)
- [Linux and Docker operations](#linux-and-docker-operations)
- [Books, audiobooks, and podcasts](#books-audiobooks-and-podcasts)
- [Plex and media services](#plex-and-media-services)
- [Monitoring and remote access](#monitoring-and-remote-access)
- [Container management, home automation, DNS, and photos](#container-management-home-automation-dns-and-photos)
- [CGNAT remote-access workaround](#cgnat-remote-access-workaround)
- [Operational case studies](#operational-case-studies)
- [Change and recovery workflow](#change-and-recovery-workflow)
- [Next documentation improvements](#next-documentation-improvements)

## Architecture overview

The diagram shows logical relationships, not exact VM placement, network segmentation, or a claim that all workloads use the same storage pool.

~~~mermaid
flowchart TD
    Admin[Administrative workstation] -->|Private remote access| Tail[Tailscale]
    Tail --> PVE[Proxmox management]
    Tail --> Utility[Utility services / Homepage]
    PVE --> Cluster[Three-node Proxmox environment]
    Cluster --- Ceph[Ceph distributed storage]
    Cluster --> VMs[Linux virtual machines]
    VMs --> Books[Books services / Audiobookshelf]
    VMs --> Plex[Plex and supporting services]
    VMs --> Monitor[Uptime Kuma]
    VMs --> Utility
    NAS[NAS / NFS storage] -->|Media storage| Books
    Monitor -. Health checks .-> Books
    Monitor -. Health checks .-> Plex
    Monitor -. Cluster health checks .-> Ceph
    Utility -. Status presentation .-> Monitor
~~~

## Technology and service inventory

| Layer | Technologies | Documented work |
| --- | --- | --- |
| Virtualization | Proxmox VE, Linux VMs | VM administration, service placement, maintenance and troubleshooting |
| Cluster storage | Ceph | Monitor quorum, OSD health, placement-group state and recovery checks |
| Shared storage | NAS, NFS | Persistent media storage and application mount validation |
| Application deployment | Docker, Docker Compose | Configuration changes, container recreation, persistent mounts and health checks |
| Container management | Portainer | Docker workload administration and inspection |
| DNS filtering | AdGuard | DNS service and filtering within the homelab |
| Photos and videos | Immich | Self-hosted media management and synchronization troubleshooting |
| Remote media access | Windscribe, OpenVPN, GL.iNet Brume 2 | Forwarded Plex access around upstream CGNAT |
| Book services | Audiobookshelf | Application upgrades, libraries, podcasts, user/progress preservation |
| Media services | Plex, Tautulli, Sonarr, Radarr, Prowlarr, Zurg | Maintenance, diagnostics, monitoring and staged media-path migration work |
| Observability | Uptime Kuma, Homepage | Health monitors, status-page organization and dashboard integration |
| Private access | Tailscale | Remote connectivity troubleshooting and application host validation |
| Home automation | Raspberry Pi, Homebridge | Separate [Homebridge setup project](https://github.com/colskid/homebridge-setup) |

Shelfmark integration and a VM update approval bot also appear in the project history. Their complete deployment and acceptance status has not been established for this edition, so they are not presented here as fully verified finished projects.

## Proxmox and Ceph

The documented cluster includes three Proxmox nodes and Ceph storage. A November 2026 recovery snapshot showed three monitor daemons in quorum, three OSDs up and in, and 33 placement groups active and clean, with three also performing deep scrubs.

Operational focus:

- Distinguish a cluster availability fault from a maintenance warning.
- Check monitor quorum, OSD availability, placement-group state, and remaining warnings separately.
- Use monitoring alerts as a starting point, then inspect the storage system’s own status.
- Follow recovery with persistence checks rather than assuming a running fix will survive a reboot.

An OSD keyring repair restored the running cluster during the documented incident. The remaining warning concerned overdue deep scrubs; scrubs were in progress at the last captured check. A final HEALTH_OK result and reboot-persistence test are not claimed here.

## Linux and Docker operations

Maintenance work includes Ubuntu package updates, Docker and Compose updates, application container recreation, and post-restart checks.

A documented books-server maintenance window completed OS package updates, updated Docker and Compose, rebooted the VM, and verified that Audiobookshelf restarted and its endpoint returned HTTP 200. A separate Ubuntu release upgrade was deliberately left outside that change.

For application changes, I focus on:

1. Identifying the service, configuration, dependencies, and persistent data before editing.
2. Saving the existing configuration and recording a rollback path.
3. Recreating only the affected container where possible.
4. Checking container health, logs, mount mappings, and the application endpoint.
5. Confirming that user-facing state remains intact.

HTTP 200 and a healthy container are useful service checks; they do not replace testing the task an actual user needs to perform.

## Books, audiobooks, and podcasts

Audiobookshelf runs in Docker on a dedicated books VM with NAS media mounted through NFS. The documented layout separates ebooks, audiobooks, and podcasts.

Work covered in the project history:

- Updating Audiobookshelf while preserving its configuration and media mounts.
- Maintaining the host OS and container tooling.
- Adding a separate podcast library with a persistent NAS-backed mount.
- Verifying that the new mount was writable.
- Comparing existing library records, user accounts, and listening-progress records before and after the podcast-library change.
- Keeping podcast downloads and retention as explicit per-podcast decisions.

**Verified outcome of the podcast change:** the library and mount were created; existing libraries, users, and progress were preserved. No podcast feeds or episodes were added during that setup, so an end-to-end podcast download test is not claimed.

Application configuration/database backups and media-file backups serve different purposes. A backup of settings or listening progress should not be described as a backup of the NAS media library.

## Plex and media services

Plex work spans server maintenance, remote playback investigation, supporting services, and staged migration between legacy and newer media paths.

The migration work emphasizes continuity:

- Compare application records and readable source paths before changing references.
- Preserve existing Plex item identity where possible.
- Quarantine candidates that fail pre-change checks instead of modifying them blindly.
- Validate playback-related paths and queue state after bounded changes.
- Retain compatibility paths until dependency reconciliation is complete.

One recorded movie batch migrated eight candidates and quarantined two before mutation because source reads failed. Another TV-library audit found that some shows still depended entirely on legacy paths. Those results argue for staged reconciliation, not broad cleanup or a claim that migration is complete.

Remote streaming checks distinguish host/app availability from actual playback quality. An off-network session must still be checked for direct versus indirect connectivity, transcoding, and buffering; green uptime checks alone do not prove smooth streaming.

## Monitoring and remote access

### Uptime Kuma and Homepage

Uptime Kuma monitors services and presents status through a page also consumed by Homepage. A documented dashboard discrepancy was caused by the dashboard reading an outdated status-page organization.

The fix aligned the published groups with the newer layout without changing monitor targets, dependencies, or historical monitoring data. At the verification point, the card showed 26 sites up and zero down. This is an incident-time result, not a live uptime claim.

### Tailscale

Tailscale provides private remote access to homelab services and management interfaces. One Homepage issue required an application-level allowed-host change rather than a network or VPN redesign.

The documented fix added the intended private-access host to the explicit allowlist, preserved the existing entries, and recreated only the Homepage container. LAN access and the private-access host were checked successfully. No wildcard host rule or broader public exposure was introduced.

## Container management, home automation, DNS, and photos

The lab also includes Portainer, Homebridge, AdGuard, and Immich, extending the environment beyond media services into application administration, home automation, network services, and personal data management.

### Portainer

Portainer provides a management interface for Docker workloads. It complements Docker Compose and command-line troubleshooting by making container state, logs, and deployed workloads easier to inspect. Persistent volumes and deployment configuration remain important when updating or recreating applications.

### Homebridge

Homebridge connects compatible home automation integrations to Apple Home. My separate [Homebridge setup project](https://github.com/colskid/homebridge-setup) documents the Raspberry Pi setup. This adds practical experience with an always-on service whose availability affects everyday household use.

### AdGuard

AdGuard provides DNS filtering within the homelab. It adds a network-service dependency to troubleshooting: client DNS configuration, name resolution, and filtering behavior must be considered alongside application and network availability.

### Immich

Immich provides self-hosted photo and video management. Work with this service includes Docker Compose deployment and investigating synchronization behavior. Its application database, configuration, and original media have distinct preservation requirements; storing photos in the service alone does not establish a tested backup and recovery process.

## CGNAT remote-access workaround

### Constraint after moving

After moving into an apartment, the upstream connection used carrier-grade NAT (CGNAT). Local router port forwarding could not provide a directly reachable inbound path to Plex through the upstream NAT. Plex remote access was limited to an indirect/relay connection.

### Implemented approach

I used a Windscribe static public endpoint with port forwarding and an OpenVPN client on a GL.iNet Brume 2 gateway. The gateway forwarded the incoming Plex TCP connection to a second, VPN-facing network interface on the Plex VM. The VM retained its normal LAN interface for local access.

~~~mermaid
flowchart LR
    Remote[Remote Plex client] --> Public[Windscribe static public endpoint]
    Public -->|Forwarded Plex TCP traffic over OpenVPN| Gateway[GL.iNet Brume 2]
    Gateway -->|DNAT to VPN-facing interface| VPN[Plex VM eth1]
    LAN[Local clients] --> Local[Plex VM eth0]
~~~

The setup used destination NAT for the inbound service path and masquerading for the VPN return path. Troubleshooting required checking the provider's forwarding configuration, tunnel state, gateway rules, VM interfaces, and return routing together.

### Recorded outcome and lessons

Plex reported **Fully Accessible** during the documented checks with the VPN interface active. This records the result of that setup; current availability, throughput, and long-term reliability have not been retested for this portfolio.

The project demonstrates working through an upstream network constraint, tracing traffic across multiple routing and NAT boundaries, and preserving local access while adding a separate remote path. Tailscale serves a separate purpose for private administrative access; it is not the public Plex forwarding path described here.

## Operational case studies

These summaries describe actual recorded work, with identifying infrastructure details omitted.

### 1. Dashboard unavailable over private remote access

**Symptom:** Homepage worked locally but returned a host-validation error through its Tailscale address.

**Investigation:** confirmed the service and Compose file, compared local and remote Host-header behavior, and found the remote host missing from the application’s allowed-host list.

**Change:** backed up the configuration, added the specific missing host, and recreated only Homepage.

**Validation:** successful local and private-access HTTP responses, healthy container, and no repeat host-validation error in the checks. Unrelated services were left running.

**Skill demonstrated:** separating application configuration from transport connectivity, making a narrow fix, and validating both access paths.

### 2. Ceph reported down by monitoring

**Symptom:** monitoring indicated a storage-cluster problem.

**Recovery evidence:** after an OSD keyring repair, the status showed all three OSDs up/in and placement groups active/clean. The remaining warning concerned overdue deep scrubs, which were already running.

**Remaining follow-up:** confirm scrub completion and verify that OSD activation recreates valid keyrings after a planned reboot.

**Skill demonstrated:** interpreting layered storage health and distinguishing restoration of availability from full incident closure.

### 3. Add podcast storage without disturbing existing users

**Goal:** create a separate podcast library backed by NAS storage.

**Change:** captured a pre-change snapshot and backup, added the persistent mount, briefly restarted Audiobookshelf, and created the library.

**Validation:** mount writable; existing libraries, users, and progress compared successfully against the snapshot. No episodes were acquired during the change.

**Skill demonstrated:** persistent storage configuration, controlled application changes, and validation of user state.

### 4. Dashboard status disagreed with monitoring

**Symptom:** Homepage displayed outdated counts despite the newer Kuma monitors being healthy.

**Change:** aligned Kuma’s public status-page groups with the intended dashboard view while retaining monitor targets, dependencies, and history. Restarted Kuma to clear the cached page configuration.

**Validation:** the Homepage card reflected the updated 26-up/zero-down result at the time of verification.

**Skill demonstrated:** diagnosing stale presentation data without treating it as a service outage.

### 5. Media migration encounters unreadable sources

**Goal:** migrate a bounded set of media references while preserving existing application state.

**Decision:** skip candidates that fail source-read checks before mutation; do not treat every failure as permission for broad retries or deletion.

**Recorded outcome:** eight movie candidates migrated; two quarantined before changes; existing identity checks and service health passed. Wider TV reconciliation remained incomplete.

**Skill demonstrated:** bounded automation, preflight checks, failure isolation, and honest reporting of partial completion.

## Change and recovery workflow

| Stage | Questions and evidence |
| --- | --- |
| Scope | Which service and dependencies are involved? What user-visible behavior is affected? |
| Baseline | What do the service status, logs, storage mounts, and endpoint checks show? |
| Preservation | Which configuration or application state needs a snapshot or backup? Is media data backed up separately? |
| Plan | What is the smallest change? What will be interrupted? How can it be reversed? |
| Execution | Apply only the approved change; retain the previous configuration. |
| Validation | Check service health, endpoints, storage, application state, and the original user task. |
| Closure | Record results, limitations, rollback notes, and outstanding follow-up. |

### Reusable change record

~~~text
Service / date:
Goal and impact:
Observed baseline:
Dependencies and persistent data:
Backup or snapshot location (private record):
Planned change:
Rollback steps and trigger:
Actions performed:
Validation results:
User-facing task tested:
Known limitations / follow-up:
~~~

## Next documentation improvements

- Add a verified hardware inventory and current VM placement map.
- Add sanitized configuration examples that have been checked against a personal test deployment.
- Document backup coverage, restore tests, and recovery objectives separately for each service.
- Capture final Ceph scrub completion and reboot-persistence evidence if available.
- Document the VM update approval bot and Shelfmark only after confirming implementation and acceptance results.
- Add lab screenshots and selected diagnostic output after removing identifying details.

No live infrastructure was changed to produce this repository. This edition documents prior work; it does not include deployment-ready configurations or scripts.
