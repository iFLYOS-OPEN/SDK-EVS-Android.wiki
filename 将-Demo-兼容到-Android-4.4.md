# 将 Demo 兼容到 Android 4.4

# 为什么

由于 Demo 中加入了可使用扫码直接替换 client id 的功能，并且使用了 cameraX 来实现，导致了无法将 demo 运行到 Android 4.4 上。本文介绍如何去掉 cameraX 相关内容以达到在 Android 4.4 上运行的目的。

# 如何做

1. 修改 `demo/build.gradle` 
    1. 将 `minSdkVersion 21` 修改 `minSdkVersion 19`
    2. 去掉 cameraX 相关依赖
    ```
    implementation 'androidx.camera:camera-core:1.0.0-alpha06'
    implementation 'androidx.camera:camera-camera2:1.0.0-alpha06'
    ```
2. 去掉 cameraX 相关代码
    1. 删除 `com.iflytek.cyber.evs.demo.SettingsActivity` 类中对 `ScanQRCodeActivity` 的相关引用
    2. 删除 `com.iflytek.cyber.evs.demo.ScanQRCodeActivity` 类
    3. 删除 `com.iflytek.cyber.evs.demo.AutoFitPreviewBuilder` 类