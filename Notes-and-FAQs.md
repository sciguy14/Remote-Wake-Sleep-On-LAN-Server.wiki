# FAQ
Q: I see a scary red page when I navigate to my HTTPS site. Why!?  
A: You're using a self-signed SSL cert. It's okay to ignore this message and proceed to the site. The V3 setup script makes installation of a signed certificate easy. I strongly recommend you try that.
  
Q: What's the deal with the hash?  
A: A hash is a one way operation that ensures your passphrase is not stored in cleartext on your raspberry pi. In the event that somebody malicious accesses your Pi and gets the hash, they won't be able to back-calculate your passphrase, since hashes are a one-way operation.

Q: Do I have to open ports on my router?  
A: Not any more. The original method forwards ports 80 and 443 to the Pi, but you can instead use a [[Cloudflare Tunnel|Remote-Access-with-Cloudflare-Tunnel]], which only makes an outbound connection from the Pi. You need a domain on Cloudflare. Re-run `python3 setup.py --remote-access` to switch.
  
Q: I turned on the hostname allowlist and now I get a blank page (HTTP 421), or I'm locked out. What do I do?  
A: The name or IP you're browsing with isn't in `$ALLOWED_HOSTS`. A bare IP is rejected unless that exact IP is listed. Add it, or see "Locked yourself out?" on the [[Security]] page. The fastest fix is to re-run `python3 setup.py --remote-access` and answer No to the allowlist.
  
Q: I get a 403 on my Cloudflare Tunnel hostname.  
A: That's Cloudflare Access (or RWSOLS checking its token). See the troubleshooting section of [[Adding Cloudflare Access|Adding-Cloudflare-Access-(optional)]] and check `sudo journalctl -t rwsols -n 50`.
  
Q: Can I wake my computer from a shortcut or a script when Access is on?  
A: Yes, with a Cloudflare Access service token. See "Non-browser clients and service tokens" on the [[Access page|Adding-Cloudflare-Access-(optional)]].
  
Q: My Let's Encrypt certificate stopped renewing after I closed port 80.  
A: certbot's `--apache` mode renews over port 80. With a Cloudflare Tunnel you don't need that certificate: the tunnel address already has a trusted one from Cloudflare. For opening the Pi directly on your LAN, run the "HTTPS on your LAN" section of the setup script. See [[Certificates with a tunnel|Remote-Access-with-Cloudflare-Tunnel#certificates-with-a-tunnel]].

Q: I use a Cloudflare Tunnel, but I still want my domain to follow my home IP for other services.  
A: That works. Dynamic DNS is its own optional section of the setup script and runs alongside the tunnel. See [[Dynamic DNS next to a tunnel|Remote-Access-with-Cloudflare-Tunnel#dynamic-dns-next-to-a-tunnel]].

Q: Can I get HTTPS without a browser warning on every name I use for the Pi?  
A: On your tunnel address, always. On a LAN name inside a domain hosted at Cloudflare, yes, with the trusted LAN certificate option. On a `.local` name or an IP address, no: nobody can issue a trusted certificate for those.
  
# Notes
## Self-Signed Certificates vs. "Let's Encrypt" Signed Certificates
In 2015, GitHub user [felixrr](https://github.com/felixrr) performed a security review of RWSOLS and pulled in self-signed SSL support.
  
In 2021, I released V3 Beta, which adds support for automatic configuration of a signed certificate from "[Let's Encrypt](https://letsencrypt.org/)." In 2023, I promoted V3 Beta to the main Branch, updated packages, and further enhanced the security with a password now required even to fetch the status of the machine being controlled. In 2026, V4 added remote access through a Cloudflare Tunnel (no open router ports), an optional Cloudflare Access login, a hostname allowlist, login throttling, and a setup script organised as a checklist.
  
I strongly recommend that you do enable encryption during the installation process. Even self-signed certificates dramatically improve the security of sending your wake/sleep passphrase over the web by encrypting the traffic. Of course, self-signed certs are not perfect. They will likely cause a warning message in your browser. This is because the certificate is not linked to a trusted certificate authority (CA). The implications of this are that a Man-in-the-Middle attacker could theoretically insert a certificate that they control into your communication with the Pi and as a result would be able to read the encrypted messages being transferred. Encryption using a self-signed certificate is not perfect, but much better than doing everything in the clear. Even better, is using a signed certificate. I recommend you try out v3 of this software and give signed SSL certificates a try!

# Cloudflare DDNS
Getting the DDNS working with a Domain whose DNS is handled by CloudFlare can be a little tricky.

First, in your Cloudflare account, go to "My Profile > API Tokens". In the "API Tokens" section, click "Create Token". Configure the token with the following permissions:
<img width="901" alt="image" src="https://github.com/sciguy14/Remote-Wake-Sleep-On-LAN-Server/assets/709615/bbf2c86d-9af4-4063-aacb-1143869815c5">
You can also restrict the zone to only the domain that you will be updating.

**Planning to use a [[Cloudflare Tunnel|Remote-Access-with-Cloudflare-Tunnel]] too?** The tunnel step of the setup script can reuse this token if you also give it `Account > Cloudflare Tunnel > Edit` (and the Access permissions listed on that page, if you want Cloudflare Access). This is optional: if you skip it, the tunnel step tells you what is missing and lets you add the permission then, or paste a separate token. Keep in mind this token stays on the Pi, so a separate one-time token is the tighter choice.

Note the token that is provided to you. On your Pi, ensure you are on the latest release using the newest ddclient. Then, the `/etc/ddclient.conf` file should look something like below (note that the setup script will automatically generate the following configuration for you if you select cloudflare as your DDNS provider):

```
# Generated by RWSOLS Setup Script: https://github.com/sciguy14/Remote-Wake-Sleep-On-LAN-Server
usev4=webv4,webv4=ipify-ipv4
ssl=yes
protocol=cloudflare
zone=<YOUR_URL_GOES_HERE>
login=token
password=<YOUR_API_TOKEN_FROM_ABOVE_GOES_HERE>
<YOUR_URL_GOES_HERE>
```