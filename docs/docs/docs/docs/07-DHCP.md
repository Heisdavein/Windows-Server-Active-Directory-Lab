# DHCP Server Configuration

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Step 1- Installing the DHCP Server Role](#step-1--installing-the-dhcp-server-role)
- [Step 2- Creating the DHCP Scope](#step-2--creating-the-dhcp-scope)
- [Step 3- Verifying DHCP Functionality](#step-3--verifying-dhcp-functionality)
- [Monitoring DHCP Leases](#monitoring-dhcp-leases)
- [DHCP Configuration Summary](#dhcp-configuration-summary)
- [How DHCP Works with Active Directory and DNS](#how-dhcp-works-with-active-directory-and-dns)
- [Validation](#validation)
- [Key Skills Demonstrated](#key-skills-demonstrated)

---

## Overview

After configuring Active Directory and DNS, the next service I configured was **Dynamic Host Configuration Protocol (DHCP)**.

DHCP automatically assigns IP addresses and other network settings to client devices when they connect to the network. Without DHCP, every computer, laptop, printer, or other network device would need to be configured with a static IP address manually.

For this lab, I installed the **DHCP Server role on server01** and configured it to distribute IP addresses to devices connected to my network.

The DHCP server was integrated with the existing Active Directory and DNS environment, allowing clients to automatically receive the correct gateway and DNS configuration.

---

## Prerequisites

Before installing DHCP, I made sure the following requirements had already been completed:

- `server01` had a static IP address.
- `server01` had already been promoted to a Domain Controller.
- DNS was already configured on `server01`.
- The Active Directory domain was already established.
- I was signed in using the Domain Administrator account.

The server's static IP address was:

```text
192.168.1.222
```

The lab domain was:

```text
corp.danieltraining.com
```

With these prerequisites in place, I was ready to install and configure DHCP.

---

# Step 1- Installing the DHCP Server Role

I started by opening **Server Manager**.

1. I selected **Manage**.
2. I clicked **Add Roles and Features**.
3. I clicked **Next** through the initial pages of the wizard.
4. I left **Role-based or feature-based installation** selected.
5. I confirmed that `server01` was the destination server.
6. From the available server roles, I selected **DHCP Server**.
7. When Windows prompted me to install the required supporting features, I clicked **Add Features**.
8. I continued through the remaining pages while keeping the default settings.
9. On the Confirmation page, I enabled:

```text
Restart the destination server automatically if required
```

10. I clicked **Install** and waited for the DHCP Server role installation to complete.

### Completing DHCP Configuration

After the installation finished, I noticed a yellow notification flag in Server Manager.

I clicked the notification and selected **Complete DHCP Configuration**.

The post-installation wizard guided me through the remaining configuration.

After clicking **Next**, I selected **Commit**.

This authorised the DHCP server within Active Directory.

### Why DHCP Authorisation Matters

In an Active Directory environment, DHCP servers must be authorised before they can lease IP addresses.

This provides an important security control because it helps prevent unauthorised or rogue DHCP servers from distributing incorrect network settings to clients.

For example, an unauthorised DHCP server could potentially provide clients with the wrong gateway or DNS server, causing network connectivity or domain-resolution problems.

After the authorisation completed successfully, I closed the wizard.
---
<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/0314fe42-2b3d-44b9-85d5-d7ff0f4d10d6" />




# Step 2 Creating the DHCP Scope

With the DHCP role installed, I opened the DHCP management console.

1. I opened **Server Manager**.
2. I selected **Tools**.
3. I launched **DHCP**.
4. Inside DHCP Manager, I expanded `server01`.
5. I selected **IPv4**.
6. I right-clicked **IPv4** and selected **New Scope**.

A DHCP scope defines the range of IP addresses that DHCP is allowed to assign to client devices. It also contains network configuration such as the subnet mask, default gateway, DNS server, and lease duration.

Microsoft describes a DHCP scope as an administrative grouping of IP addresses that a DHCP server can lease to clients on a subnet.

### Scope Name

I gave the scope the following name:

```text
LAN Network – Lab Environment
```

### IP Address Range

I configured the DHCP address range as:

| Setting | Configuration |
|---|---|
| Start IP Address | `192.168.1.5` |
| End IP Address | `192.168.1.99` |
| Subnet Mask | `255.255.255.0` |
| CIDR | `/24` |

This gave DHCP a defined pool of addresses that it could dynamically assign to clients.

### DHCP Exclusions

The wizard then asked me to configure exclusions.

Exclusions are addresses inside the DHCP scope that should never be leased to clients.

In this lab, I could have excluded addresses such as:

```text
192.168.1.1 – 192.168.1.4
```

These addresses could commonly be used for routers, servers, or other infrastructure.

However, I did **not** create an exclusion range because my static devices were already using addresses outside the DHCP range.

I therefore left the exclusion list unchanged and continued.
<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/15ef3e2c-4ee0-4821-8600-ea98daf8fdc8" />




### Lease Duration

I kept the default DHCP lease duration of:

```text
8 days
```

The lease duration determines how long a client can keep its dynamically assigned IP address before it needs to renew the lease.

### DHCP Options

When the wizard asked whether I wanted to configure DHCP options immediately, I selected:

```text
Yes
```

I then configured the default gateway.

### Default Gateway

I entered my router's IP address:

```text
192.168.1.1
```

I clicked **Add** and continued.

### DNS Configuration

The wizard automatically detected the Active Directory domain and DNS configuration.

I confirmed the domain information and verified that the DNS server pointed to:

```text
192.168.1.222
```

This is the IP address of `server01`, which was also providing DNS services.

Using the domain controller as the DNS server was important because domain-joined clients need to be able to resolve internal Active Directory resources.
<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/85623357-8dc0-4f87-9fc3-195b46ead3c5" />




### WINS

The wizard then displayed the WINS configuration page.

I was not using **Windows Internet Name Service (WINS)** in this environment, so I skipped this section.

### Activating the Scope

Finally, I selected:

```text
Activate this scope now
```

I completed the wizard by clicking **Finish**.

At this point, the DHCP server was fully configured and ready to begin assigning IP addresses to client devices.
---
<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/261552eb-3fee-49df-900b-8d13f4f27148" />





# Step 3 Verifying DHCP Functionality

After configuring DHCP, I wanted to confirm that clients were actually receiving the correct network configuration.

Rather than waiting for the client to request a new address automatically, I forced it to obtain a fresh DHCP lease.

I opened Command Prompt and ran:

```cmd
ipconfig /release
ipconfig /renew
ipconfig /all
```

### What Each Command Does

#### `ipconfig /release`

```cmd
ipconfig /release
```

This releases the client's existing DHCP-assigned IP address.

#### `ipconfig /renew`

```cmd
ipconfig /renew
```

This requests a new IP address lease from the DHCP server.

#### `ipconfig /all`

```cmd
ipconfig /all
```

This displays the complete network configuration, allowing me to verify the address, gateway, DNS server, and other network information.

### Verification Results

After running the commands, I confirmed that the client had received an IP address within my configured DHCP range:

```text
192.168.1.5 – 192.168.1.99
```

I also confirmed:

- **Default Gateway:** `192.168.1.1`
- **DNS Server:** `192.168.1.222`
- The client received its network configuration through DHCP.

This confirmed that DHCP was functioning correctly.
---
<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/129b4fff-8efb-4de0-8031-e759aab3a4ba" />




# Monitoring DHCP Leases

One feature I found particularly useful was the ability to monitor DHCP activity directly through **DHCP Manager**.

After expanding the DHCP scope, I could view several important sections.

### Address Pool

The **Address Pool** displays the range of IP addresses available for DHCP assignment.

For this lab, the configured pool was:

```text
192.168.1.5 – 192.168.1.99
```
<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/2050df9b-2e48-4f05-9e96-ff1bebf06dc6" />




### Address Leases

The **Address Leases** section shows devices that have received IP addresses from the DHCP server.

This allows an administrator to see information such as:

- Hostname
- Assigned IP address
- Lease information
- Lease expiration

This is useful when troubleshooting network connectivity or identifying which device currently holds a particular DHCP address.

### Reservations

The **Reservations** section allows an administrator to permanently associate a particular IP address with a device's MAC address.

This is useful when a device needs to receive the same IP address every time it connects to the network.

Examples include:

- Printers
- Network switches
- Wireless access points
- Other infrastructure devices

Reservations provide the convenience of DHCP while allowing important devices to consistently receive the same address.

---

# DHCP Configuration Summary

The final DHCP configuration for my lab was:

| Configuration | Value |
|---|---|
| DHCP Server | `server01` |
| Server IP | `192.168.1.222` |
| Scope Name | `LAN Network – Lab Environment` |
| Network | `192.168.1.0/24` |
| Subnet Mask | `255.255.255.0` |
| Start IP | `192.168.1.5` |
| End IP | `192.168.1.99` |
| Default Gateway | `192.168.1.1` |
| DNS Server | `192.168.1.222` |
| Lease Duration | `8 days` |
| WINS | Not configured |
| Exclusions | None |
| Scope Status | Active |

---

# How DHCP Works with Active Directory and DNS

One of the most useful parts of this stage was seeing how DHCP, DNS, and Active Directory work together rather than treating them as completely separate technologies.

The basic flow in my lab was:

```text
Client Device
     │
     │ DHCP Request
     ▼
server01
DHCP Server
     │
     ├── IP Address → 192.168.1.x
     ├── Gateway → 192.168.1.1
     └── DNS → 192.168.1.222
                    │
                    ▼
             DNS / Active Directory
             corp.danieltraining.com
```

DHCP provides the client with the network configuration it needs.

DNS allows the client to resolve names and locate resources within the domain.

Active Directory provides centralised identity and management for the Windows environment.

Seeing these services work together gave me a much better understanding of how Windows-based enterprise networks are structured.

---

# Validation

I used the following checks to validate the DHCP configuration:

### 1. DHCP Role Installation

Confirmed that the **DHCP Server** role was installed successfully on `server01`.

### 2. DHCP Authorisation

Confirmed that the DHCP server was authorised through Active Directory.

### 3. Scope Configuration

Confirmed that the active scope contained:

```text
192.168.1.5 – 192.168.1.99
```

### 4. Client Lease

Used:

```cmd
ipconfig /release
ipconfig /renew
```

to force the client to request a new DHCP lease.

### 5. Network Configuration

Used:

```cmd
ipconfig /all
```

to verify the received configuration.

### 6. Gateway Verification

Confirmed:

```text
192.168.1.1
```

was provided as the default gateway.

### 7. DNS Verification

Confirmed:

```text
192.168.1.222
```

was provided as the DNS server.

### 8. DHCP Manager

Verified the DHCP scope, address pool, leases, and reservation sections through DHCP Manager.
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/66e28b91-c4b6-484f-9c10-fcba6c78e32b" />




---
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/8955ce45-298d-4487-a1bd-04531ad93903" />
Server Manager showing the DHCP Server role installed on server01.

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/115f30e5-e5ac-4ddb-b156-7daef265b1e9" />
DHCP New Scope Wizard showing the LAN Network – Lab Environment scope configuration.

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/14d8a818-d133-4ac0-9f60-e4d0adf0161c" />
DHCP Manager displaying the configured address pool ranging from 192.168.1.5 to 192.168.1.99.

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/a36963d4-97bb-448d-ab79-3fc48a54c42e" />
DHCP Manager showing a client IP address successfully leased from the configured DHCP scope.

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/d5705d01-ac82-4316-a734-8e2db887d8a3" />
Command Prompt showing ipconfig /release, ipconfig /renew, and ipconfig /all verifying successful DHCP lease assignment




---

# Key Skills Demonstrated

This section demonstrates practical experience with:

- Windows Server 2025
- DHCP Server installation
- DHCP scope creation
- IPv4 address management
- DHCP lease management
- DHCP scope options
- Default gateway configuration
- DNS server configuration
- DHCP authorisation in Active Directory
- DHCP troubleshooting
- `ipconfig` diagnostics
- Address pool monitoring
- DHCP lease monitoring
- DHCP reservations
- Integration between DHCP, DNS, and Active Directory

---

## What I Learned

This stage helped me understand that DHCP is more than simply assigning IP addresses.

A correctly configured DHCP server automatically provides clients with the information they need to communicate on the network, including their IP address, subnet mask, default gateway, and DNS server.

The most important lesson for me was seeing how DHCP fits into the wider Windows Server environment. `server01` was not operating as an isolated DHCP server. It was already providing Active Directory and DNS services, allowing DHCP to provide clients with the correct information required to operate within the `corp.danieltraining.com` domain.

Completing this section gave me practical experience installing, authorising, configuring, testing, and monitoring DHCP in a Windows Server environment.
