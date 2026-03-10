# Active Directory Home Lab

## Objective

Build a small Windows domain to simulate a corporate IT environment and practice common help desk and junior system administrator tasks such as user management, domain authentication, DNS troubleshooting, and centralized policy enforcement.

The goal of this lab was to gain hands-on experience with how Active Directory environments are deployed and managed in real organizations. The project focuses on identity management, network configuration, and troubleshooting common issues encountered when deploying a Windows domain.

---

# Lab Overview

This lab consists of a Windows Server acting as a **Domain Controller (DC)** and a Windows client machine joined to the domain. The domain controller provides **Active Directory Domain Services (AD DS)** and **DNS**, which are used for centralized authentication and network resource management.

The client system authenticates to the domain controller using domain credentials and receives configuration from the domain infrastructure.

The environment simulates a small corporate network where:

* Users authenticate through a centralized directory
* Administrators manage accounts and groups
* Domain policies can be applied across machines
* DNS is used for locating domain services

---

# Environment

### Virtualization Platform

* VMware Workstation

### Domain Controller

* Windows Server 2022
* Roles installed:

  * Active Directory Domain Services
  * DNS Server

### Client Machine

* Windows 11 Pro

### Network Configuration

Host-only VMware network used to simulate an isolated corporate LAN.

| Machine           | Hostname | IP Address     | Role          |
| ----------------- | -------- | -------------- | ------------- |
| Domain Controller | DC01     | 192.168.220.10 | AD DS + DNS   |
| Client            | CLIENT01 | DHCP           | Domain client |

---

# Active Directory Structure

The domain was organized using Organizational Units to simulate a structured enterprise environment.

```
corp.local
│
├── Corp-Users
│   ├── jdoe
│   ├── asmith
│   └── itadmin
│
├── Corp-Groups
│   └── IT-Support
│
└── Corp-Computers
    └── CLIENT01
```

Organizational Units allow administrators to logically separate users, computers, and groups for easier management and policy application.

---

# What I Did

### Domain Controller Setup

* Created a Windows Server 2022 virtual machine in VMware
* Installed Windows Server and configured a static IP address
* Installed **Active Directory Domain Services (AD DS)**
* Promoted the server to a **Domain Controller**
* Created a new domain: `corp.local`
* Installed and configured **DNS** as part of domain promotion

### Active Directory Configuration

* Created Organizational Units for users, groups, and computers
* Created domain users:

  * John Doe (`jdoe`)
  * Alice Smith (`asmith`)
  * IT Admin (`itadmin`)
* Created a security group called **IT-Support**
* Added `itadmin` to the IT-Support security group

### Client Configuration

* Created a Windows 11 virtual machine
* Configured the client DNS server to point to the domain controller
* Verified connectivity between the client and server
* Joined the client machine to the domain `corp.local`
* Logged in using domain credentials

### Domain Authentication Verification

Used command line tools to confirm domain authentication.

Commands used:

```
whoami
echo %userdomain%
echo %logonserver%
```

Example output:

```
corp\itadmin
CORP
\\DC01
```

These commands confirmed that the client machine successfully authenticated with the domain controller.

---

# Issues & Fixes

### DNS / Network Subnet Mismatch

The client initially could not communicate with the domain controller.

Problem:
The domain controller was configured with an IP address on a different subnet than the VMware host-only network.

Incorrect configuration:

```
192.168.56.x
```

Correct configuration:

```
192.168.220.x
```

Resolution:

* Updated the domain controller static IP address
* Updated client DNS settings to point to the domain controller
* Flushed the DNS cache

Commands used:

```
ipconfig /flushdns
nslookup corp.local
```

After correcting the network configuration the client was able to resolve the domain and authenticate successfully.

---

### Domain Login Confusion

Login attempts initially failed when trying to use the display name **"IT Admin"**.

Cause:
Active Directory authentication uses the **logon name (sAMAccountName)** rather than the display name.

Correct login format:

```
CORP\itadmin
```

---

### Password Policy Conflicts

Password resets initially failed due to the **Default Domain Policy** enforcing complexity and password history requirements.

Resolution:

* Reviewed the domain password policy using Group Policy Management
* Adjusted the policy to allow testing within the lab environment
* Reset the user password successfully

---

### Windows 11 Installation Issues in VMware

The Windows 11 client installation required bypassing hardware requirements due to TPM restrictions in the VM environment.

Resolution:
Used registry configuration during installation to bypass the TPM requirement.

---

# Skills Demonstrated

This lab demonstrates hands-on experience with the following technologies and administrative tasks:

* Active Directory Domain Services (AD DS)
* DNS configuration and troubleshooting
* Organizational Unit (OU) design
* Domain user and group management
* Security group implementation
* Windows domain client configuration
* Domain authentication validation
* Network troubleshooting in a virtual environment
* Virtual machine deployment and configuration

---

# Real-World Relevance

This lab simulates the type of environment commonly managed by help desk technicians and junior system administrators.

Tasks performed in this project reflect common responsibilities in enterprise IT environments, including:

* Deploying and maintaining Active Directory infrastructure
* Managing user accounts and security groups
* Troubleshooting domain authentication problems
* Diagnosing DNS configuration issues
* Joining machines to a corporate domain
* Verifying domain connectivity and authentication

These skills are essential for supporting Windows-based corporate networks and troubleshooting common domain-related issues.

---

# Lab Architecture

The lab environment consists of two virtual machines connected through a VMware host-only network. The domain controller provides Active Directory and DNS services, while the client machine authenticates against the domain.

```
Host Machine
(Windows 11 / VMware Workstation)
        │
        │
        ▼
VMware Host-Only Network (VMnet1)
192.168.220.0/24
        │
        │
 ┌─────────────────────────┐
 │        DC01             │
 │ Windows Server 2022     │
 │                         │
 │ Roles:                  │
 │ - Active Directory      │
 │ - DNS Server            │
 │                         │
 │ IP: 192.168.220.10      │
 └─────────────────────────┘
            │
            │ Domain Authentication
            │
 ┌─────────────────────────┐
 │       CLIENT01          │
 │ Windows 11 Pro          │
 │                         │
 │ Domain: corp.local      │
 │ DNS: 192.168.220.10     │
 │ IP: DHCP                │
 └─────────────────────────┘
```

---

# Domain Authentication Flow

1. The client machine sends authentication requests to the domain controller.
2. The client queries DNS to locate the domain controller.
3. The domain controller validates the user's credentials using Active Directory.
4. If authentication is successful, the user is granted access to domain resources.

This process demonstrates how Active Directory and DNS work together to provide centralized authentication in enterprise Windows environments.

---


