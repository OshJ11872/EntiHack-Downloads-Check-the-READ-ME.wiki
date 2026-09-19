# Mac Troubleshooting

[← Back to Troubleshooting home](Troubleshooting)

## "Double-clicking Start_Entihack.command does nothing"

macOS blocks newly-downloaded scripts from running by double-click the first time, as a security measure — this isn't specific to Entihack.

**Fix:**
1. Right-click (not double-click) `Start_Entihack.command`.
2. Choose **Open** from the menu.
3. A popup will appear warning it's from an unidentified developer — click **Open** to confirm.
4. After this one-time confirmation, regular double-clicking will work normally going forward.

If right-click → Open still doesn't show a popup or do anything, the file may have lost its "executable" permission during download/unzip. Open Terminal, navigate to the folder, and run:
```bash
chmod +x Start_Entihack.command Stop_Entihack.command
```
Then try again.

---

## "No terminal window opened at all"

If nothing visibly happens — no window, no error — the most reliable fix is to run it manually instead of relying on double-click:

1. Open the **Terminal** app (Spotlight: `Cmd+Space`, type "Terminal").
2. Type `cd ` (with a trailing space), then drag the `entihack` folder from Finder into the Terminal window — this autofills the correct path. Press Enter.
3. Run:
```bash
   bash Start_Entihack.command
```
This bypasses double-click/Gatekeeper entirely and will show you any error directly in the terminal instead of failing silently.

---

## "Address already in use" errors

This means a previous run of Entihack (or something else) is still holding onto the ports it needs (2222, 8080, 8888, 5050). It usually happens if you closed the terminal window without properly stopping the servers first.

**Fix — stop everything cleanly, then restart:**
```bash
bash Stop_Entihack.command
```
If that doesn't fully clear it, force-stop each process directly:
```bash
pkill -9 -f "honeypot.py"
pkill -9 -f "tarpit.py"
pkill -9 -f "api.py"
pkill -9 -f "dashboard.py"
```
Then run `bash Start_Entihack.command` again.

**To check if a specific port is actually free before restarting:**
```bash
lsof -i :8080
```
(Replace 8080 with whichever port is complaining.) If this prints nothing, the port is free. If it prints a process, note the PID (second column) and stop it with `kill <PID>`.

---

## "The log files are blank / don't exist"

Run these to check what's actually there:
```bash
ls -la logs_*.txt
cat logs_honeypot.txt logs_tarpit.txt logs_api.txt
```

- **Files don't exist at all** → the startup script didn't get far enough to start them, usually because the `pip install` step earlier in the script failed or hung. Try running it manually to see the real error:
```bash
  pip install -r requirements.txt --break-system-packages
```
- **Files exist but are empty (0 bytes)** → the process crashed before it could print anything, almost always a missing Python package. Run the affected script directly to see the real traceback:
```bash
  python3 honeypot.py
```

---

## "ModuleNotFoundError" (e.g. "No module named 'flask'")

```bash
pip install -r requirements.txt --break-system-packages
```
If `pip` isn't recognized, try `pip3` instead. If you're on a Mac with a very locked-down Python install, you may need a virtual environment:
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

---

For issues not specific to Mac (dashboard shows no captures, Block button not working, general health check), see the **[FAQ](FAQ)** page.