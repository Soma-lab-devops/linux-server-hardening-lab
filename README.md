# Linux Server Hardening Lab

This is one of my first practical projects while learning Linux and DevOps.

In this project, I created two Ubuntu virtual machines and started learning how to set up a server, connect to it with SSH and make it more secure.

I also practiced some basic Linux networking commands and firewall settings.

## Project Overview

I used two virtual machines for this lab:

- Ubuntu Desktop: I use this machine to connect to the server and manage it.
- Ubuntu Server: This is the machine that I want to manage.

Both machines run in VirtualBox. I used Bridged Adapter for networking.

## Lab Architecture

```text
Ubuntu Desktop
      |
      | SSH Connection (Port 22)
      |
      v
Ubuntu Server
```

I removed the actual private IP addresses and MAC addresses from this documentation for privacy reasons.

## Tools I Used

- Ubuntu Linux
- VirtualBox
- SSH / OpenSSH
- UFW Firewall
- Ed25519 SSH Keys
- Basic Linux commands (`ip`, `ss`)
- systemctl
- Bash

## What I Did

### 1. Setting Up the Virtual Machines

- Created an Ubuntu Desktop VM.
- Created an Ubuntu Server VM.
- Connected both machines using Bridged Adapter.
- Checked IP addresses and network interfaces.
- Checked the routing table and default gateway.
- Set DHCP reservations on my router to keep the VM IP addresses the same.

### 2. Connecting to the Server with SSH

First, I installed and started the SSH service on Ubuntu Server.

Then I connected to the server from Ubuntu Desktop.

I also created an Ed25519 SSH key pair and added the public key to the server.

After that, I tested the connection and could log in without using the account password.

### 3. Making SSH More Secure

I changed some SSH settings to make remote access more secure.

Here are the settings I used:

| Setting | Value |
|---|---|
| PasswordAuthentication | no |
| PubkeyAuthentication | yes |
| PermitRootLogin | no |
| KbdInteractiveAuthentication | no |
| MaxAuthTries | 3 |

I created a separate configuration file here:

`/etc/ssh/sshd_config.d/00-devops-lab-security.conf`

I checked the configuration with these commands:

```bash
sudo sshd -t
sudo sshd -T
```

I also tested SSH login again after making the changes.

### 4. Setting Up UFW Firewall

I enabled UFW on Ubuntu Server.

Then I allowed SSH only from my Ubuntu Desktop IP address.

I removed the SSH rules that allowed connections from all IP addresses.

After changing the firewall rules, I tested SSH again to make sure I could still connect to the server.

### 5. Checking the Network

I practiced using some Linux commands to check the network and see what is happening on the server.

Some commands I used:

```bash
ip -br addr
```

Shows network interfaces and IP addresses.

```bash
ip route
```

Shows the routing table.

```bash
ss -tulpn
```

Shows listening network ports and services.

I also used these commands to understand which services were running and which ports they were using.

## Some Security Things I Learned

During this project, I learned why it is better to:

- Use SSH keys instead of password login.
- Disable direct root login through SSH.
- Allow SSH only from trusted IP addresses.
- Keep the private SSH key on my own computer.
- Check SSH configuration before restarting or reloading the service.

## Tests I Performed

I tested the following things:

- Checked if the SSH service was running.
- Tested SSH login with my private key.
- Checked that password login was disabled.
- Checked the SSH configuration for errors.
- Tested the connection after enabling UFW.
- Checked network connectivity after restarting the virtual machines.

## What I Want to Learn Next

This project is still in progress. I want to add more things to it step by step.

My next plans are:

- Install Docker and learn how to run containers.
- Work with Docker Compose.
- Learn how to set up Nginx as a reverse proxy.
- Write a simple Bash script to check server health.
- Learn Ansible for server setup and automation.
- Set up monitoring with Prometheus and Grafana.
- Practice troubleshooting and fixing common server problems.

## What I Learned So Far

This project helped me get more familiar with Linux, SSH, users, firewall settings and basic networking.

I still have a lot to learn, but I want to keep improving this lab and add more things as I learn them.
