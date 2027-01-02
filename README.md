# Awesome Proxmox VE Virtualization

> A list of Proxmox VE related software, tools and documentation. This project is not affiliated with Proxmox.

[![Awesome](https://awesome.re/badge-flat2.svg)](https://awesome.re)
[![GitHub License](https://img.shields.io/github/license/alexgoesgit/awesome-proxmox-ve-virtualization)](https://github.com/alexgoesgit/awesome-proxmox-ve-virtualization/blob/main/LICENSE)
[![GitHub last commit](https://img.shields.io/github/last-commit/alexgoesgit/awesome-proxmox-ve-virtualization)](https://github.com/alexgoesgit/awesome-proxmox-ve-virtualization/commits/main)
[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg?style=flat-square&logo=github)](https://github.com/alexgoesgit/awesome-proxmox-ve-virtualization/issues)
[![Stars](https://img.shields.io/github/stars/alexgoesgit/awesome-proxmox-ve-virtualization?style=flat-square&logo=github)](https://github.com/alexgoesgit/awesome-proxmox-ve-virtualization)
[![Website](https://img.shields.io/website?url=https%3A%2F%2Fawesome-pve.bitingbytes.de%2F)](https://awesome-pve.bitingbytes.de/)

**Visit the [website](https://awesome-pve.bitingbytes.de/) to search and filter more easily.**

## Contents

* [AI](#ai)
* [API](#api)
* [Autoscaling](#autoscaling)
* [Backup Tools](#backup-tools)
* [CLI & Community Tools](#cli--community-tools)
* [Cluster Tools](#cluster-tools)
* [Desktop Apps](#desktop-apps)
* [Documentation](#documentation)
* [Events](#events)
* [Forums](#forums)
* [Guest Automation](#guest-automation)
* [Infrastructure as Code](#infrastructure-as-code)
* [Inventory](#inventory)
* [Management](#management)
* [Migration](#migration)
* [Mobile Apps](#mobile-apps)
* [Monitoring](#monitoring)
* [Networking](#networking)
* [Proxmox VE](#proxmox-ve)
* [Reporting](#reporting)
* [Smarthome](#smarthome)
* [Security](#security)
* [Storage](#storage)
* [Trainings](#trainings)
* [Tutorials, Blogs & Video](#tutorials-blogs--video)
* [VDI](#vdi)
* [VPS control panels](#vps-control-panels)

## AI

* [mcp-proxmox](https://github.com/antonio-mello-ai/mcp-proxmox) - MCP server for managing Proxmox VE clusters through AI assistants.
* [Proximo](https://github.com/john-broadway/proximo) - MCP server for Proxmox VE, Backup Server, Mail Gateway, and Datacenter Manager with audited trust core (plan, prove, undo, diagnose). MCP + A2A.
* [ProxmoxMCP](https://github.com/canvrno/proxmoxmcp) - Python-based MCP server for interacting with Proxmox hypervisors, providing a clean interface for managing nodes, VMs, and containers.
* [ProxmoxMCP-Plus](https://github.com/RekklesNA/ProxmoxMCP-Plus) - MCP and OpenAPI integration to safely control Proxmox VE VMs, LXCs, backups, and snapshots from LLMs and AI agents.

## API

* [Proxmox API documentation](https://pve.proxmox.com/pve-docs/api-viewer/index.html) - Explore the official API documentation.
* Go
  * [go-proxmox](https://github.com/luthermonson/go-proxmox) - Typed Go client for the Proxmox VE REST API.
  * [Proxmox API Go](https://github.com/Telmate/proxmox-api-go) - Proxmox API in golang. For /api2/json.  
  * [proxmox-apiclient-go](https://github.com/fivetwenty-io/proxmox-apiclient-go) - Typed Go client for the Proxmox VE, Proxmox Backup Server, and Proxmox Datacenter Manager REST APIs.
* Java
  * [Proxmox VE Client API Java](https://github.com/Corsinvest/cv4pve-api-java) - Java API client Libraries.
* Perl
  * [Proxmox Perl API client](https://git.proxmox.com/?p=pve-apiclient.git;a=summary) - Official Proxmox Maintained Perl API.
* PHP
  * [cv4pve-api-php](https://github.com/Corsinvest/cv4pve-api-php) - Proxmox VE Client API for PHP.
* Powershell
  * [PowerShell for Proxmox VE](https://www.powershellgallery.com/packages/Corsinvest.ProxmoxVE.Api/) - CmdLet for PowerShell to manage Proxmox VE.
* Python
  * [proxmoxer](https://pypi.org/project/proxmoxer) - Python wrapper around the Proxmox REST API v2.
  * [proxmox-sdk](https://github.com/emersonfelipesp/proxmox-sdk) - Schema-driven FastAPI package, Python SDK, and CLI/TUI for Proxmox APIs: OpenAPI generation, mock data, SQLite/WAL-backed CRUD operations, typed service facades, and real API connections.

## Autoscaling

* [LXC AutoScale](https://github.com/fabriziosalmi/proxmox-lxc-autoscale) - Resource management daemon specifically designed for Proxmox environments. It automatically adjusts CPU and memory allocations with no downtime and can clone LXC containers based on real-time usage metrics and predefined thresholds.
* [Proxmox VM Autoscale](https://github.com/fabriziosalmi/proxmox-vm-autoscale) - Service that dynamically adjusts your Proxmox virtual machine (VM) resources (CPU cores, RAM) based on real-time metrics and user-defined thresholds.

## Backup Tools

* [Asternodis](https://asternodis.com) - Provides disaster‑recovery orchestration for Proxmox VE. It replicates virtual machines and containers to a secondary site, supports non‑intrusive recovery testing, and executes coordinated failover and failback. It works with any storage backend, including but not limited to ZFS and Ceph
* [Autorpo](https://autorpo.com) - Automatic restore testing for Proxmox and Hyper-V backups.
* [BackupZit](https://github.com/Max-Zit/backupzit) - Free open-source self-hosted backup software: Windows & Linux servers and PCs, Proxmox VE, VMware ESXi and Hyper-V VMs, SQL Server, PostgreSQL, MySQL, NAS and Microsoft 365.
* [BACKUP EAGLE](https://www.backup-eagle.com/product/proxmox) - Backup Monitoring and Reporting. Centralised view of backups, backup system health and backup storage for on-prem and cloud backups.
* [Bacula Enterprise](https://www.baculasystems.com/corporate-data-backup-software-solutions/bacula-enterprise-data-backup-software/features/) - Subscription-based enterprise data backup solution with a Proxmox plugin for the latest PVE releases.
* [BDRSuite](https://www.bdrsuite.com/proxmox-backup/) - Comprehensive backup and disaster recovery solution for virtual, physical, cloud, and SaaS applications with agentless backup for Proxmox VMs ([docs](https://www.bdrsuite.com/technical-documents/), [download](https://www.bdrsuite.com/vembu-bdr-suite-download/)).
* [Catalogic DPX](https://www.catalogicsoftware.com/portfolio/proxmox/) - Integrates seamlessly with Proxmox Virtual Environment (VE). DPX vPlus enables agentless Proxmox backup and recovery.
* [Cloud-PBS](https://cloud-pbs.com/) - Fast, secure and scalable cloud backup server for your Proxmox VE infrastructure.
* [Commvault Backup&Recovery](https://www.commvault.com/use-cases/backup-and-recovery) - Protects VMs hosted in Proxmox Virtual Environment ([docs](https://documentation.commvault.com/v11/software/backups_for_proxmox_vms.html)).
* [cv4pve-autosnap](https://github.com/Corsinvest/cv4pve-autosnap) - Automatic snapshots for VMs and containers with retention policies, via the Proxmox API.
* [FallBCK](https://github.com/OSShield/fallbck) - Application-aware backups for filesystems, databases, Kubernetes, Proxmox VE and Docker hosts, and Microsoft 365, straight into Proxmox Backup Server.
* [Joulenap](https://github.com/Joulenap/joulenap) - Web UI and scheduler for backups to a Proxmox Backup Server that stays powered off: wakes it, runs the backups, prunes, garbage-collects and shuts it down. Any number of PVE hosts and PBS, PBS to PBS sync, notifications.
* [MSP360 Backup for Proxmox](https://www.msp360.com/backup/vm/proxmox-backup/) - Back up Proxmox VE virtual machines with secure, hypervisor-level backup – stored directly to the cloud storage.
* [NAKIVO Backup & Replication](https://www.nakivo.com/proxmox-backup/) - Backup, replication, failover, cloud/tape backup, granular restore, and disaster recovery orchestration for virtual, physical, cloud, and SaaS environments ([trial](https://www.nakivo.com/resources/download/trial-download/), [docs](https://helpcenter.nakivo.com/User-Guide/Content/Home.htm)).
* [PBP - Proxmox Backup Proofing](https://github.com/Breadth-Security/Proxmox-Backup-Proofing) - Automated restore testing for Proxmox VE and Proxmox Backup Server: restores, boots and checks each guest's newest backup.
* [Proxmox Backup Client](https://pbs.proxmox.com/docs/backup-client.html) - Official command-line client for Proxmox Backup Server, including host, VM, and file backups.
* [Proxmox Backup Server](https://proxmox.com/en/products/proxmox-backup-server/overview) - Enterprise backup solution for backing up and restoring VMs, containers, and physical hosts ([download](https://proxmox.com/en/downloads/proxmox-backup-server), [docs](https://pbs.proxmox.com/docs/installation.html)).
* [proxmox-backup](https://github.com/tis24dev/proxmox-backup) - Backup tool for Proxmox PBS & PVE System Files with advanced features and notifications.
* [ProxSave](https://proxsave.dev/) - Proxmox PBS & PVE system files backup. Save your entire environment and restore it at any time.
* [ProxSnap](https://github.com/gyptazy/ProxSnap) - Lightweight CLI tool for auditing and cleaning up snapshots across Proxmox VE clusters.
* [pve-bindsnap](https://github.com/bitranox/pve-bindsnap) - Snapshot LXC containers that have bind/device mounts, which stock Proxmox greys out, via a small AGPL overlay. Can also exclude specific volumes from a snapshot; works with the GUI, API, pct and cv4pve-autosnap.
* [pve-flr-portal](https://github.com/treycentric/pve-flr-portal) - File Level Restore Portal for Proxmox Backup Server.
* [pve-zsync](https://pve.proxmox.com/wiki/PVE-zsync) - Official ZFS replication helper for copying VM and container datasets between hosts.
* [Rubrik Data Protection for Proxmox VE](https://www.rubrik.com/solutions/proxmox-ve) - Rubrik enables you to protect Proxmox workloads with the same immutable, air-gapped architecture used for your VMware, cloud, and SaaS environments—all managed through a single pane of glass.
* [S3 Compatible](https://github.com/sufficit/sufficit-proxmox-s3) - Shared S3 storage for Proxmox VE backups with resumable uploads and SHA-256 verification on restore.
* [Salvanza](https://github.com/Salvanza/salvanza_client) - Open-source backup client for Proxmox Backup Server. Folder and whole-machine backups on Windows and Linux (amd64 and arm64), with a desktop app, background service and command line. Restore, Undelete, Roll back, encryption, deduplication and P2V.
* [SEP sesam for Proxmox Virtual Environment](https://www.sep.de/solutions/proxmox-hypervisor/) - Efficient data protection for virtual machines running on Proxmox VE.
* [ServerCrate](https://servercrate.net/proxmox-backup-server-hosting/) - Hosted Proxmox Backup Server datastores in Los Angeles, from 100 GB, with a backup token that cannot delete or prune.
* [Storware Backup&Recovery](https://storware.eu/solutions/virtual-machine-backup-and-recovery/proxmox-ve-backup-and-recovery/) - Comprehensive data protection for virtual machines, containers, and files on Proxmox VE.
* [Tuxis Proxmox Backup Server](https://www.tuxis.nl/en/proxmox-backup-server) - Tuxis offers Proxmox Backup Server (PBS) as a cloud service with data storage facilities in Ede, Amsterdam, and Düsseldorf.
* [Veeam Backup for Proxmox](https://www.veeam.com/blog/veeam-backup-for-proxmox.html) - Well-known Enterprise backup solution.
* [Vinchin Backup & Recovery](https://www.vinchin.com/proxmox-backup.html) - Secure data protection and disaster recovery for VMs, cloud instances, databases, Exchange, and unstructured data ([trial](https://www.vinchin.com/vinchin-software-documentation-downloads.html), [docs](https://helpcenter.vinchin.com/)).

## CLI & Community Tools

* [cv4pve-cli](https://github.com/Corsinvest/cv4pve-cli) - kubectl-style remote CLI for Proxmox VE with multi-cluster contexts and shell completion.
* [dockur/proxmox](https://github.com/dockur/proxmox) - Full Proxmox VE node running inside a Docker container, for labs and CI.
* [LWS - Linux Web Services CLI](https://github.com/fabriziosalmi/lws) - Unified command line interface for Proxmox, LXC and Docker.
* [pmx](https://github.com/fivetwenty-io/proxmox-cli) - Command-line client for Proxmox VE, Proxmox Backup Server, and Proxmox Datacenter Manager with named contexts and table, JSON, or YAML output.
* [pmxcli](https://github.com/anibalojeda/pmxcli) - AWS CLI-style command-line client for Proxmox VE with searchable API commands, shell completion, VM IP discovery, and offline request previews.
* [Proxhawk-tui](https://github.com/Mrdindon/proxhawk-tui) - A text console for Proxmox VE.
* [ProxMorph](https://github.com/IT-BAER/proxmorph) - CSS themes for Proxmox VE, PBS, and PDM - integrates with the native Color Theme selector.
* [Proxmox Manager](https://github.com/TimInTech/proxmox-manager) - Single-file Bash tool for managing Proxmox VMs and containers.
* [Proxmox VE Helper-Scripts](https://github.com/community-scripts/ProxmoxVE) - Community-driven initiative that simplifies the setup of Proxmox Virtual Environment (VE).
* [Proxmox-Enhanced-Configuration-Utility (PECU)](https://github.com/Danilop95/Proxmox-Enhanced-Configuration-Utility) - Versatile Bash script to simplify and optimize configuration and management of Proxmox VE systems.
* [Proxmox VMID Updater](https://github.com/sannier3/proxmox-vmid-updater) - Interactive Proxmox VM/LXC ID renaming script with automatic logging, safety checks, and storage path updates.
* [ProxMenux](https://github.com/MacRimi/ProxMenux) - Management tool for Proxmox VE that simplifies system administration through an interactive menu.
* [proxtagger](https://github.com/reginleif88/proxtagger) - Lightweight, open-source web interface to bulk manage Proxmox VM and container tags.
* [proxxx](https://github.com/fabriziosalmi/proxxx) - Terminal cockpit for Proxmox VE & Proxmox Backup Server.
* [pvectl](https://github.com/mytechspacexyz/pvectl) - Pure bash CLI tool for Proxmox VE 7.x/8.x/9.x clusters management. No Python. No Go. No SDKs. 
* [PVE-mods](https://github.com/Meliox/PVE-mods) - Small collection of scripts and mods for Proxmox Virtual Environment (PVE).
* [PVE Scripts Local](https://github.com/community-scripts/ProxmoxVE-Local) - Local web UI to browse and run Proxmox VE Helper-Scripts without curl-to-bash from the site.
* [pvetui](https://github.com/devnullvoid/pvetui) - Terminal User Interface for Proxmox Virtual Environment.

## Cluster Tools

* [ProxCLMC](https://github.com/credativ/ProxCLMC) - Lightweight tool to determine the maximum CPU compatibility level supported across all nodes in a Proxmox VE cluster for live migration.
* [ProxLB](https://github.com/credativ/ProxLB) - Application to optimize the distribution of virtual machines across Proxmox cluster nodes for enhanced efficiency and performance.

## Desktop Apps

### macOS

* [Homelab Bar](https://apps.apple.com/us/app/id6842864358) - Paid macOS menu bar app for monitoring Proxmox VE nodes and starting or stopping VMs and containers, with Synology and TrueNAS support.
* [ProxmoxBar](https://github.com/ryzenixx/proxmoxbar-macos) - Native macOS menu bar app for monitoring and controlling Proxmox VE resources.

### Windows & Linux

* [KVM Studio](https://rm-networks.fr/kvm-studio/) - Virtualization workstation and hypervisor dashboard for Linux and Windows: QEMU/KVM virtual machines, network labs, Proxmox VE and ESXi in one window.
* [VirtDeck](https://github.com/mcluremail/virtdeck) - Native desktop client for Proxmox VE: monitoring, VM/container management, backups and direct Proxmox Backup Server integration (PySide6, Windows and Linux).
  
## Documentation

* [10 Ways to Ruin Your Proxmox Setup - And How Not To](https://github.com/SwamiRama/10-ways-to-ruin-proxmox) - Book about 10 common mistakes and how to avoid them.
* [free-pmx](https://free-pmx.pages.dev/) - Insights and guides on Proxmox VE.
* [Proxmox VE Documentation](https://pve.proxmox.com/pve-docs/) - Official Proxmox VE Documentation.
* [Proxmox VE Wiki](https://pve.proxmox.com/wiki/Main_Page) - Official Proxmox VE Wiki.
* [Thomas Krenn Proxmox Wiki](https://www.thomas-krenn.com/de/wiki/Kategorie:Proxmox) - Several articles and howtos related to Proxmox VE.

## Events

* [Proxday](https://www.proxday.de/) - Annual, tech conference focused on the Proxmox VE open-source virtualization ecosystem. Organized by the German IT service provider credativ GmbH.
* [Proxtalks](https://proxtalks.de) - Technical conference dedicated to users and experts of the open-source virtualization platform Proxmox VE.
* [PVEday](https://www.pveday.be/) - A Proxmox and open source community day in Belgium.
* [Proxmox Global Events & Industry Insights](https://www.proxmox.com/en/about/about-us/events) - List of events centered around Proxmox technology.

## Forums

* [Discord: Proxcord](https://discord.gg/w9Y5UPz4FG) - Unofficial Discord server for Proxmox VE.
* [Proxmox Support Forum](https://forum.proxmox.com/) - Proxmox Community Forum.
* [Reddit: Proxmox](https://www.reddit.com/r/Proxmox/) - Main subreddit regarding the Proxmox hypervisor.

## Guest Automation

* [Neckrez cloud-init generator](https://neckrez.tech/tools/cloud-init-generator) - Form that builds a cloud-config file for Debian and Ubuntu guests: SSH-key user, hardened SSH, ufw, fail2ban, swap and Docker.
* [NoctHost cloud-init generator](https://nocthost.com/tools/cloud-init-generator) - Browser tool that writes #cloud-config user-data for Ubuntu and Debian guests: sudo user with SSH key, root and password login off, updates, ufw, fail2ban and swap.
* [Open Image Cloud](https://openimages.cloud) - Signed, boot-tested qcow2 cloud images for Proxmox VE templates, kept up to date on the node by oic-sync.
* [OpenCore-ISO - OpenCore for Proxmox VE / QEMU](https://github.com/LongQT-sea/OpenCore-ISO) - OpenCore ISO image for running macOS virtual machines on Proxmox VE and QEMU/KVM. No legacy configurations, no OVMF patches, no kernel patches, true vanilla macOS.
* [osx-proxmox](https://github.com/lucid-fabrics/osx-proxmox-next) - One-command macOS VM automation for Proxmox 9 with TUI wizard, recovery image auto-download, and AMD/Intel CPU support for Sonoma, Sequoia, and Tahoe.
* [proxmox-guestos-customization](https://github.com/RobertLukan/proxmox-guestos-customization) - Community Sysprep sidecar to clone and customize Windows templates on Proxmox VE (hostname, network, AD/workgroup) via the QEMU guest agent.
* [pve-microvm](https://github.com/rcarmo/pve-microvm) - Firecracker-like microVMs for Proxmox VE — KVM isolation, under 200ms boot.
* [valheim-proxmox](https://github.com/PawelSzymanski89/valheim-proxmox) - One-command Valheim dedicated server LXC with a web panel for players, bans, worlds, backups and mods


## Infrastructure as Code

* [Ansible Collection - community.proxmox](https://github.com/ansible-collections/community.proxmox) - Canonical Ansible collection for managing Proxmox VE clusters, VMs, and containers.
* [Ansible Role - Proxmox](https://github.com/lae/ansible-role-proxmox) - Ansible role for installing and configuring Proxmox VE clusters.
* [Cluster API Provider for Proxmox VE (CAPMOX)](https://github.com/ionos-cloud/cluster-api-provider-proxmox) - Kubernetes-style declarative APIs for cluster creation, configuration, and management on Proxmox VE.
* [Hashicorp packer-plugin-proxmox](https://github.com/hashicorp/packer-plugin-proxmox) - Official HashiCorp Packer plugin for building Proxmox VM templates.
* [Karpenter Provider for Proxmox](https://github.com/sergelogvinov/karpenter-provider-proxmox) - Karpenter provider for Proxmox.
* [OpenTofu Provider for Proxmox](https://search.opentofu.org/provider/bpg/proxmox/latest) - OpenTofu provider which adds support for Proxmox solutions
* [packer-plugin-proxmox](https://github.com/natrontech/packer-plugin-proxmox) - Packer plugin for Proxmox Builder.
* [proxmox-cloud-controller-manager](https://github.com/sergelogvinov/proxmox-cloud-controller-manager) - Kubernetes cloud controller manager for Proxmox.
* [Proxmox-GitOps](https://github.com/stevius10/Proxmox-GitOps) - Self-contained GitOps environment for provisioning and orchestrating Linux Containers (LXC) on Proxmox VE.
* [Proxmox Kubernetes Engine (PKE)](https://github.com/Caprox-eu/Proxmox-Kubernetes-Engine) - Solution for automatically deploying and managing high available Kubernetes clusters directly on Proxmox VE environments.
* [Pulumi Proxmox VE](https://github.com/muhlba91/pulumi-proxmoxve) - Pulumi provider for creating and managing Proxmox VE resources.
* [Terraform Provider for Proxmox](https://github.com/bpg/terraform-provider-proxmox) - Terraform provider which adds support for Proxmox solutions.

## Inventory

* [iTop CMDB: Data collector for Proxmox](https://www.itophub.io/wiki/page?id=extensions:combodo-proxmox-data-collector) - Synchronize Proxmox managed devices into iTop.
* [netbox Enterprise Proxmox VE Integration](https://netboxlabs.com/docs/integrations/platform-integrations/proxmox-ve/) - Synchronization of Proxmox Virtual Environment (Proxmox VE) infrastructure into NetBox.
* [netbox-proxbox](https://www.emersonfelipesp.com/netbox-proxbox) - Netbox Plugin for integration between Proxmox and Netbox.
* [Proxmox Virtual Environment CMDB importer](https://www.versio.io/en/import-proxmox-cmdb-configuration-item.html) - Import, historize and process virtualized infrastructure configuration items into Versio.io.
* [Netbox-SSOT](https://github.com/bl4ko/netbox-ssot) - Microservice that syncs objects from multiple sources (including Proxmox) into NetBox as automatic SSOT
* [Scanopy](https://github.com/scanopy/scanopy) - Network documentation tool that reads VMs, LXC containers and the node running each from Proxmox VE, and draws them in a workload diagram.

## Management

* [AtlasPVE](https://atlaspve.com) - Safety-first control panel for Proxmox VE: shows what each action touches before you run it, guarded host updates (dry-run, pre-snapshot, boot-guard), storage and topology maps, built-in watchdog ([live demo](https://demo.atlaspve.com)).
* [Convoy](https://convoypanel.com/) - Traditional server management platform for interacting with Proxmox-based virtual machines ([docs](https://convoypanel.com/docs/project/introduction.html)).
* [CV4PVE-ADMIN](https://corsinvest.it/cv4pve-admin-proxmox/) - The easiest and most effective solution to monitor your multiple Proxmox VE cluster in a single web portal ([docs](https://corsinvest.github.io/cv4pve-admin/)).
* [ferrum](https://github.com/anand34577/ferrum) - Fleet control for Proxmox VE — a single dashboard for every cluster and standalone node you run, with live inventory, dashboards, backups, HA , firewall, alerting, and more. ([docs](https://anand34577.github.io/ferrum/guide/index.html)).
* [Hosbah](https://github.com/fadymondy/hosbah) - Open-source (AGPL-3.0) server management and app hosting that can create VMs and LXC containers on Proxmox VE, install an agent on them and deploy apps with zero downtime.
* [Light Suite 4 Proxmox VE](https://github.com/AMN001/light-suite-4-proxmox-ve) - Simple web dashboard for a single Proxmox VE home server featuring ZFS & SMART monitoring, patch management, VM/LXC snapshots with rollback, and hardware control.
* [MultiPortal](https://multiportal.io/) - One platform to deploy, manage, and scale environments effortlessly, cut the complexity boost efficiency, and take control of your infrastructure ([docs](https://docs.multiportal.io)).
* [PegaProx](https://pegaprox.com/) - Powerful datacenter management UI for Proxmox VE environments. Unified multi-cluster control, intelligent load balancing, and seamless cross-cluster migrations – all in one beautiful interface ([docs](https://docs.pegaprox.com/)).
* [ProxCenter](https://www.proxcenter.io/) - Modern web interface for monitoring, managing, and optimizing Proxmox VE infrastructure. Multi-cluster management, cross-hypervisor migration, workload balancing, and more — from a single pane of glass ([docs](https://docs.proxcenter.io/)).
* [Proxion](https://github.com/C2Tech-sys/proxion) - Open-source web console for managing Proxmox VE nodes, VMs and containers.
* [Proxmox Datacenter Manager](https://www.proxmox.com/en/downloads/proxmox-datacenter-manager) - Server management software to provide a unified overview of all nodes and clusters that Proxmox VE users have in their virtualized environments ([docs](https://pdm.proxmox.com/docs/introduction.html)).
* [PVMSS](https://github.com/julienhmmt/pvmss) - A lightweight, self-service web portal for Proxmox Virtual Environment. It allows users to create and manage virtual machines without needing direct access to the Proxmox web UI.
* [SkyLab](https://github.com/SkyLab-tw/SkyLab) - A self-hosted cloud for schools: students request VMs, teachers spin up whole classrooms, admins keep Proxmox VE under control.
* [Tainer](https://tainer.sh/) - A cloud dashboard for Proxmox VE. Deploy, manage, and monitor LXC containers and VMs from anywhere — no ports to open. Free tier available.

## Migration

* [EnvMap](https://github.com/ammar-hassoun/envmap) - Open-source self-hosted DevOps control plane with a preview feature for moving VMs from VMware ESXi to Proxmox VE.
* [Migrate to Proxmox VE](https://pve.proxmox.com/wiki/Migrate_to_Proxmox_VE) - Official guide for moving VMs to Proxmox VE, including the ESXi import wizard.
* [MultiPortal Migrator](https://multiportal.io/vmware-to-proxmox-migration/) - Orchestrated VM Migration from VMware to Proxmox.
* [NetApp Shift Toolkit](https://docs.netapp.com/us-en/netapp-solutions-virtualization/migration/shift-toolkit-overview.html) - Standalone product designed to simplify and accelerate VM migrations across hypervisors, such as VMware ESXi, Microsoft Hyper-V, Oracle Linux Virtualization Manager, Redhat OpenShift, Proxmox VE and others.
* [proxmove](https://github.com/ossobv/proxmove) - Migrate virtual machines between different Proxmox VE clusters with minimal downtime.
* [ProxMigrate](https://github.com/AthenaNetworks/ProxMigrate) - Powerful, user-friendly command-line tool for migrating virtual machines between Proxmox VE servers.
* [V2K Migrate](https://v2kmigrate.com/) - Enterprise tool designed to migrate virtual machines from VMware to Apache CloudStack and Proxmox VE.
* [ZeroLog Migrate](https://github.com/ZerologCH/zerolog-migrate) - Open-source (MIT) VMware ESXi-to-Proxmox VE migration toolkit with a zero-upload WebAssembly planner (RVTools/VMX, N+1 cluster placement) and a local Rust runner for cold and CBT warm migrations without VDDK.

## Mobile Apps

### Android

* [Proxmox VE Android App](https://play.google.com/store/apps/details?id=com.proxmox.app.pve_flutter_frontend&hl=en) - Official native mobile app for managing Proxmox VE.
* [ProxMan](https://play.google.com/store/apps/details?id=com.windium.proxman&hl=en) - Lightweight Proxmox VE & Backup Server Management in Your Pocket.
* [ProxMate Backup for Proxmox](https://play.google.com/store/apps/details?id=com.itss.proxmatebackup&hl=en) - Get a quick and easy overview of your Proxmox Backup Server.
* [ProxMon - A Proxmox VE client](https://play.google.com/store/apps/details?id=dev.reimu.proxmon&pcampaignid=web_share) - View Proxmox nodes, storage pools, VMs, and containers' statuses.

### iOS

* [Proxmox VE Companion](https://apps.apple.com/de/app/proxmox-ve-companion/id6748314140) - Official native mobile app for managing Proxmox VE.
* [ProxMan](https://proxman.app) - Application designed for managing Proxmox VE virtualization infrastructure and Proxmox Backup Server environments.
* [ProxMate Backup](https://apps.apple.com/de/app/proxmate-backup/id6618157722) - Manage Proxmox Backup Servers.
* [ProxMate iOS](https://apps.apple.com/de/app/proxmate/id6470526961?platform=iphone) - Manage your Proxmox Server.
* [ProxMobo: Proxmox VE & PBS Management](https://proxmobo.app/) - Powerful monitoring and management app for Proxmox VE and Proxmox Backup Server.
* [Reeve](https://github.com/JoshuaShunk/reeve) - Native SwiftUI app for iOS and MacOS to monitor, manage, and automate a Proxmox VE homelab.

## Monitoring

* [Beszel](https://www.beszel.dev/) - A lightweight server monitoring platform that includes Docker statistics, historical data, and alert functions. It can monitor the virtual machines and LXC containers on Proxmox VE nodes.
* [CheckMK](https://checkmk.com/blog/proxmox-monitoring) - Proxmox Monitoring: How to Do it Efficiently with Checkmk.
* [check_pve](https://github.com/nbuchwitz/check_pve) - Icinga check command for Proxmox VE via API.
* [Datadog](https://docs.datadoghq.com/integrations/proxmox/) - Observability and security platform used to monitor applications, infrastructure, logs, networks, user experience, and cloud environments at any scale.
* [Fivenines](https://fivenines.io/features/proxmox-monitoring) - Hosted monitoring for Proxmox VE clusters, nodes, VMs and LXC containers.
* [Grafana: Proxmox via Prometheus](https://grafana.com/grafana/dashboards/10347-proxmox-via-prometheus/) - Standard Grafana dashboard for the Prometheus Proxmox VE exporter.
* [HomeLab Monitor](https://github.com/SikamikanikoBG/homelab-monitor) - Self-hosted one-page dashboard that reads a Proxmox VE node over SSH with no agent, alongside the rest of the fleet, with per-card GPU truth and power cost by the hour.
* [LibreNMS](https://docs.librenms.org/Extensions/Proxmox/) - Community-based GPL-licensed network monitoring system. Discovers the virtual machines and LXC containers of Proxmox VE hosts and polls their CPU, memory, disk, disk IO and network usage with the Proxmox VE API.
* [LPAR2RRD](https://lpar2rrd.com/Proxmox-monitoring.php) - Server Performance Monitoring Tool - agentless monitoring, all data is gathered from Proxmox API.
* [ManageEngine OpManager](https://www.manageengine.com/network-monitoring/proxmox-monitoring.html) -  Network and IT‑infrastructure monitoring platform.
* [Netdata](https://www.netdata.cloud/integrations/data-collection/containers-and-vms/proxmox-ve/) - Real-time monitoring for infrastructure ranging from IoT devices to hybrid cloud environments with Proxmox VE support.
* [PandoraFMS](https://pandorafms.com/blog/proxmox-ve-monitoring/) - Proxmox VE monitoring with Pandora FMS.
* [pbs-exporter](https://github.com/natrontech/pbs-exporter) - Prometheus exporter for Proxmox Backup Server.
* [Prometheus Proxmox VE Exporter](https://github.com/prometheus-pve/prometheus-pve-exporter) - Exporter that exposes information gathered from Proxmox VE nodes for use by the Prometheus monitoring system.
* [Proxmox Atlas](https://proxmox-atlas.net/) - One dashboard. Every cluster. Real-time metrics, anomaly detection, and capacity planning.
* [Pulse](https://github.com/rcourtman/Pulse) - Real-time monitoring for Proxmox VE, Proxmox Mail Gateway, PBS, and Docker infrastructure with alerts and webhooks.
* [PVE-UPS](https://github.com/ffind-dev/pve-ups) - GUI-based UPS shutdown appliance for Proxmox VE - a NUT alternative with a web wizard and no config files
* [VictoriaMetrics](https://victoriametrics.com/blog/proxmox-monitoring-with-dbaas/) - The High-Performance, Open Source Time Series Database & Monitoring Solution.
* [XorMon](https://xormon.com/server/monitoring/Proxmox/Proxmox-monitoring.php) - Unified performance monitoring across servers, virtualization platforms, storage systems, databases, containers, and cloud environments.
* [Zabbix](https://www.zabbix.com/de/integrations/proxmox) - Template for monitoring Proxmox with Zabbix.

## Networking

* [Netbird on Proxmox](https://docs.netbird.io/get-started/install/proxmox-ve) - NetBird is an Open Source Zero Trust Networking platform that allows you to create secure private networks.
* [tailmox](https://github.com/willjasen/tailmox) - Cluster Proxmox over tailscale - move virtual machines and containers across geographically distant nodes.
* [Tailscale](https://tailscale.com/docs/integrations/proxmox) - Tailscale is a WireGuard-based app that makes secure, private networks easy for teams of any scale.

## Proxmox VE

* [Proxmox Virtual Environment](https://proxmox.com/en/products/proxmox-virtual-environment/overview) - Complete, open-source server management platform for enterprise virtualization. It tightly integrates the KVM hypervisor and Linux Containers (LXC), software-defined storage and networking functionality, on a single platform ([download](https://proxmox.com/en/downloads/proxmox-virtual-environment/iso), [docs](https://pve.proxmox.com/pve-docs/chapter-pve-installation.html), [forum](https://forum.proxmox.com/)).
* [Proxmox on NixOS](https://github.com/SaumonNet/proxmox-nixos) - Unofficial port of the Proxmox Hypervisor on NixOS.
* [PXvirt](https://github.com/jiangcuo/pxvirt) - A fork of Proxmox VE for ARM and LoongArch architectures.

## Reporting

* [cv4pve-report](https://github.com/Corsinvest/cv4pve-report) - Export Proxmox VE infrastructure to a navigable Excel, HTML or JSON report - like RVTools for Proxmox.
* [Proxmox Report Generator](https://github.com/AungThuMyint/ProxmoxReportGenerator) - Report PDF Generator For Your Proxmox Virtual Environment.

## Smarthome

* [Proxmox Extended Sensors (v4)](https://github.com/Javisen/proxmox_sensors) - Detailed monitoring & control system for Proxmox VE & PBS in Home Assistant.
* [Proxmox VE Custom Integration for Home Assistant](https://github.com/dougiteixeira/proxmoxve) - This integration allows you to poll various data and controls from your Proxmox VE instance.
* [Proxmox Suits](https://github.com/Sundancer78/proxmox-suits) - Home Assistant integration for monitoring Proxmox VE and Proxmox Backup Server (PBS) with tasks, datastores, and IEC (GiB) sensors.

## Security

* [hvpatch](https://github.com/prepaid-host/hvpatch) - Kernel livepatching for Proxmox VE hosts: applies kernel security fixes without a reboot, with prebuilt signed patches.
* [Proxmox Hardening Guide](https://github.com/HomeSecExplorer/Proxmox-Hardening-Guide) - Security hardening guides for PVE and PBS, built on CIS Debian Benchmark with Proxmox specific best practices.
* [proxmox-ftagent](https://github.com/Flowtriq/proxmox-ftagent) - One-command LXC deployment of the Flowtriq DDoS detection agent on Proxmox VE, with automatic dependency and systemd service setup.
* [Proxmox VE Security Advisories](https://forum.proxmox.com/threads/proxmox-virtual-environment-security-advisories.149331/) - List of security advisories since 2024-01-01 for the Proxmox Virtual Environment.
* [Proxmox VE Security Reporting](https://pve.proxmox.com/wiki/Security_Reporting) - How to report security issues to the Proxmox security team.

## Storage

* [ANAS](https://github.com/ccebelenski/anas) - The storage layer Proxmox VE doesn't have, inside the Proxmox web UI. ZFS and mixed-size Hybrid RAID pools, SMB/NFS shares, an iSCSI target, snapshots and schedules, replication, backup and restore to PBS — as native panels on the PVE node.
* [cetrafs](https://github.com/cetrafs/cetrafs) - A clustered, shared-disk filesystem for Linux - a modern, open alternative to VMFS.
* [Dell PowerStore: Deploying Proxmox Virtual Environment](https://infohub.delltechnologies.com/en-us/t/dell-powerstore-deploying-proxmox-virtual-environment-white-paper/) - White paper on deploying and configuring Proxmox Virtual Environment on Dell PowerStore with shared storage.
* [Everpure: Technology Integrations - Proxmox](https://support.everpuredata.com/access?dita:id=m_proxmox) - Guidance on how to leverage Everpure FlashArray with iSCSI, FC or NFS.
* [MeshXFS](https://github.com/sshoecraft/meshxfs) - A POSIX clustered filesystem built on XFS. Mount the same shared block device read-write from multiple nodes.
* [Netapp: Proxmox VE with ONTAP](https://docs.netapp.com/us-en/netapp-solutions/proxmox/proxmox-ontap.html) - Netapp ONTAP storage can serve the needs of Proxmox VE host environments as well as for guest file, block and object storage demands.
* [Open-E JovianDSS Proxmox Plugin](https://github.com/open-e/JovianDSS-Proxmox) - The Plugin integrates Proxmox VE with Open-E JovianDSS storage and allows administrators to manage storage-backed VM and container disks directly through standard Proxmox interfaces.
* [Proxmox VE Plugin for HPE Nimble Storage (iSCSI)](https://github.com/brngates98/pve-nimble-plugin) - Integration of HPE Nimble Storage arrays with Proxmox Virtual Environment (VE) over iSCSI. It uses the Nimble REST API to create and manage volumes and presents them as VM disks with optional multipath.
* [Proxmox VE Plugin for Pure Storage as Multipath iSCSI Source](https://github.com/kolesa-team/pve-purestorage-plugin) - Integration of Pure Storage arrays with Proxmox Virtual Environment (VE) using multipath iSCSI or Fibre Channel (FC).
* [pve-storage-cetrafs](https://github.com/cetrafs/cetrafs-proxmox) - Proxmox VE storage plugin for cetrafs, the clustered shared-disk filesystem.
* [Setting Up Highly Available Storage for Proxmox Using LINSTOR](https://linbit.com/blog/setting-up-highly-available-storage-for-proxmox-using-linstor-the-linbit-gui/) - Guide to DRBD-based highly available storage for Proxmox using LINSTOR and the LINBIT GUI.
* [SharedLVM](https://github.com/delltech1/proxmox-sharedlvmthin) - Snapshot-capable shared FC/iSCSI SAN storage for Proxmox VE 9 clusters, with Thin Pools and Thick Generations over an existing shared LVM VG.
* [StorPool Storage Powering Proxmox Virtual Environments](https://storpool.com/proxmox-virtual-environment) - Ultra-Fast, Reliable, and Scalable Block Storage as a Service for Proxmox Environments.
* [Snapbridge](https://github.com/abdoufermat5/snapbridge) - Rust CLI for managing Proxmox snapshots on NetApp ONTAP-backed storage.
* [TrueNAS Proxmox VE Storage Plugin](https://github.com/truenas/truenas-proxmox-plugin) - High-performance storage plugin for Proxmox VE that integrates TrueNAS SCALE via iSCSI, featuring live snapshots, ZFS integration, and cluster compatibility.

## Trainings

* [Croit Academy](https://www.croit.io/academy/topics/proxmox) - Proxmox VE trainings and workshops by working engineers.
* [Fast Lane](https://www.flane.de/en/courses/proxmox) - Hands-on Proxmox training courses.
* [Proxmox VE Training Courses](https://www.proxmox.com/en/services/training-courses/training) - Official Proxmox VE training courses from Proxmox Server Solutions GmbH.
* [Udemy: Proxmox VE courses](https://www.udemy.com/courses/search/?src=ukw&q=Proxmox&ratings=4.5&lang=en&lang=de) - Online learning platform with several Proxmox VE training courses.
  
## Tutorials, Blogs & Video

* [intel-igpu-passthru](https://github.com/LongQT-sea/intel-igpu-passthru) - Intel GVT-d – iGPU passthrough done right (Proxmox / QEMU / KVM)
* [Lawrence Systems](https://www.youtube.com/c/LawrenceSystems/search?query=proxmox) - Enterprise and security-focused Proxmox VE videos.
* [NVIDIA vGPU on Proxmox VE](https://pve.proxmox.com/wiki/NVIDIA_vGPU_on_Proxmox_VE) - The article describes how to use NVIDIA vGPU software with the Proxmox Virtual Environment (Proxmox VE).
* [Proxmox Pulse](https://proxmoxpulse.com/) - Practical guides for Proxmox VE administrators.
* [Proxmox Server Solutions](https://www.youtube.com/@ProxmoxVe) - Official YouTube channel for releases, webinars, and product features.
* [proxmox-igpu-passthrough](https://github.com/ogabelopes/proxmox-igpu-passthrough) - AMD Radeon 680M/780M iGPU passthrough to Windows 11 on Proxmox VE, with a read-only setup checker.
* [ServeTheHome](https://www.servethehome.com/tag/proxmox-ve/) - Hardware and Proxmox VE guides ([YouTube](https://www.youtube.com/c/ServeTheHomeVideo)).
* [sheley.org](https://sheley.org/install-proxmox/) - Proxmox VE install, app, backup and cluster guides for mini PC homelabs, with live hardware prices.
* [Techno Tim](https://technotim.live/tags/proxmox/) - Homelab blog and videos covering clusters, backups, and helper scripts ([YouTube](https://www.youtube.com/c/TechnoTimLive)).
* [Tutorial for setting up vGPU Unlock on PVE 8.x](https://gitlab.com/polloloco/vgpu-proxmox) - Guide to install NVIDIA vGPU host drivers on Proxmox VE.
* [VirtualizationHowTo](https://www.virtualizationhowto.com/tag/proxmox-ve/) - Proxmox VE tutorials and tool roundups.
* [WireGuard on Proxmox VE](https://www.vpnsmith.com/en/blog/wireguard-proxmox-2026) - Host vs VM vs LXC for a WireGuard endpoint, with the /dev/net/tun passthrough an unprivileged LXC needs and guest routing through the tunnel.

## VDI

* [Kasm Workspaces](https://docs.kasm.com/docs/latest/how-to/autoscale/autoscale_providers/proxmox) - Configuring autoscaling for Kasm Workspaces on Proxmox.
* [PVE-VDIClient](https://github.com/joshpatten/PVE-VDIClient) - Proxmox based VDI client

## VPS control panels

* [BillingServ](https://www.billingserv.com/integrations/proxmox/) - Cloud billing and automated VPS provisioning for Proxmox VE.
* [Cloudmox](https://www.cloudmox.eu/) - A Proxmox add on that is a Web based multi-tenant control panel. Proxmox manages the clusters (settings like HA, DRS, Storage, networking), Cloudmox manages all the access, limits, white labelling, billing, tenants, users and security. It allows tenants, users and user groups to create and control VMs and prevent misconfigurations.
* [NodeRings](https://noderings.com) - SaaS control plane and VPS marketplace for hosting providers who connect Proxmox VE (also VirtFusion and SolusVM 2).
* [Proxmox VE VPS & Cloud For WHMCS](https://www.modulesgarden.com/products/whmcs/proxmox-ve-vps) - High-powered module that automates every step of the virtual server provisioning process, from initial setup to ongoing management.
* [ProxCloud](https://github.com/mutex-solutions/proxcloud) - Multi-tenant cloud billing & self-service private-cloud portal for Proxmox VE.
* [Proxmox VPS WHMCS Module](https://whmcsglobalservices.com/proxmox-vps-whmcs-module/) - Provisioning and management suite from WHMCS Global Services. It connects WHMCS products to Proxmox VE clustesr so orders create guests automatically, clients manage their VPS from the Client Area, and admins control servers, IP pools, firewall templates, cloud-init scripts, backups, and console access from one place ([docs](https://wiki.whmcsglobalservices.com/index.php?title=Proxmox_VE_VPS_%26_Cloud_WHMCS_Module)).
* [SolusVM](https://solusvm.com/) - Virtual infrastructure management solution to facilitate choice, simplicity, and performance for ISPs and enterprises.
* [Virtualizor](https://www.virtualizor.com/) - Web based VPS Control Panel to deploy and manage VPS on servers with a single click. Supports KVM, Xen, OpenVZ, Proxmox, Virtuozzo, LXC, and more ([docs](https://www.virtualizor.com/docs/)).

## Contributing

Contributing guidelines can be found [here](https://github.com/alexgoesgit/awesome-proxmox-ve-virtualization/blob/main/contributing.md).
