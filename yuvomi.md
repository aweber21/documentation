# Yumovi

This file contains all of the relevant information regarding Yumovi.

## Table Of Contents

1\. [Yumovi](#1-yumovi)  
1.1\. [Features](#11-features)  
2\. [Pre-Installation](#2-pre-installation)  
2.1\. [Acquire and Prepare Image](#21-acquire-and-prepare-installation)  
3\. [Installation](#3-installation)  
3.1\. [Create Linux Container](#31-create-linux-container)  
3.2\. [Proxmox Helper Script](#32-proxmox-helper-script)  
4\. [Post-Installation](#4-post-installation)  
4.1\. [Debian Container Configuration](#debian-container-configuration)  
4.2\. [Install Yuvomi](#42-install-yuvomi)  
4.3\. [Access Server Via Browser](#43-access-server-via-browser)  
4.4\. [Users](#44-users)  
4.5\. [Reserve IP Address On Router](#44-reserve-ip-address-on-router)  
5\. [Configuration](#5-configuration)  

## 1. Yumovi

Yumovi is a free, open-source, self-hosted-family planner and household
organizer that combines calendars, tasks, meals, shopping lists, budgets, notes,
and more into one progrssive web app (PWA).

### 1.1. Features

- Tasks
- Calendar
- Meals & Recipes
- Shopping
- Budget
- Documents

## 2. Pre-Installation

This section highlights the prerequisites for installation of a new Yuvomi
installation.

Yuvomi can run on Docker, TrueNAS, UNRAID, Home Assistant, or built directly
from source to run in an Linux Containter (LXC) or on a bare metal operating
system.

This document will cover installation for an LXC on Proxmox.

There exists a Proxmox VE Helper Script, if desired.

### 2.1. Acquire and Prepare Image

The recommended operating system to run Yuvomi on is
'Debian 13 Bookworm (standard)'. Proxmox comes with a LXC Container Template
called 'debian-13-standard' and this is sufficient for the Yuvomi LXC.

Refer to [Linux Container Template](common-procedures.md#214-linux-container-template)
instructions to download a Debian LXC template.

### 3. Installation

This section highlights the installation process for a new Yuvomi installation.

**NOTE**: Some of these steps will likely have been completed for you if the
Proxmox VE Helper Script was used.

### 3.1. Create Linux Container

Refer to [Create Linux Container](common-procedures.md#create-linux-container)
instructions to create a Debian Linux Container.

Use the following specific settings for the LXC:

<ins>General</ins>
Node: pve01
CT ID: 125
Name: yuvomi
Unprivileged container: yes
Provide a password

<ins>Template</ins>
Storage: local
Template: debian-13-standard template

<ins>Disks</ins>
Storage: local-lvm
Disk size (GiB): 16

<ins>CPU</ins>
Cores: 1

<ins>Memory</ins>
Memory (MiB): 1024
Swap (MiB): 1024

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
Yuvomi installation.

Begin by clicking 'Start' in the top right corner of the Yuvomi LXC page.
Navigate to the console and login using 'root' and the password provided when
creating the LXC.

### 4.1. Debian Container Configuration

Refer to [Debian Container Configuration](common-procedures.md#41-debian-container-configuration)
to configure the Debian Linux Container.

Make sure to create a Yuvomi Administrator account with the username of
"yuvomi_admin".

### 4.2. Install Yuvomi

To install Yuvomi, you need to pull down the "docker-compose.yml" file and the
example ".env" file before starting the Docker container. This container can be
ran anywhere on the system, like the "yuvomi_admin" home folder for example, but
it is cleaner to keep it in a generic system locaion, like in a "/opt/yuvomi"
directory.

**NOTE**: If you install Yuvomi to "/opt/yuvomi" or another location in the
filesystem that is owned by "root", it will make things easier to change the
owner of the directory to the "yuvomi_admin" user and the "yuvomi_admin"
group by executing the command
`sudo chown -R yuvomi_admin:yuvomi_admin /opt/yuvomi`.

To copy the initial "docker-compose.yml" and ".env" files, use `curl` to pull
them down in the directory you're installing Yuvomi inside of:
`curl -O https://raw.githubusercontent.com/ulsklyc/yuvomi/main/docker-compose.yml`
`curl -O https://raw.githubusercontent.com/ulsklyc/yuvomi/main/.env.example`

**NOTE**: You may need to install curl via `sudo apt install curl` to run the
installation command.

Copy the ".env.example" file to ".env" and replace the locations of
"REPLACE_WITH_..." with strong encryption keys. A good way to do this is by
executing `openssl rand -hex 32` to generate each one.

Finally, run `docker compose up` to pull down the Yuvomi container image and
start it for the first time.

### 4.3. Access Server Via Browser

Refer to [Access Server Via Browser](common-procedures.md#42-access-server-via-browser)
to access the server.

The URL will be: http, the node's IP address, and a default port of 3000.

After navigating to the URL, you will be prompted to setup your administrator
account. You can create a 'yuvomi_admin' account for maintenance and updates,
and an account per user for utilization of Yuvomi.

### 4.4. Users

Navigate to 'Members' under 'Settings' when logged in as an administrator and
add the necessary users by clicking 'Add member' in the middle of the page. Make
sure to 'Allow login' by username and password to let that person login on
another device.

### 4.5. Reserve IP Address On Router

Refer to [Reserve IP Address On Router](common-procedures.md#43-reserve-ip-address-on-router)
reserve the desired IP address for the new Homepage LXC.

## 5. Configuration

This section highlights the configuration of the Yuvomi service.
