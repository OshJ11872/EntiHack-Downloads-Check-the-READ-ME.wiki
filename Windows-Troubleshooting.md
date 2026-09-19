# Windows Troubleshooting

[← Back to Troubleshooting home](Troubleshooting)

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
3. Run: