# SSH Configuration

## Introduction

In this part of my project, I worked with SSH to connect to my Ubuntu Server from another computer.

I also learned how to use SSH keys and change some settings to make the connection more secure.

I used Ubuntu Desktop to connect to Ubuntu Server.

## 1. Starting the SSH Service

First, I checked if the SSH service was installed and running on Ubuntu Server.

```bash
sudo systemctl status ssh
```

Then I enabled the service and started it:

```bash
sudo systemctl enable --now ssh
```

This command starts SSH and also makes it start automatically when the server boots.

## 2. Creating SSH Keys

Instead of using my account password every time I connect, I decided to use SSH keys.

I created an Ed25519 key pair on Ubuntu Desktop:

```bash
ssh-keygen -t ed25519 -C "devops-lab" -f ~/.ssh/devops_lab_ed25519
```

This command created two files:

- `devops_lab_ed25519`: My private key.
- `devops_lab_ed25519.pub`: My public key.

The public key was copied to Ubuntu Server with this command:

```bash
ssh-copy-id -i ~/.ssh/devops_lab_ed25519.pub USERNAME@SERVER_IP
```

I kept the private key on Ubuntu Desktop and did not copy it to the server.

## 3. Testing the SSH Connection

After copying the public key, I tested the connection from Ubuntu Desktop:

```bash
ssh -i ~/.ssh/devops_lab_ed25519 USERNAME@SERVER_IP
```

The connection worked and I could log in to Ubuntu Server using my SSH key.

I also used these commands to check where I was connected:

```bash
hostname
whoami
```

## 4. Changing SSH Settings

After testing the connection, I wanted to make SSH a little more secure.

I created a separate configuration file:

```text
/etc/ssh/sshd_config.d/00-devops-lab-security.conf
```

I added these settings:

```text
PasswordAuthentication no
PubkeyAuthentication yes
PermitRootLogin no
KbdInteractiveAuthentication no
MaxAuthTries 3
```

Here is what I understood about these settings:

| Setting | What it does |
|---|---|
| `PasswordAuthentication no` | Disables normal password login through SSH. |
| `PubkeyAuthentication yes` | Allows users to log in using SSH keys. |
| `PermitRootLogin no` | Does not allow direct root login through SSH. |
| `KbdInteractiveAuthentication no` | Disables keyboard-interactive login. |
| `MaxAuthTries 3` | Allows a maximum of 3 authentication attempts per connection. |

## 5. Checking the Configuration

Before applying the changes, I checked the SSH configuration for errors:

```bash
sudo sshd -t
```

I also used this command to see the settings that SSH actually uses:

```bash
sudo sshd -T
```

After checking everything, I reloaded the SSH service:

```bash
sudo systemctl reload ssh
```

## 6. Testing the New Settings

After changing the configuration, I tested SSH again.

The tests included:

- Connecting with my SSH private key.
- Checking that password login was rejected.
- Checking that direct root login was disabled.
- Making sure SSH was still working after reloading the service.

The tests worked as expected.

## 7. Some Things I Learned

While working on this part, I learned a few important things:

- SSH keys can be used instead of normal password authentication.
- The private key should stay on my own computer.
- The public key can be copied to the server.
- Disabling root login is a good security practice.
- It is important to check SSH configuration before reloading the service.
- It is better to keep an existing SSH session open while testing security changes, so I don't accidentally lose access to the server.

## Summary

In this part of the project, I learned how to enable SSH, create SSH keys and change some basic security settings.

I also tested the connection after making the changes to make sure everything was still working.

This was my first practical experience with SSH configuration and basic Linux server security.
