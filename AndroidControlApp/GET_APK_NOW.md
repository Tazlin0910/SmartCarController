# 🚀 快速获取APK - 三种方法

## 方法一：GitHub 自动构建（最简单，无需编程环境）⭐⭐⭐⭐⭐

### 步骤：

1. **注册 GitHub 账号**（如果你还没有）
   - 访问 https://github.com
   - 免费注册一个账号

2. **创建新仓库**
   - 点击右上角 `+` → `New repository`
   - 仓库名：`SmartCarController`
   - 设为 Public 或 Private 都可以
   - 点击 `Create repository`

3. **上传代码**
   - 在仓库页面点击 `uploading an existing file`
   - 把 `AndroidControlApp` 文件夹里的**所有文件**拖进去
   - 或者逐个上传以下文件：
     ```
     ├── .github/workflows/build.yml
     ├── app/
     ├── build.gradle.kts
     ├── settings.gradle.kts
     ├── gradle.properties
     ├── gradlew
     ├── gradlew.bat
     ├── gradle/
     └── .gitignore
     ```
   - 点击 `Commit changes`

4. **等待自动构建**
   - 点击仓库页面的 `Actions` 标签
   - 你会看到一个工作流正在运行
   - 等待 2-5 分钟，直到显示绿色的 ✅

5. **下载 APK**
   - 点击那个完成的工作流
   - 滚动到页面底部的 `Artifacts`
   - 下载 `app-debug` 文件
   - 解压后得到 `app-debug.apk`

6. **安装到手机**
   - 把 APK 文件传到手机
   - 点击安装
   - 完成！✅

---

## 方法二：使用在线构建网站（也很简单）⭐⭐⭐⭐

### 使用 AppVeyor 或类似服务：

1. 上传代码到 GitHub（同方法一步骤1-3）

2. 访问 https://www.appveyor.com
   - 用 GitHub 账号登录
   - 导入你的仓库
   - 等待构建完成
   - 下载 APK

---

## 方法三：在本地构建（需要安装软件）⭐⭐⭐

### 如果你愿意安装 Android Studio：

1. **下载 Android Studio**
   - 访问 https://developer.android.com/studio
   - 下载 Windows 版本
   - 安装（一路 Next）

2. **打开项目**
   - 启动 Android Studio
   - 选择 `Open`
   - 选择 `AndroidControlApp` 文件夹
   - 等待同步完成

3. **构建 APK**
   - 菜单：`Build` → `Build Bundle(s) / APK(s)` → `Build APK(s)`
   - 等待 2-5 分钟
   - 看到通知后点击 `locate`
   - 得到 `app-debug.apk`

---

## 方法四：请朋友帮忙构建 ⭐

如果你有懂 Android 开发的朋友：
- 把整个 `AndroidControlApp` 文件夹发给他
- 让他帮你构建 APK
- 你负责安装使用

---

## APK 安装说明

拿到 APK 文件后：

1. **传到手机**
   - 用 USB 数据线
   - 或用微信/QQ 发送给自己
   - 或用云盘（百度网盘、Google Drive等）

2. **安装**
   - 在手机文件管理器中找到 APK
   - 点击它
   - 允许"安装未知来源应用"
   - 点击安装
   - 完成！

3. **开始使用**
   - 打开应用
   - 连接小车蓝牙
   - 开始控制！🚗

---

## 推荐方案

| 方案 | 难度 | 时间 | 推荐度 |
|-----|------|------|--------|
| GitHub Actions | ⭐ | 5-10分钟 | ⭐⭐⭐⭐⭐ |
| 在线构建网站 | ⭐⭐ | 10分钟 | ⭐⭐⭐⭐ |
| 本地 Android Studio | ⭐⭐⭐ | 30-60分钟 | ⭐⭐⭐ |
| 请朋友帮忙 | - | 看朋友 | ⭐⭐⭐⭐⭐ |

---

## 需要帮助？

如果遇到问题：
1. 先看 `README.md` 和 `QUICKSTART.md`
2. 检查 GitHub Actions 日志看哪里出错了
3. 确认上传了所有必要文件

祝你成功！🎉
