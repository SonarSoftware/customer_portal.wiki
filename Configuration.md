## Initial Configuration

The entirety of the configuration of the customer portal is performed by editing a single text file. You can edit this text file in the editor of your choice, for simplicities sake we will use `nano` in this example.

To begin, type `nano /usr/share/portal/.env`. This will open the Sonar customer portal .env file where all the configuration takes place.

To edit a value, modify the section after the **=** sign. Any text with a space in it must be wrapped in double quotes (**"**). For example, if you want to change the `FROM_NAME` option from *ISP* to *My Awesome ISP*, you would change the line from `FROM_NAME="ISP"` to `FROM_NAME="My Awesome ISP"`. Each option is documented below.

### Application Configuration

1. APP_ENV