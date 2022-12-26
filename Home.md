# 介绍

此 `猫踢螺钉` 是一款服务端插件，功能是让您的服务器能够支持正版与多种外置登录共存，用来连通两个或多个外置认证服务器下的玩家，让他们能在一起玩。

# 快速上手

MultiLogin 不需要更改 `JVM` 启动参数，也没有必须安装的前置插件依赖， 在**联网**的环境下将合适的版本拖动至 `plugins` 文件夹下即可使用。 初次使用将会花费一些时间来下载缺失的依赖文件。

##  Yggdrasil 服务端配置例子

### 配置 Minecraft 原版验证服务器
    hasJoined:
      official:{}

### 配置 Blessing Skin 类型验证服务器
    hasJoined:
      blessingSkin:
        # 假设当前 Blessing Skin 的 Yggdrasil api 地址为 {url}
        apiRoot: {url}

### 或是自定义验证服务器
    hasJoined:
      custom:
        url: ""
          method: 'GET'
          ipContent: ""
          postContent: ""
			
# 指令和权限

| 指令																							| 权限											| 说明								|
| -																								| -												| -									|
|																								|command.multilogin.tab.complete				|指令补全时所需的权限				|
|/multilogin reload																				|command.multilogin.reload						|重载插件配置和语言文件				|
|/multilogin eraseUsername &lt;username&gt;														|command.multilogin.eraseusername				|清除用户名占用						|
|/multilogin list																				|command.multilogin.list						|返回带验证方式的在线玩家列表		|
|/multilogin confirm																			|command.multilogin.confirm						|确认当前风险操作					|
|/multilogin search login byName &lt;username&gt;												|command.multilogin.search.login.byname			|以用户名查询所有可能的登录方式		|
|/multilogin search login byInGameUUID &lt;inGameUUID&gt;										|command.multilogin.search.login.byingameuuid	|以游戏内uuid查询所有可能的登录方式	|
|/multilogin search inGameUUID byName &lt;username&gt;											|command.multilogin.search.ingameuuid.byname	|以用户名查询游戏内uuid				|
|/multilogin search inGameUUID byProfile &lt;yggdrasilId&gt; &lt;onlineUUID&gt;					|command.multilogin.search.ingameuuid.byprofile	|以在线档案查询游戏内uuid			|
|/multilogin search current &lt;username&gt;													|command.multilogin.search.current				|以用户名查询在线玩家的登录方式		|
|/multilogin user merge byName &lt;yggdrasilId&gt; &lt;onlineUUID&gt; &lt;username&gt;			|command.multilogin.merge.byname				|通过用户名来合并指定游戏档案		|
|/multilogin user merge byInGameUUID &lt;yggdrasilId&gt; &lt;onlineUUID&gt; &lt;inGameUUID&gt;	|command.multilogin.merge.byingameuuid			|通过游戏内uuid来合并指定游戏档案	|
|/multilogin user mergeMe byName &lt;username&gt;												|command.multilogin.mergeme.byname				|通过用户名来合并当前游戏档案		|
|/multilogin user mergeMe byInGameUUID &lt;inGameUUID&gt;										|command.multilogin.mergeme.byingameuuid		|通过游戏内uuid来合并当前游戏档案	|
|/multilogin user remove profile &lt;yggdrasilId&gt; &lt;onlineUUID&gt;								|command.multilogin.remove.profile				|移除一份在线游戏档案				|
|/multilogin whitelist add &lt;username&gt;														|command.multilogin.whitelist.add				|缓冲白名单添加						|
|/multilogin whitelist remove &lt;username&gt;													|command.multilogin.whitelist.remove			|缓冲白名单移除						|
|/multilogin whitelist permanent add &lt;yggdrasilId&gt; &lt;onlineUUID&gt;						|command.multilogin.whitelist.permanent.add		|指定白名单添加						|
|/multilogin whitelist permanent remove &lt;yggdrasilId&gt; &lt;onlineUUID&gt;							|command.multilogin.permanent.remove			|指定白名单移除						|

# 相关链接

* [Authentication wiki](https://wiki.vg/Authentication)
* [@authlib-injector](https://github.com/yushijinhun/authlib-injector)
* [@authlib-injector wiki](https://github.com/yushijinhun/authlib-injector/wiki)
* [@YggdrasilOfficialProxy](https://github.com/YggdrasilOfficialProxy/YggdrasilOfficialProxy)
* [@CustomSkinLoader](https://github.com/xfl03/MCCustomSkinLoader)
* [MCBBS 发布帖](https://www.mcbbs.net/thread-1147850-1-1.html)
* [QQ Group](https://jq.qq.com/?_wv=1027&k=WrOTGIC7)