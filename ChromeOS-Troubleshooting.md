# ChromeOS Troubleshooting

[← Back to Troubleshooting home](Troubleshooting)

ChromeOS doesn't run `.command` or `.sh` files by double-click the way Mac/Linux desktops do — you need its Linux developer environment first.

## Initial setup

1. **Enable Linux**: Settings → Advanced → Developer → "Linux development environment" → turn it on (one-time setup, takes a few minutes, downloads a real Linux container).
2. **Get the files into Linux**: open the Files app, find the `entihack` folder (wherever you downloaded/unzipped it), and either move or copy it into the **"Linux files"** location shown in the Files app sidebar. Anything outside that location isn't visible to the Linux container.
3. **Open the Terminal app** that the Linux setup added to your app launcher.
4. Navigate into the folder and run it:
```bash
   cd entihack
   bash Start_Entihack_Linux.sh
```

---

## "cd: entihack: No such file or directory"

You're not inside the "Linux files" location, or the folder didn't actually copy there. Check the Files app again; it should show a matching folder under "Linux files." If it's somewhere else (like "Downloads" at the top level, outside Linux files), move it into "Linux files" and try again.

---

## "bash: Start_Entihack_Linux.sh: Permission denied"

```bash
chmod +x Start_Entihack_Linux.sh Stop_Entihack_Linux.sh
bash Start_Entihack_Linux.sh
```

---

## The dashboard doesn't open automatically in the browser

This is expected on ChromeOS — the auto-open feature relies on `xdg-open`, which isn't always present in the Linux container. Just open Chrome yourself and go to: [http://localhost:5000](http://localhost:5000)

---

## "Address already in use" errors

```bash
bash Stop_Entihack_Linux.sh
```
If that doesn't fully clear it:
```bash
pkill -f "honeypot\.py"
pkill -f "tarpit\.py"
pkill -f "api\.py"
pkill -f "dashboard\.py"
```
Then run `bash Start_Entihack_Linux.sh` again.

---

## "ModuleNotFoundError" (e.g. "No module named 'flask'")

```bash
pip3 install -r requirements.txt --break-system-packages
```

---

For issues not specific to ChromeOS (dashboard shows no captures, Block button not working, general health check), see the **[FAQ](FAQ)** page.