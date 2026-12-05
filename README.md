# iPhone 安装 SideStore 与 LiveContainer

> 本文记录一套基于 macOS/Windows 电脑、`iloader`、`idevice_pair`、SideStore 和 LiveContainer 的安装流程。
>
> 适用对象：希望在 iPhone 上使用 SideStore 安装和刷新 IPA，并通过 LiveContainer 在较少的签名 App 槽位下运行多个应用的用户。

## 一、准备工作

### 1. 设备和网络

- 一台 iPhone，建议使用较新的 iOS 版本，并确保设备已设置锁屏密码。
- 一台 Mac 或 Windows 电脑，用于首次安装和生成配对文件。
- 一根可靠的 USB 数据线。
- iPhone 与电脑连接期间保持解锁，并在系统询问时选择“信任”。
- iPhone 和电脑连接到同一个 Wi-Fi 网络。
- 一个可用的 Apple ID。免费 Apple ID 也可以使用，但会受到开发者证书有效期、App ID 和设备数量等限制。

### 2. 下载工具

从 GitHub Releases 下载与你的电脑系统和架构匹配的最新版本：

- [iLoader](https://github.com/ProStore-iOS/iLoader/releases)：用于登录 Apple ID、识别设备和安装 SideStore/LiveContainer。
- [idevice_pair](https://github.com/jkcoxson/idevice_pair/releases)：用于生成或导出 iPhone 的配对文件。
- [LiveContainer Releases](https://github.com/LiveContainer/LiveContainer/releases)：备用下载入口；本文使用 iLoader 中的 **LiveContainer + SideStore Nightly（每夜构建版）**。

> **版本提示**
>
> iOS、SideStore 和配对协议会随版本变化。若 iOS 17.4 及以上版本无法使用旧的 Lockdown 配对文件，应使用 `idevice_pair` 或 iLoader 生成的 Remote Pairing（远程配对）文件。

## 二、使用 iLoader 安装 LiveContainer + SideStore

### 1. 连接设备

1. 使用 USB 线连接 iPhone 和电脑。
2. 解锁 iPhone。
3. 如果出现“信任此电脑”，点击“信任”并输入锁屏密码。
4. 启动 `iloader`。

### 2. 登录 Apple ID

1. 在 iLoader 中输入 Apple ID 和密码。
2. 根据提示完成双重认证。
3. 选择已连接的 iPhone。

> Apple ID 不一定要和 iPhone 当前登录的 iCloud 账号相同，但账号和密码必须正确，并且要能够完成 Apple 的验证流程。

### 3. 安装每夜构建版

在 iLoader 的安装选项中选择：

```text
LiveContainer + SideStore (Nightly)
```

等待签名和安装完成。安装完成后先不要急着登录 SideStore，继续完成配对文件和系统设置。

## 三、使用 idevice_pair 生成配对文件

1. 保持 iPhone 通过 USB 连接电脑，并保持设备解锁。
2. 启动 `idevice_pair`。
3. 选择当前连接的 iPhone。
4. 根据工具界面选择远程配对（Remote Pairing）或创建配对文件。
5. 将生成的配对文件保存到电脑上，文件名可保持工具默认名称，例如：

```text
ALTPairingFile.mobiledevicepairing
```

6. 将配对文件传输到 iPhone。对于 LiveContainer + SideStore，建议将文件放在：

```text
文件 App
└── 我的 iPhone
    └── LiveContainer
        └── SideStore
            └── Documents
                └── ALTPairingFile.mobiledevicepairing
```

如果 SideStore 后续弹出文件选择器，也可以在弹窗中手动选择这个文件。

> **配对文件说明**
>
> 配对文件包含设备配对信息，不要公开上传或发给他人。更新、抹除或重置 iPhone 后，配对文件可能失效，需要重新生成并替换。

## 四、在 iPhone 上启用开发者模式并信任应用

### 1. 启用开发者模式

1. 打开“设置”。
2. 进入“隐私与安全性”。
3. 滚动到页面底部，打开“开发者模式”。
4. 按提示确认并重启 iPhone。
5. 重启后解锁设备，确认开发者模式已启用。

### 2. 信任开发者

1. 打开“设置” → “通用” → “VPN 与设备管理”。
2. 在“开发者 App”下找到对应的 Apple ID。
3. 点击该开发者账号。
4. 点击“信任”并确认。

如果系统显示“允许与重新启动”，按提示操作，然后再次解锁设备。

## 五、安装并连接 LocalDevVPN

1. 使用美区 Apple ID 在 App Store 搜索并安装 `LocalDevVPN`。
2. 打开 LocalDevVPN。
3. 点击连接。
4. 第一次连接时，如果系统询问是否允许添加 VPN 配置，点击“允许”并输入锁屏密码。
5. 确认 LocalDevVPN 处于连接状态。

> SideStore 需要通过本地 VPN 访问设备上的系统服务。SideStore 登录、刷新或健康检查失败时，应先确认 Wi-Fi 和 LocalDevVPN 都处于可用状态。

## 六、首次配置 SideStore

打开 iPhone 上的 SideStore。第一次配置时先不要登录 Apple ID，先设置配对文件和 Anisette 参数。

### 1. 选择配对文件

1. 如果 SideStore 自动弹出配对文件选择页面，选择第二步生成的配对文件。
2. 如果没有弹窗，进入 SideStore 的设置，找到配对文件管理功能。
3. 选择或导入：

```text
LiveContainer/SideStore/Documents/ALTPairingFile.mobiledevicepairing
```

4. 确认配对文件状态正常。

### 2. 配置 User Customizations

进入：

```text
SideStore Settings
└── User Customizations
```

按下面设置：

- 关闭 **On-device Anisette**。
- 打开 **Anisette Client Configuration**。
- 按下表填写参数。

#### Client Info

```text
<MacBookPro13,3> <Mac OS X;27.2;26B118> <com.apple.AuthKit/1 (com.apple.akd/1.0)>
```

#### User Agent

```text
akd/1.0 CFNetwork/811.5.4 Darwin/16.7.0
```

5. 滚动到页面下方。
6. 点击 **Save Overrides**。

> `Client Info` 中的 macOS 版本和构建号属于易变参数。如果后续 SideStore 官方文档、服务器同步结果或错误提示要求使用其他值，应以最新值为准，不要机械沿用旧参数。

### 3. 选择 Anisette Server 并同步远程配置

1. 回到 SideStore 设置。
2. 找到 **Anisette Server**。
3. 选择：

```text
SideStore (new)
```

4. 再次进入：

```text
User Customizations
└── Anisette Client Configuration
```

5. 找到页面下方的 **Remote Server Sync**。
6. 点击 **Fetch**，等待远程配置获取完成。
7. 确认页面中已经出现同步到的信息。
8. 点击 **Save Overrides**。

如果 Fetch 后自动更新了 User Agent 或 Client Info，优先保留服务器获取到的值；如果登录仍然失败，再按照本文给出的参数重新检查。

## 七、登录 Apple ID

1. 返回 SideStore 主设置页面。
2. 输入用于 iLoader 签名的 Apple ID。
3. 完成登录和双重认证。
4. 如果 SideStore 要求重新签名或刷新，按提示确认。
5. 进入“我的 App”或类似页面，确认 SideStore 状态正常。

建议首次登录后点击一次 **Refresh All**，确认证书和配对文件都能正常工作。

## 八、在 LiveContainer 中导入 SideStore 证书

1. 退出 SideStore，回到 LiveContainer。
2. 打开 LiveContainer 的设置。
3. 选择从 SideStore 安装或导入证书的选项，例如：

```text
Import Certificate from SideStore
```

4. 按提示确认导入。
5. 如果按钮变为 **Remove Certificate**，说明证书已经导入成功。
6. 返回 LiveContainer，尝试启动一个应用，确认安装和运行正常。

至此，LiveContainer 可以复用 SideStore 的签名证书，SideStore 可以负责刷新证书，后续可在 LiveContainer 中安装或管理应用。

## 九、完整流程速记

```text
下载 iLoader + idevice_pair
        ↓
iLoader 登录 Apple ID、连接 iPhone
        ↓
安装 LiveContainer + SideStore Nightly
        ↓
idevice_pair 生成并保存配对文件
        ↓
开启 iPhone 开发者模式并信任开发者
        ↓
安装并连接 LocalDevVPN
        ↓
SideStore 导入配对文件
        ↓
关闭 On-device Anisette
        ↓
配置 Anisette Client Configuration
        ↓
选择 Anisette Server：SideStore (new)
        ↓
Remote Server Sync → Fetch → Save Overrides
        ↓
登录 Apple ID
        ↓
LiveContainer 导入 SideStore 证书
```

## 十、常见问题排查

### SideStore 找不到配对文件

- 确认文件扩展名仍然是 `.mobiledevicepairing`，没有被系统改成 `.txt`。
- 确认文件位于 LiveContainer 的 SideStore Documents 目录。
- 在 SideStore 的配对文件管理中重置旧文件后，重新导入。
- iOS 17.4 及以上优先使用 Remote Pairing 文件，不要使用过时的 Lockdown 文件。

### 无法登录 Apple ID、出现 Anisette 或 503 错误

- 确认 iPhone 已连接 Wi-Fi，而不是只使用蜂窝网络。
- 确认 LocalDevVPN 已连接。
- 确认 **On-device Anisette** 已关闭。
- 确认 Anisette Server 选择的是 `SideStore (new)`。
- 重新执行 **Remote Server Sync → Fetch → Save Overrides**。
- 强制退出 SideStore 后重新打开，再尝试登录。
- 检查 Client Info 中是否出现了旧的 `macOS;` 字样；如有需要，重新同步服务器配置。

### iLoader 看不到 iPhone

- 确认手机已解锁并信任电脑。
- 更换 USB 线或 USB 接口。
- 关闭并重新打开 iLoader。
- Windows 上确认已安装 Apple 设备驱动或 iTunes；macOS 上确认 Finder 能看到 iPhone。

### 安装后应用无法打开

- 检查“设置” → “通用” → “VPN 与设备管理”中的开发者信任状态。
- 确认开发者模式已经打开并完成重启。
- 重新连接 LocalDevVPN。
- 在 SideStore 中刷新证书，再回到 LiveContainer 导入证书。

## 参考资料

- [SideStore 官方安装文档](https://docs.sidestore.io/zh/docs/installation/install)
- [SideStore 官方前置条件](https://docs.sidestore.io/zh/docs/installation/prerequisites)
- [LiveContainer + SideStore 官方说明](https://livecontainer.github.io/docs/installation/lc_sidestore)
- [iLoader GitHub](https://github.com/ProStore-iOS/iLoader)
- [idevice_pair GitHub](https://github.com/jkcoxson/idevice_pair)

> 本文是个人操作笔记，不替代项目官方文档。软件界面、菜单名称、Anisette 服务和 Apple 的签名策略可能发生变化；遇到登录或配对问题时，优先查看 SideStore 和 LiveContainer 的最新文档及 issue。
