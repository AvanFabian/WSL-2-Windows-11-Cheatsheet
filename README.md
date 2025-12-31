# WSL-2 Complete Cheatsheet

## Table of Contents
1. [Installation & Setup](#installation--setup)
2. [Daily Management](#daily-management)
3. [Integration Commands](#integration-commands)
4. [File System Navigation](#file-system-navigation)
5. [Essential Linux Maintenance](#essential-linux-maintenance)
6. [Developer Environment Setup](#developer-environment-setup)
7. [Git Configuration](#git-configuration)
8. [Networking & Access](#networking--access)
9. [Docker Integration](#docker-integration)
10. [Performance Tuning](#performance-tuning)
11. [Backup & Export](#backup--export)
12. [Troubleshooting](#troubleshooting)

---

## Installation & Setup

### Initial WSL-2 Installation (PowerShell as Admin)

```powershell
# Install WSL with default Ubuntu distro
wsl --install

# Install specific distro
wsl --install -d Ubuntu-22.04

# List available distros to install
wsl --list --online

# Set WSL-2 as default version
wsl --set-default-version 2
```

### First Launch Setup
When you first launch your distro, you'll be asked to create a user:
- Username: lowercase, no spaces (e.g., `john` not `John Smith`)
- Password: won't show while typing (this is normal)

### Reset Forgotten Password (PowerShell)

```powershell
# Set default user to root temporarily
ubuntu config --default-user root

# Launch WSL and reset password
wsl
passwd your_username
exit

# Set default user back
ubuntu config --default-user your_username
```

---

## Daily Management (Run in PowerShell)

Control the Linux "machine" from Windows.

| Action | Command |
|--------|---------|
| Start Default Distro | `wsl` |
| List Installed Distros | `wsl -l -v` |
| Shutdown All WSL | `wsl --shutdown` (Useful if WSL freezes) |
| Terminate Specific Distro | `wsl -t Ubuntu-22.04` |
| Check IP Address | `wsl hostname -I` |
| Set Default Distro | `wsl --set-default Ubuntu-22.04` |
| Run Command Without Entering WSL | `wsl ls -la` |
| Run as Specific User | `wsl -u root` |

---

## Integration Commands (Run in Ubuntu Terminal)

These commands bridge the gap between Linux and Windows.

| Action | Command |
|--------|---------|
| Open VS Code here | `code .` |
| Open Windows File Explorer | `explorer.exe .` |
| Copy file to Windows Clipboard | `cat filename.txt \| clip.exe` |
| Run Windows App | `cmd.exe /c "command"` |
| Open Windows Browser | `explorer.exe https://google.com` |
| Access Windows PATH Apps | `notepad.exe myfile.txt` |

### VS Code Remote Development
Install the **WSL extension** in VS Code for seamless integration:
1. Open VS Code on Windows
2. Install "WSL" extension by Microsoft
3. In WSL terminal: `code .` opens VS Code with full Linux access

---

## File System Navigation

### ⚠️ CRITICAL RULE: Keep project files in `~` (Home), NOT `/mnt/c/`

**Why?** Files in `/mnt/c/` are 10-50x slower due to filesystem translation layer.

```bash
# ✅ GOOD: Go to your Linux Home folder (FAST ⚡)
cd ~

# ❌ BAD: Go to your Windows C: Drive (SLOW 🐢)
cd /mnt/c/Users/YOUR_USERNAME/Documents

# Create a projects folder in the right place
mkdir -p ~/projects
cd ~/projects
```

### Access WSL Files from Windows
Type in File Explorer address bar:
```
\\wsl$\Ubuntu-22.04\home\your_username
```
Or pin it as a network location for quick access.

### Quick Navigation Aliases (Add to `~/.bashrc`)

```bash
# Add these lines to ~/.bashrc for shortcuts
alias projects='cd ~/projects'
alias win='cd /mnt/c/Users/YOUR_USERNAME'
alias docs='cd /mnt/c/Users/YOUR_USERNAME/Documents'

# Apply changes
source ~/.bashrc
```

---

## Essential Linux Maintenance

Run these periodically to keep your system healthy.

```bash
# Update software lists and upgrade installed packages
sudo apt update && sudo apt upgrade -y

# Install common utilities (Git, Curl, Unzip, Build Tools)
sudo apt install git curl wget unzip build-essential -y

# Clean up unnecessary files (save disk space)
sudo apt autoremove -y
sudo apt autoclean

# Check disk usage
df -h
du -sh ~/*

# Check WSL distro size (in PowerShell)
# wsl --list --verbose
```

---

## Developer Environment Setup

### 🐍 Python (Standard Setup)

Ubuntu comes with Python, but you need the package manager and venv tools.

```bash
sudo apt install python3 python3-pip python3-venv -y

# Verify installation
python3 --version
pip3 --version

# Create virtual environment for projects
cd ~/projects/my-project
python3 -m venv venv
source venv/bin/activate  # Activate
deactivate  # When done
```

### 🐘 PHP & Laravel (For Web Dev)

Installing the latest PHP and Composer.

```bash
# Install PHP and extensions
sudo apt install php php-cli php-mbstring php-xml php-curl php-zip php-mysql -y

# Install Composer (Package Manager)
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
sudo php composer-setup.php --install-dir=/usr/local/bin --filename=composer
rm composer-setup.php

# Verify
composer --version

# Install Laravel installer (optional)
composer global require laravel/installer
```

### 🦀 C++ (Algorithms & Competitive Programming)

You need the compiler and debugger.

```bash
sudo apt install g++ gdb cmake -y

# Verify
g++ --version

# Compile and run example
g++ -o program program.cpp
./program
```

### 🟢 Node.js (JavaScript/Frontend)

Avoid using `apt` for Node. Use NVM (Node Version Manager) to switch versions easily.

```bash
# 1. Install NVM
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash

# 2. Close and reopen terminal, then install latest Node LTS
nvm install --lts

# 3. Verify
node --version
npm --version

# Install specific version
nvm install 18
nvm use 18
nvm alias default 18
```

### 🗄️ Database Setup

#### PostgreSQL
```bash
sudo apt install postgresql postgresql-contrib -y
sudo service postgresql start

# Create user and database
sudo -u postgres createuser --interactive
sudo -u postgres createdb mydb
```

#### MySQL
```bash
sudo apt install mysql-server -y
sudo service mysql start

# Secure installation
sudo mysql_secure_installation
```

#### Redis
```bash
sudo apt install redis-server -y
sudo service redis-server start

# Test connection
redis-cli ping  # Should return PONG
```

---

## Git Configuration (First Time Only)

Set this up so your commits are recognized.

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# Store credentials (so you don't type password every time)
# Option 1: Store permanently (less secure)
git config --global credential.helper store

# Option 2: Cache for 1 hour (more secure)
git config --global credential.helper cache

# Option 3: Use Git Credential Manager (recommended for GitHub)
git config --global credential.helper "/mnt/c/Program\ Files/Git/mingw64/bin/git-credential-manager.exe"

# Set default branch name
git config --global init.defaultBranch main

# Verify config
git config --list
```

---

## Networking & Access

### Check WSL IP Address

```bash
# Inside WSL
hostname -I

# Or from PowerShell
wsl hostname -I
```

### Access WSL Services from Windows
WSL services are accessible via `localhost`:
- If you run a server on port 3000 in WSL
- Access it from Windows at `http://localhost:3000`

### Access WSL from Other Devices (Port Forwarding)

```powershell
# In PowerShell as Admin
# Forward port 3000 from WSL to Windows
netsh interface portproxy add v4tov4 listenport=3000 listenaddress=0.0.0.0 connectport=3000 connectaddress=<WSL_IP>

# List all port forwards
netsh interface portproxy show all

# Delete port forward
netsh interface portproxy delete v4tov4 listenport=3000 listenaddress=0.0.0.0
```

### Firewall Configuration
If services aren't accessible:

```powershell
# Allow port through Windows Firewall
New-NetFirewallRule -DisplayName "WSL Port 3000" -Direction Inbound -LocalPort 3000 -Protocol TCP -Action Allow
```

---

## Docker Integration

### Install Docker in WSL-2

**Option 1: Docker Desktop (Recommended for beginners)**
1. Download Docker Desktop for Windows
2. Enable WSL-2 integration in Settings → Resources → WSL Integration
3. Docker commands work in WSL terminal automatically

**Option 2: Docker Engine in WSL (No Desktop)**

```bash
# Install Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# Add user to docker group (avoid sudo)
sudo usermod -aG docker $USER

# Start Docker service
sudo service docker start

# Auto-start Docker (add to ~/.bashrc)
if service docker status 2>&1 | grep -q "is not running"; then
    sudo service docker start
fi
```

### Docker Compose

```bash
sudo apt install docker-compose -y

# Or install latest version
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
```

---

## Performance Tuning

### Create `.wslconfig` File (Windows User Folder)

Location: `C:\Users\YOUR_USERNAME\.wslconfig`

```ini
[wsl2]
# Limit memory usage (default: 50% of RAM)
memory=8GB

# Limit CPU cores
processors=4

# Limit swap space
swap=4GB

# Disable swap file
# swap=0

# Custom kernel parameters
# kernelCommandLine = vsyscall=emulate

# Enable systemd (Ubuntu 22.04+)
# [boot]
# systemd=true
```

After editing, restart WSL:
```powershell
wsl --shutdown
```

### Disk Space Management

```bash
# Find large files
du -ah ~ | sort -rh | head -n 20

# Clean Docker images/containers
docker system prune -a

# Clean package cache
sudo apt clean
sudo apt autoremove -y
```

### Compact WSL Virtual Disk (PowerShell as Admin)

```powershell
# Shutdown WSL first
wsl --shutdown

# Optimize disk (replace Ubuntu-22.04 with your distro)
Optimize-VHD -Path "$env:LOCALAPPDATA\Packages\CanonicalGroupLimited.Ubuntu22.04LTS_79rhkp1fndgsc\LocalState\ext4.vhdx" -Mode Full
```

---

## Backup & Export

### Export Distro (Backup)

```powershell
# Export to tar file
wsl --export Ubuntu-22.04 C:\Backups\ubuntu-backup.tar

# Compress further (optional)
# Use 7-Zip or WinRAR on the .tar file
```

### Import Distro (Restore)

```powershell
# Import from backup
wsl --import Ubuntu-Restored C:\WSL\Ubuntu-Restored C:\Backups\ubuntu-backup.tar

# Set default user after import (inside WSL)
# Create /etc/wsl.conf
sudo nano /etc/wsl.conf
```

Add this content:
```ini
[user]
default=your_username
```

### Clone Distro (Create Copy)

```powershell
# Export and re-import with different name
wsl --export Ubuntu-22.04 C:\Temp\clone.tar
wsl --import Ubuntu-Dev C:\WSL\Ubuntu-Dev C:\Temp\clone.tar
```

---

## Troubleshooting

### WSL Won't Start / Stuck

```powershell
# Restart WSL service
wsl --shutdown
net stop LxssManager
net start LxssManager

# Or restart computer
```

### Network/DNS Issues

```bash
# Inside WSL: Edit resolv.conf
sudo rm /etc/resolv.conf
sudo bash -c 'echo "nameserver 8.8.8.8" > /etc/resolv.conf'
sudo bash -c 'echo "nameserver 8.8.4.4" >> /etc/resolv.conf'
sudo chattr +i /etc/resolv.conf  # Prevent auto-regeneration

# Test
ping google.com
```

### Distro Corrupted / Won't Boot

```powershell
# Unregister (WARNING: Deletes all data)
wsl --unregister Ubuntu-22.04

# Reinstall
wsl --install -d Ubuntu-22.04

# Or restore from backup
wsl --import Ubuntu-22.04 C:\WSL\Ubuntu-22.04 C:\Backups\ubuntu-backup.tar
```

### "Access Denied" Errors

```powershell
# Run as Administrator
# Reset permissions on WSL folder
icacls "%LOCALAPPDATA%\Packages\CanonicalGroupLimited.Ubuntu*" /reset /T
```

### Slow File Operations

**Cause:** Working in `/mnt/c/` instead of `~`

**Solution:** Move projects to Linux filesystem
```bash
mv /mnt/c/Users/YOUR_USERNAME/projects ~/projects
```

### "Cannot allocate memory" Errors

Edit `.wslconfig` to increase memory limit (see Performance Tuning section).

### Enable Systemd (Ubuntu 22.04+)

```bash
# Edit wsl.conf
sudo nano /etc/wsl.conf
```

Add:
```ini
[boot]
systemd=true
```

Then:
```powershell
wsl --shutdown
wsl
```

Verify:
```bash
systemctl --version
```

---

## Pro Tips

1. **Use Windows Terminal** instead of default console (better tabs, themes, fonts)
2. **Install Zsh + Oh My Zsh** for better shell experience
   ```bash
   sudo apt install zsh -y
   sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
   ```
3. **Clipboard Integration:** Use `clip.exe` to pipe output to Windows clipboard
   ```bash
   cat file.txt | clip.exe
   ```
4. **Quick Edit Files:** Use `code file.txt` to open in VS Code from WSL
5. **Backup Regularly:** Schedule monthly exports of your distro

---

## Quick Reference Card

```bash
# Start/Stop
wsl                          # Start default distro
wsl --shutdown               # Shutdown all instances

# File Navigation
cd ~                         # Linux home (FAST)
cd /mnt/c                    # Windows C: drive (SLOW)
explorer.exe .               # Open Windows Explorer

# Updates
sudo apt update && sudo apt upgrade -y

# Git
git config --global user.name "Name"
git config --global user.email "email@example.com"

# Services
sudo service docker start
sudo service postgresql start
sudo service mysql start
```

---

**Last Updated:** December 2024  
**WSL Version:** WSL-2  
**Tested On:** Ubuntu 22.04 LTS

For latest WSL documentation: [https://learn.microsoft.com/windows/wsl](https://learn.microsoft.com/windows/wsl)
