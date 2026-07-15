# Windows Troubleshooting

[← Back to Troubleshooting](Troubleshooting)

## "Double-clicking Start_Entihack.bat does nothing, or a window flashes and closes"

Two separate common causes:

**1. Python isn't installed, or isn't on your PATH.** Install it from
[python.org](https://python.org) — during installation, check the box
labeled **"Add Python to PATH"** (unchecked by default). If you skip this,
the window will flash open and closed almost instantly because the very
first command fails.

**2. Windows SmartScreen blocked it.** If you see "Windows protected your
PC," click **More info**, then **Run anyway**. This is standard Windows
behavior for any downloaded `.bat` file, not specific to Entihack.

**To see the actual error instead of a window that closes instantly:**
1. Open Command Prompt (Start menu → type `cmd` → Enter).
2. Type `cd ` (with a trailing space), then drag the `entihack` folder from
   File Explorer into the Command Prompt window to autofill the path, then
   press Enter.
3. Run:Start_Entihack.bat
Since this runs it inside a window that stays open, you'll see the real
error message instead of a flash-and-close.

---

## "Address already in use" / port conflict errors

Windows doesn't have `lsof`, so use:
netstat -ano | findstr :8080
(Replace 8080 with whichever port is complaining.) The last column is the PID. Stop it with:
taskkill /PID <that number> /F
Then run `Start_Entihack.bat` again. Or, more simply, just run `Stop_Entihack.bat` first, which handles this for you in most cases.

---

## "The log files are blank / don't exist"

Run these in Command Prompt to check what's actually there: Then run `Start_Entihack.bat` again. Or, more simply, just run `Stop_Entihack.bat` first, which handles this for you in most cases.

---

## "The log files are blank / don't exist"

Run these in Command Prompt to check what's actually there:
dir logs_*.txt
type logs_honeypot.txt
type logs_tarpit.txt
type logs_api.txt
- **Files don't exist at all** → the startup script didn't get far enough to start them, usually because the `pip install` step earlier in the script failed or hung. Try running it manually to see the real error:
pip install -r requirements.txt
- **Files exist but are empty (0 bytes)** → the process crashed before it could print anything, almost always a missing Python package. Run the affected script directly to see the real traceback:
python honeypot.py
(Usually `python`, not `python3`, is the correct command on Windows.)

---

## "ModuleNotFoundError" (e.g. "No module named 'flask'"):
pip install -r requirements.txt
If `pip` isn't recognized, try:py -m pip install -r requirements.txt
---

For issues not specific to Windows (dashboard shows no captures, Block button not working, general health check), see the **[FAQ](FAQ)** page.
