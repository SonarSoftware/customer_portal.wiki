## Initial Configuration

The entirety of the configuration of the customer portal is performed by editing a single text file. You can edit this text file in the editor of your choice, for simplicities sake we will use `nano` in this example.

To begin, type `nano /usr/share/portal/.env`. This will open the Sonar customer portal .env file where all the configuration takes place.

To edit a value, modify the section after the **=** sign. Any text with a space in it must be wrapped in double quotes (**"**). For example, if you want to change the `FROM_NAME` option from *ISP* to *My Awesome ISP*, you would change the line from `FROM_NAME="ISP"` to `FROM_NAME="My Awesome ISP"`. Each option is documented below.

### Application Configuration

1. APP_ENV - This is the environment that Laravel (the framework used to build the portal) is running in. Unless you understand the function of this option, leave it as `production`.
2. APP_DEBUG - As above, this is a Laravel function. Leave it set to `false` unless you know why to change it!
3. APP_KEY - This is the key used for any encryption in the customer portal. It is automatically set to a random string during portal installation - don't change it.
4. APP_URL - This must be set to the full URL of your customer portal, including https (e.g. **https://portal.myisp.com**)