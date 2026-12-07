# Group Policy Preferences: Drive Mapping & Troubleshooting

## GPO Scope and Link

* **GPO Name:** `GPO-Drive-Mappings-and-Shortcuts`
* **Linked OU:** `ServerLab.local/AvaTech/Departments` (`Link Enabled: Yes`, `Enforced: No`)
* **Security Filtering:** `Authenticated Users`

![GPO Link and Scope](../screenshots/05-gpo-scope-and-link.png)

## Drive Map Configuration

Configured under:

`User Configuration > Preferences > Windows Settings > Drive Maps`

Example configuration for the public drive (`P:`):

* **Action:** `Update`
* **Location:** `\\ServerLab2026DC\public$`
* **Label as:** `Public Share`
* **Reconnect:** Enabled
* **Drive Letter:** `Use: P`

Departmental and confidential shares follow the same pattern pointing to their respective SMB shares (`\\ServerLab2026DC\dep_it$`, `\\ServerLab2026DC\dep_dev$`, `\\ServerLab2026DC\Dep_Sales$`, and `\\ServerLab2026DC\HR_Confidential$`) scoped to their corresponding security groups.

![Drive Map Properties in GPMC](../screenshots/06-drive-map-properties.png)

## Troubleshooting & Validation Notes

1. **Invalid UNC Path Format:** An initial test path included a local drive letter (`\\192.168.1.200\C:\Shares$\Public$`), which is invalid for SMB UNC paths.
2. **Error `0x80070043` (`The network name cannot be found`):** Testing `\\ServerLab2026DC\Shares$\Public$` from Windows 10 triggered error `0x80070043` because `Shares$` itself was not published as a share—only the individual subfolders (`public$`, `dep_it$`, `dep_dev$`, `Dep_Sales$`, `HR_Confidential$`) were shared.
3. **Resolution & Verification:** Updating the Drive Map location to `\\ServerLab2026DC\public$`, running `gpupdate /force` on the client, and verifying with File Explorer / `net use` confirmed proper drive mapping.

![Network Error 0x80070043 During Troubleshooting](../screenshots/07-troubleshooting-error-0x80070043.png)
