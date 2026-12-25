---
title: Flutter 通过 GitHub Actions 打包 iOS 版本
date: 2026-04-01 17:22:00
updated: 2026-12-25 16:00:00
tags: [Flutter, iOS, GitHub Actions]
---

在没有 Mac 电脑的情况下，可以利用 GitHub Actions 提供的云端 macOS 构建机自动化打包 Flutter iOS 应用。

根据是否拥有付费 Apple 开发者账号（$99/年），分为两种方案：

| 方案 | 适用场景 | 成本 | 是否需要配置 Secrets | 签名有效期 |
| --- | --- | --- | --- | --- |
| **方案一：未签名 IPA + Sideloadly（推荐）** | 个人真机临时调试 / 测试 | **完全免费**（普通 Apple ID 即可） | ❌ 不需要 | 7 天（可一键续签） |
| **方案二：云端直接签名 IPA** | 团队分发 / 长期测试 / 有付费开发者账号 | $99/年 Apple 开发者账号 | ✅ 需要证书与描述文件 | 1 年 |

---

## 方案一：免费 Apple ID + Sideloadly（无需开发者账号，推荐个人测试）

核心思路：**GitHub Actions 云端只负责编译出未签名的 `.ipa`，下载到 Windows 后用免费工具 Sideloadly 配合普通 Apple ID 自动签名并装到 iPhone**。全程无需付费账号、无需配 GitHub Secrets、无需注册设备 UDID。

### 1. 创建 GitHub Actions Workflow

在项目根目录创建 `.github/workflows/build-ios-unsigned.yml`（如果项目含企业私有代码，仓库请务必设为 **Private**）：

```yaml
name: Build Unsigned iOS IPA

on:
  workflow_dispatch:
    inputs:
      app_env:
        description: '环境参数 (APP_ENV)'
        required: true
        default: 'pre'
        type: choice
        options:
          - pre
          - prod

jobs:
  build-ios:
    runs-on: macos-15
    timeout-minutes: 25

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Flutter
        uses: subosito/flutter-action@v2
        with:
          channel: 'stable'
          cache: true

      - name: Select latest Xcode
        run: |
          LATEST_XCODE=$(ls -d /Applications/Xcode_*.app 2>/dev/null | sort -V | tail -n 1 || true)
          if [ -n "$LATEST_XCODE" ]; then
            sudo xcode-select -s "$LATEST_XCODE/Contents/Developer"
          fi
          xcodebuild -version

      - name: Install Flutter dependencies
        run: flutter pub get

      - name: Build unsigned iOS Runner.app
        run: |
          flutter build ios --release --no-codesign \
            --dart-define=APP_ENV=${{ inputs.app_env }}

      - name: Package unsigned IPA
        run: |
          mkdir -p build/ipa_out/Payload
          cp -R build/ios/iphoneos/Runner.app build/ipa_out/Payload/Runner.app
          cd build/ipa_out
          zip -r -q "app_${{ inputs.app_env }}_unsigned.ipa" Payload
          ls -lh "app_${{ inputs.app_env }}_unsigned.ipa"

      - name: Upload unsigned IPA artifact
        uses: actions/upload-artifact@v4
        with:
          name: ios-${{ inputs.app_env }}-unsigned-ipa
          path: build/ipa_out/app_${{ inputs.app_env }}_unsigned.ipa
          retention-days: 14
```

> 提示：如果工程里为了兼容鸿蒙（HarmonyOS）在 `pubspec.yaml` 中写了 `dependency_overrides`（指向 gitcode 等三方源），可以在 `flutter pub get` 前增加一步脚本，在 CI 临时剔除 `dependency_overrides` 并置空鸿蒙插件注册文件，避免云端 iOS 构建拉取失败。

### 2. 触发构建并下载未签名 IPA

1. 打开 GitHub 仓库的 **Actions** 页面，选择 **Build Unsigned iOS IPA** → 点击 **Run workflow**。
2. 等待约 3~8 分钟构建完成，在页面底部的 **Artifacts** 中下载压缩包并解压，得到 `app_pre_unsigned.ipa`。

### 3. Windows 使用 Sideloadly 签名并安装到 iPhone

#### 准备工作

1. **苹果 USB 驱动**：如果电脑已安装 **爱思助手** 或 **iTunes（苹果官网传统安装包，非微软商店版）**，系统已经带有 `Apple Mobile Device Support` 驱动，无需重复安装；若未安装，装一个即可。
2. **安装 Sideloadly**：前往官网 https://sideloadly.io/ 下载 **Windows 64-bit** 版本安装。

#### 安装步骤

1. 用数据线将 iPhone 连接至 Windows，解锁手机并在弹窗中点击 **「信任」**。
2. 打开 **Sideloadly**：
   - **iDevice**：确认下拉框已识别到你的 iPhone；
   - **IPA**：将刚下载的 `*_unsigned.ipa` 拖入左侧 IPA 图标框；
   - **Apple account**：填写任意一个普通免费 Apple ID（邮箱或 `+86手机号`）。
     > **注意**：这里填写的 Apple ID **不需要和 iPhone 当前登录的 iCloud / App Store 账号一致**，拿小号签也完全可以，不影响手机原有账号。
   - *（可选）* 如果手机里已安装同包名的正式版、想共存测试，可展开 **Advanced Options** 修改 `Bundle ID`（如加 `.dev` 后缀）。
