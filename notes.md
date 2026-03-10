# Troubleshooting

---

## Issue 1: Incorrect Windows Server edition selected during VM creation

### Problem

The initial Windows Server VM was being created with the Datacenter edition selected instead of the intended Standard edition for the lab.

### Symptoms / Error Messages

* VMware setup screen showed **Windows Server 2022 Datacenter**
* Concern that the wrong server build would be used for the lab

### Cause

The default VMware selection did not match the intended lab design. For this project, **Windows Server 2022 Standard** was preferred because it more closely reflects common SMB and enterprise support environments.

### Resolution

* Changed the selected edition from **Datacenter** to **Windows Server 2022 Standard**
* Continued the VM creation process using the Standard edition

### Lesson Learned

Always verify the **OS edition before installing a server VM**. A small mismatch early in the build can create unnecessary inconsistency in documentation and environment design.

---

## Issue 2: VMware Easy Install caused Windows Server license terms error

### Problem

The Windows Server installation failed before setup could proceed.

### Symptoms / Error Messages

Error:

```
Windows cannot find the Microsoft Software License Terms
```

### Cause

VMware **Easy Install** was interfering with the Windows Server evaluation ISO. VMware injects unattended installation settings that sometimes conflict with server images.

### Resolution

* Powered off the VM
* Removed the broken VM from VMware
* Deleted the existing VM folder
* Recreated the server VM using **Custom (Advanced)**
* Selected **I will install the operating system later**
* Manually attached the Windows Server ISO through VM settings

### Lesson Learned

Avoid **VMware Easy Install** for Windows Server labs. Manual installation provides better control and reduces setup failures.

---

## Issue 3: VM failed to boot from ISO and dropped into network/EFI boot sequence

### Problem

After recreating the server VM, the machine did not boot into Windows Setup.

### Symptoms / Error Messages

* VM attempted **PXE / network boot**
* Boot menu showed firmware or EFI options instead of Windows Setup
* System appeared stuck before installation

### Cause

The VM was not booting from the ISO correctly.

### Resolution

* Powered off the VM
* Verified **CD/DVD settings** in VMware
* Confirmed **Use ISO image file** was selected
* Enabled **Connect at power on**
* Used the boot manager to select:

```
EFI VMware Virtual SATA CDROM Drive
```

### Lesson Learned

When a VM does not enter setup, verify the **boot source first** before troubleshooting the OS.

---

## Issue 4: Unattended answer file injected an invalid product key

### Problem

The rebuilt server VM still failed during setup due to an unattended installation configuration.

### Symptoms / Error Messages

```
The unattended answer file contains an invalid product key
```

### Cause

VMware still injected unattended installation data into the VM configuration.

### Resolution

* Deleted the server VM again
* Recreated using **Custom (Advanced)**
* Chose **I will install the operating system later**
* Manually attached the ISO
* Avoided Easy Install entirely

### Lesson Learned

Evaluation media and unattended install files often conflict. **Manual VM builds prevent hidden configuration errors.**

---

## Issue 5: Virtual floppy device interfered with VM boot behavior

### Problem

Even after fixing ISO attachment, the VM still exhibited abnormal boot behavior.

### Symptoms / Error Messages

* Boot process did not behave as expected
* VM did not cleanly proceed into installation

### Cause

The **virtual floppy device** was still enabled with **Connect at power on**.

### Resolution

* Opened **VM settings**
* Navigated to **Floppy device**
* Unchecked **Connect at power on**

### Lesson Learned

Unused virtual hardware can still interfere with system behavior.

---

## Issue 6: Confusion about DHCP vs static IP for the Domain Controller

### Problem

Uncertainty about why VMware DHCP remained enabled while the server used a static IP.

### Symptoms

* Concern that instructions were contradictory
* Confusion about disabling DHCP

### Cause

Two layers existed:

1. VMware virtual network layer
2. Windows Server NIC configuration

### Resolution

* Left **VMware DHCP enabled**
* Configured **DC01 static IP**
* Left DHCP available for client VM

### Lesson Learned

Different networking layers serve different purposes.

---

## Issue 7: Confusion about build order (client vs server)

### Problem

Uncertainty about whether the client should be installed before finishing the domain controller.

### Cause

Infrastructure order was not yet clear.

### Resolution

Correct build order:

1. Build **DC01**
2. Install **AD DS**
3. Promote to **Domain Controller**
4. Configure **DNS**
5. Build **CLIENT01**
6. Join client to domain

### Lesson Learned

Infrastructure must exist before endpoints consume it.

---

## Issue 8: Domain promotion succeeded but login context was unclear

### Problem

Uncertainty whether promotion completed successfully.

### Symptoms

Login screen did not clearly show:

```
CORP\Administrator
```

### Resolution

Verified using:

```
whoami
```

Checked **Active Directory Users and Computers**.

### Lesson Learned

