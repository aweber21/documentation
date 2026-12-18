# Proxmox Datacenter Manager

This file contains all of the relevant information regarding Proxmox Datacenter
Manager.

## Table Of Contents

1\. [Proxmox Datacenter Manager](#1-proxmox-datacenter-manager)  
1.1\. [Features](#11-features)  
2\. [Pre-Installation](#2-pre-installation)  
2.1\. [Acquire and Prepare Image](#21-acquire-and-prepare-installation)  
3\. [Installation](#3-installation)  
3.1\. [Create Linux Container](#31-create-linux-container)  
3.2\. [Proxmox Helper Script](#32-proxmox-helper-script)  
4\. [Post-Installation](#4-post-installation)  
4.1\. [Debian Container Configuration](#41-debian-container-configuration)  
4.2\. [Install Proxmox Datacenter Manager](#42-install-proxmox-datacenter-manager)  
4.3\. [Access Server Via Browser](#43-access-server-via-browser)  
4.4\. [Fix Repositories](#44-fix-repositories)  
4.5\. [Reserve IP Address On Router](#45-reserve-ip-address-on-router)  
5\. [Configuration](#5-configuration)  

## 1. Vaultwarden

Proxmox Datacenter Manager (PDM) is a centralized management solution to oversee
and manage multiple nodes and clusters of Proxmox-based virtual environments.
Designed for large-scale enterprise environments, it gives IT teams a complete
overview of their distributed Proxmox virtualization infrastructures.

Visit "https://www.proxmox.com/en/products/proxmox-datacenter-manager/overview"
for more information.

### 1.1. Features

- Centralized Inventory
- Unified Resource Monitoring
- Global Dashboard
- Task Aggregation
- Lifecycle Management
- Update Management
- Cross-Cluster Migration
- Advanced Access Control
- Certificate Management

## 2. Pre-Installation

This section highlights the prerequisites for installation of a new Proxmox
Datacenter Manager installation.

Proxmox Backup Server should run a modern AMD or Inter 64-bit CPU with at least
2 cores and a minimum of 4GB RAM for the OS. It can be installed in a VM, Linux
Container (LXC), or bare metal. This document will cover the installation in a
Linux Container (LXC) on Proxmox.

### 2.1. Acquire and Prepare Image

The recommended operating system to run Proxmox Datacenter Manager on is
'Debian 13 Bookworm (standard)'. Proxmox comes with a LXC Container Template
called 'debian-13-standard' and this is sufficient for the Proxmox Datacenter
Manager LXC.

Refer to [Linux Container Template](common-procedures.md#214-linux-container-template)
instructions to download a Debian LXC template.

## 3. Installation

This section highlights the installation process for a new Proxmox Datacenter
Manager system using a Proxmox VE Linux Container.

### 3.1. Create Linux Container

Refer to [Create Linux Container](common-procedures.md#create-linux-container)
instructions to create a Debian Linux Container.

Use the following specific settings for the LXC:

<ins>General</ins>
Node: pve01
CT ID: 105
Name: pdm
Unprivileged container: yes
Provide a password

<ins>Template</ins>
Storage: local
Template: debian-13-standard template

<ins>Disks</ins>
Storage: local-lvm
Disk size (GiB): 32

<ins>CPU</ins>
Cores: 2

<ins>Memory</ins>
Memory (MiB): 2048
Swap (MiB): 2048

<ins>Network</ins>
IPv4: DHCP
IPv6: DHCP

<ins>DNS</ins>
Defaults

<ins>Confirm</ins>
Start after created: yes

### 3.2. Proxmox Helper Script

There exists a Proxmox VE Helper Script, if desired to install that way instead.

Refer to [Proxmox Helper Scripts](common-procedures.md#33-proxmox-helper-scripts)
if desired instead.

## 4. Post-Installation

This section highlights the recommended post-installation steps for the new
Vaultwarden system.

### 4.1. Debian Container Configuration

Refer to [Debian Container Configuration](common-procedures.md#41-debian-container-configuration)
to configure the Debian Linux Container.

Make sure to create a PDM Administrator account with the username of
"pdm_manager". You do not need to install Docker.

### 4.2. Install Proxmox Datacenter Manager

In order to install Proxmox Datacenter Manager, it is best to follow the
official documentation provided at
'https://pdm.proxmox.com/docs/installation.html'. Specifically, follow the
section that is named "Install Proxmox Datacenter Manager on Debian". Before you
follow these instructions, however, you must configure the signing key and the
repositories in sections "SecureApt" and "Proxmox Datacenter Manager
No-Subscription Repository" sections, respectively.

These sections will tell you how to use `wget` to get the signing key, modify
'/etc/apt/sources.list.d/proxmox.sources', and finally run
`apt install proxmox-datacenter-manager-container-meta` to install PDM.

### 4.3. Access Server Via Browser

Refer to [Access Server Via Browser](common-procedures.md#42-access-server-via-browser)
to access the server.

The URL will be: https, the node's IP address, and a default port of 8443.

### 4.4. Fix Repositories

When you first log in to Proxmox Datacenter Manager via a web browser, you may
see a warning in the dashboard that says 'Enterprise repository needs valid
subscription'. To fix this, navigate to the 'Repositories' section under the
'Administration' menu. Select the enterprise repository and click disable.

After the repositories are fixed, navigate up to the 'Updates' section and click
'Refresh' to run a `apt update` and update references to apt packages. Once that
completes, click 'Upgrade' to run a `apt upgrade` and upgrade all installed
packages.

### 4.5. Reserve IP Address On Router

Refer to [Reserve IP Address On Router](common-procedures.md#43-reserve-ip-address-on-router)
reserve the desired IP address for the new Vaultwarden LXC.

## 5. Configuration

This section highlights the different parts of Proxmox Datacenter Manager
configuration.

### 5.1. Add Remotes

In order to monitor other Proxmox-based systems, you must add them as remotes
inside of Proxmox Datacenter Manager. To do this, navigate to the 'Remotes' menu
and under the 'COnfiguration' tab click 'Add'.

#### 5.1.1. Add Proxmox VE Remote

Click the "Proxmox VE" option when adding a remote to add a Proxmox VE remote
system to monitor.

Enter the Proxmox VE server address and click 'Next'. If there is a connection
certificate warning, click 'Yes' to trust the Proxmox VE certificate and save
its fingerprint.

Fill in a desired "Remote ID". This will only be used in PDM to identify the
remote. It is recommended to make it the same name as the node's hostname.

You can select "Use existing Token" if you'd like to use a token that already
exists at your remote. Otherwise, select "Login and create Token" to allow PDM
to do this automatically. Enter your login credentials for the remote and modify
the "API Token Name" and "Folder" if desired. Click 'Next' to continue.

You can add another endpoint if desired. More can be added later if necessary.

Click 'Finish' on the summary page if everything looks correct.

#### 5.1.2. Add Proxmox Backup Server Remote

Click the "Proxmox Backup Server" option when adding a remote to add a Proxmox
Backup Server remote system to monitor.

Enter the Proxmox Backup Server address and click 'Next'. If there is a
connection certificate warning, click 'Yes' to trust the Proxmox Backup Server
certificate and save its fingerprint.

Fill in a desired "Remote ID". This will only be used in PDM to identify the
remote. It is recommended to make it the same name as the node's hostname.

You can select "Use existing Token" if you'd like to use a token that already
exists at your remote. Otherwise, select "Login and create Token" to allow PDM
to do this automatically. Enter your login credentials for the remote and modify
the "API Token Name" and "Folder" if desired. Click 'Next' to continue.

Click 'Finish' on the summary page if everything looks correct.
