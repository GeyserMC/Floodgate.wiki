
Floodgate 2.0: https://ci.opencollab.dev/job/GeyserMC/job/Floodgate/job/master/  
Geyser: https://ci.opencollab.dev/job/GeyserMC/job/Geyser/job/master/

## Prerequisites

- You must own/manage the server in order to add Floodgate. *If you do not own the server, Floodgate does not allow you to bypass logging into Java servers that require a Mojang Java account*.
- You must either be running Geyser as a [plugin](https://github.com/GeyserMC/Geyser/wiki/Setup#plugin-setup), or be running [Geyser Standalone](https://github.com/GeyserMC/Geyser/wiki/Setup#Standalone-Setup). Floodgate does not replace Geyser.
- `floodgate-spigot.jar` cannot be installed on CraftBukkit/Bukkit servers.

## Setting Up
*Any reference to Spigot here also refers to any compatible server software such as Paper.*

For multi-server setups: you only are required to install Floodgate on the BungeeCord or Velocity proxy unless you want to use the Floodgate API on the other servers - see below for the installation process.

- Download the Floodgate plugin from [here](https://ci.opencollab.dev/job/GeyserMC/job/Floodgate/job/master/) and add it to your plugins folder on your frontend server.
    - `floodgate-spigot.jar` for Spigot, Paper, etc
    - `floodgate-bungee.jar` for BungeeCord, Waterfall, etc
    - `floodgate-velocity.jar` for Velocity
- Change the `auth-type` in the Geyser config to `floodgate`.
- Restart/start up the server.

**ONLY do this step if using Geyser Standalone:**
- *Copy* the `key.pem` file in the Floodgate config folder to the same directory as Geyser Standalone. **DO NOT DISTRIBUTE THIS KEY TO ANYBODY!** This key is what allows for Bedrock accounts to bypass the Java Edition authentication, and if anyone gets ahold of this, they can wreak havoc on your server.

### Installing Floodgate also on Spigot servers behind BungeeCord or Velocity

This is only needed when you want to use the Floodgate API on your Spigot server(s) behind a proxy.

- Install Floodgate on the proxy and on *all* backend servers as per the [previous insructions](#installing-floodgate-on-frontend-servers-proxies-or-normal-servers)
- Enable `ip_forward` in your BungeeCord `config.yml` if using BungeeCord
- Set `bungeecord` to `true` in your `spigot.yml`
- Start the proxy server.
- Edit the Floodgate config on your proxy server and set `send-floodgate-data` to `true`.
- *Copy* the `key.pem` file in the proxy Floodgate config folder to all Spigot servers' Floodgate config folder. **DO NOT DISTRIBUTE THIS KEY TO ANYBODY!** This key is what allows for Bedrock accounts to bypass the Java Edition authentication, and if anyone gets ahold of this, they can wreak havoc on your server.
- Restart the Spigot servers and proxy server.

## How do I migrate from Floodgate 1.0 to Floodgate 2.0?
Floodgate 2.0 is not compatible with Floodgate 1.0 and Floodgate 1.0 is not compatible with Floodgate 2.0, which means there may be some manual upgrading required. When Floodgate 2.0 is loaded for the first time (on your server), it will try to convert the Floodgate 1.0 config to a Floodgate 2.0 config and it will generate a new key (the old one can be found under `old-key.pem`). Floodgate 2.0 uses a different algorithm for the key and because of that, you now only have one key (called `key.pem`) instead of two. You will have to copy the new Floodgate key (like you had to do in the initial startup) to all the servers that use Floodgate, including Geyser.<br>

Probably not everyone will understand what has been said, so here is a step-by-step guide:
1. Replace Geyser with the [latest Geyser version with Floodgate 2.0 support](https://ci.opencollab.dev/job/GeyserMC/job/Geyser/job/floodgate-2.0/) (the latest Geyser master doesn't work) and replace every server that uses Floodgate with the [latest Floodgate 2.0 version](https://ci.opencollab.dev/job/GeyserMC/job/Floodgate/job/dev%252F2.0/).
2. Restart **one** server that uses Floodgate and let Floodgate update the config and let Floodgate generate a new key (you don't have to do anything for that, except for restarting the server).
3. Look at the Floodgate configuration of that server and check if `config-version` is present in the Floodgate config. While you are there, please decide if you want to continue using the legacy prefix `*` or use one of the recommended prefixes: `.` (the new default), `+` or `-`. All those new prefixes are easier to use for commands since you don't have to wrap them in quotes. For example `/tp "*Tim203"` becomes `/tp .Tim203`. If `config-version` is not present there, make sure to check if you really installed Floodgate 2.0 and if you did, please contact us on Discord. If `config-version` is present there, copy the files: `config.yml` and `key.pem` to all your servers that use Floodgate. You only have to copy `key.pem` for Geyser (since it would override the Geyser config if you did copy `config.yml`), but make sure that you edit the Geyser config to point to `key.pem` instead of `public-key.pem` (under the name `floodgate-key-file`).
4. Restart the other servers and check for errors.
5. Try to join Geyser with one account to check if everything works as expected. If it doesn't, please make sure that you followed every step correctly. If you did everything correctly and it still doesn't work, join our Discord to get support.

Depending on if you want to keep using [Global Linking](#What-is-Global-Linking), which is enabled by default, you should be ready to go.

## Changing/disabling the prefix

***Please note: we do not recommend removing the prefix unless you are certain that no one will share a username between a Java and Bedrock player.***

In your Floodgate config, change `username-prefix` to whichever prefix you desire - you can set it to `""` and there will be no prefix.

On some older Paper servers (or any forks that use them), you may need to also shut down your server and delete your `usercache.json` file located in the same folder as your server jar to prevent users who already joined from having the old prefix. See below if you qualify.

## Running commands
In some instances, like if you have the `username-prefix` set to `*`, you may need to wrap the Bedrock player's username in quotes; for example: `/tp "*BedrockPlayer"`. Setting the prefix to `.` should also fix this.

## Obtaining UUIDs for Floodgate players
Check your server logs, or use [this](https://floodgate-uuid.heathmitchell1.repl.co/) page. If this doesn't work, then try this method:

First, you'll need to get the XUID of the player. There are several third-party websites to find this, for example, this one (unaffiliated with Geyser). Make sure to choose "Hexidecimal." You'll need to enter the player's Xbox Gamertag, and, once submitted, and it should display the XUID in the format of `xxxxxxxxxxxxxxxx`. To turn the XUID into a UUID that Java Edition can recognize, you need to put the XUID in this format: `00000000-0000-0000-xxxx-xxxxxxxxxxxx`. If formatted right, Java Edition should accept it as a UUID.

## Using PlaceholderAPI
If you're using the Bukkit version of Floodgate, download the Placeholder plugin [here](https://github.com/rtm516/FloodgatePlaceholders/). Using the placeholders shouldn't require additional setup other than having [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) installed. See the section above on installing Floodgate on backend servers if you wish to use this on BungeeCord.

## Using Skript
If you're using the Bukkit version of Floodgate, there is an unofficial plugin that adds Skript support [here](https://github.com/Camotoy/floodgate-skript). 
