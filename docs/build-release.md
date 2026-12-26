# 构建、测试与发布

## 本地环境

- 使用仓库的 Gradle Wrapper。Gradle daemon 使用 Java 25，应用的 Java 源码和字节码兼容级别为 21。CI 的启动 JDK 配置为 Temurin 21。Android 模块使用 AGP 内置的 Kotlin 支持。版本见 [daemon JVM 配置](../gradle/gradle-daemon-jvm.properties) 和 [Gradle Wrapper 配置](../gradle/wrapper/gradle-wrapper.properties)。终端构建前让 `JAVA_HOME` 指向 Java 25，例如 `export JAVA_HOME="/Applications/Android Studio.app/Contents/jbr/Contents/Home"`。
- 安装 Android SDK `platforms;android-37.2`、Build-Tools 36.0.0、NDK `28.2.13676358` 和 CMake 3.22.1。通过 `local.properties` 的 `sdk.dir` 或环境变量 `ANDROID_HOME` 指定 SDK。
- 当前 APK 仅含 `arm64-v8a`，`minSdk` 为 33，`targetSdk` 为 36，`compileSdk` 为 37.2。应用版本和 ABI 由 [app/build.gradle.kts](../app/build.gradle.kts) 定义。

## Debug 与测试

在仓库根目录执行，无需配置 Release 签名即可直接构建 Debug 包和运行单元测试：

```bash
./gradlew :app:assembleDebug
./gradlew :app:testDebugUnitTest
```

Debug APK 位于 `app/build/outputs/apk/debug/app-debug.apk`，包名为 `com.xiaojiwei.fbng.debug`，应用名为 `FBNGDebug`，使用 Android 默认调试证书签名，可以与正式版（`com.xiaojiwei.fbng` / `FBNG`）在同一台设备上共存且数据目录相互隔离。Debug 与 Release 打包后都会检查原生库的 ELF 和 APK 16 KB 对齐。核心来源和校验见[固定的 FBNeo 核心与资源](fbneo-core.md)。

Debug 包不会在启动时自动检查 GitHub Releases 更新；端内更新仅用于正式版包名与发布证书。

[测试源码](../app/src/test/java/com/xiaojiwei/fbng/)使用 JUnit、Robolectric 和 Compose 测试库，覆盖 DAT、归档识别、目录扫描、核心加载路径、游戏库检索、存档、更新元数据、焦点、布局和对比度。

## 准备 Release 签名材料

仅构建 Release 包需要签名材料，签名文件严格存放在仓库目录之外，不进入 Git 历史。Gradle 按以下顺序读取签名配置：

1. 环境变量（CI 优先）：`FBNG_RELEASE_STORE_FILE`、`FBNG_RELEASE_STORE_PASSWORD`、`FBNG_RELEASE_KEY_ALIAS`、`FBNG_RELEASE_KEY_PASSWORD`。
2. 本机独立配置（本地开发默认）：`~/.android/keystores/fbng/signing.properties`。

本地准备步骤：

1. 将 FBNG 独立的 PKCS#12 发布密钥库放到 `~/.android/keystores/fbng/release.p12`，目录权限设为 `700`，文件权限设为 `600`。
2. 在同目录创建 `~/.android/keystores/fbng/signing.properties`（权限设为 `600`），`storeFile` 可省略，默认读取同目录下的 `release.p12`：

   ```properties
   storePassword=<store password>
   keyAlias=fbng
   keyPassword=<key password>
   ```

缺少签名材料时，执行 `:app:assembleRelease` 会在打包前直接报错，不会产出未签名 APK。

## 本地构建签名 Release APK

按「本地环境」准备 JDK 和 SDK，按「准备 Release 签名材料」配置本机密钥，然后在仓库根目录构建并验签。若 SDK 装在其他位置，按实际路径设置 `ANDROID_HOME`。产物为 `app/build/outputs/apk/release/app-release.apk`。

```bash
(
  set -e
  ./gradlew :app:assembleRelease --no-daemon --no-configuration-cache

  tools="${ANDROID_HOME:-$HOME/Library/Android/sdk}/build-tools/36.0.0"
  apk="app/build/outputs/apk/release/app-release.apk"
  "$tools/apksigner" verify --min-sdk-version 21 --verbose "$apk"
  "$tools/apksigner" verify --min-sdk-version 24 --verbose "$apk"
  "$tools/apksigner" verify --min-sdk-version 33 --verbose --print-certs "$apk"
  "$tools/zipalign" -c -P 16 4 "$apk"
)
```

分别确认 API 21、24、33 的输出中 v1、v2、v3 签名为 `true`，证书 SHA-256 与发布证书一致，且 16 KB 对齐检查通过。保留 v1 签名是为了给 ColorOS 侧载提供其检查的 `META-INF` 签名条目。

如果本机仅因 Release Lint 依赖未缓存且无法连接 Google Maven 而构建失败，可以临时在上述 Gradle 命令中加 `--offline -x :app:lintVitalRelease`，并执行同样的验签和对齐检查。

## GitHub Actions 与应用更新

[Assemble release APK](../.github/workflows/android-release.yml) 在向 `main` 推送、针对 `main` 的 PR 和手动触发时执行 `:app:testDebugUnitTest :app:assembleRelease`。Actions 从以下仓库 Secrets 取得签名材料，临时解码密钥库到 `RUNNER_TEMP` 供 Gradle 使用，任务结束后删除临时文件。

- `FBNG_RELEASE_KEYSTORE_BASE64` 存放 FBNG 独立 PKCS#12 二进制文件的 Base64。
- `FBNG_RELEASE_STORE_PASSWORD`、`FBNG_RELEASE_KEY_ALIAS`、`FBNG_RELEASE_KEY_PASSWORD` 对应本地签名设置。

Gradle 依赖缓存按工具链和依赖配置复用。依赖解析失败时刷新依赖元数据后重试一次。

工作流验证 v1、v2、v3 签名和 APK 的 16 KB 对齐。成功后上传 `FBNG-<versionName>` artifact，保留 14 天。PR 到此结束。向 `main` 推送时，仅在 `versionName` 或 `versionCode` 变化后发布，手动运行也可发布。Release 标题为 `FBNG <versionName>`，tag 为 `v<versionName>`，附件为 `FBNG-<versionName>.apk`。0.x 版本标记为 prerelease。

PR 产物对应分支提交。发布任务按 Git ref 排队，避免后续同版本提交取消先前的版本更新构建。

正式版启动时会自动匿名检查 GitHub Releases，也可通过「设置 → 关于 → 应用更新」手动检查、下载和安装。发布新版时递增 `versionCode` 并沿用同一张 Release 证书。发布说明中的 `版本 <versionName>（versionCode <versionCode>）` 与 tag、附件名和附件摘要共同供应用识别更新。应用核对下载文件的大小和 SHA-256，安装前再核对包名、版本和签名。首次安装更新按系统提示授权 FBNG 安装未知应用，系统要求确认时会打开安装界面。
