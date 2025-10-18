Markdown

# 💾 Versioned Binary Backup Script (`~/.local/bin`)

This repository contains the configuration and script logic for backing up essential user-level binary files (`~/.local/bin`) and other custom utility files. The script implements **versioned backups** across two separate target locations, ensuring both redundancy and historical file preservation.

---

## ✨ Features

* **Dual Target Backup:** Files are simultaneously copied to two distinct, user-specified target locations for redundancy.
    * **Target 1 (Primary):** `/run/media/carlos/nvme/backup/bin`
    * **Target 2 (Secondary):** `/run/media/carlos/nvme/Media/Other/bin-backup`
* **Version Control:** Uses file hashing (SHA256) to detect changes. If a file in the source directory has been modified, the *old* version in the backup targets is automatically renamed with a timestamp (`filename_YYYY-MM-DD_HH-MM-SS`) before the new version is copied.
* **Safety Checks:** Performs filesystem checks to ensure target directories exist before beginning the backup.
* **Audio Notifications:** Plays distinct sound files to indicate success or a fatal error.

---

## ⚙️ Usage

The script is intended to be run manually or via a simple scheduled job (e.g., a cron job or systemd timer).

### Source Directory
The source directory containing the custom binaries and scripts:
/home/carlos/.local/bin


### Execution
Simply run the script from your terminal:

```bash
/home/carlos/.local/bin/YOUR_SCRIPT_NAME.py
# (e.g., ./binbak.py or ./backup.sh)
🗂️ Restoration / Rollback
To restore a file, you can manually copy a version from one of the backup directories.

Example: Restoring bin-sort
Locate the Versions: Navigate to your desired backup target and find the old version you wish to restore.

# In one of your backup folders:
bin-sort_2025-10-17_18-30-00
bin-sort_2025-10-18_14-54-25  <-- The version you might want
bin-sort
Copy and Rename: Copy the desired version back to the source directory, overwriting the current version.

Bash

# Assuming you want to restore the 14:54 version
cp /run/media/carlos/nvme/backup/bin/bin-sort_2025-10-18_14-54-25 /home/carlos/.local/bin/bin-sort
The next time the backup script runs, it will detect this restored file as the new, current version.

⚠️ Requirements
This script is written in Python and uses standard libraries like os, shutil, hashlib, logging, and datetime. It also relies on a utility like aplay (or another sound playing application) to be installed on the system to handle the audio notifications.

Target Drives: Ensure both external drives or partitions (/run/media/carlos/nvme/...) are mounted and accessible before running the backup.
