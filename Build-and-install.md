## 准备开发环境

使用 Apple 芯片 Mac，安装 Xcode 及 visionOS SDK。在 Xcode 的 **Settings → Components** 安装匹配的 visionOS Simulator 运行时。项目的最低部署目标为 visionOS 27.0，已验证工具链为 Xcode 27.2。以下命令从新的工作目录开始执行。

### 1. 检出源码并重建宿主

```sh
git clone https://github.com/obsidianplusplus/Minecraft-vsp.git
cd Minecraft-vsp
git clone --branch 1.0.3 --depth 1 https://github.com/rebelancap/vivecraft-visionos.git ../Minecraft-vsp-host
Tools/build-host.sh ../Minecraft-vsp-host
```

宿主脚本会核对上游提交 `ef7b9ff6e8b2af537c171dd7b4d7408b2fe83c07`，应用输入与会话补丁，并生成 `Vendor/GameHost.xcframework`。一个框架包含真机和 Apple 芯片模拟器两种构建。修改宿主补丁后重新执行最后一条命令。[宿主构建脚本](https://github.com/obsidianplusplus/Minecraft-vsp/blob/main/Tools/build-host.sh)

### 2. 先验证启动器

```sh
xcodebuild -project Minecraft-vsp.xcodeproj -scheme Minecraft \
  -configuration Debug -destination 'generic/platform=visionOS Simulator' build
```

该命令只构建应用。要启动它，在 Xcode 打开 `Minecraft-vsp.xcodeproj`，选择 **Minecraft** scheme 和具体的 Vision Pro 模拟器，按 **Run**。只准备宿主时，Debug 构建会提示缺少运行包；仍可进入启动器并浏览版本库。纯源码检出已验证可按上述步骤重建宿主并完成模拟器 Debug 构建。

### 3. 添加可玩的版本

在工程根目录导入与目标平台相同的 26.2 基础运行包。需要在头显上游玩 26.3 时，再导入 26.3 附加包。重新构建应用，使 Xcode 校验并嵌入新文件。Release 构建会检查基础运行包。[运行包来源与命令](https://github.com/obsidianplusplus/Minecraft-vsp/wiki/Runtime-packs)

### 4. 安装到 Vision Pro

1. 在 Xcode 登录具有开发签名权限的 Apple 账户，选择已配对、已解锁的 Vision Pro。
2. 在 **Minecraft → Signing & Capabilities** 选择自己的 **Team**。公共工程留空开发团队。如果默认 Bundle Identifier 已被占用，改成该团队可签名的唯一标识。需要在本机保留团队配置时，可使用工程预留的 `Config/LocalSigning.xcconfig`。
3. 默认的 `Config/Personal.entitlements` 申请 Increased Memory Limit。若团队和描述文件支持 Extended Virtual Addressing，可把 `GAME_MEMORY_ENTITLEMENTS` 改为 `Config/Game.entitlements`。
4. 按 **Run**。在「游玩」选择已嵌入版本，点击「开始离线试玩」。首个世界的创建流程见账户页面。[离线游玩](https://github.com/obsidianplusplus/Minecraft-vsp/wiki/Accounts-and-offline-play)
