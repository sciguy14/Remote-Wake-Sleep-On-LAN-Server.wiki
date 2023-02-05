# FAQ
Q: I see a scary red page when I navigate to my HTTPS site. Why!?  
A: You're using a self-signed SSL cert. It's okay to ignore this message and proceed to the site. The V3 setup script makes installation of a signed certificate easy. I strongly recommend you try that.
  
Q: What's the deal with the hash?  
A: A hash is a one way operation that ensures your passphrase is not stored in cleartext on your raspberry pi. In the event that somebody malicious accesses your Pi and gets the hash, they won't be able to back-calculate your passphrase, since hashes are a one-way operation.

# Notes
## Self-Signed Certificates vs. "Let's Encrypt" Signed Certificates
In 2015, GitHub user [felixrr](https://github.com/felixrr) performed a security review of RWSOLS and pulled in self-signed SSL support.
  
In 2021, I released V3 Beta, which adds support for automatic configuration of a signed certificate from "[Let's Encrypt](https://letsencrypt.org/)." In 2023, I promoted V3 Beta to the main Branch, updated packages, and further enhanced the security with a password now required even to fetch the status of the machine being controlled.
  
I strongly recommend that you do enable encryption during the installation process. Even self-signed certificates dramatically improve the security of sending your wake/sleep passphrase over the web by encrypting the traffic. Of course, self-signed certs are not perfect. They will likely cause a warning message in your browser. This is because the certificate is not linked to a trusted certificate authority (CA). The implications of this are that a Man-in-the-Middle attacker could theoretically insert a certificate that they control into your communication with the Pi and as a result would be able to read the encrypted messages being transferred. Encryption using a self-signed certificate is not perfect, but much better than doing everything in the clear. Even better, is using a signed certificate. I recommend you try out v3 of this software and give signed SSL certificates a try!