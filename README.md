# Linux Server Hardening Lab

A hands-on DevOps and Linux security project focused on deploying and securing an Ubuntu Server virtual machine using SSH, Linux networking tools, and UFW firewall.


## Project Overview

The goal of this project is to build a Linux server environment and apply essential server administration and security practices.

An Ubuntu Desktop virtual machine is used as the administration machine, while Ubuntu Server acts as the managed host.

## Lab Architecture

Ubuntu Desktop
       |
       | SSH over TCP/22
       |
       v
Ubuntu Server

Both virtual machines run on VirtualBox using Bridged Adapter networking.

Actual private IP addresses and MAC addresses are intentionally omitted from this documentation.

## Technologies & Tools

- Ubuntu Linux
- VirtualBox
- OpenSSH
- SSH Key Authentication (Ed25519)
- UFW Firewall
- Linux Networking (`ip`, `ss`)
- systemd / systemctl
- Bash

## Implemented Tasks

### 1. Linux Server Setup

- Created Ubuntu Desktop and Ubuntu Server virtual machines.
- Configured Bridged Adapter networking.
- Inspected network interfaces, IP addresses, and routing tables.
- Configured DHCP reservations for consistent private IP addresses.

### 2. SSH Configuration

- Installed and enabled the SSH service.
- Configured remote administration from Ubuntu Desktop to Ubuntu Server.
- Generated an Ed25519 SSH key pair.
- Configured public-key authentication.
- Verified remote access using SSH keys.

### 3. SSH Hardening

Applied the following SSH security settings:

| Configuration | Value |
|---|---|
| PasswordAuthentication | no |
| PubkeyAuthentication | yes |
| PermitRootLogin | no |
| KbdInteractiveAuthentication | no |
| MaxAuthTries | 3 |

Created a dedicated SSH configuration file:

`/etc/ssh/sshd_config.d/00-devops-lab-security.conf`

Validated the configuration using `sshd -t` and inspected effective settings using `sshd -T`.

### 4. UFW Firewall Configuration

- Enabled UFW.
- Restricted SSH access to the administration machine's reserved IPv4 address.
- Removed unrestricted SSH access rules for IPv4 and IPv6.
- Verified that SSH connectivity remained functional after firewall changes.

### 5. Network Inspection

Used Linux networking tools to inspect:

- Network interfaces and IP addresses.
- Routing tables and default gateways.
- Listening TCP and UDP sockets.
- Services listening on network ports.

Commands used include:

`ip -br addr`

`ip route`

`ss -tulpn`

## Security Practices

- Used SSH key-based authentication instead of password-based SSH login.
- Disabled direct root login over SSH.
- Restricted inbound SSH access through UFW.
- Kept the private SSH key on the administration machine.
- Validated SSH configuration before applying changes.

## Verification

The following checks were performed:

- Verified SSH service status.
- Tested SSH key-based authentication.
- Verified that password-based SSH authentication was rejected.
- Validated SSH configuration syntax and effective settings.
- Tested remote SSH connectivity after enabling UFW.
- Verified network connectivity after virtual machine restarts.

## Planned Improvements

The following components will be added in future stages:

- Docker and Docker Compose deployment.
- Nginx reverse proxy configuration.
- Bash health-check automation.
- Ansible-based server provisioning and configuration.
- Monitoring, logging, and troubleshooting.
- Additional Linux security hardening.

## Learning Outcomes

This project provides hands-on experience with Linux server administration, SSH security, firewall configuration, networking, and infrastructure management.

More components will be added as the project evolves.
