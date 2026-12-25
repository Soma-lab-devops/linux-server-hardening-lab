# UFW Firewall Configuration

## Introduction

In this part of my project, I worked with UFW on Ubuntu Server.

I wanted to learn how to control network access to my server and allow SSH connections only from my Ubuntu Desktop machine.

UFW is a simple firewall tool in Ubuntu that helps control incoming and outgoing network connections.

## 1. Checking the Firewall

First, I checked the firewall status:

```bash
sudo ufw status verbose
```

At the beginning, the firewall was inactive.

I also checked the existing rules with:

```bash
sudo ufw status numbered
```

This command shows the firewall rules with numbers, so it is easier to find and remove a rule later.

## 2. Allowing SSH

Before turning on the firewall, I added a rule for SSH.

```bash
sudo ufw allow OpenSSH
```

I did this because I connect to Ubuntu Server using SSH, and I did not want to lose my connection after enabling the firewall.

I checked the added rule:

```bash
sudo ufw show added
```

Then I enabled UFW:

```bash
sudo ufw enable
```

After that, I checked its status again:

```bash
sudo ufw status verbose
```

## 3. Allowing SSH Only From My Desktop

At first, the SSH rule allowed connections from any IP address.

I wanted to make this more restricted, so I added a new rule to allow SSH only from my Ubuntu Desktop IP address.

```bash
sudo ufw allow from ADMIN_WORKSTATION_IP to any port 22 proto tcp
```

`ADMIN_WORKSTATION_IP` is a placeholder for the private IP address of my Ubuntu Desktop machine.

I used this rule because I only wanted my own administration machine to connect to the server through SSH.

After adding the new rule, I removed the old rules that allowed SSH connections from everywhere.

## 4. Checking the Final Rules

I used this command to check the firewall rules again:

```bash
sudo ufw status numbered
```

The final rule should look similar to this:

```text
22/tcp ALLOW IN ADMIN_WORKSTATION_IP
```

This means that SSH connections are allowed only from the IP address I specified.

I also removed the unrestricted SSH rules for IPv4 and IPv6.

## 5. Testing the SSH Connection

After changing the firewall rules, I tested the SSH connection again from Ubuntu Desktop.

```bash
ssh -i ~/.ssh/devops_lab_ed25519 USERNAME@SERVER_IP
```

The connection worked, so I could still manage the server after restricting SSH access.

This test was important because I wanted to make sure that my firewall settings were not blocking my own connection.

## 6. Commands I Learned

These are some commands I used while working with UFW:

| Command | What it does |
|---|---|
| `sudo ufw status` | Shows if the firewall is active. |
| `sudo ufw status verbose` | Shows more information about UFW. |
| `sudo ufw status numbered` | Shows firewall rules with numbers. |
| `sudo ufw show added` | Shows the rules that were added. |
| `sudo ufw enable` | Turns on the firewall. |
| `sudo systemctl status ufw` | Checks the UFW service status. |
| `sudo ss -tulpn` | Shows listening network ports. |

## 7. Things I Learned

During this part, I learned:

- What a firewall does.
- How to check the status of UFW.
- How to allow SSH connections.
- How to restrict access to a specific IP address.
- How to check and remove firewall rules.
- Why it is important to allow SSH before enabling UFW on a remote server.

I also learned that if the IP address of my Desktop machine changes, I may need to update the firewall rule.

## Summary

In this part of my project, I enabled UFW on Ubuntu Server and restricted SSH access to my Ubuntu Desktop machine.

I tested the SSH connection after changing the rules to make sure everything was still working.

This was my first practical experience with setting up a firewall and controlling access to a Linux server.
