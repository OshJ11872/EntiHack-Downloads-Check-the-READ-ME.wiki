# Upgrading

> **V1 (the original build) is no longer supported.** It included a feature that's since been removed. You can still use it as-is, but upgrading is strongly recommended — everyone on v1 should follow the one-time manual upgrade below.

## If you already have `update.py` in your folder

You're on v2 or later. Just run:
```bash
python3 update.py --check-only   # see what would change, no risk
python3 update.py                # backs up your data/keys, then applies the update
```
That's the whole process — it backs up `data/entihack.db` and your key files automatically before touching anything, then downloads and applies the latest code. See the main README's "Updating automatically" section for details.

## If you don't have `update.py` yet (you're on the original v1 build)

The very first Entihack builds didn't include `update.py`, `backup.py`, `diagnostics.py`, or a `VERSION` file at all — those were added later. If your folder is missing `update.py`, you're on one of these early builds, and you need a one-time manual upgrade to get onto a version that has `update.py` in it. After this one time, every future upgrade goes through the normal `python3 update.py` path above.

**Run this from the folder that *contains* your `entihack` folder — not from inside it.** This matters: running it from inside `entihack/` creates a messy nested `entihack/entihack/` folder instead of merging cleanly, since the zip itself already contains an `entihack/` folder inside it.

```bash
curl -sL -o entihack_latest.zip https://raw.githubusercontent.com/OshJ11872/EntiHack-Downloads-Check-the-READ-ME/main/entihack.zip
unzip -oq entihack_latest.zip
rm entihack_latest.zip
rm -f entihack/rubiscout.py entihack/rubiscout_key.txt.example
```

**Why that last line matters:** extracting a zip only *overwrites* files that exist in the new archive — it never deletes files that were removed from the project. Without that last line, `rubiscout.py` (removed as of v2.1) would silently survive the upgrade forever, even though it's supposed to be gone. This was a real gap I found and fixed while testing — confirmed the old command left the file behind, confirmed adding the explicit removal fixes it, and confirmed your data and keys are untouched either way (that line only ever removes those two specific filenames, nothing else).

What this does, in order:
1. Downloads the current zip from the GitHub repo
2. Extracts it into your existing `entihack` folder — `-o` overwrites matching files, but since `data/entihack.db` and your key files are never included in any Entihack zip, there's nothing in the new zip that could overwrite them
3. Deletes the downloaded zip afterward, since you don't need to keep it around
4. Removes the specific files that were deliberately dropped from the project, since step 2 alone can't do that

**Verify it worked:**
```bash
ls entihack/update.py entihack/VERSION
```
If both show up (instead of "No such file or directory"), you're upgraded. Your captured data and any keys you'd configured are untouched — confirm with:
```bash
cat entihack/api_key.txt   # should show your real key, not the template text
```

### If you don't have `curl` or `unzip`

- **Mac/Linux:** both are almost always already installed. If `unzip` is missing on Linux, install it with your package manager (e.g. `sudo apt install unzip` on Debian/Ubuntu).
- **Windows:** use PowerShell instead —
```powershell
  Invoke-WebRequest -Uri "https://raw.githubusercontent.com/OshJ11872/EntiHack-Downloads-Check-the-READ-ME/main/entihack.zip" -OutFile "entihack_latest.zip"
  Expand-Archive -Path "entihack_latest.zip" -DestinationPath "." -Force
  Remove-Item "entihack_latest.zip"
```
  Run this from the folder containing your `entihack` folder, same as above.

### If the download doesn't match what you expect

The command above always pulls whatever is currently on the GitHub repo's `main` branch. If you just updated the repo and the download still looks old, that's a browser/CDN caching issue on GitHub's side, not your command — wait a minute and try again, or check the file directly at the repo's GitHub page to confirm what's actually there before troubleshooting further.