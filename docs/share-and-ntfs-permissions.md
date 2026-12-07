# Shared Folders, SMB Shares, and NTFS Permissions

## Directory & Share Layout

All shared folders were created under `C:\shares$` on `ServerLab2026DC` and published as individual SMB shares:

| Local Path | SMB Share Name | Target Audience / Purpose |
| :--- | :--- | :--- |
| `C:\shares$\public$` | `public$` | Company-wide shared files and general announcements |
| `C:\shares$\dep_it$` | `dep_it$` | IT Support tools, scripts, and operational files (`G_IT_Support`) |
| `C:\shares$\dep_dev$` | `dep_dev$` | Development team workspace and artifacts (`G_Developers`) |
| `C:\shares$\Dep_Sales$` | `Dep_Sales$` | Sales team documents and reports (`G_Sales`) |
| `C:\shares$\HR_Confidential$` | `HR_Confidential$` | Restricted HR records accessed via nested group membership (`G_HR` -> `G_Confidential_Shared_Access`) |

![NTFS Security Permissions](../screenshots/03-ntfs-security-permissions.png)

## Permission Strategy: Share vs. NTFS

Effective network access is bounded by the intersection of **Share Permissions** and **NTFS Permissions**:

* **Share Permissions:** Replaced broad `Everyone` access with `Authenticated Users` (`Change` / `Read` as appropriate) so unauthenticated sessions cannot connect over SMB while granular access control remains centralized in NTFS.
* **NTFS Permissions:**
  * Kept `SYSTEM`, `Administrators`, and `CREATOR OWNER` intact for system operation and administrative management.
  * Granted `Read & execute` / `List folder contents` on `public$` for standard domain users without exposing sensitive departmental folders.
  * Disabled inheritance and removed broad `Users` access on restricted/departmental folders where isolation is required, assigning `Modify` to the relevant security group (`G_IT_Support`, `G_Developers`, `G_Sales`, or `G_Confidential_Shared_Access`).

![Advanced Security Settings](../screenshots/04-advanced-security-inheritance.png)
