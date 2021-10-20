# Before Installing the Plugin
Make sure you downloaded the plugin from [here](https://theprogramsrc.xyz/products/1). Also we recommend you to check the [Settings Guide](Settings-Guide) so you can understand the Settings file you're going to customize.

# Single Server Setup
This setup is not recommended but you can use SuperAuth in a single server.

1. Make sure your server is stopped
2. Copy the downladed file inside the plugins folder. (If you are using a server hosting panel you should see an option to connect through FTP or similar. You need to upload the plugin to the plugins folder.)
3. Start the server, this will generate the intial settings file that you need to configure. (If you plan to use MySQL fill in the credentials in the `Settings.yml` file. If you're going to use SQLite, you can just skip this step.)
4. Now restart your server so the plugin can generate the remaining files.
5. Now that the `AuthSettings.yml` file was generated you can customize it.

> If you plan to let your users access to the My Account GUI you can follow this guide to install the plugin, just make sure that you have the option `AuthEnabled` in `false`, otherwise your users will be requested to login.


# Network Setup
If you own a network we recommend you to have 1 server dedicated to the authentication of your users.

1. Stop your bungeecord instance
2. Copy the downladed file inside the plugins folder. (If you are using a server hosting panel you should see an option to connect through FTP or similar. You need to upload the plugin to the plugins folder.)
3. Start the server, this will generate the intial settings file. 
4. Fill in the MySQL credentials in your `Settings.yml` file. (Since this is a network setup you are required to use MySQL) You will need to customize your Settings.yml file.
5. Now to install the plugin in your auth server and other servers folllow the steps in [Single Server Setup](#single-server-setup).