 **_第一轮 IRC 开申期为 2020 年 10-1 到 10-31（现已结束）_** 

 **_申请时请关闭 ipv6 网络！！另外，由于申请时对 IP 有限定，请务必使用本地客户端，如 HexChat。请关闭电脑端 IPV6 地址、关闭多拨、切换单线、关闭梯子。_** 


> 可能有人会问了，IRC 又老又丑，为什么海豚要采用这样一种方式。下面简要介绍原因：
> - IRC 是全球 PT 站普遍采用的聊天工具，利用 IRC，可以加入其他站点，包括联盟站的一些对外频道，增加了解，如果你喜欢和老外聊天打屁，它也是极好的媒介。
> - 通过 IRC 的 #announce 频道进行的 autodl-irssi 种子订阅方便快捷，尤其对于音乐站，以小体积种子为主，它比 RSS 更快，可能 autodl-irssi 订阅的种子都出种了，RSS 才姗姗来迟，送上一波人头。
> - 对于很多国人来说，IRC 是比较陌生的，但由于它非常实用，我们希望引导用户掌握这样一款虽然老旧但功能强大的工具，从而能够在接触到外站的时候也能从容不迫。这也是我们采用 IRC 申请的初衷。万事开头难，借此踏出第一步，后续使用就会自如很多。

## DIC IRC 服务器信息

> 服务器：irc.kshare.club
>
> SSL 端口：6697

注意：你必须连接到 SSL 端口才能加入 DICMusic 的官方频道。


### 频道列表
-  **#public**  - 公开频道，对外交流、入站申请咨询等。
-  **#help**  - 如果你需要帮助可以加入。禁止在此频道挂机。
-  **#disabled**  - 如果你的账号被禁用可以加入。禁止在此频道挂机。


## 进入 IRC 频道
下文将以 HexChat（[下载链接](https://hexchat.github.io/downloads.html)）为例详细介绍 #public 频道的加入步骤。如果你是 Mac 用户，请在 AppStore 搜索 LimeChat 下载使用。

### 1. 连接 DIC 的 IRC 服务器

首次启动 HexChat，映入你眼帘的是网络列表（Network List）界面（英文的，如何设置简中在后文会讲述）：

![网络列表](https://ptpimg.me/4fidbg.png "网络列表")

「昵称」「第二选择」「用户名」必填。「昵称」是你连接 DIC IRC 服务器时默认采用的昵称，如果失败，就会自动切换「第二选择」再次尝试连接。

点击「添加」以新增一个站点服务器，如图所示设置为「*DICMusic」，会使之因星号的原因置顶，便于选择，你也可以根据自己的需求任意改名，只要分得清就可以。

选中「*DICMusic」，点击「编辑…」以进入详情编辑界面：

![编辑服务器](https://ptpimg.me/wm7pub.png "编辑服务器")

如图所示，将默认的示例地址 `newserver/6667` 编辑为 `irc.kshare.club/6697`；「在本网络的所有服务器上使用 SSL」和「接受无效的 SSL 证书」两项必须勾选，其他项按需勾选。

然后「关闭」该窗口，回到之前的列表界面「连接」DIC 的 IRC 服务器。

连接成功后会弹窗提示，直接取消「每次连接后都显示该对话框」的勾选，「确定」即可。


### 2. 界面和语言设置

 **如不设置，会导致所有简体中文聊天内容显示乱码！** 

前往「Settings (设置)」→「Preferences (首选项)」：

![首选项](https://ptpimg.me/r9ds0u.png "首选项")

「Language (语言)」切换到「Chinese (Simplified)」，「Main font (主要字体)」则需要点击右侧的「Browse… (浏览)」进行具体设置：

![字体选择](https://ptpimg.me/m68u5c.png "字体选择")

字体推荐「Microsoft YaHei (微软雅黑)」和「DengXian (等线)」。


### 3. 注册 IRC 昵称

首次连接，NickServ 会提示你「Your nickname is not registered.」，要求你注册一下这个昵称， **注册昵称只需要一次。** 但如果 30 天都不使用这个 Nick，它就会过期，需要你重新注册过。

 **使用此命令注册 IRC 昵称：** `/msg NickServ REGISTER <NickServ密码> <邮箱>`
> 例：/msg NickServ REGISTER abc123 dolphin@dic.com

邮箱地址中最好不包含你的个人信息。

![发送讯息](https://ptpimg.me/6273f8.png "发送讯息")

如图输入内容并发送，注册成功后，NickServ 就会提示你「Nickname YourUsername registered.」然后就可以进行下一步了。

<details>
<summary>注册详解</summary>
简单来说，就是你和 NickServ 约定一个密码，叫这个昵称的人必须掏出这个唯一的密码才会被 NickServ 放行。在完成注册以后，这个特定的昵称就只有你一个人能用了，其他人即使占用这个昵称，由于无法提供约定的暗号，就不能通过 NickServ 这一关，即使占用了你的昵称也毫无意义。</details>

<details>
<summary>IRC 昵称详解</summary>
你在 IRC 的昵称是可更换的，与 QQ 不同，在同一服务器内，一人一昵称，不允许重复。在第一次成功连接到本站 IRC 服务器后，你需要让 NickServ (昵称管理机器人) 认识你，这样它才会放你进门，从而与本站的官方机器人交流并加入官方频道，在完成注册后，你下次再来只需要跟 NickServ 验证一下就可以了。

 **如何更改昵称呢？** 
输入 `/nick 你想要的昵称` 即可。
或者是点击发言栏左侧的昵称，也同样可以修改。
修改昵称后，你需要重新注册、验证昵称然后加入频道。
</details>


### 4. 验证 IRC 昵称

 **使用此命令验证已注册的 IRC 昵称：** `/msg NickServ IDENTIFY <NickServ密码>`
> 例：/msg NickServ IDENTIFY abc123

![发送讯息](https://ptpimg.me/f04072.png "发送讯息")

如图输入内容并发送，验证成功后，NickServ 就会提示你「You are already identified.」然后就可以进行下一步了。

<details>
<summary>验证详解</summary>
当你第 N 次连上 DIC 的 IRC 服务器，NickServ 就非常殷勤地跑来看看你的昵称是不是它认识的，如果认识，就问你要密码，提供正确，它就自动为你开门。
</details>

### 5. 加入 #public 频道
公共频道的加入方式非常简单，只需要输入 `/join #public` 即可。
而后，你需要在 #public 发送 `!apply` 来激活站点机器人 Aobing（敖丙），它会私戳你，需要你打开和它的单独聊天窗。之后，你就可以根据提示按格式向敖丙提供它要求你提供的相关信息，然后获取你专用的申请链接了。


### 6. 注意事项
1. 申请时填写的邮箱若不同于获取链接时使用的邮箱，会导致申请无法提交，因此，请确保申请时填写了正确的邮箱。
1. 在向 Aobing 提交申请命令时，不要将邮箱用尖括号包裹起来，正确格式如：`apply example@example.com example@example.com`。