# Phone Info — OSINT & Lookup CLI Suite

**Author:** Elijah Atienza (CEO of TokemekiAi)  
**Group:** The Shadow Group  
**Version:** 2.1.0  
**Release Date:** 2026-12-06  

---

## About Phone Info

**Phone Info** is an animated terminal-based OSINT and lookup suite featuring a centered yellow ASCII dragon emblem, side-by-side tool panels, loading and policy animations, single-account storage at `/root/accounts/phoneuser.data` (with a 2-hour live lock after 10 failed login attempts and owner verification via `ElijahAtienza`), and **100 categorized tools (10 categories × 10 tools each)**. All tools are packaged inside the repository's `.zip` archive.

---

## Installation & Setup (Download Tools-installer First)

> **Required First Step:** Download and set up **`Tools-installer`** first before extracting or running the tools inside the `.zip` archive.

```bash
# 1. Download and run Tools-installer first
cd Tools-installer
ls -la
# Run the installer script inside Tools-installer according to its instructions

# 2. Extract the tools ZIP archive
cd ..
unzip <YOUR_TOOLS_ARCHIVE>.zip -d ./tools
cd ./tools

# 3. Install required Python packages and launch Phone Info
pip install requests phonenumbers
sudo python3 phone_info.py
