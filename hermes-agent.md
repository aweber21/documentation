# Hermes Agent

This file contains all of the relevant information regarding Hermes Agent.

## Table Of Contents

1\. [Hermes Agent](#1-hermes-agent)  
1.1\. [Features](#11-features)  
2\. [Pre-Installation](#2-pre-installation)  
2.1\. [Acquire and Prepare Image](#21-acquire-and-prepare-installation)  
2.2\. [Create Nous Portal Account](#22-create-nous-portal-account)  
3\. [Installation](#3-installation)  
3.1\. [Create Linux Container](#31-create-linux-container)  
3.2\. [Proxmox Helper Script](#32-proxmox-helper-script)  
4\. [Post-Installation](#4-post-installation)  
4.1\. [Debian Container Configuration](#debian-container-configuration)  
4.2\. [Install Hermes Agent](#42-install-hermes-agent)  
4.2.1\. [Full Setup](#421-full-setup)  
4.2.2\. [Configure Models](#422-configure-models)  
4.2.3\. [Configure Tools](#423-configure-tools)  
4.2.4\. [Configure Gateway and WebApp](#424-configure-gateway-and-webapp)  
4.2.5\. [Configure Memory](#424-configure-memory)  
4.3\. [Reserve IP Address On Router](#43-reserve-ip-address-on-router)  
5\. [Configuration](#5-configuration)  
5.1\. [Messaging Platforms](#5-messaging-platforms)  
5.1.1\. [Open WebUI](#511-open-webui)  
5.1.1.1\. [Users](#5111-users)  
5.1.1.2\. [Connect To Hermes](#5112-connect-to-hermes)  

## 1. Hermes Agent

Hermes Agent is a self-improving AI agent built by Nouse Research. It is the
only agent with a built-in learning loop. It creates skills from experience,
improves them during use, nudges itself to persist knowledge, and builds a
deepening model of who you are across sessions.

### 1.1. Features

- Lives Everywhere
- Persistent Memory
- Focused Automation
- Tasks Multiplied
- Browse the Web
- Isolated Sandboxing

## 2. Pre-Installation

This section highlights the prerequisites for installation of a new Hermes Agent
installation.

There are multiple ways to host a Hermes Agent.

This document will cover installation for an LXC on Proxmox.

There exists a Proxmox VE Helper Script, if desired.

### 2.1. Acquire and Prepare Image

Refer to [Linux Container Template](common-procedures.md#214-linux-container-template)
instructions to download a Debian LXC template.

### 2.2. Create Nous Portal Account

A Nous Portal account will allow you to use free models for your Hermes Agent.
Hermes supports connecting any external model, so this is not strictly necessary
unless you plan to use models from the Nous Portal. Nous Portal also offers free
models to use if desired.

Navigate to 'https://portal.nousresearch.com' and click the 'Create Nous
Account' in the top left. Continue through the account creation process.

Once you are logged in, navigate to the 'General' tab under 'Settings' to change
the display name for the tailnet. Also if desired, navigate to the 'Device
management' tab and turn on the 'Manually approve new devices' switch if you
want to explicitly approve new devices that try and join the tailnet. This is
more secure than allowing any device to join if provided the correct link.

### 3. Installation

This section highlights the installation process for a new Hermes Agent
installation.

### 3.1. Create Linux Container

Refer to [Create Linux Container](common-procedures.md#create-linux-container)
instructions to create a Debian Linux Container.

Use the following specific settings for the LXC:

<ins>General</ins>
Node: pve01
CT ID: 150
Name: hermes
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
Memory (MiB): 4096
Swap (MiB): 4096

<ins>Network</ins>
IPv4: DHCP
IPv6: DHCP

<ins>DNS</ins>
Defaults

<ins>Confirm</ins>
Start after created: no

### 3.2. Proxmox Helper Script

Refer to [Proxmox Helper Scripts](common-procedures.md#33-proxmox-helper-scripts)
if desired instead.

## 4. Post-Installation

This section highlights the recommended post-installation steps for a new
Hermes installation.

Begin by clicking 'Start' in the top right corner of the Hermes LXC page.
Navigate to the console and login using 'root' and the password provided when
creating the LXC.

### 4.1. Debian Container Configuration

Refer to [Debian Container Configuration](common-procedures.md#41-debian-container-configuration)
to configure the Debian Linux Container.

Make sure to create a Hermes Administrator account with the username of
"hermes_admin". You do not need to install Docker unless you want to utilize
Open WebUI.

### 4.2. Install Hermes Agent

In order to install Hermes Agent, it is best to follow the official
documentation provided at
'https://hermes-agent.nousresearch.com/docs/getting-started/installation'.
Specifically, follow the section that is named "Without Hermes Desktop".

This section will tell you to run the command
`curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash`. Follow the
instructions to complete the installation.

**NOTE**: You may need to install curl via `sudo apt install curl` to run the
installation command. It may also tell you that you need to install git via
`sudo apt install git`.

After the installation command is ran, select the configuration option to set up
Hermes Agent for the first time. It is recommended to do "Full setup" to
configure everything from the beginning.

**NOTE**: You can run `hermes setup` later to go through the "Full Setup"
process again, or if you went with another option initially.

After configuration is complete, restart your terminal or execute
`source ~/.bashrc` and `hermes` to start chatting. You will have temporary
access to a free model for your first interactions.

#### 4.2.1. Full Setup

The "Full setup" option walks you through every provider, tool, and option. The
recommended setup is described below.

To start out, select "Nous Portal" to connect the account you created in the
Nous Portal. Follow the connection instructions and select a free model to start
off with. Also, select "medium" reasoning to start.

This Hermes Agent installation will be running on the current installation that
is being configured, so you will select "Local" as the backend. If you're
configuring this on another machine and wanting to use this server as a backend,
you would choose another option.

You do not need to configure any platforms initially. This can be configured
later. So, just press "Enter" with no platforms toggled.

For a server installation, you do want to install the gateway service to Hermes
starts automatically and keeps the Hermes Agent available at all times.

Unless there is specific functionality that should be enabled from the
beginning, it is sufficient to keep the default set of tools for the CLI. Again,
these can be changed later.

For a browser for web search, the "Local Browser" should be sufficient unless
other functionality is needed with other browsers.

For image generation, you can keep "Nous Subscription" and configure other
options later.

For text-to-speech, you can keep "Microsoft Edge TTS" and configure other
options later.

For search providers, you can keep "Nous Subscription" and configure other
options later.

To maintain privacy, don't share data with Nous by selecting "No thanks".

After setup is complete, run `hermes doctor` to see if everything looks
acceptable. There may be many warnings that do not matter, but sift through them
to make sure what you are looking for is working correctly.

**NOTE**: One of the main warnings you need to fix for a server is the "Systemd
linger disabled" error. Run the `sudo loginctl enable-linger $USER` to make sure
the gateway doesn't stop after logout.

**NOTE**: Upstream lockfile vulnerabilities may be worth fixing, but will be
overwritten on the next `hermes update`.

#### 4.2.2. Configure Models

In the terminal, execute `hermes model` to connect models that you can use with
Hermes Agent. You can add multiple providers to have options if desired.

**NOTE**: All available models will be shown after a provider is added. It is
your responsibility to select free models.

#### 4.2.3. Configure Tools

In the terminal, execute `hermes tools` to set up tools that your Hermes Agent
can use.

In this menu, you also can connect other providers for certain tools. For
example, you can connect OpenAI's free image generation tool when you connect
your account.

#### 4.2.4. Configure Gateway and WebApp

The Hermes Agent Gateway can serve a Hermes Desktop-like workspace to a normal
browser. This will be used mostly by the Hermes Agent administrator to manage
the Hermes Agent through a GUI.

To enable the WebApp, run `hermes config set webapp.enabled true`.

To access the WebApp from other devices add "host: 0.0.0.0" and "port: 9120"
under the "webapp" section in "~/.hermes/config.yaml" to open the WebApp to
other devices on the network. On top of this, you must configure a means of
authentication. For local access, username and password is sufficient. To do
this, create a "dashboard.basic_auth" section in the same file and add
"username" and "password" fields. These can be environment variables that are
set in "~/.hermes/.env" if desired.

Afterward, restart the gateway with `hermes gateway restart` and start the
webapp with `hermes webapp`.

The URL will be: http, the node's IP address, and a default port of 9120.

#### 4.2.5. Configure Memory

You can configure external memory like Honcho, Hindsight, Mnemosyne, etc. This
is optional since Hermes has built-in memory already. These external memory
providers add another layer to memory. This can always be added later.

### 4.3. Reserve IP Address On Router

Refer to [Reserve IP Address On Router](common-procedures.md#43-reserve-ip-address-on-router)
reserve the desired IP address for the new Tailscale LXC.

## 5. Configuration

This section highlights the configuration of the Hermes Agent.

### 5.1. Messaging Platforms

Messaging platforms provide a means for interacting with Hermes Agent. As many
of these platforms can be configured at once.

#### 5.1.1. Open WebUI

When you first run Open WebUI, it creates the necessary directory structure for
you. You will need to create a blank Docker Compose file using the command
`touch docker-compose.yml`.

This command needs to be executed within the folder that Open WebUI is to be
installed in. This can be anywhere on the system, like the "hermes_admin" home
folder for example, but it is cleaner to keep it in a generic system location,
like in a "/opt/open-webui" directory.

**NOTE**: If you install Open WebUI to "/opt/open-webui" or another location in
the filesystem that is owned by "root", it will make things easier to change
the owner of the directory to the "hermes_admin" user and the "hermes_admin"
group by executing the command `sudo chown -R hermes_admin:hermes_admin
/opt/open-webui`.

Navigate to 'https://hermesagent.com/docs/user-guide/messaging/open-webui/' and
copy the initial Open WebUI Docker Compose contents from the 'Docker Compose
Setup' section and paste it into the 'docker-compose.yml' that was just created.
Modify it if necessary.

**NOTE**: You may want to connect Hermes before running `docker compose up`
because environment variables stick after initial launch.

Finally, run `docker compose up` to pull down the Open WebUI container image and
start it for the first time. After the logs settle down, navigate to the URL of
the Open WebUI interface.

The URL will be: http, the node's IP address, and a default port of 3000.

#### 5.1.1.1. Connect To Hermes

In your terminal, enable the API server by adding "platforms.api_server.enabled"
to "true" in "~/.hermes/config.yaml".

Also, add a new environment variable in "~/.hermes/.env" called "API_SERVER_KEY"
to use for authentication. This can also be done using the command
`hermes config set API_SERVER_KEY _desired key_`.

**NOTE**: The API_SERVER_KEY must meet certain criteria. The best way to meet
the criteria is to use `openssl rand -hex 32` to generate a random key.

After Hermes is configured, add the same server key to the Open WebUI Docker
environment variables and run `docker compose up` to start Open WebUI.

**NOTE**: If you already started the Docker container previously, you can
execute `docker volume ls` and delete the volume with `docker volume rm _desired
volume_` to start over, or you can manually modify the API keys.

#### 5.1.1.2. Users

Navigate to the "Settings" menu found after clicking the logged in administrator
account picture in the bottom left. Under "Users", click the '+' button in the
top right of the page to create a new user.

**NOTE**: In order for other users to see models, the models must be set to
"Public" in the "Models" menu in the administrator settings.
