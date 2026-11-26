# Network Architecture

## Overview

This document describes the network architecture of the Linux Server Hardening Lab.

The lab consists of two Ubuntu virtual machines running on Oracle VirtualBox.

- **Ubuntu Desktop:** Administration workstation (SSH Client).
- **Ubuntu Server:** Managed Linux server (SSH Server).

Both virtual machines use Bridged Adapter networking.

## Network Topology

                 Local Network
                       |
                  Home Router
                 (DHCP Server)
                       |
              Bridged Networking
                       |
            +----------+----------+
            |                     |
            v                     v
      Ubuntu Desktop        Ubuntu Server
      Administration        Managed Host
      Workstation
            |                     |
            +------ SSH ----------+
                  TCP Port 22


## Machine Roles

### Ubuntu Desktop

The administration machine is used to:

- Connect to the server remotely.
- Manage SSH keys.
- Execute Linux networking commands.
- Perform server administration tasks.
- Act as the Ansible control node in future stages.

### Ubuntu Server

The managed server is used to:

- Run the SSH service.
- Accept public-key-based authentication.
- Enforce SSH security configurations.
- Apply UFW firewall rules.
- Host application services in future stages.

## Network Configuration

- Virtualization platform: Oracle VirtualBox
- Network mode: Bridged Adapter
- Network address assignment: DHCP
- IP management: DHCP Reservation on the router
- Actual private IP and MAC addresses are intentionally excluded from this public documentation.

## Remote Administration

Remote administration is performed over SSH using TCP port 22.

The lab uses Ed25519 public-key authentication.

The server SSH configuration includes:

- Password authentication disabled.
- Public-key authentication enabled.
- Direct root login disabled.
- Maximum authentication attempts limited to three.

## Firewall Access Control

UFW is configured on Ubuntu Server.

Inbound SSH traffic is restricted to the administration workstation's reserved IPv4 address.

Unrestricted SSH access rules for IPv4 and IPv6 have been removed.

## Network Verification

The following commands were used during setup:

ip -br addr
ip route
ping -c 4 <SERVER_PRIVATE_IP>
ss -tulpn


SSH connectivity was tested from Ubuntu Desktop after applying the security and firewall configurations.

## Security Considerations

- The private SSH key remains on the administration machine.
- No private keys or passwords are stored in this repository.
- Network access is restricted using UFW.
- Private network details are omitted from public documentation.

## Future Improvements

- Ansible-based server provisioning.
- Docker and Docker Compose deployment.
- Nginx reverse proxy.
- Bash health-check automation.
- Monitoring and logging.