3. 点击 **Start**，按提示输入 Apple ID 密码和 6 位双重验证码，等待约 1 分钟显示 `Done.` 即安装成功。

### 4. iPhone 首次打开前授权（仅首次需要）

1. **信任开发者证书**：`设置 -> 通用 -> VPN与设备管理` → 找到刚才签名的 Apple ID → 点击 **「信任」**。
2. **开启开发者模式**（iOS 16+ 必开）：`设置 -> 隐私与安全性 -> 开发者模式` → 打开并按提示重启一次手机，重启后即可正常打开 App。

### 5. 方案一注意事项

- **有效期 7 天**：免费 Apple ID 签出的应用 7 天后过期，到期后重新在 Sideloadly 点一次 **Start** 覆盖重签即可，App 内本地数据不会丢失（Sideloadly 也支持同一 Wi-Fi 下自动续签）。
- **数量限制**：同一台 iPhone 通过免费账号最多同时安装 **3 个** 侧载 App。
- **常见构建坑**：如果遇到某些插件（如 `video_player_avfoundation` 新版）报 Swift 语法编译错误，通常是因为 `macos` Runner 默认 Xcode 版本偏低，使用上面 workflow 中的 `Select latest Xcode` 步骤切换最新 Xcode，或锁定兼容的插件版本即可解决。

---

## 方案二：付费 Apple 开发者账号（云端直接产出已签名 IPA）

如果你已有 **$99/年** 的 Apple 开发者账号，可以将证书与描述文件配置到 GitHub Secrets，让 Actions 直接产出已签名、可直接安装（或推送 TestFlight）的 `.ipa`。

### 一、获取开发者证书与描述文件

