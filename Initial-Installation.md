### Getting started

First, you'll need a Linux server to run the customer portal on. We currently support Ubuntu 14.04 x64 and Ubuntu 16.04 x64. You can [download Ubuntu here](http://www.ubuntu.com/download/server) or host it online (we recommend [Digital Ocean](https://digitalocean.com)!)

Once your server is up and running, perform the following steps to prepare it for install. First, SSH into your new server using an SSH client like [PuTTy](http://www.putty.org/) and then issue the following command as root:

`apt-get -y update && apt-get -y upgrade && apt-get -y install php`