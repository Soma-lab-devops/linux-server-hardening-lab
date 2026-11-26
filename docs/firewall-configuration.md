# UFW Firewall Configuration

## Overview

This document describes the firewall configuration implemented on the Ubuntu Server virtual machine.

UFW (Uncomplicated Firewall) was used to control inbound network access and restrict SSH connections to the administration workstation.

## 1. Firewall Status Inspection

The initial firewall status was inspected using:

sudo ufw status verbose


The firewall was initially inactive.

Existing firewall rules were inspected using:

sudo ufw status numbered


## 2. Allowing SSH Before Enabling UFW

Before enabling the firewall, an SSH access rule was added to avoid losing remote administrative access.

Command used:

sudo ufw allow OpenSSH


The added rule was verified using:

sudo ufw show added


UFW was then enabled:

sudo ufw enable


The firewall status was checked again:

sudo ufw status verbose


## 3. Restricting SSH Access

Initially, SSH access was allowed from any IPv4 address and through the corresponding IPv6 rule.

To apply the principle of least privilege, a specific rule was added for the administration workstation.

Command used:

sudo ufw allow from ADMIN_WORKSTATION_IP to any port 22 proto tcp


The placeholder `ADMIN_WORKSTATION_IP` represents the reserved private IPv4 address of the Ubuntu Desktop machine.

After verifying the specific rule, unrestricted SSH access rules for IPv4 and IPv6 were removed.

The final intended rule was:
22/tcp ALLOW IN ADMIN_WORKSTATION_IP


This restricts inbound SSH access to the administration workstation's reserved IPv4 address.

## 4. Firewall Rule Verification

Firewall rules were inspected using:

sudo ufw status numbered


The final configuration was verified to contain the specific SSH access rule without unrestricted SSH access rules.

## 5. Connectivity Testing

After applying the firewall restrictions, SSH connectivity was tested again from the Ubuntu Desktop machine.

Example:

ssh -i ~/.ssh/devops_lab_ed25519 USERNAME@SERVER_IP


Successful remote access confirmed that the administration workstation could still connect to the server.

## 6. Security Considerations

- SSH access should be restricted to trusted administration systems.
- Firewall rules should follow the principle of least privilege.
- SSH access should be allowed before enabling UFW on a remotely managed server.
- Existing administrative sessions and console access should be kept available during firewall changes.
- Network addressing should remain consistent when firewall rules depend on a specific IP address.
- Firewall rules should be reviewed periodically to remove unnecessary access.

## 7. Troubleshooting Commands

The following commands are useful for inspecting and troubleshooting UFW:

sudo ufw status verbose
sudo ufw status numbered
sudo ufw show added
sudo systemctl status ufw
sudo ss -tulpn


## Summary

UFW was enabled on Ubuntu Server and SSH access was restricted to the administration workstation's reserved IPv4 address.

Remote connectivity was successfully tested after applying the firewall restrictions.

This configuration demonstrates basic Linux firewall administration, network access control, and the principle of least privilege.
