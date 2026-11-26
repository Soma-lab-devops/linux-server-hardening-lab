# SSH Configuration and Hardening

## Overview

This document describes the SSH setup and security hardening performed on the Ubuntu Server virtual machine.

The Ubuntu Desktop machine is used as the SSH client, while Ubuntu Server acts as the remote SSH host.

## 1. SSH Service Setup

The OpenSSH server service was checked and enabled using systemd.

Commands used:

sudo systemctl status ssh
sudo systemctl enable --now ssh


The service status was verified to ensure that SSH was running.

## 2. SSH Key Generation

An Ed25519 key pair was generated on the Ubuntu Desktop administration machine.

Command used:

ssh-keygen -t ed25519 -C "devops-lab" -f ~/.ssh/devops_lab_ed25519

The generated files:

- `devops_lab_ed25519`: Private key.
- `devops_lab_ed25519.pub`: Public key.

The public key was transferred to Ubuntu Server using:

ssh-copy-id -i ~/.ssh/devops_lab_ed25519.pub USERNAME@SERVER_IP


The private key was kept on the administration machine and was not transferred to the server.

## 3. SSH Authentication Testing

The connection was tested using public-key authentication:

```bash
ssh -i ~/.ssh/devops_lab_ed25519 USERNAME@SERVER_IP
```

Successful authentication was verified by checking the remote username and hostname.

## 4. SSH Security Hardening

A dedicated SSH configuration file was created:

```text
/etc/ssh/sshd_config.d/00-devops-lab-security.conf
```

The following security settings were applied:

```text
PasswordAuthentication no
PubkeyAuthentication yes
PermitRootLogin no
KbdInteractiveAuthentication no
MaxAuthTries 3
```

### Explanation of Security Settings

| Setting | Value | Purpose |
|---|---|---|
| PasswordAuthentication | no | Disables password-based SSH authentication. |
| PubkeyAuthentication | yes | Allows public-key authentication. |
| PermitRootLogin | no | Prevents direct root login through SSH. |
| KbdInteractiveAuthentication | no | Disables keyboard-interactive authentication. |
| MaxAuthTries | 3 | Limits authentication attempts per connection. |

## 5. Configuration Validation

SSH configuration syntax was validated before applying the changes:

```bash
sudo sshd -t
```

Effective SSH settings were inspected using:

```bash
sudo sshd -T
```

The SSH service was then reloaded:

```bash
sudo systemctl reload ssh
```

## 6. Security Verification

The following tests were performed:

- Verified successful SSH key-based authentication.
- Tested that password-based SSH authentication was rejected.
- Verified that direct root login was disabled in the effective configuration.
- Confirmed that SSH remained accessible after reloading the service.

## 7. Security Considerations

- Private SSH keys must never be uploaded to public repositories.
- Passphrases and account passwords must not be stored in project documentation.
- SSH access should be restricted to trusted administration systems.
- SSH configuration should be validated before applying changes.
- An existing administrative session and console access should be kept available during security configuration changes.

## Summary

SSH key-based authentication was configured successfully, password-based SSH authentication was disabled, and direct root login was prohibited.

The resulting configuration provides a more controlled approach to remote Linux server administration.
