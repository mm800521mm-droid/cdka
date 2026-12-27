HP Display DLC 组件文件（16.0 版本）

三个文件：
- libgadget.so          加载器
- libgadget.config.so   加载器配置，指向 libhpdlc.so
- libhpdlc.so           HP 显示脚本（实际是 JS 文本，文件名必须是 .so）

放进新版 APK 的步骤：
1. 用 APK Easy Tool 解包目标游戏 APK。
2. 把这三个文件复制到解包目录的 lib/arm64-v8a/ 下。
3. 打开 AndroidManifest.xml，在 <application ...> 上加：
   android:extractNativeLibs="true"
4. 打开 MyActivity.smali（通常在 smali_classes4/jp/co/ponos/battlecats/MyActivity.smali），
   在 <clinit> 里 System.loadLibrary("native-lib") 之后加：
   System.loadLibrary("gadget")
   对应 smali 两行：
   const-string v0, "gadget"
   invoke-static {v0}, Ljava/lang/System;->loadLibrary(Ljava/lang/String;)V
5. 重新打包、zipalign、签名。
6. 想覆盖旧 DLC 并保留数据：包名和签名必须和旧 DLC 完全一样。
   想并存：用手机里没有的新包名；如果改用已有 GA/SO 的包名，需要那个包的原签名。

注意：
- 这套文件基于 16.0 的 libnative-lib.so（SHA-256:
  c8356d1821c4cf27f7ecfa1f12695d6f4d62321727fc7f6e071d101ecf4e4f28）。
- 如果新版游戏的 libnative-lib.so 变了，HP/镜头/缩放地址可能要重新定位；
  到时候要更新的是 libhpdlc.so（其源脚本是 tools/hp_overlay_v2_body.js）。
- 原版游戏的 libnative-lib.so 不需要修改。
