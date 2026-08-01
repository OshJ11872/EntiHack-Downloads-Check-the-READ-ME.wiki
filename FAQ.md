# FAQ

[← Back to Troubleshooting home](Troubleshooting)

These apply the same way regardless of which OS you're running Entihack on. For OS-specific setup problems, go back to [Troubleshooting](Troubleshooting) and pick your system's page.

## "Dashboard opens but shows no captures"

This is expected if nothing has actually connected to the honeypot or tarpit yet — it doesn't generate fake activity on its own. Test it against yourself:
```bash
curl http://localhost:8080/
curl http://localhost:8888/test
```
Refresh `http://localhost:5000` after — you should see one or two new entries within a couple of seconds. If you still see nothing after that, check `logs_honeypot.txt` and `logs_dashboard.txt` for errors, and confirm both processes are actually running:
```bash
curl http://localhost:8080/ -v
```
"Connection refused" means the honeypot isn't actually running — see your OS-specific troubleshooting page for "Address already in use" and "blank logs."

---

## "The Block button doesn't work in the live viewer"

This means no API key is configured yet (block/unblock requires one; viewing data does not). Set one:
```bash
cp api_key.txt.example api_key.txt
```
Then open `api_key.txt` in any text editor and type any text you want on its own line below the `#PUT YOUR KEY HERE` comment, save, and restart `api.py`. Paste that same key into the live viewer's "API key" field when connecting.

You can confirm whether a key is currently active without opening the viewer:
```bash
curl http://localhost:5050/api/health
```
Look for `"auth_configured":true` — if it says `false`, no key is set yet.

---

## General health check

Run all of these — if each returns something (even a small fake page), that service is alive:
```bash
curl http://localhost:8080/            # honeypot (fake HTTP)
curl http://localhost:8888/anything    # tarpit
curl http://localhost:5050/api/health  # live API
curl -I http://localhost:5000          # dashboard
```
"Connection refused" on any of these means that specific service isn't running — check its log file and your OS-specific troubleshooting page for the likely cause.

---

## "Diagnostics says all five ports are already in use, right after starting fresh"

This almost always means an **earlier** Entihack session is still running in the background — most commonly because it was started with an older, buggy copy where `Stop_Entihack.command` looked like it worked (printed "Stopped") but silently failed to actually kill anything. That bug is fixed as of the current build, but if you'd been running an older copy before upgrading, its leftover processes can still be sitting there.

Check what's actually holding the ports:
```bash
lsof -i :2222 -i :8080 -i :8888 -i :5050 -i :5000
```
If that shows `honeypot.py`, `tarpit.py`, `api.py`, or `dashboard.py` (they may show up as `Python` rather than those names on some Mac setups), force-kill them directly:
```bash
pkill -9 -f "honeypot.py"
pkill -9 -f "tarpit.py"
pkill -9 -f "api.py"
pkill -9 -f "dashboard.py"
```
Run the `lsof` command again to confirm it's actually empty, then start Entihack again — diagnostics should show all green this time.

If `lsof` only shows something like your browser (e.g. `Google` in a `CLOSE_WAIT` state) and nothing from Entihack itself, that's harmless — it's just a browser tab's socket finishing its own cleanup, not a real conflict, and it'll clear on its own.

---

## "Do I need the AbuseIPDB key to use Entihack?"

No — it's an optional add-on. The honeypot, tarpit, blocking, dashboard, and live viewer all work fully without it. Without an AbuseIPDB key, the "worldwide reports" column just says so and skips it.

---

## "Why did my own test request get blocked?"

If you hit the honeypot/tarpit repeatedly while testing (e.g. several `curl` commands in a row), you may trip the same rate-based blocking that's meant for real scanners — it doesn't distinguish your own testing traffic from anything else. Unblock yourself with:
```bash
python3 blocker.py list
python3 blocker.py unblock 127.0.0.1
```