Verify domain status using **AD tools and commands**, not just login screen appearance.

---

## Issue 9: Confusion while creating Organizational Units

### Problem

Uncertainty about where OUs should be created.

### Resolution

Created OUs directly under:

```
corp.local
```

Created:

* Corp-Users
* Corp-Computers
* Corp-Groups

### Lesson Learned

Administrative OUs should be created at the **domain root**.

---

## Issue 10: CLIENT01 VM missing

### Problem

Client machine did not appear in VMware.

### Resolution

Recreated CLIENT01 using:

* **Custom (Advanced)**
* Windows 11 ISO
* Host-only networking
* Manual ISO attachment

### Lesson Learned

Always confirm required VMs exist before continuing lab stages.

---

## Issue 11: Windows 11 blocked installation due to TPM

### Problem

Windows 11 installation failed.

### Symptoms

```
This PC doesn't meet Windows 11 requirements
```

### Resolution

Registry bypass:

```
Shift + F10
regedit
```

Created:

```
HKEY_LOCAL_MACHINE\SYSTEM\Setup\LabConfig
```

Added DWORD:

```
BypassTPMCheck = 1
BypassSecureBootCheck = 1
BypassRAMCheck = 1
```

### Lesson Learned

Virtual environments often require bypassing hardware checks.

---

## Issue 12: Windows 11 OOBE required internet

### Problem

Setup blocked at:

```
Let's connect you to a network
```

### Resolution

Registry bypass:

```
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\OOBE
```

Added:

```
BypassNRO = 1
```

Rebooted:

```
shutdown /r /t 0
```

### Lesson Learned

Modern Windows installs sometimes require **OOBE registry bypass methods**.

---

## Issue 13: Network adapter disabled

### Problem

Client NIC appeared disabled.

### Resolution

Re-enabled through:

```
Advanced Network Settings
More Adapter Options
```

### Lesson Learned

Verify NIC state before troubleshooting higher-layer networking.

---

## Issue 14: Client and server on different subnet

### Problem

CLIENT01 could not reach DC01.

### Symptoms

```
ping 192.168.56.10 failed
```

Client IP:

```
192.168.220.x
```

Server IP:

```
192.168.56.10
```

### Resolution

Aligned environment:

```
DC01 -> 192.168.220.10
CLIENT01 DNS -> 192.168.220.10
```

### Lesson Learned

Always verify **VMnet subnet before assigning static IPs**.

---

## Issue 15: Stale DNS records

### Problem

DNS returned both old and new IPs.

### Symptoms

```
nslookup corp.local
192.168.220.10
192.168.56.10
```

### Resolution

Flushed DNS:

```
ipconfig /flushdns
```

### Lesson Learned

Cached DNS records can make a fixed environment appear broken.

---

## Issue 16: Password resets blocked by domain policy

### Cause

Default Domain Policy enforced:

* Complexity
* Password history

### Resolution

Modified policy in **Group Policy Management** and ran:

```
gpupdate /force
```

### Lesson Learned

Always check **domain password policy** before repeated reset attempts.

---

## Issue 17: Display name used instead of logon name

### Problem

Login attempted with:

```
IT Admin
```

Actual logon name:

```
CORP\itadmin
```

### Lesson Learned

Display names are not authentication identifiers.

---

## Issue 18: Logged into local account instead of domain

### Symptoms

```
whoami
client01\localadmin
```

### Resolution

Logged in with:

```
CORP\itadmin
```

### Lesson Learned

Joining a domain does not automatically switch the session identity.

---

## Issue 19: Elevation blocked client rename

### Error

```
requested operation requires elevation
```

### Cause

Session lacked administrative privileges.

### Lesson Learned

Not every blocked action indicates system failure.

---

## Issue 20: Local vs domain admin confusion

### Correct credential formats

Domain:

```
CORP\itadmin
```

Local:

```
.\localadmin
```

### Lesson Learned

Credential format determines identity source.

---

## Issue 21: Difficulty proving domain join in GUI

### Resolution

Used command validation:

```
whoami
echo %userdomain%
echo %logonserver%
```

### Lesson Learned

Command-line validation is often clearer than GUI workflows.

---

## Issue 22: Confusion about README vs notes.md

### Resolution

Defined documentation structure:

**README.md**

* Project overview
* Architecture
* Screenshots
* Skills demonstrated

**notes.md**

* Raw troubleshooting
* Lessons learned

### Lesson Learned

Professional projects separate **polished documentation from engineering notes**.

---

# Troubleshooting Skills Demonstrated

This lab required troubleshooting across multiple layers:

* VM provisioning
* ISO boot configuration
* Virtual hardware conflicts
* VMware networking
* Static IP configuration
* DNS troubleshooting
* Active Directory validation
* Group Policy interpretation
* Authentication context debugging
* Command-line verification
* Documentation practices

---
