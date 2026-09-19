# Known Issues

[← Back to Troubleshooting home](Troubleshooting)

Real, current limitations of this build — not bugs to report, just things worth knowing before you rely on them.

## SSH capture is fingerprinting-only, not credential capture

The fake-SSH listener in `honeypot.py` is a raw socket, not a real SSH server. It can detect and log that something connected and sent an SSH handshake, but it cannot decrypt or capture real SSH usernames/passwords — genuine SSH authentication is encrypted and requires a real (fake) SSH server implementation (e.g. via the `paramiko` library) to intercept, which this build doesn't include.

## IP geolocation is approximate

Location data (city/country/ISP) comes from ip-api.com's free service. It's frequently wrong for VPN, proxy, or hosting-provider traffic — which describes most attack traffic. Treat it as a lead, not a confirmed location.

## Rate-based blocking can be evaded by a patient enough attacker

The multi-tier blocking system (10 seconds up to 24 hours) catches anything faster than roughly one attempt every ~36 minutes. An attacker who paces slower than that, or spreads attempts across many different IPs (a botnet, or a distributed scan) so no single IP ever crosses a threshold, will not get blocked. This is a structural limit of any per-IP, threshold-based system, not something more tiers would fully solve.

## No distinction between attackers and legitimate testers

The honeypot can't tell intent from behavior. A security researcher or your own future self testing from a new IP looks identical to a real attacker, since nothing legitimate is supposed to be connecting to a honeypot in the first place. There's currently no allowlist for trusted IPs — if you add one yourself, exempt it from the strike system entirely rather than just raising its thresholds.

## "Worldwide" report counts are per-IP, not per-installation

The AbuseIPDB integration shows real, worldwide report data for a *specific IP address*. It is not the same as "how many people running Entihack have been attacked" — there is no shared server that different Entihack installations report into, so no genuine cross-installation total exists yet. `/api/stats` only reports totals for your own single installation, and says so explicitly.

## The API key has no expiry or rotation

Once set, the same key is valid indefinitely until you manually change it (edit `api_key.txt` or the `ENTIHACK_API_KEY` environment variable and restart `api.py`). There's no session system, no expiry, and no per-request audit trail of who used the key. Fine for personal/local use; not suitable as-is for a shared multi-person deployment.

## No HTTPS by default

If you run `api.py` reachable from outside your own machine (e.g. on a GCP VM) without setting up your own TLS certificate, the API key travels in plain text over the network. Set up HTTPS (e.g. via a reverse proxy like Caddy or nginx with Let's Encrypt) before relying on this outside a trusted local network.