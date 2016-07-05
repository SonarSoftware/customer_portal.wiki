The customer portal is only available over SSL (HTTPS) and ships with a self-signed SSL certificate. This will work for testing, but will cause warning messages in customer browsers and should be replaced with a real certificate.

### Generating an SSL certificate

If you already have an SSL certificate you wish to use, skip to the next step.

To generate a new SSL certificate, you must purchase one from a Certificate Authority - I like [Namecheap](https://namecheap.com). There is a [great tutorial available on generating the necessary key and CSR to get your certificate from Namecheap.](https://www.digitalocean.com/community/tutorials/how-to-install-an-ssl-certificate-from-a-commercial-certificate-authority) Don't follow the parts regarding installation - we'll do that next.

### Installing your SSL certificate

The web server used by the customer portal is **Apache** - your CA may ask which web server you are using when you download your certificate. If so, choose **Apache**!

The default, self-signed certificate is in **/etc/apache2/ssl**. Copy your new certificate files into **/etc/apache2/ssl**. You should have, at a minimum, a **.key** file and a **.crt** file. You will also almost certainly have some kind of intermediate certificate (normally with a name containing *Bundle* or something similar.)