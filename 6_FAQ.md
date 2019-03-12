<a name="6"></a>
# 6 常见问题

1. [连接直播间，退出直播间，或者视频/音频流回调是否必须在主线程处理？哪些是必须主线程，哪些是可以在子线程操作的](#6.1)
2. [直播暂停时（空载）是否还会有流量消耗？](#6.2)
3. [是否支持bitcode？](#6.3)
4. [播放器是否会与其他第三方的播放器有冲突？](#6.4)
5. [提示鉴权失败错误日志](#6.5)
6. [加入连麦库之后出现非常多的warning](#6.6)
7. [海外直播](#6.7)

<a name="7.0"></a>
## 如何定位问题

问题定位一般可从三方面着手，`直播端` - `后端服务(含网络)` - `播放端`，遇到问题可按照以下步骤对客户端进行简单的定位，其中step 1和step 2是可以在移动端进行的

### step 1. 直播端定位：上行速度是否正常

- 情形1: 已安装Demo

    可打开Demo推流界面，左上角可以看到上传速度大小

- 情形2: 未安装Demo

    可使用speedTest或者其他软件进行测速

[结果分析]

- 推流速度正常，则说明问题可能存在于后端服务或者播放端，请继续step 2
- 如果无法正常推流，可尝试以下检查
    - 对比Demo程序，检查是否SDK接入过程有误。
    - 检查AccessKey和推流地址是否正确配置

### step 2. 播放端定位：对比其他播放工具

可尝试使用其他播放工具，vlc、ffplay等，或者网页端播放工具: http://www.cutv.com/demo/live_test.swf

[结果分析]

- 其他播放工具和播放端都无法播放，则说明问题可能存在于网络线路或者后端服务，请继续step 3
- 其他播放工具可正常播放，但是播放端无法播放，可尝试以下检查
    - 播放id是否正确与推流id保持一致

### step 3. 后端服务、网络定位

- 推流线路切换比对: 可在Demo中切换线路2尝试重新推流播放，若播放成功，则说明网络线路或者后端服务存在问题
- DNS是否正常解析: 可使用ping工具进行检查

### step 4. 联系技术支持

若问题依然无法定位解决，请[联系技术支持](7_Feedback)，麻烦提供上述定位结果以及出错日志，截图等信息。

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
## 4. 加入连麦库之后出现非常多的warning

warning: (armv7) /Users/yurun/.jenkins/workspace/agora-release-ios/	media_sdk2/proj.ios/output/tmp/mediasdk.build/Release-iphoneos/	mediasdk.build/Objects-normal/armv7/json_wrapper.o unable to open 	object file: No such file or directory  
当出现过多类似这类的warning警告时，可配置下项目配置  
Build Settings->Debug Information Format->Debug中的`DWARF with dSYM File`修改为`DWARF`

<a name="6.5"></a>
## 5. 海外直播

如果您需要支持海外直播，请及时[联系技术支持](7_Feedback)处理。