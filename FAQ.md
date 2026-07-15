# FAQ

[← Back to Troubleshooting home](Troubleshooting)

These apply the same way regardless of which OS you're running Entihack on. For OS-specific setup problems, go back to [Troubleshooting](Troubleshooting) and pick your system's page.

## "Dashboard opens but shows no captures"

This is expected if nothing has actually connected to the honeypot or tarpit yet — it doesn't generate fake activity on its own. Test it against yourself:
curl http://localhost:8080/
curl http://localhost:8888/test
Refresh `http://localhost:5000` after — you should see one or two new entries within a couple of seconds. If you still see nothing after that, check `logs_honeypot.txt` and `logs_dashboard.txt` for errors, and confirm both processes are actually running:
curl http://localhost:8080/ -v
"Connection refused" means the honeypot isn't actually running — see your OS-specific troubleshooting page for "Address already in use" and "blank logs."

---

## "The Block button doesn't work in the live viewer"

This means no API key is configured yet (block/unblock requires one; viewing data does not). Set one: 
cp api_key.txt.example api_key.txt
Then open `api_key.txt` in any text editor and type any text you want on its own line below the `#PUT YOUR KEY HERE` comment, save, and restart `api.py`. Paste that same key into the live viewer's "API key" field when connecting.

You can confirm whether a key is currently active without opening the viewer:curl http://localhost:5050/api/health
Look for `"auth_configured":true` — if it says `false`, no key is set yet.

---

## General health check

Run all of these — if each returns something (even a small fake page), that service is alive:
curl http://localhost:8080/            # honeypot (fake HTTP)
curl http://localhost:8888/anything    # tarpit
curl http://localhost:5050/api/health  # live API
curl -I http://localhost:5000/          # dashboard
"Connection refused" on any of these means that specific service isn't running — check its log file and your OS-specific troubleshooting page for the likely cause.

---

## "Do I need the AbuseIPDB / Rubiscout key to use Entihack?"

No — both are optional add-ons. The honeypot, tarpit, blocking, dashboard, and live viewer all work fully without either one. Without an AbuseIPDB key, the "worldwide reports" column just says so and skips it. Without a Rubiscout key, `rubiscout.py` (a separate, standalone tool for analyzing suspicious emails) simply won't run until you add one.

---

## "Why did my own test request get blocked?"

If you hit the honeypot/tarpit repeatedly while testing (e.g. several `curl` commands in a row), you may trip the same rate-based blocking that's meant for real scanners — it doesn't distinguish your own testing traffic from anything else. Unblock yourself with:"Connection refused" on any of these means that specific service isn't running — check its log file and your OS-specific troubleshooting page for the likely cause.

---

## "Do I need the AbuseIPDB / Rubiscout key to use Entihack?"

No — both are optional add-ons. The honeypot, tarpit, blocking, dashboard, and live viewer all work fully without either one. Without an AbuseIPDB key, the "worldwide reports" column just says so and skips it. Without a Rubiscout key, `rubiscout.py` (a separate, standalone tool for analyzing suspicious emails) simply won't run until you add one.

---

## "Why did my own test request get blocked?"

If you hit the honeypot/tarpit repeatedly while testing (e.g. several `curl` commands in a row), you may trip the same rate-based blocking that's meant for real scanners — it doesn't distinguish your own testing traffic from anything else. Unblock yourself with:"Connection refused" on any of these means that specific service isn't running — check its log file and your OS-specific troubleshooting page for the likely cause.

---

## "Do I need the AbuseIPDB / Rubiscout key to use Entihack?"

No — both are optional add-ons. The honeypot, tarpit, blocking, dashboard, and live viewer all work fully without either one. Without an AbuseIPDB key, the "worldwide reports" column just says so and skips it. Without a Rubiscout key, `rubiscout.py` (a separate, standalone tool for analyzing suspicious emails) simply won't run until you add one.

---

## "Why did my own test request get blocked?"

If you hit the honeypot/tarpit repeatedly while testing (e.g. several `curl` commands in a row), you may trip the same rate-based blocking that's meant for real scanners — it doesn't distinguish your own testing traffic from anything else. Unblock yourself with:
python3 blocker.py list
python3 blocker.py unblock 127.0.0.1