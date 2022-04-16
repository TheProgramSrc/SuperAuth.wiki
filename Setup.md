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

# Argon2 Setup
_\*NOT AVAILABLE YET\*_

<!-- Unix with Homebrew -->
<details>
<summary>macOS/Linux Setup (With Homebrew)</summary>

1. Install [brew.sh](https://brew.sh)
2. Install the [`argon2`](https://formulae.brew.sh/formula/argon2#default) formula. (You can also use this command: `brew update && brew install argon2`)

</details>

<!-- Unix and Windows with CMAKE -->
<details>
<summary>Unix and Windows Setup (Git and CMAKE)</summary>

We assume that you have installed CMAKE. <br>
* For Unix: We recommend you to install it through Homebrew with the formula [`cmake`](https://formulae.brew.sh/formula/cmake#default)
* For Windows: We recommend you to install [MINGW](https://sourceforge.net/projects/mingw/files/Installer/) and [Git Bash](https://git-for-windows.github.io/)

Execute the following commands to compile with cmake:
```sh
git clone https://www.github.com/P-H-C/phc-winner-argon2.git argon2-src;
cd argon2-src && sudo make && sudo make install;
```

> In windows, the commands should be executed in a git bash window with administrator privileges.

</details>

<!-- Arch linux -->
<details>
<summary>Arch Linux Setup (Pacman)</summary>

Execute the following command to install argon2:
```sh
pacman -S argon2
```

</details>

<!-- Debian Based -->
<details>
<summary>Debian Based Setup (apt)</summary>

Execute the following commands to install argon2:
```sh
apt install libargon2-0-dev
ln -s /usr/lib/x86_64-linux-gnu/libargon2.so /usr/lib/libargon2.so
```

</details>

<!-- NixOS -->
<details>
<summary>NixOS Setup (nix-env)</summary>

Execute the following command to install argon2:
```sh
nix-env -iA nixos.libargon2
```

</details>

<!-- OpenSUSE -->
<details>
<summary>OpenSUSE Setup (zypper)</summary>

Execute the following command to install argon2:
```sh
zypper install argon2-devel
```
</details>

If your system is not listed here, please [open a new issue](https://github.com/TheProgramSrc/SuperAuth/issues/new) or [join our discord](https://go.theprogramsrc.xyz/discord) for a faster response