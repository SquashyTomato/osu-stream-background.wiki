## If you are unable to access the config webpage then you may edit the file manually.

File contents with default values:
```json
{
    "server": {
        "host": "127.0.0.1",
        "port": 727
    },
    "integrations": {
        "twitch": {
            "username": "",
            "token": "",
            "channel": "",
            "rewardID": ""
        },
        "discord": {
            "webhookID": "",
            "webhookToken": ""
        }
    },
    "operation": {
        "prefix": "!",
        "enableQueue": 0,
        "requestTimeout": 300,
        "webSettings": 1
    }
}
```

### Server
* `host` - The hostname or IP address of the web server
* `port` - The port of the web server, can be changed if you are experiencing conflicts

### Integrations
**Twitch**
* `username` - The Chat Bot's Username (usually your own user account)
* `token` - The Chat Bot's OAuth Token
* `channel` - The Chat Bot's Username (usually your own channel)
* `rewardID` - The Unique ID of the Channel Reward used to submit images

**Discord**
* `webhookID` - The ID for your Webhook
* `webhookToken` - The Token for your Webhook

### Operation
* `prefix` - The prefix the Bot will use in Twitch chat
* `enableQueue` - Toggle the request queue
* `requestTimeout` - The amount of time (in seconds) until a request in the queue gets automatically removed.
* `webSettings` - Toggle access to the web panel (except `/output`)