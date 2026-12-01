# Android 项目因 SDK 或 Gradle 插件版本过低而编译失败怎么办

Android Studio 新建项目或更新依赖后，如果构建停在 `checkDebugAarMetadata`，并提示 `issues were found when checking AAR metadata`，先展开 **Build** 窗口里的完整错误。AAR 是 Android 库的打包格式。这里检查的是各个库声明的最低构建要求，同一个库可能因编译 SDK 和插件版本各产生一条提示。

先记录报错中的模块名、依赖名、当前版本和最低要求。如果错误出现在一次依赖更新之后，优先按第一节恢复兼容版本。如果项目需要使用新版库提供的 API，按第二节升级编译 SDK 和 Android Gradle 插件（AGP）。如果报错中的库没有直接写在构建脚本里，按第三节查找引入它的依赖。

## 一、保留当前编译环境，调整依赖版本

已有项目可以从版本控制中找到上次成功构建时的依赖版本。新项目可根据库的发布说明选择与当前工具链兼容的版本，然后重新构建验证。

1. 在 Android Studio 左侧展开 **Gradle Scripts**。如果项目有 `gradle/libs.versions.toml`，在 `[libraries]` 中按报错里的库名找到 `version.ref`，再到 `[versions]` 修改对应的值。如果版本直接写在模块的 `build.gradle.kts` 或 `build.gradle` 中，就修改对应的依赖声明。
2. 下面是一组已通过构建的 **SDK 34 示例**，适用环境为 AGP 8.7.3、Gradle Wrapper 8.9、Kotlin 2.0.0 和 Compose BOM 2024.04.01。按项目实际使用的库调整对应版本即可。前三项供应用使用，后两项供仪器测试使用。

   ```toml
   coreKtx = "1.13.1"
   lifecycleRuntimeKtx = "2.8.7"
   activityCompose = "1.9.3"
   junitVersion = "1.2.1"
   espressoCore = "3.6.1"
   ```

   版本键名由各项目自行定义。例如，这里的 `junitVersion` 对应仪器测试依赖 `androidx.test.ext:junit`。修改前可通过 `[libraries]` 确认它指向的库，以免改到本地单元测试使用的 `junit:junit`。

3. 保存后点 **Sync Now**，或选择 **File → Sync Project with Gradle Files**。
4. 打开 Android Studio 底部的 **Terminal**，在含有 `gradlew.bat` 的项目根目录用 PowerShell 执行：

   ```powershell
   .\gradlew.bat :app:assembleDebug :app:assembleDebugAndroidTest
   ```

   示例中的 `:app` 和 `Debug` 分别是模块路径和构建变体，请按报错中的实际名称替换。仅验证应用时可只运行 `:app:assembleDebug`。在 macOS 或 Linux 下将 `.\gradlew.bat` 改为 `./gradlew`。看到 **BUILD SUCCESSFUL** 即表示所选构建任务通过。

## 二、需要新版依赖时，按最高要求升级

在完整日志中搜索下表中的英文片段。分别找出所有依赖要求的最高 SDK 和最高 AGP，各自与当前项目比较。

| 日志中的文字 | 含义 | 对应配置 |
| --- | --- | --- |
| `requires ... to compile against version` | 这个库要求的最低编译 SDK | 报错模块的构建脚本中声明或引用的 `compileSdk` |
| `requires Android Gradle plugin` | 这个库要求的最低 AGP | 版本目录或项目构建脚本中 Android 插件的版本声明 |
| `currently compiled against`、`currently uses Android Gradle plugin` | 当前参与构建的模块和实际版本 | 用于确认应调整哪个模块、差几个版本 |

例如，一个库要求 SDK 36，另一个要求 SDK 37，保留两个库时就要按 SDK 37 选择工具链。即使库只声明 AGP 至少为 9.1.0，Android 官方支持 API 37 的最低 AGP 也是 **9.1.1**，该插件要求 Gradle **9.3.1** 和 JDK **17 或更高**。处理其他 API 级别时，可在同一张兼容表里查对应版本。[Android 工具兼容表](https://developer.android.com/build/releases/about-agp) · [AGP 9.1.1 兼容说明](https://developer.android.com/build/releases/agp-9-1-0-release-notes)

1. 根据官方兼容表确认 Android Studio 支持所选 AGP。需要升级插件时，可通过 **Tools → AGP Upgrade Assistant** 处理插件和构建脚本迁移。使用 Kotlin 的项目跨到 AGP 9 时，还需检查内置 Kotlin 的迁移要求。[内置 Kotlin 迁移指南](https://developer.android.com/build/migrate-to-built-in-kotlin)
2. 在 **Tools → SDK Manager → SDK Platforms** 安装所需 Android SDK Platform。把应用模块的 `compileSdk` 设为对应 API，并核对 `gradle/wrapper/gradle-wrapper.properties` 的 `distributionUrl` 是否与所选 AGP 配套。单纯处理这类编译要求时，可以保留原来的 `minSdk` 和 `targetSdk`。
3. 同步项目，重新运行原先失败的构建任务，再按第一节的命令验证需要交付的 APK。

## 三、已经改了版本，日志仍指向新版库

有些库由其他依赖间接引入。若修改了直接依赖，日志却仍显示旧报错里的版本，在项目根目录用 Gradle 查明哪个依赖引入了它：

```powershell
.\gradlew.bat :app:dependencyInsight --configuration debugRuntimeClasspath --dependency androidx.core:core
```

把末尾的 `androidx.core:core` 换成报错中的库名。查看输出里的最终选中版本和依赖路径，再调整引入它的上层依赖。如果失败任务是 `checkDebugAndroidTestAarMetadata`，将配置名改为 `debugAndroidTestRuntimeClasspath`，检查仪器测试使用的依赖。
