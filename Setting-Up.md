# Getting Started
This will get the app up and running for you, you must have access to the channel points system on Twitch for this to work!

1. Go to the [Releases page](https://github.com/SquashyTomato/osu-stream-background/releases) and download the latest version.

2. Run the executable, the errors you will see are perfectly normal.

![](https://i.imgur.com/yuSje6P.png)

3. By default, navigate to [http://127.0.0.1:727/config](http://127.0.0.1:727/config).

![](https://i.imgur.com/VS9z95f.png)

4. Enter your Twitch Username in the Bot and Channel Username boxes, to get your Twitch Bot Token [go here](https://twitchapps.com/tmi/#access_token) and generate it, paste the result in the box.

5. [Create a custom reward on Twitch](https://help.twitch.tv/s/article/channel-points-guide?language=en_US#streamer) and make sure `Require Viewer to Enter Text` is on, the Cooldown & Limits can be adjusted to suit your needs.

![](https://i.imgur.com/eWHLLp7.png)

6. To get your Twitch Reward ID, [go here](https://www.instafluff.tv/TwitchCustomRewardID/) and follow the instructions, then go to your chat and run the reward, the ID will appear on the website, copy it into Reward ID.

7. Press Submit and restart the app.


***
# Enabling the Queue
To prevent complete chaos, there is an option to allow mods to verify images to have them display.

1. Open Discord and create a new channel with restricted permissions, edit the channel, navigate to Integrations and Create Webhook.

![](https://i.imgur.com/pcWFUuf.png)

2. Copy the Webhook URL and put the ID and Token in the correct boxes.

From this example: `https://ptb.discord.com/api/webhooks/835912545633697834/mGWyBUDxb7zY6LmC4ILXIsDDsdeMFjD9EvIlUpP4lHGAfkaPfmZYRpNrWJMWYnE_tC3y`

The Webhook ID would be: `835912545633697834`

The Webhook Token would be: `mGWyBUDxb7zY6LmC4ILXIsDDsdeMFjD9EvIlUpP4lHGAfkaPfmZYRpNrWJMWYnE_tC3y`

![](https://i.imgur.com/t3tBVBS.png)

3. Make sure Enable Queue is checked and press Submit.

4. Restart the app.
