# 🔐 Data Shield - Incremental Backup System

> Smart, efficient, and automated file backup system built using Python.
> Performs **incremental backups** by copying only newly added or modified files and storing them in compressed archives.

---

## 🚀 Overview

Data Shield is a lightweight automation tool designed to eliminate redundant backups.
Instead of copying all files repeatedly, it uses **MD5 hashing** to detect changes and ensures that only updated or new files are backed up.

This approach significantly improves:

* ⏱️ Backup speed
* 💾 Storage efficiency
* 🔁 System performance

---

## 🛠️ Tech Stack

* **Language**: Python
* **Libraries**:

  * `os` – File system traversal
  * `shutil` – File operations
  * `hashlib` – MD5 hashing
  * `zipfile` – File compression
  * `schedule` – Task automation

---

## ⚙️ Key Features

✔️ Incremental backup (only changed files)  
✔️ MD5 hash-based file comparison  
✔️ Automated scheduled execution  
✔️ Timestamped ZIP archive creation  
✔️ Preserves original directory structure  
✔️ Optimized for large datasets  
---

## 🧠 How It Works

1. Traverses the source directory
2. Computes **MD5 hash** for each file
3. Compares it with the backup directory
4. Copies only:

   * New files
   * Modified files (hash mismatch)
5. Creates a **timestamped ZIP archive**

---

## ▶️ Usage

### Install dependency:

pip install schedule

### Run the script:

python main.py 5 Data

### Parameters:

* `5` → Time interval (in minutes)
* `Data` → Source directory to backup

---

## 📌 Use Cases

* Personal file backup automation
* System maintenance scripts
* Log file archiving
* Lightweight DevOps utility

---

## 🔮 Future Enhancements

* Email notifications after backup
* Logging system for monitoring
* GUI-based interface
* Cloud integration (AWS / Google Drive)

---

## 👩‍💻 Author

**Pallavi Sable**
Backend Developer | System Programming Enthusiast

---

## ⭐ Why This Project Stands Out

* Demonstrates **real-world problem solving**
* Uses **efficient hashing techniques**
* Combines **automation + system programming**
* Focuses on **performance and optimization**

---

⭐ If you found this useful, consider giving it a star!
