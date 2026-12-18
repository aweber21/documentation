# Vaultwarden

This file contains all of the relevant information regarding Vaultwarden.

## Table Of Contents

1\. [Vaultwarden](#1-vaultwarden)  
1.1\. [Features](#11-features)  
2\. [Pre-Installation](#2-pre-installation)  
2.1\. [Acquire and Prepare Image](#21-acquire-and-prepare-installation)  
3\. [Installation](#3-installation)  
3.1\. [Create Linux Container](#31-create-linux-container)  
3.2\. [Proxmox Helper Script](#32-proxmox-helper-script)  
4\. [Post-Installation](#4-post-installation)  
4.1\. [Debian Container Configuration](#41-debian-container-configuration)  
4.2\. [Install Vaultwarden](#42-install-vaultwarden)  
4.3\. [Access Server Via Browser](#43-access-server-via-browser)  
4.3.1\. [Enable Admin Page](#431-enable-admin-page)  
4.4\. [Users and Organizations](#44-users-and-organizations)  
4.5\. [Reserve IP Address On Router](#45-reserve-ip-address-on-router)  
5\. [Configuration](#5-configuration)  
5.1\. [Bitwarden Backups](#51-bitwarden-backups)  

## 1. Vaultwarden

Vaultwarden is an alternative server implementation of the Bitwarden Client API,
written in Rust and compatible with official Bitwarden clients, perfect for
self-hosted deployment where running the official resource-heavy service might
not be ideal.

### 1.1. Features

- Personal Vault
- Send
- Attachments
- Website Icons
- Personal API Key
- Organizations
- MFA/2FA
- Emergency Access
- Vaultwarden Admin Backend
- Modified Web Vault Client

## 2. Pre-Installation

This section highlights the prerequisites for installation of a new Vaultwarden
installation.

Vaultwarden offers multiple container options as well as the capability to build
from source. This makes it mostly agnostic to the OS it is deployed on. This
document will cover the Docker installation in a Linux Container (LXC) on
Proxmox.

### 2.1. Acquire and Prepare Image

The recommended operating system to run Vaultwarden on is
'Debian 13 Bookworm (standard)'. Proxmox comes with a LXC Container Template
called 'debian-13-standard' and this is sufficient for the Vaultwarden LXC.

Refer to [Linux Container Template](common-procedures.md#214-linux-container-template)
instructions to download a Debian LXC template.

## 3. Installation

This section highlights the installation process for a new Vaultwarden system
using a Proxmox VE Linux Container.

Begin by clicking 'Start' in the top right corner of the Vaultwarden LXC page.
Navigate to the console and login using 'root' and the password provided when
creating the LXC.

### 3.1. Create Linux Container

Refer to [Create Linux Container](common-procedures.md#create-linux-container)
instructions to create a Debian Linux Container.

Use the following specific settings for the LXC:

<ins>General</ins>
Node: pve01
CT ID: 104
Name: vaultwarden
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

There exists a Proxmox VE Helper Script, if desired to install that way instead.

Refer to [Proxmox Helper Scripts](common-procedures.md#33-proxmox-helper-scripts)
if desired instead.

## 4. Post-Installation

This section highlights the recommended post-installation steps for the new
Vaultwarden system.

### 4.1. Debian Container Configuration

Refer to [Debian Container Configuration](common-procedures.md#41-debian-container-configuration)
to configure the Debian Linux Container.

Make sure to create a Vaultwarden Administrator account with the username of
"vaultwarden_admin".

### 4.2. Install Vaultwarden

When you first run Vaultwarden, it creates the necessary directory structure for
you. You will need to create a blank Docker Compose file using the command
`touch docker-compose.yml`.

This command needs to be executed within the folder that Vaultwarden is to be
installed in. This can be anywhere on the system, like the "vaultwarden_admin"
home folder for example, but it is cleaner to keep it in a generic system
location, like in a "/opt/vaultwarden" directory.

**NOTE**: If you install Vaultwarden to "/opt/vaultwarden" or another location
in the filesystem that is owned by "root", it will make things easier to change
the owner of the directory to the "vaultwarden_admin" user and the
"vaultwarden_admin" group by executing the command
`sudo chown -R vaultwarden_admin:vaultwarden_admin /opt/vaultwarden`.

Navigate to
'https://github.com/dani-garcia/vaultwarden/wiki/Using-Docker-Compose' and copy
the initial Vaultwarden Docker Compose contents from the 'Minimal template...'
section and paste it into the 'docker-compose.yml' that was just created.
Modify it if necessary.

Finally, run `docker compose up` to pull down the Vaultwarden container image
and start it for the first time.

### 4.3. Access Server Via Browser

Refer to [Access Server Via Browser](common-procedures.md#42-access-server-via-browser)
to access the server.

**NOTE**: Vaultwarden requires HTTPS to work and will not work with plain HTTP.
Make sure to update your reverse proxy if necessary.

The URL will be: https, the reverse proxy's IP address, and the reverse proxy's
IP address mapped to http://vaultwarden-ip:vaultwarden-port

#### 4.3.1. Enable Admin Page

The admin page can be enabled to configure the Vaultwarden instance via a web
browser. Everything in the admin page can also be done through environment
variables.

To enable the admin page, set the 'ADMIN_TOKEN' environment variable and pass it
through to the Docker container. This will be used as the password to enter the
admin page.

The URL will be the same as the Vaultwarden address followed by "/admin":
http://vaultwarden-ip:vaultwarden-port/admin

### 4.4. Users and Organizations

The admin page offers an "Invite User" functionality under the "Users" tab to
invite users to create accounts. Users can also navigate to the Vaultwarden
login page and click "Create Account" if the 'SIGNUPS_ALLOWED' environment
variable is still set to true.

**NOTE**: It is recommended to set 'SIGNUPS_ALLOWED' to false once you have the
admin panel create for invite, or you created the necessary accounts.

### 4.5. Reserve IP Address On Router

Refer to [Reserve IP Address On Router](common-procedures.md#43-reserve-ip-address-on-router)
reserve the desired IP address for the new Vaultwarden LXC.

## 5. Configuration

This section highlights the different parts of Vaultwarden configuration.

### 5.1. Bitwarden Backups

TODO:
