Floodgate 2.0 is a major update to Floodgate. It has a lot of new features, concepts, and bugfixes. Because of that, we decided to make a wiki page dedicated to Floodgate 2.0.

## Download

Floodgate 2.0: https://ci.opencollab.dev/job/GeyserMC/job/Floodgate/job/master/
Geyser: https://ci.opencollab.dev/job/GeyserMC/job/Geyser/job/master/

## Content

- [How do I migrate from Floodgate 1.0 to Floodgate 2.0?](#How-do-I-migrate-from-Floodgate-10-to-Floodgate-20)
- [What is the Global Api?](#What-is-the-Global-Api)
- [What is Global Linking?](#What-is-Global-Linking)
- [What is skin uploading?](#What-is-skin-uploading)
- [Changes to the Floodgate API](#Changes-to-the-Floodgate-API)
- [What is Cumulus?](#What-is-Cumulus)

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