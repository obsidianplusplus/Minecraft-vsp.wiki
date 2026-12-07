## 版本支持

| 游戏内容 | Vision Pro 真机 | Apple 芯片模拟器 |
| --- | --- | --- |
| Java 26.2 | 基础包 `RuntimePacks/xros`。可从源码生成，或从已支持的本地 1.0.2 发行归档导入 | 基础包 `RuntimePacks/xrsimulator`。使用 26.2 源码流程生成 |
| Java 26.3 | 附加包 `RuntimePacks/xros-26.3`。先准备 26.2 真机基础包，再导入已支持的本地 1.0.3 归档 | 当前工程提供的模拟器游玩流程为 26.2 |
| Mojang 清单中的其他 Java 版本 | 可下载或校验客户端。可启动版本以「游玩」页列出的本机镜像为准 | 同左 |

每个运行包包含为目标平台预先编译的原生游戏镜像、图形和音频库，以及版本对应的游戏资源。Xcode 打包时复核文件清单和目标平台并签名。导入成功后应重新构建应用。[打包器源码](https://github.com/obsidianplusplus/Minecraft-vsp/blob/main/Tools/runtime_pack.py)

## 从源码生成 26.2

准备 JDK 25、Python 3.9 或更新版本、Xcode 27 的 visionOS 及模拟器工具链。保持 Mac 图形桌面已登录，首次采集会打开一次桌面试玩窗口。选择无空格且空间足够的构建路径，留出依赖、编译中间文件、Xcode 构建及系统交换空间。以下命令均从仓库根目录执行。

```sh
BUILD_DIR="$PWD/../Minecraft-vsp-build26"
Tools/Build26.2/build.sh "$BUILD_DIR"
Tools/import-runtime.sh "$BUILD_DIR/avp-craft" xrsimulator
Tools/import-runtime.sh "$BUILD_DIR/avp-craft" xros
```

只开发其中一个平台时，执行该平台对应的导入命令即可。`VIVECRAFT_JDK` 可以指向已有 JDK 的 `Contents/Home`。上游提交、JAR 和下载归档的摘要、缓存复用与失败恢复方法见源码构建说明。[26.2 的完整构建说明](https://github.com/obsidianplusplus/Minecraft-vsp/blob/main/Docs/Build26.2.md)

## 从本地发行归档导入真机包

已有匹配的上游原始设备归档时，将路径换成实际文件位置。第一条准备基础包，第二条增加 26.3。

```sh
Tools/import-runtime.sh --release "/path/to/vivecraft-visionos-1.0.2.ipa"
Tools/import-runtime.sh --release "/path/to/vivecraft-visionos-1.0.3.ipa"
```

导入器按归档 SHA-256 识别版本，并在生成本地清单前检查原生库、资产索引和启动参数。重新打包、重新签名或内容不完整的归档会被拒绝。保留脚本输出中的第一条错误，便于区分归档摘要错误和运行库缺失。[导入脚本](https://github.com/obsidianplusplus/Minecraft-vsp/blob/main/Tools/import-runtime.sh)

## 在头显上管理客户端

在「版本库」按正式版、快照或历史版本浏览，打开详情可以下载、校验、修复或移除客户端。相同版本已有本机运行包时，启动器会校验下载文件并准备游戏使用的副本。首次离线进入已随包准备的版本可以直接使用本地资源。切换已载入的引擎版本前，在游戏中保存退出，再完全关闭并重开启动器。
