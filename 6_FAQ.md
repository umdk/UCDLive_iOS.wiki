<a name="6"></a>
# 6 常见问题

1. [连接直播间，退出直播间，或者视频/音频流回调是否必须在主线程处理？哪些是必须主线程，哪些是可以在子线程操作的](#6.1)
2. [直播暂停时（空载）是否还会有流量消耗？](#6.2)
3. [是否支持bitcode？](#6.3)
4. [播放器是否会与其他第三方的播放器有冲突？](#6.4)
5. [提示鉴权失败错误日志](#6.5)

<a name="6.1"></a>
## 1. 连接直播间，退出直播间，或者视频/音频流回调是否必须在主线程处理？哪些是必须主线程，哪些是可以在子线程操作的

视频/音频流已处理好自身线程，回调可根据自身情况而定

<a name="6.2"></a>
## 2. 直播暂停时（空载）是否还会有流量消耗？

直播暂时后即停止推流，编码亦会停止，不会产生性能和流量的消耗

<a name="6.3"></a>
## 3. 是否支持bitcode？

目前版本已支持bitcode，声网SDK当前版本不支持bitcode

<a name="6.4"></a>
## 4.  播放器是否会与其他第三方的播放器有冲突？

播放器是基于FFmpeg进行的二次开发，因提供的是静态库版本，会有冲突存在的。如需动态库版本，请按填写以下信息并发送至[sdk_spt@ucloud.cn](mailto:sdk_spt@ucloud.cn)处理。

| 名称    | 描述                                   |
| ----- | ------------------------------------ |
| 公司名称  |  |
| 联系人  |  |
| 联系电话 |  |
| 问题描述 | SDK FFMpeg解码库与其他音视频类SDK产品冲突，需要动态库版本                            |

<a name="6.5"></a>
## 5. 提示鉴权失败错误日志
出现该错误提示表示域名配置错误，请按填写以下信息并发送至[sdk_spt@ucloud.cn](mailto:sdk_spt@ucloud.cn)处理。

| 名称    | 描述                                   |
| ----- | ------------------------------------ |
| 公司名称  |  |
| 联系人  |  |
| 联系电话 |  |
| 问题描述 | 鉴权失败，需要添加以下域名的授权（不支持通配符），例如：</br>1、push.yourdomainname.com</br>2、……|

## 6. 加入连麦库之后出现非常多的warning

warning: (armv7) /Users/yurun/.jenkins/workspace/agora-release-ios/	media_sdk2/proj.ios/output/tmp/mediasdk.build/Release-iphoneos/	mediasdk.build/Objects-normal/armv7/json_wrapper.o unable to open 	object file: No such file or directory  
当出现过多类似这类的warning警告时，可配置下项目配置  
Build Settings->Debug Information Format->Debug中的`DWARF with dSYM File`修改为`DWARF`
