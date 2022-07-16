# 介绍

此 `猫踢螺钉` 是一款服务端插件，功能是让您的服务器能够支持正版与多种外置登录共存，用来连通两个或多个外置认证服务器下的玩家，让他们能在一起玩。

# 快速上手

MultiLogin 不需要更改 `JVM` 启动参数，也没有必须安装的前置插件依赖， 在**联网**的环境下将合适的版本拖动至 `plugins` 文件夹下即可使用。 初次使用将会花费一些时间来下载缺失的依赖文件。

配置文件位于 `multilogin/config.yml`，

自定义语言文件请新建 `multilogin/message.properties`

## Yggdrasil 服务端配置例子

### 配置 Minecraft 原版验证服务器

      official:
        name: "正版"
        body:
          url: "https://sessionserver.mojang.com/session/minecraft/hasJoined?username={username}&serverId={serverId}{passIpContent}"

### 配置 Blessing Skin 类型验证服务器

      blessingSkin:
        name: "Blessing Skin"
        body:
    
          # 假设当前 Blessing Skin 的 Yggdrasil api 地址为 {url}
          url: "{url}/sessionserver/session/minecraft/hasJoined?username={username}&serverId={serverId}{passIpContent}"

### 配置 统一通行证 账户验证服务器

      nide8:
        name: "统一通行证"
        body:
    
          # 假设当前服务器 UID 为 {uid}
          url: "https://auth2.nide8.com:233/{uid}/sessionserver/session/minecraft/hasJoined?username={username}&serverId={serverId}{passIpContent}"

# 命令、权限和变量

| 命令                                                                   | 权限                                              | 简介              |
|----------------------------------------------------------------------|-------------------------------------------------|-----------------|
|                                                                      | command.multilogin.tab.complete                 | 补全命令时所需要的权限     |
| /multilogin reload                                                   | command.multilogin.reload                       | 重新加载配置文件        |
| /multilogin yggdrasil info <yggdrasil_path>                          | command.multilogin.yggdrasil.info               | 获得 Yggdrasil 信息 |
| /multilogin yggdrasil list                                           | command.multilogin.yggdrasil.list               | 获得 Yggdrasil 列表 |
| /multilogin userdata info <online_uuid>                              | command.multilogin.userdata.info                | 获得一条用户记录        |
| /multilogin userdata modify yggdrasil <yggdrasil_path> <online_uuid> | command.multilogin.userdata.modify.yggdrasil    | 更改某用户的登入方式      |
| /multilogin userdata modify redirect <redirect_uuid> <online_uuid>   | command.multilogin.userdata.modify.redirectUuid | 更改某用户的游戏内UUID   |
| /multilogin userdata remove <online_uuid>                            | command.multilogin.userdata.remove              | 移除某用户的记录        |
| /multilogin skinrestorer remove <online_uuid>                        | ommand.multilogin.skinrestorer.remove           | 移除某用户的皮肤修复记录    |
| /multilogin skinrestorer removeAll                                   | command.multilogin.skinrestorer.remove.all      | 移除所有用户的皮肤修复记录   |
| /multilogin confirm                                                  | command.multilogin.confirm                      | 确认当前风险操作        |
| /multilogin list                                                     | command.multilogin.list                         | 获得玩家列表          |
| /multilogin update                                                   | command.multilogin.update                       | 检查更新            |
| /whitelist add <name&#124;uuid>                                      | command.multilogin.whitelist.add                | 白名单添加           |
| /whitelist remove <name&#124;uuid>                                   | command.multilogin.whitelist.remove             | 白名单移除           |
| /whitelist list                                                      | command.multilogin.whitelist.list               | 白名单列表           |
| /whitelist clearCache                                                | command.multilogin.whitelist.clearCache         | 清除缓存白名单         |

| 简介                         | 变量                          |
|----------------------------|-----------------------------|
| 玩家当前的游戏 ID                 | %multilogin_currentname%    |
| 玩家在线的 UUID                 | %multilogin_onlineuuid%     |
| 玩家在游戏内的 UUID               | %multilogin_redirecteduuid% |
| 玩家是否具有白名单                  | %multilogin_whitelist%      |
| 玩家所在的 Yggdrasil 账户验证服务器的名字 | %multilogin_yggdrasilname%  |
| 玩家所在的 Yggdrasil 账户验证服务器的路径 | %multilogin_yggdrasilpath%  |

# FaQ

## Yggdrasil 和 外置登录 是什么

Yggdrasil 是 Minecraft Java 使用的账户认证方案，专门用来处理 Minecraft 的账号验证的请求；而外置登录，可以说是仿照 Yggdrasil 这套系统为非溢价玩家提供像正版一样的账号安全登录的体验。

## 多外置登录的弊端

由于第三方 Yggdrasil 之间不存在任何联系，共存后难免会有以下问题

* 重名:\
 众所周知，正常的服务器内是不可能出现 username 一模一样的两个玩家同时游戏的，
但是多外置的环境下打破了这个限制，而几乎所有的 Minecraft Server 都是以玩家的 uuid 作为主键处理和存取玩家数据的，所以不会对重复的 username 做出限制，即在服务器中就可能出现两个 uuid 不同但是 username 相同的玩家同时游戏。
而相同的 username 会导致一些命令中的玩家选择器发生异常或故障，也有可能导致一些第三方组件的崩溃，而他的实现成本非常低，是个不可忽视的大问题。
* uuid 碰撞:\
  几乎所有的 Minecraft Server 都是以玩家的 uuid 作为主键处理和存取玩家数据的，所以 Yggdrasil 给玩家分配的 uuid 是绝对不可能重复的，但是在多外置的环境下打破了这个限制。
虽然 uuid 碰撞的概率相当的低，但也不是不可能的事情，并且一旦出现 uuid 碰撞，就很有可能能造成毁灭性的后果，并且原因还及难排查。这并不是一般的服务器维护者能承受得住的。。。
* 皮肤问题:\
  由于原版的安全机制，会对即将在客户端中显示的材质进行签名检查，在多外置的情况下，由于每个外置服务商几乎都不可能提供他们的数字签名密钥，所以难免会存在一些显示上的问题，
即不同外置登录下的玩家都不能看到对方的皮肤。这听起来是没什么大不了的事情，但还是多外置共存下最难解决的问题之一。
* 失效的 Mojang API:\
  由于多外置共存，Mojang API 它有可能帮倒忙，在以 username 检索玩家的在线 uuid 时将会变得异常困难，并且还可能获取不到正确的结果。典型的就是原版基于 uuid 的白名单系统。
在多外置的环境下它将失效，达不到预期的使用效果。

...

## MultiLogin 是怎么处理这些安全问题的呢？

待编辑

# 相关链接

* [Authentication wiki](https://wiki.vg/Authentication)
* [@authlib-injector](https://github.com/yushijinhun/authlib-injector)
* [@authlib-injector wiki](https://github.com/yushijinhun/authlib-injector/wiki)
* [@YggdrasilOfficialProxy](https://github.com/YggdrasilOfficialProxy/YggdrasilOfficialProxy)
* [@CustomSkinLoader](https://github.com/xfl03/MCCustomSkinLoader)
* [@统一通行证](https://login2.nide8.com:233)
* [MCBBS 发布帖](https://www.mcbbs.net/thread-1147850-1-1.html)
* [QQ Group](https://jq.qq.com/?_wv=1027&k=WrOTGIC7)