# LubeLogger

This file contains all of the relevant information regarding LubeLogger.

## Table Of Contents

1\. [LubeLogger](#1-lubelogger)  
1.1\. [Features](#11-features)  
2\. [Pre-Installation](#2-pre-installation)  
2.1\. [Acquire and Prepare Image](#21-acquire-and-prepare-installation)  
3\. [Installation](#3-installation)  
3.1\. [Create Linux Container](#31-create-linux-container)  
3.2\. [Proxmox Helper Script](#32-proxmox-helper-script)  
4\. [Post-Installation](#4-post-installation)  
4.1\. [Debian Container Configuration](#debian-container-configuration)  
4.2\. [Install LubeLogger](#42-install-lube-logger)  
4.3\. [Users](#43-users)  
4.4\. [Access Server Via Browser](#44-access-server-via-browser)  
4.5\. [Reserve IP Address On Router](#45-reserve-ip-address-on-router)  
5\. [Configuration](#5-configuration)  

## 1. LubeLogger

LubeLogger is a self-hosted, open-source, unconventionally-named vehicle
maintenance records and fuel mileage tracker application. It allows for an
overview of vehicle expenses, plan and track progress of to-do's, and track work
done and fuel economy for your vehicles. It helps to never miss another
scheduled maintenance.

### 1.1. Features

- Dashboard
- Planner
- Vehicle Records
- Fuel Tracker
- Supplies
- Reminders

## 2. Pre-Installation

This section highlights the prerequisites for installation of a new LubeLogger
installation.

LubeLogger can run in Docker, Kubernetes, Windows executables, and on Linux bare
metal.

This document will cover installation for a Docker container in an LXC on
Proxmox.

There exists a Proxmox VE Helper Script, if desired.

### 2.1. Acquire and Prepare Image

The recommended operating system to run LubeLogger on is
'Debian 13 Bookworm (standard)'. Proxmox comes with a LXC Container Template
called 'debian-13-standard' and this is sufficient for the LubeLogger LXC.

Refer to [Linux Container Template](common-procedures.md#214-linux-container-template)
instructions to download a Debian LXC template.

### 3. Installation

This section highlights the installation process for a new LubeLogger
installation.

**NOTE**: Some of these steps will likely have been completed for you if the
Proxmox VE Helper Script was used.

### 3.1. Create Linux Container

Refer to [Create Linux Container](common-procedures.md#create-linux-container)
instructions to create a Debian Linux Container.

Use the following specific settings for the LXC:

<ins>General</ins>
Node: pve01
CT ID: 107
Name: lubelogger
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
"lubelogger_admin".

### 4.2. Install LubeLogger

When you first run Actual, it creates the necessary directory structure for
you. You will need to create a blank Docker Compose file using the command
`touch docker-compose.yml`.

This command needs to be executed within the folder that LubeLogger is to be
installed in. This can be anywhere on the system, like the "lubelogger_admin"
home folder for example, but it is cleaner to keep it in a generic system
location, like in a "/opt/lubelogger" directory.

**NOTE**: If you install LubeLogger to "/opt/lubelogger" or another location
in the filesystem that is owned by "root", it will make things easier to change
the owner of the directory to the "lubelogger_admin" user and the
"lubelogger_admin" group by executing the command
`sudo chown -R lubelogger_admin:lubelogger_admin /opt/lubelogger`.

Navigate to
'https://github.com/hargata/lubelog/blob/main/docker-compose.yml' and copy
the initial LubeLogger Docker Compose contents and paste it into the
'docker-compose.yml' that was just created. Modify it if necessary.

Finally, run `docker compose up` to pull down the LubeLogger container image
and start it for the first time.

### 4.3. Users

In order to create users for LubeLogger, navigate to the "Settings" menu and
"Enable Authentication". Create a username and password for the administrator
account. For example, "lubelogger_admin" will be the administrator.

After logging in as the administrator, navigate to the "Admin Panel" by clicking
the dropdown arrow in the top-left. Click the 'Manage Tokens' button and
'Generate' a new token for an email address. Copy this token and "Register" the
account at the LubeLogger login screen.

### 4.4. Access Server Via Browser

Refer to [Access Server Via Browser](common-procedures.md#42-access-server-via-browser)
to access the server.

The URL will be: http, the node's IP address, and a default port of 8080.

**NOTE**: You will need to set a password for your server on the first login.
Make sure to record this to use in the future.

### 4.5. Reserve IP Address On Router

Refer to [Reserve IP Address On Router](common-procedures.md#43-reserve-ip-address-on-router)
reserve the desired IP address for the new Homepage LXC.

## 5. Configuration

This section highlights the configuration of the LubeLogger service.
