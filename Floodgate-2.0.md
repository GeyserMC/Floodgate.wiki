Floodgate 2.0 is a major update to Floodgate. It has a lot of new features, concepts, and bugfixes. Because of that, we decided to make a wiki page dedicated to Floodgate 2.0.

## Download

After Geyser's 1.17 changes are merged, these links will become obsolete as Floodgate 2.0 is intended to become a part of the main Geyser branch at that time.

Floodgate 2.0: https://ci.opencollab.dev/job/GeyserMC/job/Floodgate/job/dev%252F2.0/

Geyser changes required for Floodgate: https://ci.opencollab.dev/job/GeyserMC/job/Geyser/job/floodgate-2.0/

## Content

- [What is Floodgate?](#What-is-Floodgate)
- [What has Floodgate 2.0 to offer?](#What-has-Floodgate-2.0-to-offer)
- [How do I migrate from Floodgate 1.0 to Floodgate 2.0?](#How-do-I-migrate-from-Floodgate-10-to-Floodgate-20)
- [What is the Global Api?](#What-is-the-Global-Api)
- [What is Global Linking?](#What-is-Global-Linking)
- [What is skin uploading?](#What-is-skin-uploading)
- [Changes to the Floodgate API](#Changes-to-the-Floodgate-API)
- [What is Cumulus?](#What-is-Cumulus)

## What is Floodgate?
Floodgate is a hybrid mode plugin that allows Minecraft: Bedrock Accounts to join Minecraft: Java Edition servers without needing a Minecraft: Java Edition account. This is something you install in addition to Geyser. Unlike Geyser, Floodgate can only be installed as a plugin on Spigot (including Paper and forks), Bungeecord, and Velocity, and can only be utilized on servers that have it installed.

## What has Floodgate 2.0 to offer?
Floodgate 2.0 is a rewrite of Floodgate 1.0, with various bugfixes and improvements. It also introduces new features: being able to [see Bedrock player skins on Java edition](#What-is-skin-uploading), being able to [use Bedrock forms](#What-is-Cumulus), link your account once and login on every server that has [Global Linking](#What-is-Global-Linking) enabled, and the [Global Api](#What-is-the-Global-Api).<br>
While Floodgate 2.0 is still in development, the biggest changes are done. By allowing people to test Floodgate 2.0 we hope to fix the remaining problems (if there are any) before releasing it.

## How do I migrate from Floodgate 1.0 to Floodgate 2.0?
Floodgate 2.0 is not compatible with Floodgate 1.0 and Floodgate 1.0 is not compatible with Floodgate 2.0, which means there may be some manual upgrading required. When Floodgate 2.0 is loaded for the first time (on your server), it will try to convert the Floodgate 1.0 config to a Floodgate 2.0 config and it will generate a new key (the old one can be found under `old-key.pem`). Floodgate 2.0 uses a different algorithm for the key and because of that, you now only have one key (called `key.pem`) instead of two. You will have to copy the new Floodgate key (like you had to do in the initial startup) to all the servers that use Floodgate, including Geyser.<br>

Probably not everyone will understand what has been said, so here is a step-by-step guide:
1. Replace Geyser with the [latest Geyser version with Floodgate 2.0 support](https://ci.opencollab.dev/job/GeyserMC/job/Geyser/job/floodgate-2.0/) (the latest Geyser master doesn't work) and replace every server that uses Floodgate with the [latest Floodgate 2.0 version](https://ci.opencollab.dev/job/GeyserMC/job/Floodgate/job/dev%252F2.0/).
2. Restart **one** server that uses Floodgate and let Floodgate update the config and let Floodgate generate a new key (you don't have to do anything for that, except for restarting the server).
3. Look at the Floodgate configuration of that server and check if `config-version` is present in the Floodgate config. While you are there, please decide if you want to continue using the legacy prefix `*` or use one of the recommended prefixes: `.` (the new default), `+` or `-`. All those new prefixes are easier to use for commands since you don't have to wrap them in quotes. For example `/tp "*Tim203"` becomes `/tp .Tim203`. If `config-version` is not present there, make sure to check if you really installed Floodgate 2.0 and if you did, please contact us on Discord. If `config-version` is present there, copy the files: `config.yml` and `key.pem` to all your servers that use Floodgate. You only have to copy `key.pem` for Geyser (since it would override the Geyser config if you did copy `config.yml`), but make sure that you edit the Geyser config to point to `key.pem` instead of `public-key.pem` (under the name `floodgate-key-file`).
4. Restart the other servers and check for errors.
5. Try to join Geyser with one account to check if everything works as expected. If it doesn't, please make sure that you followed every step correctly. If you did everything correctly and it still doesn't work, join our Discord to get support.

Depending on if you want to keep using [Global Linking](#What-is-Global-Linking), which is enabled by default, you should be ready to go.

## What is the Global Api?
The Global Api is an API that is available for every server. It currently includes: [Global Linking](#What-is-Global-Linking), [skin uploading](#What-is-skin-uploading), getting a xuid by gamertag, and getting a gamertag by xuid.
We don't store anything else than you can access by the Global Api, except for some non-identifiable metrics. The source code of the Global Api is available [here](https://github.com/GeyserMC/global_api) and the source code of the Global Linking server is available [here](https://github.com/GeyserMC/GlobalLinkServer).

## What is Global Linking?
Before we introduced Global Linking, you always had to link your Java and Bedrock account on every individual server you visited (that has Floodgate). Global Linking is here to fix that problem. Link once, join everywhere.<br>
Global Linking is part of the [Global Api](#What-is-the-Global-Api) and uses the GlobalLinkServer to link your account. To be able to link your account you have to do the following:
1. Join the GlobalLinkServer with both your Java and Bedrock account (IP: link.geysermc.org, Java port: 25565, Bedrock port: 19132)
2. Start the linking process by typing `/linkaccount` on your Java **or** Bedrock account
3. You'll get a message with a random number that you have to enter on the account that you did not start the linking process on.
4. Enter the random number on the other account by typing `/linkaccount <code>`
5. You should get kicked from the server on both your Bedrock and Java account with the message that it had successfully linked your accounts.

Global Linking should be enabled by default on every server running Floodgate 2.0, but in the case that you disabled it, you can enable it again by opening your Floodgate config and make sure that the `player-link` section looks similar to this:
```yml
# Configuration for player linking
player-link:
  # Whether to enable the linking system. Turning this off will prevent
  # players from using the linking feature even if they are already linked.
  enabled: true
  # Whether to use global linking. Global linking uses a central server to request link
  # accounts, allowing people to link once, join everywhere (on servers with global linking).
  use-global-linking: true
```
([see the default config](https://github.com/GeyserMC/Floodgate/blob/dev/2.0/common/src/main/resources/config.yml))

Once you saved the config and restarted your server you should be using Global Linking.

If you for whatever reason don't want to use Global Linking, you can choose to not use it. You can find the download links for the supported databases [at the same place where you can download Floodgate 2.0](https://ci.opencollab.dev/job/GeyserMC/job/Floodgate/job/dev%252F2.0/). Note that there is no wiki page with info on how to use that yet, but will likely be there in the future.

## What is skin uploading?
Skin uploading is also a part of the [Global Api](#What-is-the-Global-Api). It is responsible for converting Bedrock skins to Java skins and uploading them to make them show up on Java Edition.

![Example skin upload](https://cdn.discordapp.com/attachments/613168850925649981/815969801763160104/unknown.png)


## Changes to the Floodgate API
The Floodgate API has also changed. The most important change is that the API methods are no longer static and instead instance-based (you can get the instance using `FloodgateApi#getInstance()`). Most [API methods also have a simple explanation](https://github.com/GeyserMC/Floodgate/tree/dev/2.0/api/src/main/java/org/geysermc/floodgate/api). The [Floodgate Api page](FloodgateApi) will be improved later.

## What is Cumulus?
Cumulus is the new Forms API that we use in Geyser and Floodgate. The source code is available [here](https://github.com/GeyserMC/Cumulus). More information about it and examples can be found [here](Forms)

![Example of a SimpleForm](https://i.imgur.com/3rj2OQ2.png)