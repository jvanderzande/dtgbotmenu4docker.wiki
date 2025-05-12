
# DTGBOTMENU for Docker Web-interface

## DTGBOT Main menu

Open the DTGBOTMENU URL <http://host-ip:8099> which will show the status, log and options:
<img src= "images/DTGBOTIndex.png" alt="DTGBOT Main Menu" style="border: 2px solid grey;">

## DTGBOTMENU for Docker configuration instructions

### Add ChatID to the WhiteList 
An unknown Telegram ChatID will automatically be added to the WhiteList table as disabled.  
Steps to enable access for this account:

1. Open the DTGBOTMENU URL <http://host-ip:8099> which will show the log
2. Send an initial message ***[/]menu*** or ***[/]start*** to your Telegram BOT  
    You will receive a message back from DTGBOT telling you that your ***chatid*** doesn't have access:  
    **⚡️Id *123456789* has no access⚡️**  
    <img src= "images/phone_Telegram1.jpg" alt="AccessDenied" style="border: 2px solid grey;">
3. DTGBOT will add your ChatId as you will see in the Log on the DTGBOT Main Menu:  

    ``` txt
    2025-05-12 14:45:39 :  - No bot messages, next longpoll..
    2025-05-12 14:45:39 !!! Telegram ChatID ***123456789*** added to ChatIDWhiteList. Open Configuration Menu to unblock the account.
    ```

4. Select the Configuration Menu button at the right top of the DTGBOT Main Menu
    <img src= "images/DTGBOTConfig_authorisation.png" alt="DTGBOT Configuration Menu" style="border: 2px solid grey;">  

5. Allow access for this new ChatID by checking the Checkbox, add a Name for this ChatID and optionally define the room-buttons to show.  
    <img src= "images/DTGBOTConfig.png" alt="DTGBOT Configuration Menu" style="border: 2px solid grey;">

6. Send the message again and an Keyboard with the Rooms should be shown ***[/]menu*** or ***[/]start*** 
    <img src= "images/phone_Telegram2.jpg" alt="AccessOk" style="border: 2px solid grey;">    
