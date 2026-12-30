<p align="center">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://cdn.adguard.com/public/Adguard/Common/Logos/vpn_logo_dark_cli.svg" width="300px" alt="AdGuard VPN CLI" />
<img src="https://cdn.adguard.com/public/Adguard/Common/Logos/vpn_logo_light_cli.svg?" width="300px" alt="AdGuard VPN CLI" />
</picture>
</p>

<h3 align="center">Fast, flexible and reliable VPN solution for command-line enthusiasts</h3>

<p align="center">
  Your online safety and anonymity guaranteed by a trusted developer.
</p>

<p align="center">
    <a href="https://adguard-vpn.com/">Website</a> |
    <a href="https://reddit.com/r/Adguard">Reddit</a> |
    <a href="https://twitter.com/AdGuard">Twitter</a> |
    <a href="https://t.me/adguard_en">Telegram</a>
    <br /><br />
    <a href="https://github.com/AdguardTeam/AdguardVPNCLI/releases/"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FAdguardTeam%2FAdGuardVPNCLI%2Fmaster%2Fscripts%2Frelease%2Fbadge.json" alt="Latest release" /></a>
    <a href="https://github.com/AdguardTeam/AdguardVPNCLI/releases/"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FAdguardTeam%2FAdGuardVPNCLI%2Fmaster%2Fscripts%2Fbeta%2Fbadge.json" alt="Beta version" /></a>
    <a href="https://github.com/AdguardTeam/AdguardVPNCLI/releases/"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FAdguardTeam%2FAdGuardVPNCLI%2Fmaster%2Fscripts%2Fnightly%2Fbadge.json" alt="Nightly version" /></a>

<p align="center">
<img src="https://cdn.adtidy.org/content/release_notes/vpn/cli/v1.0/adguardvpn-cli_connect.gif" width = "600"px>
</p>

