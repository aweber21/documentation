# Actual Budget

This file contains all of the relevant information regarding Actual Budget.

## Table Of Contents

1\. [Actual Budget](#1-actual-budget)  
1.1\. [Features](#11-features)  
2\. [Pre-Installation](#2-pre-installation)  
2.1\. [Acquire and Prepare Image](#21-acquire-and-prepare-installation)  
3\. [Installation](#3-installation)  
3.1\. [Create Linux Container](#31-create-linux-container)  
3.2\. [Proxmox Helper Script](#32-proxmox-helper-script)  
4\. [Post-Installation](#4-post-installation)  
4.1\. [Debian Container Configuration](#debian-container-configuration)  
4.2\. [Install Actual Budget](#42-install-actual-budget)  
4.3\. [Access Server Via Browser](#43-access-server-via-browser)  
4.4\. [Reserve IP Address On Router](#44-reserve-ip-address-on-router)  
5\. [Configuration](#5-configuration)  
5.1\. [Tracking Budgeting](#51-tracking-budgeting)  

## 1. Actual Budget

Actual Budget is a super fast and privacy-focues app for managing your finances.
At its heart is the well proven and much loved Envelope Budgeting methodology.
You own your data and can do whateber you want with it. Featuring multi-device
sync, optional end-to-end encryption, and so much more.

### 1.1. Features

- Everything in one place
- Syncing across devices
- Bank Sync
- Enevlope Style Budgeting
- Transfers
- Importing Transactions
- Undo and redo
- Migrate your data
- Dark Mode
- API

## 2. Pre-Installation

This section highlights the prerequisites for installation of a new Actual
Budget installation.

Actual Budget can run on Docker, NPM's server CLI, Fly.io, or building from
source on a bare metal OS.

This document will cover installation for a Docker container in an LXC on
Proxmox.

There exists a Proxmox VE Helper Script, if desired.

### 2.1. Acquire and Prepare Image

The recommended operating system to run Actual Budget on is
'Debian 13 Bookworm (standard)'. Proxmox comes with a LXC Container Template
called 'debian-13-standard' and this is sufficient for the Actual Budget LXC.

Refer to [Linux Container Template](common-procedures.md#214-linux-container-template)
instructions to download a Debian LXC template.

### 3. Installation

This section highlights the installation process for a new Actual Budget
installation.

**NOTE**: Some of these steps will likely have been completed for you if the
Proxmox VE Helper Script was used.

### 3.1. Create Linux Container

Refer to [Create Linux Container](common-procedures.md#create-linux-container)
instructions to create a Debian Linux Container.

Use the following specific settings for the LXC:

<ins>General</ins>
Node: pve01
CT ID: 106
Name: actual
Unprivileged container: yes
Provide a password

<ins>Template</ins>
Storage: local
Template: debian-13-standard template

<ins>Disks</ins>
Storage: local-lvm
Disk size (GiB): 16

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

Refer to [Proxmox Helper Scripts](common-procedures.md#33-proxmox-helper-scripts)
if desired instead.

## 4. Post-Installation

This section highlights the recommended post-installation steps for a new
Actual Budget installation.

### 4.1. Debian Container Configuration

Refer to [Debian Container Configuration](common-procedures.md#41-debian-container-configuration)
to configure the Debian Linux Container.

Make sure to create a Actual Administrator account with the username of
"actual_admin".

### 4.2. Install Actual Budget

When you first run Actual, it creates the necessary directory structure for
you. You will need to create a blank Docker Compose file using the command
`touch docker-compose.yml`.

This command needs to be executed within the folder that Actual is to be
installed in. This can be anywhere on the system, like the "actual_admin"
home folder for example, but it is cleaner to keep it in a generic system
location, like in a "/opt/actual" directory.

**NOTE**: If you install Actual to "/opt/actual" or another location
in the filesystem that is owned by "root", it will make things easier to change
the owner of the directory to the "actual_admin" user and the
"actual_admin" group by executing the command
`sudo chown -R actual_admin:actual_admin /opt/actual`.

Navigate to
'https://github.com/actualbudget/actual/blob/master/packages/sync-server/docker-compose.yml'
and copy the initial Actual Docker Compose contents and paste it into the
'docker-compose.yml' that was just created. Modify it if necessary.

Finally, run `docker compose up` to pull down the Actual container image
and start it for the first time.

### 4.3. Access Server Via Browser

Refer to [Access Server Via Browser](common-procedures.md#42-access-server-via-browser)
to access the server.

The URL will be: http, the node's IP address, and a default port of 5006.

**NOTE**: You will need to set a password for your server on the first login.
Make sure to record this to use in the future.

### 4.4. Reserve IP Address On Router

Refer to [Reserve IP Address On Router](common-procedures.md#43-reserve-ip-address-on-router)
reserve the desired IP address for the new Homepage LXC.

**NOTE**: Make sure to update /opt/homepage/.env with the newly reserved IP to
maintain access from other devices through that IP address.

## 5. Configuration

This section highlights the configuration of the Homepage service.

### 5.1. Tracking Budgeting

By default, Actual uses "Envelope Budgeting". In this system, every dollar has
an envelope that it falls into. You can switch Actual to use "Tracking
Budgeting" instead. In this system, you are monitoring where money goes and keep
track of how much money is saved.

To set up tracking budgeting, navigate to the 'General' tab under the 'Settings'
menu. There is a "Budget" section that allows you to 'Switch to tracking
budgeting' to change the system.
