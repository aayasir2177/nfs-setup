# Linux NFS Lab

## Purpose

My lab demonstrates how to configure an NFS server and client on Linux. The goal was to create a shared directory on the NFS server and mount it on the client.

## Environment

Fedora: NFS Server 
Ubuntu: NFS Client 

## NFS Server Configuration

### Install NFS Utilities

```bash
sudo dnf install nfs-utils
```

### Enable and Start the NFS Service

```bash
sudo systemctl enable --now nfs-server.service
sudo systemctl status nfs-server.service
```

### Configure Firewall

```bash
sudo firewall-cmd --permanent --add-service=nfs
sudo firewall-cmd --reload
sudo firewall-cmd --list-services
```

### Create a Shared Directory

```bash
sudo mkdir -p /nfs/share
sudo chmod 777 /nfs/share
sudo chown nobody:nobody /nfs/share
```

### Configure NFS Exports

Edit the exports file:

```bash
vim /etc/exports
```

Example configuration:

```text
/nfs/share *(rw,sync,no_subtree_check)
```

After this i ran into a problem, I wasn't able to save the file because I edited the file without sudo, so I used a vim trick:

```
:w !sudo tee %
:q!
```

Apply the export configuration:

```bash
sudo exportfs -a
sudo exportfs -v
```

Restart the NFS service:

```bash
sudo systemctl restart nfs-server.service
```

---

## NFS Client Configuration

### Install NFS Client Utilities

```bash
sudo apt install nfs-common
```

### Create a Mount Point

```bash
sudo mkdir -p /nfs/mnt
```

### Configure Persistent Mount

Edit `/etc/fstab`:

```bash
sudo vim /etc/fstab
```

Add an entry similar to:

```text
192.168.122.68:/nfs/share /nfs/mnt nfs defaults 0 0
```

### Mount the Share

```bash
sudo mount -a
sudo systemctl daemon-reload
```

---

## Verification

Verify that the NFS share is mounted:

Create a test file from the client:

```bash
touch /nfs/mnt/test
```

List the contents:

```bash
ls /nfs/mnt
```

The file should appear in the shared directory on the NFS server.

---

## Skills Practiced

* Installing and configuring NFS
* Configuring firewall rules
* Exporting NFS shares
* Mounting remote filesystems
* Using `/etc/fstab` for persistent mounts

## Screenshots
<img width="1886" height="656" alt="image" src="https://github.com/user-attachments/assets/ab6ba06c-072e-46f4-bcfa-3944d48763ac" />

<img width="674" height="85" alt="image" src="https://github.com/user-attachments/assets/37e3cafc-08b1-400f-aff6-e8c16dedde37" />

<img width="1800" height="188" alt="image" src="https://github.com/user-attachments/assets/5e9f28cd-8e52-4ce6-80b5-2bf65a06624b" />

<img width="598" height="76" alt="image" src="https://github.com/user-attachments/assets/8621e742-0f16-4ea3-9476-9cc988d97d51" />

<img width="1837" height="532" alt="image" src="https://github.com/user-attachments/assets/bad0e4f2-09ae-4f30-bb98-963807c18992" />




