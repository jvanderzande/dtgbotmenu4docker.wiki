# Telegram Bot - inlineaction Functionality

## DTGBotMenu supports commands from other Telegram messages:
Example for a dimmer: (see below for the details)  
<img src= "images/inline1.png" alt="Inline" style="border: 2px solid grey;">  
<img src= "images/inline2.png" alt="Inline" style="border: 2px solid grey;">

You can send your own Telegram messages that contain an inline_keyboard and let DTGBOTMENU4Docker process the selection.  
This allows you to have an event in domoticz or nodered to send an Telegram messages so you can select what you want to do when the event occurs.
The selected option is processed by dtgbotmenu4docker.

The callback format that is supported by dtgbotmenu4docker:

``` txt
inlineaction DeviceName Action [-st]
-or-
ia DeviceName Action [-st]

where:  
  DeviceName                 -> Domoticz DeviceName to perform the action for. Optional
  
  Action On/Off/Set level xx -> Action to perform on DeviceName
  Action udevice "x[;y;z]"   -> Action to perform an udevice on DeviceName
      -t parameter to trigger event when udevice is used. default is no event triggered
  
  Action exit                -> remove the inline menu with closing message
  Action remove              -> remove the whole message with keyboard.
  
  -s parameter to perform the action silently without any response text send by dtgbotmenu4docker
```

Just some simple examples of messages you can send with the bottoken used by dtgbotmenu4docker that are supported:

1. Basic example on/off switch:

``` txt
    https://api.telegram.org/bot123456890:aaa...xxx/sendMessage?
      chat_id=123456789
      &text=actions for DeviceName
      &reply_markup={"inline_keyboard":[[
        {"text":"On","callback_data":"ia DeviceName on"},
        {"text":"Off","callback_data":"ia DeviceName off"},
        {"text":"exit","callback_data":"ia DeviceName exit"},
      ] ] }
```

1. Example for a dimmer:

  ``` txt
      https://api.telegram.org/bot123456890:aaa...xxx/sendMessage?
        chat_id=123456789
        &text=actions for DeviceName
        &reply_markup={"inline_keyboard":[ [
          {"text":"Aan",   "callback_data":"ia DeviceName on"},
          {"text":"25%",   "callback_data":"ia DeviceName set level 25"},
          {"text":"50%",   "callback_data":"ia DeviceName set level 50"},
          {"text":"75%",   "callback_data":"ia DeviceName set level 75"},
          {"text":"Uit",   "callback_data":"ia DeviceName off"},
          {"text":"exit",  "callback_data":"ia exit"},
          ] ] }
  ```

1. Example for a Setpoint with event trigger:

``` txt
   https://api.telegram.org/bot123456890:aaa...xxx/sendMessage?
     chat_id=123456789
     &text=actions for DeviceName
     &reply_markup={"inline_keyboard":[ [
       {"text":"18.0c", "callback_data":"ia DeviceName udevice 18 -t"},
       {"text":"18.5c", "callback_data":"ia DeviceName udevice 18.5 -t"},
       {"text":"19.0c", "callback_data":"ia DeviceName udevice 19 -t"},
       {"text":"exit",  "callback_data":"ia exit"},
       ] ] }
```
