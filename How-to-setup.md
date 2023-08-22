## Installation

**NodeJS**
1. Download NodeJS from https://nodejs.org/en and use "LTS". Right now V18 works perfect.
2. After Installation open "Command Prompt" and enter `node -v`. If NodeJS installed correctly you should see the installed node version.

**Packages**
1. Install all Node Modules, simply open "install_packages.bat" or open "Command Prompt" and use `npm i` (In your backend Folder)
2. After installation you can close the Window

**Configurate**

Open [Config/config.json](https://github.com/SkyAlumny/LawinServerV2-Modified/blob/main/Config/config.json)

-----------------------------

### `moderators`
Insert your Discord ID there | [Need help with that?](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-)

**Example**

`"moderators": ["1124382296477270137"]` or `"moderators": ["1124382296477270137", "1140141667169615892"]`

-----------------------------

### `bot_token`
Insert the Discord Bot token here | [Need help with that?](https://discordgsm.com/guide/how-to-get-a-discord-bot-token)

-----------------------------

### `client_id, client_secret, auth_url`
Please check the [Website Setup Page](https://github.com/SkyAlumny/LawinServerV2-Modified/wiki/INSTALLATION-%7C-WEBSITE)

-----------------------------

### `status_channel_Id`

Insert the Channel ID where the Bot should send the Status messages | [Need help with that?](https://turbofuture.com/internet/Discord-Channel-ID)

THE CHANNEL SHOULD BE ALWAYS EMPTY!

-----------------------------

### `database`

Insert the connection string from https://www.mongodb.com/ | You can find a good tutorial here: https://www.youtube.com/watch?v=RcxdF3Lzoac

-----------------------------

### `matchmakerIP`

Change 127.0.0.1 to your public IP. This Backend has a basic inbuild Matchmaker

-----------------------------

### `gameServerIP`

Change it to your Public IP + PORT | Project Reboot works perfect, the default port is 7777

-----------------------------

### `APIKEY`

Make something secure, this will be used for advanced API stuff. You can use https://bitwarden.com/password-generator/ 

-----------------------------

If you find Bugs open a issue else join our Discord for support (https://tetstentfry.com/discord)