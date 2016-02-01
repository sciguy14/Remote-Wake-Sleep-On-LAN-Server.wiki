# FAQ
Q: I see a scary red page when I navigate to my HTTPS site. Why!?  
A: You're using a self-signed SSL cert. It's okay to ignore this message and proceed to the site.
  
Q: What's the deal with the hash?  
A: A hash is a one way operation that ensures your passphrase is not stored in cleartext on your raspberry pi. In the event that somebody malicious accesses your Pi and gets the hash, they won't be able to back-calculate your passphrase, since hashes are a one-way operation.

# Notes
## Self-Signed Certificate SSL Encryption
Thanks to GitHub user [felixrr](https://github.com/felixrr) for doing a security review of RWSOLS and pulling in SSL support. I strongly recommend that you do [[enable encryption|Installation#enabling-encryption]]. Note that the SSL setup in this project does use self-signed certificates. These dramatically improve the security of sending your wake/sleep passphrase over the web by encrypting the traffic. Of course, self-signed certs are not perfect. They will likely cause a warning message in your browser. This is because the certificate is not linked to a trusted certificate authority (CA). The implications of this are that a Man-in-the-Middle attacker could theoretically insert a certificate that they control into your communication with the Pi and as a result would be able to read the encrypted messages being transferred. In summary, encryption using a self-signed certificate is not perfect, but much better than doing everything in the clear. If you're really paranoid, you can pay for a certificate signed by a CA. If you frequently access your RWSOLS website from the same browser, you can configure your browser to always allow self-signed certs from your site.