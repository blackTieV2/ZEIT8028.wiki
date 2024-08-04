# How to Mount an Attached Virtual Drive and Mount a Host Folder.

This guide provides step-by-step instructions to set up and automate tasks on your Forensics VM.

## Task 1: Mounting the Virtual HDD

### Step 1: Verify the Disk in Kali VM
1. Power on the Kali VM.
2. Open a terminal and list all attached disks:
    ```bash
    sudo fdisk -l
    ```
3. Identify the 500 GB disk (e.g., `/dev/sdb`).

### Step 2: Mount the Disk
1. Create a mount point:
    ```bash
    sudo mkdir /mnt/8028HDD
    ```
2. Mount the disk:
    ```bash
    sudo mount /dev/sdb1 /mnt/8028HDD
    ```
3. Verify the mount:
    ```bash
    ls /mnt/8028HDD
    ```

### Step 3: Edit `/etc/fstab` to Automate Mounting
1. Find the UUID of the partition:
    ```bash
    sudo blkid /dev/sdb1
    ```
2. Open `/etc/fstab` in a text editor:
    ```bash
    sudo nano /etc/fstab
    ```
3. Add the following line with the correct UUID:
    ```plaintext
    UUID=8564c20c-d8ea-4119-ae19-e762ddc45a5c /mnt/8028HDD ext4 defaults 0 2
    ```
4. Save and close the editor.
5. Remount the filesystem:
    ```bash
    sudo mount -a
    ```
6. Reboot the VM to verify the changes:
    ```bash
    sudo reboot
    ```

## Task: Taking Ownership of All Folders and Files in the 8028HDD Drive

To ensure you have the necessary permissions to modify all files and directories within the `8028HDD` drive, you need to take ownership of its contents. Follow the steps below to change the ownership to your user account.

### Step 1: Open a Terminal
1. Open a terminal in your Kali VM.

### Step 2: Change Ownership
2. Run the following command to change ownership of all files and directories in `/mnt/8028HDD` to your user. Replace `analyst` with your actual username if it is different.

    ```bash
    sudo chown -R analyst:analyst /mnt/8028HDD
    ```

    **Explanation:**
    - `sudo`: Runs the command with superuser (root) privileges.
    - `chown`: Command to change file ownership.
    - `-R`: Applies the changes recursively to all files and directories within the specified path.
    - `analyst:analyst`: Specifies the new owner and group for the files and directories.
    - `/mnt/8028HDD`: The path to the drive where ownership should be changed.

### Step 3: Verify the Changes
3. Verify the ownership changes by listing the files with detailed information:

    ```bash
    ls -l /mnt/8028HDD
    ```

    This should show that all files and directories are now owned by the `analyst` user and group.

### Step 2: Mount the Disk
1. Create a mount point:
    ```bash
    sudo mkdir /mnt/8028HDD
    ```
2. Mount the disk:
    ```bash
    sudo mount /dev/sdb1 /mnt/8028HDD
    ```
3. Verify the mount:
    ```bash
    ls /mnt/8028HDD
    ```

### Step 3: Edit `/etc/fstab` to Automate Mounting
1. Find the UUID of the partition:
    ```bash
    sudo blkid /dev/sdb1
    ```
2. Open `/etc/fstab` in a text editor:
    ```bash
    sudo nano /etc/fstab
    ```
3. Add the following line with the correct UUID:
    ```plaintext
    UUID=8564c20c-d8ea-4119-ae19-e762ddc45a5c /mnt/8028HDD ext4 defaults 0 2
    ```
4. Save and close the editor.
5. Remount the filesystem:
    ```bash
    sudo mount -a
    ```
6. Reboot the VM to verify the changes:
    ```bash
    sudo reboot
    ```

## Task 2: Setting Up Shared Folder to Mount Automatically

### Step 1: Create a Mount Point
1. Create a directory for the shared folder:
    ```bash
    sudo mkdir /mnt/n_drive
    ```

### Step 2: Edit `/etc/fstab` to Automate Mounting
1. Open `/etc/fstab` in a text editor:
    ```bash
    sudo nano /etc/fstab
    ```
2. Add the following line:
    ```plaintext
    .host:/8028 /mnt/n_drive fuse.vmhgfs-fuse allow_other,defaults 0 0
    ```
3. Save and close the editor.
4. Remount the filesystem:
    ```bash
    sudo mount -a
    ```
5. Reboot the VM to verify the changes:
    ```bash
    sudo reboot
    ```

## Automate Updating class Wiki and VM at Startup

To automate running `update-VM` and `update-wiki` commands at startup.

### Step 1: Using `~/.profile`
1. Open your `~/.profile` file::
    ```bash
    nano ~/.profile
    ```
2. Add the commands at the end of the file:
    ```ini
    update-VM
    update-wiki
    ```
3. Save and close the editor.


By following these steps, you can ensure that your virtual HDD and shared folder are mounted automatically and your custom commands are run each time the VM starts.

