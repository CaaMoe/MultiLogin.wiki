# 介绍

## 前言

# 快速上手

MultiLogin 不需要更改 `JVM` 启动参数，也没有必须安装的前置依赖，
在**联网**的环境下将合适的版本拖动至 `plugins` 文件夹下即可使用。
初次使用将会花费一些时间来下载缺失的文件。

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