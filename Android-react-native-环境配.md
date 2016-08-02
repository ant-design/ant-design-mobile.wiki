### Android react-native 环境配置 (无需 android studio)

1. 安装 git
2. 安装 JDK： http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
3. 安装 android-sdk： `brew install android-sdk`
4. 添加环境变量： `export ANDROID_HOME=/usr/local/opt/android-sdk` 至 ~/.bashrc 或 ~/.zshrc
5. 配置 SDK, 命令行： `android`， 在弹出的 Android SDK Manager 里安装以下：

    <img src="http://aligitlab.oss-cn-hangzhou-zmf.aliyuncs.com/uploads/react-ui/ant-mobile/d76e9df510603081ad193127b1778edf/image.png" width="400" />  <img src="http://aligitlab.oss-cn-hangzhou-zmf.aliyuncs.com/uploads/react-ui/ant-mobile/09570ceee08e95397b667d34263fd371/image.png" width="400" /> <img src="http://aligitlab.oss-cn-hangzhou-zmf.aliyuncs.com/uploads/react-ui/ant-mobile/726b4fe5fe744f6c67e4bd80b7e1d17f/image.png" width="400" /> 

6. 模拟器：
   - Genymotion
   - 自己创建： 命令行 `android avd`
   