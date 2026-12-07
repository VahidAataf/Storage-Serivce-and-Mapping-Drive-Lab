# Storage-Serivce-and-Mapping-Drive-Lab (`ServerLab.local`)
# Active Directory File Server & GPO Drive Mapping Lab (`ServerLab.local`)

A hands-on Windows Server Active Directory lab extending the **AvaTech** (`ServerLab.local`) environment to deploy shared network folders via **File and Storage Services**, enforce least-privilege **Share** and **NTFS** permissions, and map network drives dynamically using **Group Policy Preferences (Drive Maps)**.

## Lab Environment

* **Hypervisor:** VMware Workstation
* **Domain:** `ServerLab.local`
* **File Server / Domain Controller:** Windows Server 2019 (`ServerLab2026DC`)
* **Domain Clients:** Windows 10 domain-joined workstations
* **Tools Used:** Server Manager (`File and Storage Services > Shares`), Windows Explorer (`Security` / `Advanced Security Settings`), Group Policy Management (`gpmc.msc`), `gpupdate /force`, `gpresult /h`, and `net use`

## Key Highlights

1. **Dedicated SMB Shares:** Published individual hidden/departmental SMB shares (`public$`, `dep_it$`, `dep_dev$`, `Dep_Sales$`, `HR_Confidential$`) under `C:\shares$` instead of exposing a single broad root share.
2. **Share vs. NTFS Least Privilege:** Configured SMB Share access cleanly while enforcing granular NTFS permissions, inheritance control, and group nesting (`G_HR` nested inside `G_Confidential_Shared_Access`).
3. **Automated Drive Mapping via GPO:** Configured `GPO-Drive-Mappings-and-Shortcuts` linked to `ServerLab.local/AvaTech/Departments` using Group Policy Preferences (`Drive Maps`) with `Update` action and `Reconnect`.
4. **Real-World Troubleshooting:** Diagnosed and resolved UNC path formatting (`\\ServerLab2026DC\public$`) and network share lookup error `0x80070043` (`The network name cannot be found`) during client validation.

## Repository Structure

* [`docs/share-and-ntfs-permissions.md`](docs/share-and-ntfs-permissions.md) — Shared folder layout, SMB share design, and NTFS permission logic.
* [`docs/drive-mapping-gpo.md`](docs/drive-mapping-gpo.md) — Group Policy Preferences drive mapping setup, targeting strategy, and verification/troubleshooting notes.
* `screenshots/` — Screenshots of shares, permissions, GPO settings, and Windows 10 client results.

## Shares Overview

![Configured SMB Shares on ServerLab2026DC](screenshots/01-file-server-shares.png)

## Client Verification

![Mapped Drive on Windows 10 Client](screenshots/02-client-mapped-drive.png)
