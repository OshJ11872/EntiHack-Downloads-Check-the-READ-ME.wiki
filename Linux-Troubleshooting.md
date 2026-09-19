# Linux Troubleshooting

[← Back to Troubleshooting home](Troubleshooting)

## "No terminal window opened at all" / double-clicking does nothing

Most file managers (Nautilus, Files, Dolphin, etc.) will run `Start_Entihack_Linux.sh` if you double-click it and choose "Run" or "Run in Terminal." If double-clicking just opens it as a text file instead:

1. Right-click the file → Properties → Permissions → enable "Allow executing file as program."
2. Try double-clicking again.

Always works as a fallback — open a terminal in the folder and run:
```bash
bash Start_Entihack_Linux.sh
```
This shows you any real error directly instead of failing silently.

---

## "Permission denied" when running the script

The script lost its executable bit (common after downloading/unzipping). Fix:
```bash
chmod +x Start_Entihack_Linux.sh Stop_Entihack_Linux.sh
bash Start_Entihack_Linux.sh
```

---

## "Address already in use" errors

This means a previous run of Entihack (or something else) is still holding onto the ports it needs (2222, 8080, 8888, 5050).

**Fix — stop everything cleanly, then restart:**
```bash
bash Stop_Entihack_Linux.sh
```
If that doesn't fully clear it, force-stop each process directly:
```bash
pkill -f "honeypot\.py"
pkill -f "tarpit\.py"
pkill -f "api\.py"
pkill -f "dashboard\.py"
```
Then run `bash Start_Entihack_Linux.sh` again.

**To check if a specific port is actually free before restarting:**
```bash
lsof -i :8080
```
(Replace 8080 with whichever port is complaining.) If this prints nothing, the port is free. If it prints a process, note the PID (second column) and stop it with `kill <PID>`.

---

## "The log files are blank / don't exist"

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
If `pip` isn't recognized, try `pip3` instead. If your distro's Python is very locked down, use a virtual environment instead:
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

---

For issues not specific to Linux (dashboard shows no captures, Block button not working, general health check), see the **[FAQ](FAQ)** page.