> 说明：除了使用下文介绍的第三方工具 `appuploader` 外，在 Windows 上也可以直接用 **OpenSSL** 生成私钥与 CSR，再通过浏览器登录 [Apple Developer](https://developer.apple.com) 官网签发 `.cer` 并合成 `.p12`（免费且无需把 Apple ID 密码输入第三方工具）。

#### 准备工作

- 拥有付费 Apple 开发者账号（$99/年）
- 下载 [appuploader](https://www.appuploader.net/) 工具（或使用 OpenSSL + Apple Developer 官网）

#### 生成 Bundle ID

打开 appuploader，创建 Bundle ID，需要与 Flutter 项目中的 `bundle identifier` 保持一致。

![image-20260401175159600](https://picgo.sinuw.com/image-20260401175159600.png)

#### 生成证书

在 appuploader 中创建开发证书或发布证书：

![image-20260401175212136](https://picgo.sinuw.com/image-20260401175212136.png)

#### 获取设备 UDID

创建描述文件前，需要添加测试设备的 UDID。可通过蒲公英分发平台的 UDID 工具获取：

https://www.pgyer.com/tools/udid

使用 iOS 设备访问该链接，按照提示安装描述文件后即可获取设备的 UDID。

![image-20260401175444352](https://picgo.sinuw.com/image-20260401175444352.png)

#### 创建描述文件

在 appuploader 中根据证书类型创建对应的描述文件（Provisioning Profile），添加测试设备。

![image-20260401175221588](https://picgo.sinuw.com/image-20260401175221588.png)

### 二、配置 GitHub Actions 自动签名

在项目根目录创建 `.github/workflows/ios-build.yml`：

```yaml
name: Build Signed iOS IPA

on:
  push:
    branches: [ main, master ]
  workflow_dispatch:

jobs:
  build-ios:
    runs-on: macos-15

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Flutter
        uses: subosito/flutter-action@v2
        with:
          channel: 'stable'
          cache: true

      - name: Install Dependencies
        run: flutter pub get

      - name: Install CocoaPods Dependencies
        working-directory: ios
        run: pod install

      - name: Install Apple Certificate & Provisioning Profile
        env:
          IOS_CERTIFICATE: ${{ secrets.IOS_CERTIFICATE }}
          IOS_CERTIFICATE_PASSWORD: ${{ secrets.IOS_CERTIFICATE_PASSWORD }}
          IOS_PROVISIONING_PROFILE: ${{ secrets.IOS_PROVISIONING_PROFILE }}
          KEYCHAIN_PASSWORD: ${{ secrets.KEYCHAIN_PASSWORD }}
        run: |
          # Create temporary keychain
          KEYCHAIN_PATH=$RUNNER_TEMP/app-signing.keychain-db
          security create-keychain -p "$KEYCHAIN_PASSWORD" $KEYCHAIN_PATH
          security set-keychain-settings -lut 21600 $KEYCHAIN_PATH
          security unlock-keychain -p "$KEYCHAIN_PASSWORD" $KEYCHAIN_PATH

          # Import certificate
          CERT_PATH=$RUNNER_TEMP/certificate.p12
          echo -n "$IOS_CERTIFICATE" | base64 --decode -o $CERT_PATH
          security import $CERT_PATH -P "$IOS_CERTIFICATE_PASSWORD" -A -t cert -f pkcs12 -k $KEYCHAIN_PATH
          security list-keychain -d user -s $KEYCHAIN_PATH

          # Install provisioning profile with UUID as filename
          PROFILE_DIR=~/Library/MobileDevice/Provisioning\ Profiles
          mkdir -p "$PROFILE_DIR"

          TEMP_PROFILE=$RUNNER_TEMP/profile.mobileprovision
          echo -n "$IOS_PROVISIONING_PROFILE" | base64 --decode > "$TEMP_PROFILE"

          # Extract UUID and install with correct filename
          PROFILE_UUID=$(security cms -D -i "$TEMP_PROFILE" | plutil -extract UUID raw -)
          mv "$TEMP_PROFILE" "$PROFILE_DIR/$PROFILE_UUID.mobileprovision"

          echo "Installed profile: $PROFILE_UUID.mobileprovision"

      - name: Build iOS
        run: flutter build ios --release --no-codesign

      - name: Sign and Package IPA
        run: |
          # Get signing identity (兼容 Apple Development / Apple Distribution)
          SIGNING_IDENTITY=$(security find-identity -v -p codesigning $RUNNER_TEMP/app-signing.keychain-db | grep -E "Apple Development|Apple Distribution|iPhone Distribution" | head -1 | awk -F'"' '{print $2}')
          echo "Signing identity: $SIGNING_IDENTITY"

          # Get provisioning profile
          PROFILE_PATH=$(ls ~/Library/MobileDevice/Provisioning\ Profiles/*.mobileprovision | head -1)
          echo "Using profile: $PROFILE_PATH"

          # Extract entitlements from provisioning profile
          ENTITLEMENTS_PATH="$RUNNER_TEMP/app.entitlements"
          PROFILE_PLIST="$RUNNER_TEMP/profile.plist"

          security cms -D -i "$PROFILE_PATH" > "$PROFILE_PLIST"
          plutil -extract Entitlements xml1 -o "$ENTITLEMENTS_PATH" "$PROFILE_PLIST"

          # Embed profile into app
          APP_PATH="build/ios/iphoneos/Runner.app"
          cp "$PROFILE_PATH" "$APP_PATH/embedded.mobileprovision"

          # Sign frameworks
          for framework in "$APP_PATH/Frameworks"/*; do
            if [ -d "$framework" ]; then
              codesign --force --deep --sign "$SIGNING_IDENTITY" --timestamp=none "$framework"
            fi
          done

          # Sign app with extracted entitlements
          codesign --force --deep --sign "$SIGNING_IDENTITY" --entitlements "$ENTITLEMENTS_PATH" --timestamp=none "$APP_PATH"
          codesign -dvv "$APP_PATH"

          # Create IPA
          mkdir -p Payload
          cp -r "$APP_PATH" Payload/
          zip -r build/ios_build.ipa Payload

      - name: Upload IPA Artifact
        uses: actions/upload-artifact@v4
        with:
          name: ios-release
          path: build/ios_build.ipa
          retention-days: 30

      - name: Clean up Keychain
        if: ${{ always() }}
        run: security delete-keychain $RUNNER_TEMP/app-signing.keychain-db || true
```

#### 配置 GitHub Secrets

在仓库的 `Settings -> Secrets and variables -> Actions` 中添加：

- `IOS_CERTIFICATE`：证书文件（`.p12`）的 base64 编码
- `IOS_CERTIFICATE_PASSWORD`：证书密码
- `IOS_PROVISIONING_PROFILE`：描述文件（`.mobileprovision`）的 base64 编码
- `KEYCHAIN_PASSWORD`：临时钥匙串密码（可自定义）

将证书转换为 base64：

**macOS/Linux:**

```bash
base64 -i your_certificate.p12 | pbcopy
base64 -i your_profile.mobileprovision | pbcopy
```

**Windows PowerShell:**

```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("证书.p12"))
[Convert]::ToBase64String([IO.File]::ReadAllBytes("描述文件.mobileprovision"))
```

### 三、安装已签名的 IPA

- **方法一（爱思助手）**：连接 iPhone → 打开爱思助手 → 「应用游戏」→「导入安装」→ 选择下载好的 `.ipa`。
- **方法二（appuploader）**：将下载好的 `.ipa` 上传至 appuploader 直接安装到已连接的 iOS 设备。

### 四、方案二注意事项

- **证书有效期**：付费开发者证书有效期为 **1 年**，到期后需重新生成证书与描述文件并更新 GitHub Secrets。
- **设备限制**：单个 Apple 开发者账号最多可注册 **100 台**测试设备（含 iPhone、iPad、iPod touch）。
- **私有仓库额度**：GitHub Free 账号的私有仓库每月有 2000 分钟免费 Actions 额度，但 `macos` 构建机按 **10 倍**计费（约合 200 分钟/月），一般个人或小团队按需触发打包完全够用。
