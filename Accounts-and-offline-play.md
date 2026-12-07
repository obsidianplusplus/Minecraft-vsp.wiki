## 第一次离线游玩

1. 使用已嵌入运行包的应用，打开「游玩」并选择版本。
2. 保持默认离线模式，点击「开始离线试玩」。在 Java 标题菜单选择 **Play Demo World**，再在试玩说明页选择 **Continue Playing**。
3. 通过游戏内的 **Save and Quit** 保存退出。下次点击启动器的「继续离线试玩」，即可回到该版本的世界。试玩时间与玩法沿用原版规则。

稳定的本机玩家身份与试玩存档保存在同一设备上。试玩世界的创建和续玩均可在没有 Microsoft 会话时完成。

## 已验证玩家的离线单人游戏

在同一设备上通过此启动器验证过 Java 版授权的玩家，可选择离线模式并使用原玩家 UUID 继续完整单人存档。进入离线模式时读取本机保存的玩家资料。试玩身份和已验证身份各自拥有存档目录，版本号也参与存档隔离。[存档位置与备份](https://github.com/obsidianplusplus/Minecraft-vsp/wiki/Controllers-and-worlds)

## 为构建启用在线登录

工程将 `MICROSOFT_CLIENT_ID` 留空。需要向玩家提供在线功能的构建者，使用其应用获准访问 Minecraft 游戏服务的**公共客户端 ID**。

1. 在 Microsoft Entra 应用注册中启用个人 Microsoft 账户，登记回调 URI `mcvspauth://oauth/callback`。如需备用设备代码登录，同时启用相应的公共客户端流程。
2. 将 Application (client) ID 填入构建设置 `MICROSOFT_CLIENT_ID`，或在应用的「账户」页保存。公共客户端使用授权码和 PKCE，不需要设置客户端密钥。
3. 玩家从「账户」打开 Microsoft 网页完成授权。启动器核对回调，再通过 Xbox Live、XSTS 与 Minecraft Services 获取玩家档案并验证 Java 版授权。刷新凭据保存在系统钥匙串。
4. 选择 Microsoft 在线模式后，可在「游玩」里选择「加入服务器」并填写 Java 服务器地址。在线登录和服务器连接需要网络。

退出此设备上的账户会移除凭据和已验证的离线身份。相同玩家 UUID 下的世界保留，重新验证该档案后可以继续。在线流程已使用固定服务响应验证；端到端的真实账户和服务器仍需使用有效注册及已授权的玩家账户复验。[Microsoft 授权码和 PKCE](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-auth-code-flow) · [Microsoft 设备授权](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-device-code) · [Minecraft 游戏服务应用审核](https://aka.ms/mce-reviewappid)
