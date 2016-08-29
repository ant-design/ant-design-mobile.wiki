### Android react-native 环境配置（无需 android studio）。

1. 安装 git
2. 安装 JDK：http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
3. 安装 android-sdk/ndk：`brew install android-sdk android-ndk`
4. 添加环境变量至 `~/.bashrc` 或 `~/.zshrc`：

   ```
   export ANDROID_HOME=/usr/local/opt/android-sdk
   export ANDROID_SDK=/usr/local/opt/android-sdk
   export ANDROID_NDK=/usr/local/opt/android-ndk
   ```
 
5. 配置 SDK，命令行：`android`，在弹出的 Android SDK Manager 里安装以下：
  
  ![image](https://cloud.githubusercontent.com/assets/1698185/18039467/e5821548-6dd5-11e6-97fb-f94a5ae8c5d6.png)
  
6. 模拟器：

  - Genymotion
  - 自己创建：命令行 `android avd`
   