# DTGBOTMENU for Docker setup instructions

## Setup instructions DTGBOT

instruction to setup a Telegram BOT and get the name and its BotToken. https://core.telegram.org/bots/tutorial

### Docker installation

- Use the below compose definition and update the settings for:
  - domoticz url
  - TelegramBotToken:
  - The persistent directories to use for your date and modules.
  - optionally change the port you like to use. Default is 8099.

The compose definition:

```yaml
services:
  DTGBOTMENU:
    container_name: DTGBOTMENU
    restart: on-failure
    image: jvdzande/dtgbotmenu:latest
    environment:
      - TZ=Europe/Amsterdam                                            # Timezone setting
      - DomoticzURL=http://dtgbot:domoticz@domoticz-host:8080          # your domoticz url
      - TelegramBotToken=121212121:Aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa  # your bottoken
    # - SECURITY_PIN=111                                               # Optional Security Pin for WebFrontend
    ports:
      - 8099:8099                          # External port to use on the host. default 8099
    volumes:
      - /opt/dtgbot/data:/data             # Mapping of local folder data    to /opt/dtgbot/data
      - /opt/dtgbot/modules:/modules       # Mapping of local folder modules to /opt/dtgbot/modules
    healthcheck:  # restart container when dtgbot is hanging in the longpoll
      test: if [[ $(($(date +%s) - $(date -r "/tmp/dtgloop.txt" +%s))) -gt 40 ]]; then echo 0; pkill -f dtgbot__main.lua; exit 1; else echo "Ok"; fi
      interval: 10s
      start_period: 30s
      timeout: 2s
      retries: 0
```

After your container is created and started, check the docker log for errors.
It should look like this:

  ``` txt
########## Docker ############
2025-05-11 11:01:07 :  ####################################################################################
2025-05-11 11:01:07 :  Load DTGBOT configuration files
2025-05-11 11:01:07 :  Start DTGBOT (git release:v0.9.1)
2025-05-11 11:01:07 :  DTGBOT LogFile set to    :/data/logs/dtgbot.log
2025-05-11 11:01:07 :  Starting dtgbot_version   :1.0 202505081503
2025-05-11 11:01:07 :  dtg_main_functions_version:1.0 202505101611
2025-05-11 11:01:07 :  dtg_domoticz_version      :1.0 202505081455
2025-05-11 11:01:07 :  BotLogLevel set to  :1
2025-05-11 11:01:07 :  Persistent table loaded
2025-05-11 11:01:07 :  >> Start Initial connectivity check for Domoticz and Telegram ==
2025-05-11 11:01:07 :  +> Initial test connection to Domoticz successfull.
2025-05-11 11:01:07 :  +> Initial test connection to Telegram successfull.
2025-05-11 11:01:07 :  << All connections working, dtgbot will start.
2025-05-11 11:01:07 :  Domoticz version :2024.7  Revision:16678  BuildDate:20240713
2025-05-11 11:01:07 :  Domoticz url used:http://192.168.0.111:8080
2025-05-11 11:01:08 :  Domoticz language is set to:en
2025-05-11 11:01:08 :  #> Starting message loop with Telegram servers
2025-05-11 11:01:09 :  -> In contact with Telegram servers. Start Longpoll loop every 30 seconds.
2025-05-11 11:01:09 :  ===========================================================================
2025-05-11 11:01:09 :  Further detailed Logging can be found in /data/logs/dtgbot.log
2025-05-11 11:01:09 :  Open http://DTGBOT-Host:8099 to view log and update configuration settings.
2025-05-11 11:01:09 :  ===========================================================================
```

You can now go to the [DTGBOT Main Menu webpage](configuration#dtgbot-main-menu) where you can chek the log and configure access for the Telegram ChatID's.
