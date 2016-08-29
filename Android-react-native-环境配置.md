### Android react-native 环境配置 (无需 android studio)

1. 安装 git
2. 安装 JDK： http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
3. 安装 android-sdk/ndk： `brew install android-sdk android-ndk`
4. 添加环境变量：
 `export ANDROID_HOME=/usr/local/opt/android-sdk`
 `export ANDROID_NDK=/usr/local/opt/android-ndk`
 至 ~/.bashrc 或 ~/.zshrc
5. 配置 SDK, 命令行： `android`， 在弹出的 Android SDK Manager 里安装以下：
   
   ![](https://zos.alipayobjects.com/rmsportal/pIarNuprxZyQNAB.png)
   ![](https://zos.alipayobjects.com/rmsportal/GsNcsBcnJoonvbY.png)
   ![](https://zos.alipayobjects.com/rmsportal/AFRjhmdZbGHrGXc.png)

6. 模拟器：
   - Genymotion
   - 自己创建： 命令行 `android avd`
   