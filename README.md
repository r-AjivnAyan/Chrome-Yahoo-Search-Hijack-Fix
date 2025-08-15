# Chrome Yahoo Search Hijack Fix

A simple Windows batch script to automatically remove the **Yahoo Search hijack** from Google Chrome by cleaning corrupted `Preferences` and `Secure Preferences` files in your Chrome profile.

---

## Features
- 🚫 **Closes Chrome** to avoid file conflicts.
- 📂 **Backs up** original preference files before modification.
- 🧹 **Removes hijacked search provider entries** using PowerShell regex.
- 🔄 **Restarts Chrome** after cleaning.

---

## Requirements
- Windows 10 or later.
- Google Chrome installed.
- PowerShell available (default in Windows 10+).

---

## How It Works
1. **Terminate Chrome** to prevent file locking.
2. **Backup**:
   - `%LocalAppData%\Google\Chrome\User Data\Default\Preferences`
   - `%LocalAppData%\Google\Chrome\User Data\Default\Secure Preferences`
3. **Clean**: Remove hijacked `"default_search_provider"` config entries.
4. **Restart Chrome**.

---

## Usage
1. **Download** the script file:  
   `chrome_yahoo_fix.cmd`
2. **Right-click** the file → **Run as Administrator**.
3. Wait until you see the completion message.
4. Chrome will restart with the default search engine restored.

---

## Notes
- Always **close Chrome** before running the script (the script also force-closes it).
- A `.bak` backup of your original preferences will be created in the same folder.
- If you use a non-default Chrome profile, update the `CHROME_DIR` path in the script.

---

## Troubleshooting

### ❌ Error: *Access Denied*
**Cause:** Script wasn’t run with Administrator privileges.  
**Fix:**  
- Right-click the script → **Run as Administrator**.

---

### ❌ Error: *File not found: Preferences*
**Cause:** Chrome profile path is different (e.g., using a custom profile or portable Chrome).  
**Fix:**  
- Open the script in a text editor and update:
  ```bat
  set "CHROME_DIR=%LocalAppData%\Google\Chrome\User Data\Default"
  ```
  Replace `Default` with your profile name.

---

### ❌ Chrome still opens with Yahoo Search
**Cause:** Multiple Chrome profiles or a sync restoring the hijacked settings from your Google account.  
**Fix:**  
- Disable Chrome Sync temporarily in **Settings → You and Google → Sync**.
- Run the script again.
- Re-enable sync after confirming the hijack is removed.

---

### ❌ Script runs but PowerShell errors appear
**Cause:** PowerShell execution policy or file access restrictions.  
**Fix:**  
- Run this command in PowerShell as admin:
  ```powershell
  Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
  ```
- Then rerun the script.

---

## Disclaimer
This script is provided **as-is** with no warranty. Use at your own risk. Always back up your data before making changes.
