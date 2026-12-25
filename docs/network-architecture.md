# Network Architecture

## Introduction

In this part of my project, I created two Ubuntu virtual machines using VirtualBox.

I wanted to connect these two machines and use one of them to manage the other one.

I used Ubuntu Desktop to connect to Ubuntu Server through SSH.

## My Lab Setup

I have two virtual machines:

- **Ubuntu Desktop:** I use this machine to manage the server and run commands.
- **Ubuntu Server:** This is the machine that I connect to and manage.

Both machines use Bridged Adapter in VirtualBox.

## Network Diagram

```text
              Local Network
                    |
                Home Router
                    |
              DHCP / Network
                    |
             Bridged Adapter
                    |
          -----------------------
          |                     |
          v                     v
    Ubuntu Desktop        Ubuntu Server
    My Computer           Remote Server
          |                     |
          +------ SSH ----------+
                Port 22
```

I used this setup so both virtual machines could connect to the same local network.

I did not include the real private IP addresses or MAC addresses in this repository.

## What Each Machine Does

### Ubuntu Desktop

This is my main machine for managing the server.

I use it to:

- Connect to Ubuntu Server using SSH.
- Create and manage SSH keys.
- Run Linux commands.
- Check network information.
- Manage the server remotely.

I also plan to use this machine for Ansible in the next parts of my learning.

### Ubuntu Server

This is the machine I want to manage.

I used it to:

- Install and run the SSH service.
- Allow SSH key login.
- Change some SSH security settings.
- Configure the UFW firewall.
- Test remote connections from Ubuntu Desktop.

I will use this server for more experiments in the future.

## Network Settings

Here are the network settings I used:

| Setting | Value |
|---|---|
| Virtualization Software | Oracle VirtualBox |
| Network Mode | Bridged Adapter |
| IP Address | DHCP |
| IP Reservation | DHCP Reservation on the router |
| Connection | Local Network |

I used DHCP reservations on my router so the virtual machines could keep the same private IP addresses.

The real IP addresses and MAC addresses are not included here for privacy reasons.

## SSH Connection

I used SSH to connect from Ubuntu Desktop to Ubuntu Server.

SSH uses TCP port 22 by default.

I also created an Ed25519 key pair and used the public key for login instead of a normal password.

Some SSH settings I changed:

- Disabled password login.
- Enabled public key login.
- Disabled direct root login.
- Set the maximum authentication attempts to 3.

## Firewall Settings

I enabled UFW on Ubuntu Server.

I allowed SSH connections only from the IP address of my Ubuntu Desktop.

I also removed the rules that allowed SSH connections from all IPv4 and IPv6 addresses.

After changing the firewall settings, I tested the SSH connection again.

## Network Commands I Practiced

I used these commands to learn more about the network:

### 1. Check IP addresses

```bash
ip -br addr
```

I used this command to see the network interfaces and their IP addresses.

### 2. Check the routing table

```bash
ip route
```

This command shows how the system sends network traffic and which gateway it uses.

### 3. Test the connection

```bash
ping -c 4 SERVER_PRIVATE_IP
```

I used ping to check if the server responds to network requests. I replaced `SERVER_PRIVATE_IP` with the actual server IP.

### 4. Check listening ports

```bash
ss -tulpn
```

This command shows the ports and services that are listening on the system.

## What I Learned

During this part, I learned:

- How Bridged Adapter works in VirtualBox.
- How two virtual machines can connect to the same network.
- How DHCP gives IP
