# Linux System Administration Lab Tasks

This repository contains the solutions and documentation for a series of Linux system administration tasks, organized by phase. Each task includes a description, objective, and screenshots of execution.

---

## Phase 1: File Management & Globbing

**Objective:** Clean up legacy data and organize configuration files.

### Task 1.1

**Create 10 `.log` files in `/opt/legacy_data` and move all `.log` files to `/var/log/app_legacy`.**

![Task](assets/1.png)
![Task](assets/2.png)

### Task 1.2

**Create 10 files starting with `config_` and move them to `/etc/app_new`.**

![Task 1.2 Screenshot](assets/3.png)

### Task 1.3

**Find all files in `/home` larger than 100MB and move them to `/tmp/backups`.**

![Task 1.3 Screenshot](assets/4.png)
![Task 1.3 Screenshot](assets/5.png)
### Task 1.4

**Create a symbolic link from `/etc/app_new/` to the current user's home directory.**

![Task 1.4 Screenshot](assets/6.png)
![Task 1.4 Screenshot](assets/7.png)

### Task 1.5

**Create a hard link of `/etc/app_new/production.env` into `/root/backups/`.**

![Task 1.5 Screenshot](assets/8.png)
![Task 1.5 Screenshot](assets/9.png)

---

## Phase 2: User Management & Permissions 

**Objective:** Implement a "Least Privilege" security model.

### Task 2.1

**Create two groups: `sysadmins` and `developers`.**

![Task 2.1 Screenshot](assets/10.png)

### Task 2.2

**Description:** Create three users:

- `alice`: add to `sysadmins` and grant full sudo privileges.
- `bob` and `charlie`: add to the `developers` group.

![Task 2.2 Screenshot](assets/11.png)
![Task 2.2 Screenshot](assets/12.png)
![Task 2.2 Screenshot](assets/13.png)

### Task 2.3

**Create a shared directory `/project/dev_code`.**

- Set ownership to the `developers` group.
- Enable SetGID so new files inherit the group.
- Enable Sticky Bit so users cannot delete each other’s files.

![Task 2.3 Screenshot](assets/14.png)

### Task 2.4

**Use ACLs to ensure `alice` has read-only (`r--`) access to `/etc/app_new/` regardless of group permissions.**

![Task 2.4 Screenshot](assets/15.png)

### Task 2.5

**Ensure all users have passwords valid for only 30 days.**

![Task 2.5 Screenshot](assets/16.png)

---

## Phase 3: Storage & File Systems 

**Objective:** Configure persistent and scalable storage using LVM.

### Task 3.1

**Initialize a new 10GB virtual disk.**

![Task 3.1 Screenshot](assets/17.png)

### Task 3.2

**Create a Physical Volume (PV) and a Volume Group (VG) named `vg_data`.**

![Task 3.2 Screenshot](assets/18.png)

### Task 3.3

**Create a Logical Volume (LV) named `lv_storage` with an initial size of 5GB.**

![Task 3.3 Screenshot](assets/19.png)

### Task 3.4

**Format `lv_storage` with XFS and mount persistently via `/etc/fstab` to `/mnt/data`.**

![Task 3.4 Screenshot](assets/20.png)
![Task 3.4 Screenshot](assets/21.png)
![Task 3.4 Screenshot](assets/22.png)
![Task 3.5 Screenshot](assets/23.png)

### Task 3.5

**Extend `lv_storage` to the full 10GB and grow the filesystem while mounted.**

![Task 3.5 Screenshot](assets/24.png)
![Task 3.5 Screenshot](assets/25.png)

### Task 3.6

**Create an NFS share from `/mnt/share` and mount it in `/home/shared` as read-only.**
on server
![Task 3.6 Screenshot](assets/26.png)
![Task 3.6 Screenshot](assets/27.png)
![Task 3.6 Screenshot](assets/28.png)
on client 
![Task 3.6 Screenshot](assets/29.png)

### Task 3.7

**Create a daily backup of `/home` at 01:00 AM named `<username>_date.tar.gz` and save in `/mnt/share`.**

![Task 3.7 Screenshot](assets/30.png)

---

## Phase 4: Networking & Services 

**Objective:** Network configuration and firewall hardening.

### Task 4.1

**Assign a static IP address to the primary network interface using `nmcli`.**

![Task 4.1 Screenshot](assets/31.png)
![Task 4.1 Screenshot](assets/32.png)

### Task 4.2

**Change system hostname to `prod-srv-01.internal`.**

![Task 4.2 Screenshot](assets/33.png)

### Task 4.3

**Configure firewall to:**

- Allow SSH and HTTPS.
- Block all other incoming traffic.
- Persist settings after reboot.

![Task 4.3 Screenshot](assets/34.png)

### Task 4.4

**Add a local host entry in `/etc/hosts` mapping `db-internal` to `10.0.0.50`.**

![Task 4.4 Screenshot](assets/35.png)

### Task 4.5

**Change SSH port to `54661` and disable root login over SSH.**

![Task 4.5 Screenshot](assets/36.png)

### Task 4.6

**Description:** Allow SSH access using public keys only and deny password authentication.

![Task 4.6 Screenshot](assets/38.png)

---

