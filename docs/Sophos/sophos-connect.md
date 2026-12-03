# Sophos Connect: Client Reinstall Procedure

Remote users reach the office through the **Sophos Connect** VPN client. On several Windows 11 PCs, reinstalling the client failed every time at the virtual network adapter step. This page describes the cause and the **standard cleanup and reinstall procedure** that was set up and applied to those PCs.

| Item | Details |
|---|---|
| Environment | Windows 11 24H2, Sophos Connect 2.5 MR releases |
| Problem | Reinstall fails at `tapinstall.exe` with error `0x80070002`, and the MSI rolls back |
| Cause | Leftover Sophos TAP driver packages and an orphaned adapter device from earlier installs |
| Fix | Remove the orphaned device, delete every Sophos TAP driver package, reboot, reinstall |

---

## 1. Symptom

- After uninstalling Sophos Connect, the new install stops at the **TAP adapter** step (`tapinstall.exe`) with `0x80070002` and rolls back.
- **Device Manager** and `ipconfig /all` show no Sophos TAP Adapter.
- But **Settings > Network & internet > Advanced network settings > Hardware and connection properties** still lists a Sophos TAP Adapter as **Not operational**.
- Running the installer again without cleanup fails the same way every time.

---

## 2. Cause

Three leftovers from earlier installs and failed attempts block the new adapter:

| Leftover | What it looks like |
|---|---|
| Old and new driver packages side by side | The driver store holds more than one Sophos TAP package, for example one from years ago and one from the current release (`oemNN.inf` entries) |
| Orphaned device node | A failed install leaves a device like `ROOT\NET\0000` with no working driver |
| Pending reboot | The MSI log shows `MsiSystemRebootPending = 1`, so the new driver install cannot finish cleanly |

The order of the cleanup matters. Deleting packages while the orphaned device still references them, or installing before the reboot, leads to the same failure.

---

## 3. Standard Procedure

Run each step in an **elevated PowerShell** on the affected PC.

### Step 1. Remove the orphaned Sophos TAP device

```powershell
# List Sophos TAP devices, including ones that are not present
Get-PnpDevice -FriendlyName "*Sophos TAP*" | Format-List FriendlyName, InstanceId, Status

# Remove each one by its InstanceId
pnputil /remove-device "ROOT\NET\0000"
```

### Step 2. Delete every Sophos TAP driver package

```powershell
# Find the oemNN.inf names of Sophos driver packages
Get-WindowsDriver -Online | Where-Object { $_.ProviderName -like "*Sophos*" } |
    Format-Table Driver, OriginalFileName, Version, Date

# Delete each Sophos TAP package (repeat for every oemNN.inf found)
pnputil /delete-driver oemNN.inf /uninstall
```

### Step 3. Reboot

A reboot is **required** here, even if Windows does not ask for one. It clears the pending-reboot state and unloads the removed driver.

### Step 4. Reinstall with a verbose log

```powershell
msiexec /i "C:\Temp\SophosConnect.msi" /l*v "C:\Temp\SophosConnect_install.log"
```

!!! tip
    PowerShell does not expand `%temp%`. Use `$env:TEMP` or a full path such as `C:\Temp\...`.

### Step 5. Verify

```powershell
Get-NetAdapter -InterfaceDescription "*Sophos TAP*"
Get-PnpDevice -FriendlyName "*Sophos TAP*"
```

The adapter appears with status **OK**, and the client connects. After this procedure, the TAP adapter registered with status OK on the affected PCs.

---

## 4. If the Install Still Fails

Open `C:\Windows\INF\setupapi.dev.log` and look at the section for the Sophos TAP driver (`tapSophos`). The usual causes are:

| What the log shows | Where to look |
|---|---|
| Device installation blocked by policy | Intune / Group Policy **device installation restrictions** |
| Signature or catalog error | Corrupted installer file; download it again |
| Install blocked by another product | Endpoint security software that blocks driver installs |

---

## 5. Practical Notes

- **Opening an elevated PowerShell when Windows Search does not respond:** Win+X menu, Task Manager > Run new task (with "Create this task with administrative privileges"), or Win+R then **Ctrl+Shift+Enter**.
- **WAN Miniport adapters** that show `Unknown` in device lists are normal Windows system entries and are not part of this problem.

---

## References

- [PnPUtil command syntax (Microsoft Learn)](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/pnputil-command-syntax)
- [Sophos Connect troubleshooting (Sophos documentation)](https://docs.sophos.com/nsg/sophos-connect/help/en-us/Troubleshooting/General/index.html)
