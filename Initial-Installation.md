### Getting Started

First, you'll need a Linux server to run the customer portal on. We currently support Ubuntu 16.04 x64. You can [download Ubuntu here](http://www.ubuntu.com/download/server) or host it online (we recommend [Digital Ocean](https://m.do.co/c/84841b1bca8e)!)

Once your server is up and running, perform the following steps to prepare it for install. First, SSH into your new server using an SSH client like [PuTTy](http://www.putty.org/) and then issue the following command as root:

`apt-get -y update && apt-get -y upgrade && apt-get -y install php && apt-get -y install php-zip`

### Initial Installation

We're now ready to begin the install. Download [Composer](https://getcomposer.org/download/) - follow the instructions in the section titled **Command-line installation**. All you need to do is copy and paste the commands into your terminal!

Once Composer is installed, we can pull down the customer portal files easily. Run `php composer.phar require sonarsoftware/customer_portal` in your terminal, and Composer will download the customer portal files automatically. We can also use Composer in the future to update to the latest files and keep your installation current.

Once Composer has finished downloading the customer portal installer, it's time to begin the install. Run `chmod +x vendor/sonarsoftware/customer_portal/install.sh` and then `vendor/sonarsoftware/customer_portal/install.sh` and the portal installer will run through the installation process.

Once the installation is completed, move on to [configuring your portal.](https://github.com/SonarSoftware/customer_portal/wiki/Configuration)