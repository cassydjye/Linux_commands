# 🐧 Linux Commands Recreated in C

![C](https://img.shields.io/badge/Language-C-blue?style=flat-square)
![Linux](https://img.shields.io/badge/Platform-Linux-green?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square)

A learning project where I recreated essential Linux commands in C to better understand **system-level programming** and **process management**.

---

## 🚀 Commands Implemented

### 1. `my_ls` 📂
A reimplementation of the `ls` command to list directory contents.

**Key functions used:**
- `opendir()`
- `readdir()`
- `stat()`
- `closedir()`
- `my_getopt()`

---

### 2. `my_top` 📊
A recreation of the `top` command to display running processes in the terminal.

**Key functions used:**
- `opendir()`
- `readdir()`
- `closedir()`
- `mvprintw()`
- `get_pwuid()`

---

### 3. `my_sudo` 🔑
A simplified version of `sudo` implemented collaboratively.

**Key functions used:**
- `getuid()`
- `getgid()`
- `fopen()` / `fclose()`
- `strtok()`

> **Note:** `my_sudo` was completed as a **two-person assignment**.

---

## 🎯 Project Goal
- Practice **low-level system programming in C**.  
- Gain understanding of **Linux file systems, process management, and permissions**.  
- Experiment with **directory traversal and user identification functions**.


## ⚡ Notes
This project focuses on **learning and experimentation**. It is **not meant for production use**.
