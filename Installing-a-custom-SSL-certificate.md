The customer portal is only available over SSL (HTTPS) and ships with a self-signed SSL certificate. This will work for testing, but will cause warning messages in customer browsers and should be replaced with a real certificate.

### Using Let's Encrypt

If you'd like to use [Let's Encrypt](https://letsencrypt.org/) for a free SSL certificate, please follow the instructions below.

First, make sure that you have the appropriate DNS entries in place before you begin the process (CNAME, A, AAAA, whatever is right for your implementation.) These records must exist prior to using Let's Encrypt, or the certificate generation will fail.

Run the following commands to install the necessary tools:

    sudo apt-get update
    sudo apt-get install python-letsencrypt-apache

You need to enter your hostname into the Apache configuration file for renewal to work correctly. Open the configuration file by typing `nano -w /etc/apache2/sites-enabled/000-default.conf`. You will see a section that begins with `<VirtualHost _default_:443>`. On the next line, enter `ServerAlias portal.example.com` where `portal.example.com` is your customer portal hostname. Press `CTRL+X` to exit, and enter `Y` to save your changes.

Begin the generation of the SSL certificates for your server:

    sudo letsencrypt --apache -d <MY_DOMAIN_HERE>

You'll be asked to enter your e-mail address for key recovery, agree to the ToS, and then probably select the right Apache site configuration to use. If it's still default, select default-000.conf. (You may also get questions about should all traffic be redirected to HTTPS. You can ignore this, as the Sonar customer portal installation already sets this up for you.)

At this point, your site should be secured with an SSL certificate that's valid for 3 months. You'll need to set up automatic renewal:

    sudo crontab -e

(If prompted, select the text editor that you're most familiar with. nano is easiest if you have no specific experience, and it's the default.) 

Enter the following in your crontab file, which will attempt a renewal automatically at 3:18AM (server time) each Monday.

    18 3 * * 1 /usr/bin/letsencrypt renew >> /var/log/le-renew.log

### Using a commercial SSL certificate

If you already have an SSL certificate you wish to use, skip to the next step.

To generate a new SSL certificate, you must purchase one from a Certificate Authority - I like [Namecheap](https://namecheap.com). There is a [great tutorial available on generating the necessary key and CSR to get your certificate from Namecheap.](https://www.digitalocean.com/community/tutorials/how-to-install-an-ssl-certificate-from-a-commercial-certificate-authority) Don't follow the parts regarding installation - we'll do that next.

### Installing your SSL certificate

The web server used by the customer portal is **Apache** - your CA may ask which web server you are using when you download your certificate. If so, choose **Apache**!

The default, self-signed certificate is in **/etc/apache2/ssl**. Copy your new certificate files into **/etc/apache2/ssl**. You should have, at a minimum, a **.key** file and a **.crt** file. You will also almost certainly have some kind of intermediate certificate (normally with a name containing *Bundle* or something similar.)

Once all the files are copied into the **/etc/apache2/ssl** directory, we need to reconfigure Apache to use these files. Type `nano /etc/apache2/sites-enabled/000-default.conf`. You will see two or three lines that need to be changed.

To update the key file, find the line that starts with **SSLCertificateKeyFile** and replace the part that says **customerportal.key** with the name of your key file.

To update the certificate, find the line that starts with **SSLCertificateFile** and replace the part that says **customerportal.crt** with your certificate name.

If you have an intermediate/bundle file, remove the **#** from the beginning of the line that starts **#SSLCertificateChainFile** and replace the part that says **sonar.ca-bundle** with your intermediate/bundle cert filename.

Once you have made these changes, press `CTRL+X` to exit, type `y` to save and press enter. We now need to restart Apache - type `sudo service apache2 restart`.

OK, you're almost done! Finish up by [setting a custom logo](https://github.com/SonarSoftware/customer_portal/wiki/Setting-your-company-logo), [securing your portal](https://github.com/SonarSoftware/customer_portal/wiki/Securing-your-portal), and [setting up automatic updates.](https://github.com/SonarSoftware/customer_portal/wiki/Automatic-Updates)