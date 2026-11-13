_This page describes the Cloudflare Tunnel remote access mode of RWSOLS V3. For the original router-based method, see the port forwarding sections of the [[Installation (v3)|Installation-(v3)]] page._

# Why use a tunnel?
The original way to reach RWSOLS from outside your house is to forward ports 80 and 443 on your router to the Pi, and keep a dynamic DNS record pointed at your home IP. That works, but it means your Pi's web server is on the open internet, your home IP is published in DNS, and some ISPs block port 80 (which also breaks automatic certificate renewal).

A Cloudflare Tunnel flips this around. A small program called `cloudflared` runs on the Pi and makes an **outbound** connection to Cloudflare. Cloudflare answers requests for your hostname (for example `wol.example.com`) and passes them down that connection to the Pi. You open no ports on your router, you don't need DDNS, your home IP isn't in DNS, and Cloudflare provides the HTTPS certificate for your hostname.

Use a tunnel if:
* your ISP blocks port 80/443, or puts you behind CGNAT (so port forwarding can't work at all),
* you'd rather not have any inbound ports open,
* you want to put a login in front of RWSOLS with [[Cloudflare Access|Adding-Cloudflare-Access-(optional)]].

Stick with port forwarding (or just LAN-only) if you don't have, or don't want to use, a domain on Cloudflare. A tunnel adds a dependency on Cloudflare being up, and all of your traffic passes through their network. See [[Security]] for what each mode exposes.

# Prerequisites
* A domain whose DNS is managed by Cloudflare (a free Cloudflare account is fine). The hostname you pick, like `rwsols.example.com`, must be in that domain. See [Is my domain on Cloudflare?](#is-my-domain-on-cloudflare) below.
* A Raspberry Pi with a supported CPU. `cloudflared` is installed from Cloudflare's apt repository, which supports 64-bit ARM (`arm64`), 32-bit ARM (`armhf`, ARMv7) and `amd64`. **ARMv6 boards (Pi Zero and original Pi 1) are not supported**; the wizard checks and stops with a message if it finds one.
* RWSOLS V3 already cloned on the Pi (see the [[Installation (v3)|Installation-(v3)]] page). If you've already completed the full setup once, you can add the tunnel later by running `python3 setup.py --remote-access`.
* For the automatic path: a Cloudflare API token (described below). For the manual path: a tunnel you created in the Cloudflare dashboard.

# Is my domain on Cloudflare?
Cloudflare Tunnel and Cloudflare Access only work for a domain whose **DNS is managed by Cloudflare**. That means the domain's nameservers are Cloudflare's (they look like `ada.ns.cloudflare.com`). It does not matter where you bought the domain, and you do not have to move the registration.

People mix this up with dynamic DNS, so to be clear about the cases:

| Your situation | Can you use the tunnel? |
|---|---|
| Domain's DNS is on Cloudflare, and ddclient on the Pi updates it (protocol `cloudflare`). | Yes. |
| Domain's DNS is on Cloudflare, but your router or another tool updates the IP, or nothing does. | Yes. The tunnel does not use your home IP, so how (or whether) it is updated makes no difference. |
| You use a dynamic DNS provider's own name (for example a `dyndns` or `no-ip` host name). | No. You don't control that domain's DNS. Use a domain of your own on Cloudflare, or stay with port forwarding. |
| You own a domain, but its DNS is hosted somewhere else. | Not yet. Add the site in the Cloudflare dashboard, set the nameservers it shows you at your registrar, wait for Cloudflare to mark it active, then re-run `python3 setup.py --remote-access`. |
| You have no domain. | No. Choose None (LAN only) or port forwarding with a dynamic DNS provider. |

**The wizard checks this for you.** It asks one thing at a time:

1. **Where do you want to use RWSOLS?** Only at home, or also from outside your home. Home only ends the questions here.
2. **What address will you use from outside your home?** A domain of your own, or a free dynamic DNS name from a provider (for example `myhome.ddns.net`). A provider's name cannot be used with Cloudflare, because the name belongs to the provider; the wizard says so and sets up port forwarding. This question is skipped when a name is already known (a tunnel hostname from an earlier run, or the names in `/etc/ddclient.conf`); those are checked automatically.
3. **How should outside connections reach this Pi?** Asked only when the domain's DNS is on Cloudflare: Cloudflare Tunnel or port forwarding, explained side by side.

For a domain of your own it then asks: "Your domain, e.g. example.com". Enter the domain you registered (`example.com`), not a full address. The wizard queries public DNS servers and prints what it found, for example:

```
Checking example.com ...
Found example.com.
Nameservers: ada.ns.cloudflare.com, bob.ns.cloudflare.com
DNS provider: Cloudflare. Cloudflare Tunnel is available.
```

With any other DNS provider the last line reads "DNS provider: not Cloudflare. Only port forwarding is available.", and setup continues with port forwarding. A name that does not exist is reported and asked again. If dynamic DNS is already set up on the Pi with names that are not on Cloudflare, the wizard instead asks "Do you have another domain whose DNS is managed by Cloudflare?" (default No); answer Yes to enter a Cloudflare-managed domain that the Pi's ddclient does not know about, for example one your router updates.

If no domain qualifies, the third question is not asked. The wizard shows "Outside access will use port forwarding" with the line "Cloudflare Tunnel is not available:" and the reason, explains port forwarding, and says what it takes to use the tunnel later. Two exceptions keep the tunnel on offer: the lookup itself failed (no internet, DNS over HTTPS blocked), or the install is already in Tunnel mode.

The lookup is an ordinary public DNS question (NS records, sent over HTTPS to Cloudflare's public resolver at `cloudflare-dns.com`). It needs no Cloudflare login or API token, and sends nothing but the domain name.

# How it fits together
`cloudflared` does not talk to your normal web server port. The wizard adds a second Apache virtual host that only listens on the Pi's loopback address (by default `127.0.0.1:8080`), and `cloudflared` forwards to that. Your normal LAN listener (ports 80/443) is untouched, so you can keep using RWSOLS on your LAN exactly as before.

I did it this way on purpose. If you point the tunnel at port 80 and your install uses HTTPS (`$USE_HTTPS` or a certbot certificate), RWSOLS redirects HTTP to HTTPS, and Cloudflare would follow that redirect straight back to itself in an endless loop. The loopback listener doesn't redirect, and because it is bound to `127.0.0.1` nothing else on your network can reach it.

# Certificates with a tunnel
**The tunnel address needs nothing from you.** `https://wol.example.com` gets a certificate that every browser trusts. Cloudflare provides and renews it, and it works the same inside and outside your home. If you never want to see a browser warning, use that one address everywhere.

**The port 80 Let's Encrypt certificate is no longer needed.** The certificate the port forwarding setup gets (certbot's `--apache` method) renews through port 80. With a tunnel there is no port 80 forward, so it stops renewing. The tunnel does not use it.

**Opening the Pi directly on your LAN** (by its `.local` name, another LAN name or its IP) still goes to Apache on the Pi, and still works when your internet connection is down. The "HTTPS on your LAN" section of the setup script decides how that is served:

| Choice | Browser warning? | Notes |
| --- | --- | --- |
| Plain HTTP | No | Not encrypted. Only your own network can see it. |
| Self-signed certificate | Yes | Encrypted, but no authority vouches for the certificate. |
| Trusted certificate for a LAN name (DNS challenge) | No, for that name | For a name inside a domain hosted at Cloudflare, for example `rwsols.home.example.com`. Can be a wildcard (`*.home.example.com`) for every name next to it. |

A `.local` name or a bare IP address can never get a certificate that browsers trust, from anyone. So "no warning on every name" is only possible for names inside a domain you own.

## The trusted LAN certificate (DNS challenge)
Let's Encrypt proves you own the name by having certbot add a DNS record through the Cloudflare API. No router port has to be open. What you need:

* A name inside a domain whose DNS is hosted at Cloudflare.
* That name must lead to this Pi on your home network. Either your router's local DNS already gives the Pi such a name (the script suggests the ones it finds), or you add a DNS record for it at Cloudflare holding the Pi's LAN address, set to "DNS only".
* A Cloudflare API token with `Zone > DNS > Edit` and `Zone > Zone > Read` for that zone. The script prints a link that opens Cloudflare's Create Token page with these filled in. If ddclient on the Pi already has a Cloudflare token for dynamic DNS, the script offers to use that one, since it has exactly these permissions.

Unlike the token for the tunnel setup, this token is kept: renewals happen unattended every couple of months, so it is stored in `/etc/letsencrypt/rwsols-cloudflare.ini`, readable only by root. Choosing self-signed or plain HTTP later removes the certificate and that file.

If you turn on the hostname allowlist, tick the certificate name there too (the allowlist section offers it).

### One name, or a wildcard for your whole home network
After you enter the LAN name, the script asks "What should the certificate cover?":

1. **Only that name** (the default), for example `rwsols.home.example.com`. This is all RWSOLS needs.
2. **Every name directly under its parent**, a wildcard certificate for `*.home.example.com`. One certificate is then valid for `nas.home.example.com`, `printer.home.example.com` and so on, as well as for the Pi.

What to know before choosing the wildcard:

* It covers one level only. `home.example.com` itself is not covered, and neither is `a.b.home.example.com`.
* The certificate and its private key stay on the Pi, in `/etc/letsencrypt/live/rwsols-lan/` (`fullchain.pem` and `privkey.pem`, readable only by root). The script sets up Apache on the Pi to use them and nothing else.
* To use it on another device you have two options, and both are yours to set up: copy the two files to that device, and copy them again after every renewal (Let's Encrypt certificates last 90 days; certbot renews about every 60), or run a reverse proxy on the Pi in front of that device.
* Each of those names still needs a DNS record that leads to the right device on your LAN (your router's local DNS, or "DNS only" records at Cloudflare holding LAN addresses).
* Whoever holds the private key can pose as any name under `home.example.com` on your network. Copy it only to devices you trust.
* The API token needed is the same as for a single name.

Run the "HTTPS on your LAN" section again to switch between one name and the wildcard.

# Dynamic DNS next to a tunnel
RWSOLS itself needs no dynamic DNS in tunnel mode. You may still want a domain name to follow your home IP for other things, such as a VPN or another service on your network. That works alongside the tunnel:

* The tunnel uses its own DNS record (`wol.example.com`, a proxied CNAME).
* Dynamic DNS keeps updating a different record (`example.com`, for example) with your home IP.

In the setup script this is the "Dynamic DNS (optional)" section. If ddclient is already running on the Pi, the default is to keep it. Otherwise the default is no dynamic DNS, and you can choose to set it up on the Pi or say that your router handles it. Do not put the tunnel hostname itself in the dynamic DNS list; the wizard warns you if you do.

# Running the wizard
You pick Cloudflare Tunnel in the Remote access section of `python3 setup.py` (the second section, right after the base install; run that section again at any time to switch). You can also run the remote access questions on their own:

`python3 setup.py --remote-access`

If you want to see what it will do first, add `--dry-run`: it asks all the questions, prints what it would change (`[dry-run] would run: ...`), and changes nothing. Read-only calls to the Cloudflare API still happen in a dry run, so for the automatic path you still need to supply a token.

## The Cloudflare API token (automatic path)
**Already using Cloudflare for dynamic DNS on the Pi?** Then ddclient has a Cloudflare API token in `/etc/ddclient.conf`, and the wizard offers to use it ("Check whether the dynamic DNS token can be used?"). It checks what the token can do and tells you the result:

* If the token has the permissions listed below, the wizard uses it and you paste nothing.
* A token made only for dynamic DNS normally has the two Zone permissions but not `Account > Cloudflare Tunnel > Edit`. The wizard lists what is missing. Leave the wizard open, add the permission to that token in the Cloudflare dashboard (My Profile > API Tokens > Edit; the token value does not change), and choose "Check it again". Or choose to paste a different token.
* The trade-off: the ddclient token is stored on the Pi for good (readable only by root), so widening it leaves a more powerful token there permanently. A separate token that you paste once and delete afterwards is the tighter choice. Both work.

The offer only appears when every entry in `/etc/ddclient.conf` uses `protocol=cloudflare` with `login=token`. A Global API Key (login set to your email address) is never used. Setting `CLOUDFLARE_API_TOKEN` skips the offer.

For the automatic path the wizard needs an API token so it can create the tunnel and DNS record for you.

**The quick way:** when the wizard reaches this step it prints a link. Opening it takes you to Cloudflare's Create Token page with a suggested name (`RWSOLS setup (wol.example.com)`) and the permissions already filled in. Compare the page with the list the wizard shows, add anything that is missing, then choose "Continue to summary" and "Create Token", and paste the token into the wizard. The link only fills in the form; you still create the token yourself, and the link selects all your zones and accounts unless you narrow it on that page.

The wizard checks the pasted token before it changes anything. If a permission is missing it says which one, and you can fix the token in the dashboard and choose "Check it again", paste a different token, or continue anyway.

**By hand:** create one at https://dash.cloudflare.com/profile/api-tokens ("Create Token" > "Create Custom Token") with at least these permissions:

* Account > Cloudflare Tunnel > Edit
* Zone > DNS > Edit (restrict it to the zone that contains your hostname)
* Zone > Zone > Read (same zone)

If you also want the wizard to set up Cloudflare Access, add the permissions listed on the [[Access page|Adding-Cloudflare-Access-(optional)]].

You can either set the token in an environment variable before running the wizard, or paste it when asked (the prompt is hidden):

`CLOUDFLARE_API_TOKEN=your_token python3 setup.py --remote-access`

The token is kept in memory only. It is never written to config.php, the state file, or anywhere else on disk. You can delete the token in the Cloudflare dashboard when you're done.

## Choosing the hostname
Two names are involved, and they do different jobs:

* **Your domain** (`example.com`) is the name you registered. Its DNS must be managed by Cloudflare. RWSOLS does not take it over.
* **The tunnel hostname** (`wol.example.com`) is the one address you type to reach RWSOLS from outside your home. It is the only name handed to the tunnel. After you enter it, the wizard confirms that its DNS is on Cloudflare.

Use a dedicated subdomain such as `wol.example.com` rather than the bare domain (`example.com`).

* The tunnel takes over the DNS record of the name you give it (a proxied CNAME to Cloudflare). On its own name, RWSOLS leaves your bare domain free for dynamic DNS or a website, and you can add other tunnelled services later, each on its own name (for example `nas.example.com`).
* The bare domain works too, but then it cannot also be your dynamic DNS name.
* **Dynamic DNS keeps working.** If ddclient is configured, the wizard says so: ddclient keeps updating its names to your home IP exactly as before. The tunnel hostname is a separate DNS record, and the two coexist. The only thing to avoid is putting the tunnel hostname itself in `/etc/ddclient.conf` (the wizard warns you if you do).
* If ddclient is configured and you have not used the tunnel before, the wizard suggests `rwsols.` followed by the first ddclient name as the default (for example `rwsols.home.example.com`). Otherwise the previous tunnel hostname is the default, or there is none.

## Walkthrough: automatic path
These are the prompts, in the order they appear:

1. **Where, what address, how.** Answer "At home, and also from outside my home.", then (on a fresh install) "A domain of my own" and your domain. The wizard checks that its DNS is on Cloudflare (see [Is my domain on Cloudflare?](#is-my-domain-on-cloudflare)). At "How should outside connections reach this Pi?" pick Cloudflare Tunnel (`1`, the default on a new install; an existing port forwarding install defaults to `2`). If you were previously on Cloudflare Tunnel and pick a different mode here, the wizard offers to remove the old tunnel setup first.
2. **Public hostname.** A short explanation box comes first (see [Choosing the hostname](#choosing-the-hostname)), then "Public hostname for RWSOLS (e.g. rwsols.example.com)". It must be a full domain name in a domain on Cloudflare; the wizard looks it up and asks again if it is not.
3. **ddclient warning.** If your hostname is also in `/etc/ddclient.conf`, you'll get a warning. See the troubleshooting section below.
4. **Local port.** "Local port for the loopback Apache listener cloudflared connects to" (default `8080`). This is a loopback-only Apache listener that only cloudflared on this Pi can reach; your LAN site on ports 80/443 is not touched. It checks that the port is free, and asks again if not.
5. **Automatic or manual.** "How should the tunnel be set up?" Pick `1` for Automatic.
6. **Tunnel name.** "Tunnel name" (default `rwsols`). If a tunnel with that name already exists and is managed from the Cloudflare dashboard, the wizard reuses it. If one exists but is configured through a local config file, the wizard stops and asks you to choose another name.
7. **Cloudflare Access.** "Enable Cloudflare Access for wol.example.com?" (default No). Say No for now if you just want the tunnel. The questions that follow are covered on the [[Access page|Adding-Cloudflare-Access-(optional)]].
8. **Hostname allowlist.** After a short explanation of DNS rebinding, "Enable the hostname allowlist?" Pick `1` to turn it on. You then get one multi-select list of candidate names, each with a reason: move with the Up/Down arrow keys, press Space to tick or untick, `a` to add a name of your own, and Enter to accept. (In plain text mode, without `python3-rich` or over a piped connection, you type the numbers instead, space or comma separated.) The tunnel hostname is required (it cannot be unticked). Your Pi's `.local` name is ticked, and so is your router's local DNS name for the Pi when the wizard can find it: either a reverse lookup of the Pi's LAN IP, or the Pi's hostname followed by the DNS search domain your router hands out, in both cases only if the name resolves back to the Pi's LAN IP (nothing is offered on networks without local DNS). The LAN IP is listed but unticked unless it was already on your list (only tick it if you browse by IP, and reserve the address in your router). Names already on your list stay ticked, and ddclient names are listed unticked in this mode. A lockout warning follows, then two yes/no questions: whether to also allow localhost, and whether to log rejected requests to syslog. This is optional, but recommended; read [[Security]] first so you know what you're signing up for.
9. **API token.** If you didn't set `CLOUDFLARE_API_TOKEN`, the wizard shows the permissions it needs and asks for "Cloudflare API token" (hidden).

Then the wizard goes to work. In order, it:
* finds the Cloudflare zone for your hostname,
* finds or creates the tunnel (a remotely-managed tunnel, named `rwsols` unless you chose otherwise),
* sets the tunnel's ingress: your hostname forwards to `http://127.0.0.1:8080`, and anything else gets a 404. If the tunnel already had other ingress rules, they are kept, and the wizard tells you so,
* creates (or updates) a **proxied CNAME** record for your hostname pointing at `<tunnel-id>.cfargotunnel.com`. If a different A, AAAA or CNAME record already exists for that name, the wizard stops and shows it. Delete it yourself, or re-run with `--force` to have the wizard replace it,
* writes the new settings into config.php and copies it to `/var/www/html`,
* writes and enables the Apache loopback virtual host (and the allowlist configuration if you enabled it), checking Apache's configuration before reloading it,
* installs `cloudflared` from Cloudflare's apt repository, if it isn't already there, and installs and starts the `rwsols-cloudflared` service,
* runs some checks and prints `[ok]` or `[FAIL]` for each: the service is active, the local origin answers for your hostname, (with Access) the origin refuses requests that have no Access header, the tunnel is connected to Cloudflare, and `https://<your hostname>` responds.

The whole thing is safe to re-run. It reuses what exists and only changes what's different.

At the end it reminds you to remove your router's port forwards for 80/443, and to deal with certbot renewal if applicable (see below).

## Walkthrough: manual path
Choose this if you'd rather not create an API token, or you want to create the tunnel yourself. The dashboard menu names change from time to time; the names below are the current ones at the time of writing.

1. In the Cloudflare dashboard, open Zero Trust (Cloudflare One) and go to Networking > Tunnels. (Older versions of the dashboard call this Networks > Tunnels.) Select "Create a tunnel", choose the Cloudflared connector, and give it a name.
2. The page then shows an install command that includes a long token (the string after `--token`). Copy just the token. **Don't run that command on your Pi**; the wizard installs the service for you.
3. In that tunnel's settings, add a published application (public hostname) route:
   * Hostname: `wol.example.com` (your subdomain and domain)
   * Service: type HTTP, URL `127.0.0.1:8080` (if you chose a different local port, use that). In the newer interface this is a single "Service URL" field: `http://127.0.0.1:8080`.
   
   The dashboard creates the DNS record for the hostname when you save the route.
4. On the Pi, run `python3 setup.py --remote-access`, pick mode `3`, enter the same hostname and port, and pick `2` (Manual) when asked how the tunnel should be set up.
5. Answer the Access and allowlist questions as above. Then paste the tunnel token when asked for "Tunnel token" (hidden). The wizard checks that it looks like a tunnel token.

The rest is the same as the automatic path, except that the wizard never touches your Cloudflare account, so there is nothing for it to create there (and nothing for it to remove later).

# What gets installed where
| What | Where |
|---|---|
| Loopback Apache virtual host (listens on `127.0.0.1:8080` by default; logs to `tunnel_access.log` and `tunnel_error.log` in `/var/log/apache2`) | `/etc/apache2/sites-available/rwsols-tunnel.conf`, enabled with `a2ensite` |
| Hostname allowlist, if enabled | `/etc/apache2/conf-available/rwsols-allowed-hosts.conf`, enabled with `a2enconf` |
| systemd service | `/etc/systemd/system/rwsols-cloudflared.service` (`rwsols-cloudflared`) |
| Tunnel token (owned by root, mode 0600) | `/etc/cloudflared/rwsols-tunnel.env` |
| `cloudflared` package and Cloudflare's signing key and apt source | `/usr/share/keyrings/cloudflare-main.gpg`, `/etc/apt/sources.list.d/cloudflared.list` |
| Settings | `www/html/config.php` in the repo folder, copied to `/var/www/html/config.php` |
| A record of what the wizard created, so it can undo it (contains no secrets) | `.rwsols_remote_access.json` in the repo folder |

You may wonder why I don't just use `cloudflared service install <token>`, which is what Cloudflare's dashboard suggests. It writes the token right into the systemd unit file, which anyone with a login on the Pi can read. The wizard writes its own unit that reads the token from the root-only environment file instead. The service runs as an unprivileged, sandboxed user.

DDNS is left alone. If you have `ddclient` running for other hostnames, it keeps running.

# Switching back and removing the tunnel
To switch modes, run `python3 setup.py --remote-access` again and pick a different mode. If a tunnel setup exists, the wizard asks "Remove the tunnel setup now ...?" To remove it without changing anything else, run:

`python3 setup.py --remove-tunnel`

You'll be asked to confirm. The wizard removes only what it created, according to `.rwsols_remote_access.json`:
* the `rwsols-cloudflared` service and `/etc/cloudflared/rwsols-tunnel.env`,
* the Apache virtual host `rwsols-tunnel`,
* the `$TUNNEL_HOSTNAME`, `$ACCESS_TEAM_DOMAIN` and `$ACCESS_AUD` settings in config.php (and the tunnel hostname from `$ALLOWED_HOSTS`),
* if you give it an API token: the DNS record, the tunnel, and any Access application, policies and service token that it created. It only deletes the DNS record if it still points at the wizard's tunnel.

It prints a list of what it removed and what it left alone (for example, a tunnel that already existed before the wizard ran). If you don't provide a token, the Cloudflare-side items are left in place and the wizard tells you to delete them in the dashboard. It then offers to uninstall the `cloudflared` package. Cloudflare's apt source and key stay on the system. Your router's port forwards (if you want to go back to port forwarding) are, of course, up to you.

`--dry-run` works with `--remove-tunnel` too.

# Troubleshooting
**The wizard says the service isn't active, or the site doesn't load.** Look at the service log:
`sudo journalctl -u rwsols-cloudflared -n 50`
Common causes are no outbound internet from the Pi, or a tunnel token that doesn't belong to the tunnel you routed the hostname to. Restart with `sudo systemctl restart rwsols-cloudflared`. `sudo systemctl status rwsols-cloudflared` shows whether it's running.

**I get a blank page and HTTP 421.** The hostname allowlist is rejecting the request. The tunnel hostname is added to `$ALLOWED_HOSTS` automatically by the wizard, but if you edited config.php by hand, check that it's listed, then re-run `python3 setup.py --remote-access` so the Apache configuration is regenerated. Turn on `$LOG_HOST_REJECTIONS` and look at `journalctl -t rwsols`. See [[Security]].

**I get a 403.** That's Cloudflare Access, not the allowlist. See the [[Access page|Adding-Cloudflare-Access-(optional)]].

**The browser says "too many redirects" (redirect loop).** The tunnel is pointed at port 80 (or at an HTTPS-redirecting site) instead of the loopback listener. In the Cloudflare dashboard, check the tunnel's route: the service should be `http://127.0.0.1:8080`, not `http://localhost` or `http://localhost:80`.

**"A DNS record for ... already exists".** Something else already owns that name (an old A record from port forwarding, for example). The wizard won't overwrite it. Either delete the record in the Cloudflare DNS dashboard, or re-run with `--force`, which replaces it with the tunnel's CNAME.

**ddclient keeps changing my DNS record.** If the tunnel hostname is also listed in `/etc/ddclient.conf`, ddclient will keep overwriting the tunnel's CNAME with your IP address. Remove that hostname from the ddclient file and restart it (`sudo systemctl restart ddclient`). The wizard warns you when it spots this.

**"Port 8080 on 127.0.0.1 is already in use."** Another program is using the port. Pick a different port (1024-65535) when the wizard asks. `sudo ss -ltnp | grep 8080` shows what's using it.

**The wizard says my Pi has an ARMv6 CPU.** Cloudflare doesn't publish a `cloudflared` build for ARMv6 (Pi Zero, Pi 1), so Cloudflare Tunnel can't be used on that board. Use another mode, or a newer Pi.

**My Let's Encrypt certificate stopped renewing.** If you set up the certificate with certbot's `--apache` option, it renews over HTTP-01 on port 80. Once you close port 80 on your router, that stops working. Run the "HTTPS on your LAN" section of `python3 setup.py` and choose the trusted certificate for a LAN name (a DNS challenge), a self-signed certificate, or plain HTTP; see [Certificates with a tunnel](#certificates-with-a-tunnel). The tunnel itself doesn't use that certificate: Cloudflare presents its own for your public hostname.

**Wrong API token permissions.** The wizard reports the failing API call, with a note when the token is invalid or lacks a permission. Re-check the permissions above, and that the zone restriction includes your domain.
