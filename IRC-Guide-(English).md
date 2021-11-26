 **_Application opens from Oct. 1 to Oct. 8._** 

 **_Please close your ipv6 during applying. Because our limitation to your IP address, please use local client like HexChat._** 

## DIC IRC Server information

> Server: irc.kshare.club
>
> SSL Port: 6697

Note: You have to connect to SSL port to join DICMusic's official channels.


### Channel list
-  **#help**  - Please join if you need help. DO NOT hang-up in this channel.
-  **#disabled**  - Please join if your account was disabled. DO NOT hang-up in this channel.
-  **#public**  - Public channel, please communicate, gossip, and ask question about joining DIC here.

## Join IRC chennel
We use HexChat ([Download link](https://hexchat.github.io/downloads.html)) as example to introduce how to join #public.

### 1. Connect DIC's IRC server

Start HexChat, you can see Network List:

![网络列表](https://ptpimg.me/4fidbg.png "网络列表")

You have to fill "Nick" "Second choice" "Username". "Nick"is your default nickname when you connect to DIC's IRC server.

Click "Add" to add a new server.

Choose "*DICMusic", Click "Edit..." to open Edit window:

![编辑服务器](https://ptpimg.me/wm7pub.png "编辑服务器")

Edit `newserver/6667` to `irc.kshare.club/6697`; check "Use SSL for all the servers on this network" and "Accept invalid SSL certificates".

"Close" and back to "Connect".


### 2. Language settings:

 **If you don't change this setting, you won't see meaningful Chinese characters (They will display as blocks).** 

Go to "Settings" → "Preferences":

![首选项](https://ptpimg.me/r9ds0u.png "首选项")

Click "Browse..." near the "Main font":

![字体选择](https://ptpimg.me/m68u5c.png "字体选择")

We recommend you to use "Microsoft YaHei" or "DengXian".


### 3. Register IRC nickname

On the first time you join IRC server, NickServ will remind you "Your nickname is not registered." You need to register your nickname. **You just need to register once.** But if you do not use this nick for over 30 days, it will expired and need you to register again.

 **Use this command to regist IRC nick: ** `/msg NickServ REGISTER <NickServ password> <email>`
> E.g.: /msg NickServ REGISTER abc123 dolphin@dic.com

You'd better to use an email address which doesn't contain your personal information.

![发送讯息](https://ptpimg.me/6273f8.png "发送讯息")

Send te message as the screenshot, after register successfully, NickServ will tell you "Nickname YourUsername registered."


### 4. Identify IRC nickname

 **Use this command to identify your IRC nickname：** `/msg NickServ IDENTIFY <NickServ password>`
> E.g.: /msg NickServ IDENTIFY abc123

![发送讯息](https://ptpimg.me/f04072.png "发送讯息")

Send te message as the screenshot, after identify successfully, NickServ will tell you "You are already identified."


### 5. Join #public channel
You just need to send `/join #public`.
Then, you need to send `!apply` in #public, then Aobing (our IRC bot) will send message to you privately. Then you may follow the instructions to fetch your personal application link.

 **Note: You can not submit your application if your application email is defferent from the email you used to fech application link.** 