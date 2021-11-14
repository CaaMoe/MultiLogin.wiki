# 介绍

## 前言

在 [authlib-injector](https://github.com/to2mbn/authlib-injector) 及其 
[技术规范](https://github.com/yushijinhun/authlib-injector/wiki/Yggdrasil-%E6%9C%8D%E5%8A%A1%E7%AB%AF%E6%8A%80%E6%9C%AF%E8%A7%84%E8%8C%83)
发布后，
出现了很多第三方的 Yggdrasil 服务器，但是它并不支持应用多个 Yggdrasil 服务器，
这将导致用户需要使用服务器指定的账号才能登录游戏。本项目就是为了实现多 Yggdrasil 共存而诞生的。

## 共存后出现的一些问题

众所周知，原版 Minecraft 开启了在线验证的服务端都是以从 Yggdrasil API 验证通过后传来的 UUID 作为主键来分发和记录用户数据的，
Yggdrasil 服务端在这里起到维护用户 UUID 的唯一性的作用。
而第三方 Yggdrasil API 数据不共享，共存后难以确保 UUID 的唯一性，难免会产生 UUID 碰撞的问题。
而 UUID 重复往往将会造成用户数据混乱，甚至不明用户可以借助这一个漏洞使用超级管理员账户的 UUID 成功混入游戏，
这造成的损失并不是一般的维护者能承受得住的，这是实现共存后面临的最大且危害最严重的一个问题。

在共存的环境下也会产生同名账户，同名账户使得命令中的用户选择器失效，导致命令执行偏差。
然而很多 Yggdrasil API 提供商没有像 Mojang 那样拥有改名的冷却期和缓冲期，重名实现容易且代价很小，
潜在危害也是不可估量的。

由于 Mojang 对 Java 版材质（皮肤）安全问题的更新 （[详见此处](https://www.minecraft.net/en-us/article/minecraft-java-edition-skins-issue-update)），对 Mojang 认为安全的材质都将会附加一段签名字串，
使得原版 Minecraft 客户端只会显示具有 Mojang 签名的材质，
对此，[authlib-injector](https://github.com/to2mbn/authlib-injector) 实现了个让原版和预设的 Yggdrasil API 材质公钥共存的做法，
这至少可以让共存后所有用户都能看到 Mojang 签名的材质，但是，未使用
[authlib-injector](https://github.com/to2mbn/authlib-injector) （使用 Mojang Yggdrasil API）的用户看不到第三方 Yggdrasil 下的用户的材质，
不同第三方 Yggdrasil 下的用户却互相看不到对方的材质，这就需要使用 [CustomSkinLoader](https://github.com/xfl03/MCCustomSkinLoader) 来帮忙了。

共存后，Mojang API 已经没有意义，白名单程序将会彻底失效，也会造成各种奇怪的问题。

# 快速上手

MultiLogin 不需要更改 JVM 启动参数，也没有必须安装的前置依赖，
在**联网**的的环境下将合适的版本拖动至plugins(mods)文件夹下即可使用。
初次使用将会花费一些时间来下载缺失文件。

配置文件位于`multilogin/config.yml`，

自定义语言文件请新建`multilogin/message.properties`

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

## 命令和权限

在 fabric 端中，所有权限值都为 op level == 4

| 命令 | 权限 | 简介 |
|  ----  | ----  | --- |
|  |  command.multilogin.tab.complete | 补全命令时所需要的权限
| /multilogin reload                                                    |  command.multilogin.reload            | 重新加载配置文件
| /multilogin yggdrasil info <yggdrasil_path>                            |  command.multilogin.yggdrasil.info            | 获得 Yggdrasil 信息
| /multilogin yggdrasil list                                            |  command.multilogin.yggdrasil.list            | 获得 Yggdrasil 列表
| /multilogin userdata info <online_uuid>                                |  command.multilogin.userdata.info            | 获得一条用户记录
| /multilogin userdata modify yggdrasil <yggdrasil_path> <online_uuid>    |  command.multilogin.userdata.modify.yggdrasil            | 更改某用户的登入方式
| /multilogin userdata modify redirect <redirect_uuid> <online_uuid>    |  command.multilogin.userdata.modify.redirectUuid            | 更改某用户的游戏内UUID
| /multilogin userdata remove <online_uuid>                                |  command.multilogin.userdata.remove            | 移除某用户的记录
| /multilogin skinrestorer remove <online_uuid>                            |  ommand.multilogin.skinrestorer.remove            | 移除某用户的皮肤修复记录
| /multilogin skinrestorer removeAll                                    |  command.multilogin.skinrestorer.remove.all            | 移除所有用户的皮肤修复记录
| /multilogin confirm                                                    |  command.multilogin.confirm            | 确认当前风险操作
| /multilogin list                                                        |  command.multilogin.list            | 获得玩家列表
| /multilogin update                                                    |  command.multilogin.update            | 检查更新
| /whitelist add <name&#124;uuid>                                        |  command.multilogin.whitelist.add            | 白名单添加
| /whitelist remove <name&#124;uuid>                                    |  command.multilogin.whitelist.remove            | 白名单移除
| /whitelist list                                                        |  command.multilogin.whitelist.list            | 白名单列表
| /whitelist clearCache                                                    |  command.multilogin.whitelist.clearCache            | 清除缓存白名单


## 变量

| 变量 | 简介 |
|  ----  | --- |
| %multilogin_currentname%   | 玩家当前的游戏 ID|
| %multilogin_onlineuuid%   | 玩家在线的 UUID|
| %multilogin_redirecteduuid%   | 玩家在游戏内的 UUID|
| %multilogin_whitelist%  | 玩家是否具有白名单|
| %multilogin_yggdrasilname%  | 玩家所在的 Yggdrasil 账户验证服务器的名字|
| %multilogin_yggdrasilpath% | 玩家所在的 Yggdrasil 账户验证服务器的路径|

# 进阶使用

## 重定向UUID的高级用法

等待编辑

# API

## 获取 API

等待编辑

# 相关链接
* [@authlib-injector](https://github.com/yushijinhun/authlib-injector)
* [@authlib-injector wiki](https://github.com/yushijinhun/authlib-injector/wiki)
* [@YggdrasilOfficialProxy](https://github.com/YggdrasilOfficialProxy/YggdrasilOfficialProxy)
* [@CustomSkinLoader](https://github.com/xfl03/MCCustomSkinLoader)
* [@统一通行证](https://login2.nide8.com:233)
* [MCBBS 发布帖](https://www.mcbbs.net/thread-1147850-1-1.html)
* [QQ Group](https://jq.qq.com/?_wv=1027&k=WrOTGIC7)