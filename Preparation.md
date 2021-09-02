## Make sure to have: [NodeJS](https://nodejs.org/en/download/current/) and to clone the repository before following instructions
* Go to Discord settings -> Advanced -> Developer Mode and toggle the switch. (This is needed for a later step)

## Getting your Discord bot information:
* Go to: [Discord Developer Portal](https://discord.com/developers/applications)
* Click: "New Application"
* Name your application
* Click copy below "Application ID" and save somewhere for later
* Go to the "Bot" tab on the left panel or hamburger menu
* Click: "Add Bot"
* Click: "Yes, do it!"
* Click copy below "Click to Reveal Token" and save somewhere for later
* Scroll down until you see "Privileged Gateway Intents"
* Enable both "Presence Intent" and "Server Members Intent"

## Getting your Spotify API information:
* Go to: [Spotify for Developers](https://developer.spotify.com/)
* Go to "Dashboard"
* Click: "Login" to login with your Spotify or make an account
* Click: "Create an app"
* Name your app below "App name"
* Add a description below "App description"
* Click the checkbox next to "I understand and agree with Spotify's Developer Terms of Service and Branding Guidelines"
* Click: "Create"
* Copy the Client ID next to "Client ID" and save somewhere for later
* Click: "Show Client Secret"
* Copy the Client Secret next to "Client Secret" and save somewhere for later

## Putting in the requirements: (Do this in the "Anata" folder)
* Make a file named ".env" and copy everything from the "Template.env" file
* Replace "AaaOoOOOoaAooOOOOAOaooaoOOAOOAOoo.AOOAOAOOAOao.OAOAOAOOA" with your token, saved from earlier.
* Replace "YOURSPOTIFYID" with your Client ID, saved from earlier.
* Replace "YOURSPOTIFYSECRET" with your Client Secret, saved from earlier.
* Go to the "fetchslash.js" file (This is for testing, instantly appears in your testing server)
* Replace "883027690683240488" on the 10th line with your bot's Application ID, saved from earlier.
* Replace "876706169576652801" on the 11th line with your server ID (For testing)
* Go to the "fetchslashglobal.js" file (This is for global commands, can take up to 2 hours to appear in servers)
* Replace "883027690683240488" on the 10th line with your bot's Application ID, saved from earlier.

## Steps: (Preparing the bot, do this in the "Anata" folder)
* Run: `node fetchslash.js` (If you want to deploy globally, run `node fetchslashglobal.js`)
* Run: `npm install -g yarn`
* Run: `yarn install`
* Run: `yarn start` or `node shard.js`

## If you have improvements for this page, join the [Discord server](https://discord.gg/MCHbrf3SwS)