# Linux Users and Permissions

In this part of my project, I practiced creating users, working with groups and setting file permissions.

I wanted to make a directory where one user can manage files and another user can only read them.

## 1. Users

I worked with three users:

- `soma`: My main user on the server. It has sudo access.
- `deploy1`: A normal user that I created for deployment tasks.
- `www-data`: A system user that is commonly used by web servers like Nginx.

I created `deploy1` because I did not want to use my main user for every task.

## 2. Creating a Group

I created a group called `webdeploy`.

```bash
sudo groupadd webdeploy
```

Then I added `deploy1` and `www-data` to this group.

```bash
sudo usermod -aG webdeploy deploy1
sudo usermod -aG webdeploy www-data
```

I checked the group with:

```bash
getent group webdeploy
```

The output showed that both users were members of the group.

```text
webdeploy:x:1002:deploy1,www-data
```

## 3. Creating a Directory

I created a directory for the deployment files:

```text
/srv/permission-lab
```

I used `/srv` because it is a common place for service-related files.

I changed the owner and group of the directory:

```bash
sudo chown deploy1:webdeploy /srv/permission-lab
```

Then I changed its permissions:

```bash
sudo chmod 750 /srv/permission-lab
```

With permission `750`:

- The owner can read, write and enter the directory.
- The group can read and enter the directory.
- Other users have no access.

## 4. Using SGID

I also enabled SGID on the directory:

```bash
sudo chmod g+s /srv/permission-lab
```

I learned that SGID makes new files inside this directory use the same group as the directory.

This is useful because I don't have to change the group of every new file manually.

## 5. Checking Umask

I checked the umask of my deployment user:

```bash
umask
```

The result was:

```text
0002
```

I learned that umask affects the default permissions of new files and directories.

With this value, new files usually get `664` permissions and new directories usually get `775` permissions.

I created a test file and checked its permissions.

```bash
touch /srv/permission-lab/umask-test.txt
ls -l /srv/permission-lab/
```

The file was created with `664` permissions.

## 6. Giving www-data Read Access

I wanted `www-data` to read the files but not change them.

First, I added `www-data` to the `webdeploy` group.

Then I changed the permission of my test file:

```bash
sudo chmod 640 /srv/permission-lab/umask-test.txt
```

Now the permissions were:

- Owner: Read and write
- Group: Read only
- Others: No access

## 7. Testing the Permissions

I tested if `www-data` could read the file:

```bash
sudo -u www-data cat /srv/permission-lab/umask-test.txt
```

It worked and showed the text inside the file.

Then I tried to write something to the file as `www-data`:

```bash
sudo -u www-data sh -c 'echo "Web server edit" >> /srv/permission-lab/umask-test.txt'
```

I got this error:

```text
Permission denied
```

This was expected because `www-data` only has read permission.

## What I Learned

In this part, I learned how to:

- Create users and groups in Linux.
- Change file owners and groups.
- Use `chmod` to change permissions.
- Understand basic `umask` behavior.
- Use SGID on a directory.
- Test permissions with `sudo -u`.

