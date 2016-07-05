## Initial Configuration

The entirety of the configuration of the customer portal is performed by editing a single text file. You can edit this text file in the editor of your choice, for simplicities sake we will use `nano` in this example.

To begin, type `nano /usr/share/portal/.env`. This will open the Sonar customer portal .env file where all the configuration takes place.

To edit a value, modify the section after the **=** sign. Any text with a space in it must be wrapped in double quotes (**"**). For example, if you want to change the `FROM_NAME` option from *ISP* to *My Awesome ISP*, you would change the line from `FROM_NAME="ISP"` to `FROM_NAME="My Awesome ISP"`. Each option is documented below.

### Application Configuration

The top section of the .env file deals with the configuration of the basic application. The portal is built on top of [Laravel](https://laravel.com) and most of these options deal with the Laravel framework. The only one you need to change is **APP_URL**.

1. APP_ENV - This is the environment that Laravel (the framework used to build the portal) is running in. Unless you understand the function of this option, leave it as `production`.
2. APP_DEBUG - As above, this is a Laravel function. Leave it set to `false` unless you know why to change it!
3. APP_KEY - This is the key used for any encryption in the customer portal. It is automatically set to a random string during portal installation - don't change it.
4. APP_URL - This must be set to the full URL of your customer portal, including https (e.g. **https://portal.myisp.com**)

### Mail Configuration

This section deals with outbound mail from your customer portal. It is very important that this is configured correctly, or users will not be able to create accounts or reset passwords. We will be able to test these settings later.

1. MAIL_DRIVER - Leave this as `smtp` if you plan to use an external SMTP server. Laravel has some [other drivers](https://laravel.com/docs/5.2/mail) but I recommend sticking with SMTP for simplicity.
2. MAIL_HOST - The hostname or IP address of your SMTP server.
3. MAIL_PORT - The SMTP port of your mail server.
4. MAIL_USERNAME - The username to use when authenticating to the remote server, if it requires authentication. Leave as `null` if it does not.
5. MAIL_PASSWORD - The password to use when authenticating to the remote server, if it requires authentication. Leave as `null` if it does not.
6. MAIL_ENCRYPTION - Set this to `tls` to use TLS encryption, if your mail server supports it. Set it to `null` otherwise.
7. FROM_ADDRESS - The email address to use on outbound emails (e.g. **donotreply@myisp.com**)
8. FROM_NAME - The name to use on outbound emails (e.g. **My ISP**)