> ### Disclaimer
>* AdGuard VPN CLI is not an open source project. We use GitHub as an open bug tracker for users to see what developers are working on. However, we at AdGuard create [a lot of open source software](https://github.com/search?o=desc&q=topic%3Aopen-source+org%3AAdguardTeam+fork%3Atrue&s=stars&type=Repositories).
> * Privacy policy: https://adguard-vpn.com/privacy.html

## Overview

AdGuard VPN CLI provides a command-line interface for managing VPN connection.

## Installation

### Installation script

To install the latest version of AdGuard VPN CLI, run the following command:

Release channel:

```shell
curl -fsSL https://raw.githubusercontent.com/AdguardTeam/AdGuardVPNCLI/HEAD/scripts/release/install.sh | sh -s -- -v
```

Beta channel:

```shell
curl -fsSL https://raw.githubusercontent.com/AdguardTeam/AdGuardVPNCLI/HEAD/scripts/beta/install.sh | sh -s -- -v
```

Nightly channel:

```shell
curl -fsSL https://raw.githubusercontent.com/AdguardTeam/AdGuardVPNCLI/HEAD/scripts/nightly/install.sh | sh -s -- -v
```

> [!NOTE]
> You can also install and run the AdGuard VPN CLI Docker container on MikroTik routers with RouterOS. For more information and detailed instructions, refer to our [dedicated guide](https://adguard-vpn.com/kb/adguard-vpn-for-linux/setting-up-on-a-router/mikrotik/).

### macOS (Homebrew)

The easiest way to install AdGuard VPN CLI on macOS is via our [Homebrew tap](https://github.com/AdguardTeam/homebrew-tap):

```shell
brew install AdguardTeam/tap/adguardvpn-cli
```

This installs a prebuilt binary of the latest release along with shell completions. To update it later:

```shell
brew upgrade adguardvpn-cli
```

To uninstall:

```shell
brew uninstall adguardvpn-cli
```

> The Homebrew formula tracks the release channel only. For beta or nightly builds, use the installation script.

## Verify Releases

Inside an archive file there's a small file with `.sig` extension which contains the signature data. In a hypothetic
situation when the binary file inside an archive is replaced by someone, you'll know that it isn't an official release
from AdGuard.

To verify the signature, you need to have the `gpg` tool installed.

First, import the AdGuard public key:

```shell
gpg --keyserver 'keys.openpgp.org' --recv-key '28645AC9776EC4C00BCE2AFC0FE641E7235E2EC6'
```

Then, verify the signature:
    
```shell
gpg --verify /opt/adguardvpn_cli/adguardvpn-cli.sig 
```  

If you use custom installation path, replace `/opt/adguardvpn_cli/adguardvpn-cli.sig` with the path to the signature
file. It should be in the same directory as the binary file.

You'll see something like this:

```
gpg: assuming signed data in 'adguardvpn-cli'
gpg: Signature made Wed Feb 28 19:24:43 2024 +08
gpg:                using RSA key 28645AC9776EC4C00BCE2AFC0FE641E7235E2EC6
gpg:                issuer "devteam@adguard.com"
gpg: Good signature from "AdGuard <devteam@adguard.com>" [ultimate]
```

Check the following:
- RSA key: must be `28645AC9776EC4C00BCE2AFC0FE641E7235E2EC6`;
- issuer name: must be `AdGuard`;
- E-mail address: must be `devteam@adguard.com`;

There may also be the following warning:

```
gpg: WARNING: The key's User ID is not certified with a trusted signature!
gpg:          There is no indication that the signature belongs to the owner.
Primary key fingerprint: 2864 5AC9 776E C4C0 0BCE  2AFC 0FE6 41E7 235E 2EC6
```

## Usage

Run `adguardvpn-cli [command]` to use the VPN service. Below are the available commands and their options:

### General Options

- `-h, --help`: Print the help message and exit.
- `--help-all`: Expand all help.
- `-v, --version`: Display program version information and exit.

### Subcommands

Each subcommand has its own set of options. Run `adguardvpn-cli [command] --help` to see the list of available options.

#### Log in and log out

To log in or create an account, type:

    adguardvpn-cli login

When prompted with the menu:

    b - Open link in browser
    s - Speed up check
    x - Cancel

select `b` to open the authentication page in your default browser. Enter your email address. Once you are logged in, you will see the message *Successfully logged in* in the Terminal.

You can set up your preferred login method (password or one-time code) and two-factor authentication in your [AdGuard account](https://adguardaccount.com/account/settings).

>**Note:**
You can also create an AdGuard account on our [website](https://auth.adguardaccount.com/login.html) and then log in to AdGuard VPN for Linux using your credentials.


To log out of AdGuard VPN, type:

    adguardvpn-cli logout

#### list-locations

List all available VPN locations.

- `count INT`: Number of locations to display, sorted by ping.
- `--bash-completion TEXT`: List suggestions for bash-completion.

#### connect

Connect to the VPN service.

- `-l, --location TEXT`: Specify the location to connect to (city name, country name, or ISO code). Defaults to the last used location.
- `-f, --fastest`: Connect to the fastest available location.
- `-v, --verbose`: Show log from the VPN service.
- `--no-fork`: Do not fork the VPN service to the background.
- `-y, --yes`: Automatically answer 'yes' to all questions.
- `-4, --ipv4only`: Force the application to connect only to IPv4 servers.
- `-6, --ipv6only`: Force the application to connect only to IPv6 servers.

#### disconnect

Stop the VPN service.

#### status

Display the current status of the VPN service.

#### license

Get license information.

#### config

Configure the VPN service with the following subcommands:

- `set-mode`: Set VPN operating mode (TUN/SOCKS). SOCKS default address is `127.0.0.1:1080`. You can adjust the port number.
- `set-dns`: Set the DNS upstream server.
- `set-socks-port`: Set the SOCKS port.
- `set-socks-host`: Set the SOCKS listen host. For non-localhost addresses, you need to protect the proxy with a username and password.
- `set-socks-username`: Set the SOCKS username.
- `set-socks-password`: Set the SOCKS password.
- `clear-socks-auth`: Clear the SOCKS username and password.
- `set-change-system-dns`: Set the system DNS servers.
- `set-tun-routing-mode`: Set VPN tunnel routing mode (AUTO/SCRIPT/NONE).
- `create-route-script`: Create a route script with proper permissions.
- `set-crash-reporting`: Send crash reports to developers.
- `set-update-channel`: Set the update channel (release, beta, nightly).
- `set-protocol`: Set the protocol used by AdGuard VPN. Available values: `auto`, `http2`, `quic`
- `set-post-quantum`: Set the use of advanced cryptographic algorithms resistant to quantum computer attacks to protect your traffic from potential future threats.
- `set-show-hints`: Show hints after command execution.
- `set-debug-logging`: Enable or disable debug logging.
- `set-show-notifications`: Show notifications about the VPN connection status.
- `set-bound-if-override`: Override network interface to use for outbound VPN traffic (pass "" to disable).
- `show`: Show the current configuration.

#### check-update

Check for updates to the VPN service.

#### export-logs

Export logs to a zip file.

- `-o, --output TEXT`: Path to the output artifact. Can be a directory.
- `-f, --force`: Overwrite the output artifact without asking.

#### update

Install the latest version if available.

- `-v, --verbose`: Show update script output.
- `-y, --yes`: Automatically answer 'yes' to all questions.

#### site-exclusions

Control site exclusions with the following subcommands:

- `add`: Add specified exclusions.
- `remove`: Remove specified exclusions.
- `show`: Show all exclusions.
- `clear`: Clear all exclusions.
- `mode`: Set VPN exclusion mode (general/selective) or show the current mode if no options are passed.

## Projects that use AdGuard VPN CLI

Please note that these projects are not affiliated with AdGuard, but are made by third-party developers and fans.

- [adguardvpn-gui](https://github.com/SpazzRabbit/adguardvpn-gui): unofficial modern desktop GUI for the official CLI, by [@SpazzRabbit](https://github.com/SpazzRabbit).
- [DMS AdGuard VPN Plugin](https://github.com/bernardopg/dms-adguard-vpn-plugin): DankMaterialShell plugin for controlling AdGuard VPN CLI from the desktop bar, by [@bernardopg](https://github.com/bernardopg).
- [Docker images for AdGuard VPN CLI](https://github.com/supersunho/docker-adguardvpn-cli): multi-arch (amd64/arm64/armv7) builds with CI/CD, by [@supersunho](https://github.com/supersunho).
- [adguardvpn-cli-gui](https://github.com/pablo-chitaksa/adguardvpn-cli-gui): simple Tkinter-based desktop GUI for the official CLI, by [@pablo-chitaksa](https://github.com/pablo-chitaksa).
- [adguard-vpn-manager](https://github.com/squijello/adguard-vpn-manager): GTK desktop GUI for AdGuard VPN CLI on Linux with system tray integration, by [@squijello](https://github.com/squijello).
