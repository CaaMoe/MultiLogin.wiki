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

## Minecraft Yggdrasil 是什么？

Yggdrasil 是 Minecraft Java 1.6 之后使用的账户认证方案，专门用来处理客户端的正版登录和服务端的正版认证。

## 什么是外置登录，什么是内置登录？

在客户端登录服务器时完成的账户认证操作属于外置登录，比如正版登录，它通常是无感的。\
而需要在登录服务器后输入类似认证的指令时属于内置登录，比如 AuthMe ，它需要玩家登录后输入指令 ‘/registr’、 ‘/login’ 来认证登录。\
这两套登录系统互不影响，也就是说可以共存。。。

## 多外置共存后会有哪些安全问题呢？

由于不同的外置服务器间没有任何联系，所以共存后将会有以下问题

* 重名:\
  众所周知，Minecraft 账户是绝对不可能出现 name 一模一样的两个账户的，但是多外置的环境下打破了这个限制，而 Vanilla Server 是以玩家 uuid 作为依据处理和存取玩家数据的，它几乎不会管你 name
  长啥样的， 所以在 Vanilla Server 系的服务端中就可能出现两个 uuid 不同但是 name
  相同的玩家同时游戏。这样坏处就显而易见了，首先是很多外置提供商没有类似的改名缓冲期，实现成本超级低，然后就是怎么区分这俩货呢...
* uuid 碰撞:\
  由于 Vanilla Server 是以玩家 uuid 作为依据处理和存取玩家数据的，所以外置认证服务器分配给每个用户的 uuid 都是不会重复的，但是多外置的环境下又打破了这个限制。\
  虽然 UUID 碰撞的概率非常非常低，但也不是不可能。 一旦出现 uuid 碰撞就有可能造成毁灭性的后果，这并不是一般的维护者能承受得住的。。。
* 皮肤问题:\
  多外置的情况下就会有多份外置皮肤签名密钥，这些密钥并不会被服务端主动分发给客户端，这将导致不同外置验证下的玩家都看不到对方的皮肤。\
  好在是 `authlib-injector` 在客户端方向主动实现了正版和设定的外置皮肤密钥共存，至少能让使用 `authlib-injector` 的玩家可以看到正版的皮肤，仅此而已。
* 白名单问题:\
  由于实现了多外置共存，在以 name 检索玩家 uuid 时可能得不到正确的结果，获取将会变得异常困难，甚至无法实现。这将导致 Vanilla Server 的白名单部分失效。

以上是外置共存后最关键的问题，还有很多。。。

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