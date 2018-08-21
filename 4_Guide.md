- 4 [快速集成](#4)
    - 4.1 [基础集成](#4.1)
    	- [导入静态库](#4.1.1)
    	- [依赖库说明](#4.1.2)
    	- [iOS9中ATS配置](#4.1.3)
    	- [iOS10中麦克风、摄像头权限获取](#4.1.4)
    	- [iOS11beta版运行出错问题解决](#4.1.5)
    - 4.2 [推流库集成](#4.2)
        - step 1: [添加头文件](#4.2.1)
        - step 2: [设置AccessKey](#4.2.2)
        - step 3: [启动推流](#4.2.3)
        - step 4: [关闭采集推流](#4.2.4)
    - 4.3 [连麦解决方案](#4.3)
        - step 1: [引入相关库文件](#4.3.1)
        - step 2: [依赖库说明](#4.3.2)
        - step 3: [代码集成](#4.3.3)
    - 4.4 [faceunity集成](#4.4)
        - step 1: [引入相关库文件](#4.4.1)
        - step 2: [依赖库说明](#4.4.2)
        - step 3: [代码集成](#4.4.3)
    - 4.5 [播放器接入](#4.5)
    	- [引入静态库](#4.5.1)
    	- [集成播放器](#4.5.2)

	

<a name="4"></a>
# 4 快速集成

先下载 Git 源码，然后您可以选择以下两种开始方式，直接运行Demo源码，或者集成SDK到已有项目。

```
git clone https://github.com/umdk/UCDLive_iOS.git --depth 1
```
因项目包含多个SDK库，因此项目工程相对较庞大，建议使用`Download Zip`下载  

目录结构：  
- demo	: UCDLive演示demo，展示本SDK的主要接口使用  
- doc/docset : appleDoc风格接口文档，安装后可在Xcode中直接查看，亦可在Dash APP上查看使用  
- doc/html : appleDoc风格网页版接口文档，可直接点击index.html查看  
- lib/Player : 直播播放器静态库和相关头文件  
- lib/Recorder : 推流静态库和相关头文件
- lib/libyuv* : libyuv库（需要连麦方案时才需接入）
- lib/Agora : 声网SDK（需要连麦方案时才需接入）  

分支：  
- lib/FaceUnity : faceunity SDK(包含相应的库和头文件)   
- lib/FUAPIDemoBar.framework : 动态贴纸类型选择动态库


<a name="4.1"></a>
### 4.1 基础集成

<a name="4.1.1"></a>
#### 4.1.1 导入静态库

将lib文件夹下的Recorder直接拉到Xcode的工程中；

*Recorder文件夹中相关文件意义:  

| 类文件                             | 描述                                 |
| ------------------------------- | ---------------------------------- |
| CameraServer.h                  | 直播推流类，包含视频数据采集和音频数据相关采集，数据推流服务器操作等 |
| UCloudRecorderTypeDef.h         | 直播推流所需常量及配置信息                      |
| libUCloudMediaRecorder.a        | 直播推流静态库                            |
| NSString+UCloudCameraCode.h     | 直播状态返回码                            |
| FilterManager.h/FilterManager.m | 滤镜管理器                              |
| Filter文件夹                       | 所有滤镜库，包含美颜滤镜                       |

<a name="4.1.2"></a>
#### 4.1.2 依赖库说明 

 添加libUCloudMediaRecorder.a所需引用的系统 framework,如下: 

| framework              |
| ---------------------- |
| VideoToolbox.framework |
| CoreMedia.framework    |
| AVFoundation.framework |
| AudioToolbox.framework |
| libz.thd、 libc++.tbd   |

<a name="4.1.3"></a>
#### 4.1.3 iOS9中ATS配置

由于iOS9引入了AppTransportSecurity(ATS)特性，要求App访问的网络使用HTTPS协议，如果不做特殊设置，http请求会失败，所以需要开发者在工程中增加设置以便可以发送http请求，如下：  
在info plist中增加字段：

\< key\>NSAppTransportSecurity\< /key\>  
\< dict\>  
 \< key\>NSAllowsArbitraryLoads\< /key\>  
 \< true\>  
\< /dict\>


<a name="4.1.4"></a>
#### 4.1.4 iOS10中麦克风、摄像头权限获取

由于iOS10要求App使用麦克风、摄像头时，需要对相应的设备获得权限，如下：  
在info plist中增加字段：

\<key\>NSCameraUsageDescription\</key\>  
\<string\>允许此权限才能使用相机功能\</string\>  
\<key\>NSMicrophoneUsageDescription\</key\>  
\<string\>允许此权限才能录音\</string\>

<a name="4.1.5"></a>
#### 4.1.5 iOS11beta版运行出错问题解决
![error](https://raw.githubusercontent.com/wiki/umdk/UCDLive_iOS/screenshot/iOS11beta_error.jpeg)  
如果出现类似的情况，请打开项目工程，edit scheme->Run->Options中GPU Frame Capture选项更改为Disable

<a name="4.2"></a>
### 4.2 推流库集成

<a name="2.4.1"></a>
#### 4.2.1 添加头文件到需要使用SDK的文件中
```
#import "CameraServer.h"
#import "FilterManager.h"
#import "NSString+UCloudCameraCode.h"
```

<a name="4.2.2"></a>
#### 4.2.2 设置AccessKey，定义推流地址和播放地址

demo中的推流地址仅供测试使用，`AccessKey`用于推流鉴权，当前的`publish3-key`，相应的推流地址为 `rtmp://demo.push.ucloud.com.cn/live/%@`，仅供测试使用，如需更换推流域名，请[提交工单](7_Feedback)申请配置。详情看UCDLiveDemoHeader.h  

```
#define AccessKey @"publish3-key"

//****************测试线路1****************
#define RecordDomainOne @"rtmp://demo.push.ucloud.com.cn/live/%@";
//【推荐】使用http-flv作为直播播放必须设置urltype为UrlTypeLive，详见PlayerManager.m
#define PlayDomainOne @"http://demo.pull.ucloud.com.cn/live/%@.flv";
//#define PlayDomainOne @"rtmp://demo.pull.ucloud.com.cn/live/%@";
//#define PlayDomainOne @"http://demo.hls.ucloud.com.cn/live/%@/playlist.m3u8";


//****************测试线路2****************
#define RecordDomainTwo @"rtmp://publish3.usmtd.ucloud.com.cn/live/%@";
//【推荐】使用http-flv作为直播播放必须设置urltype为UrlTypeLive，详见PlayerManager.m
#define PlayDomainTwo @"http://rtmp3.usmtd.ucloud.com.cn/live/%@.flv";
//#define PlayDomainTwo @"rtmp://rtmp3.usmtd.ucloud.com.cn/live/%@";
//#define PlayDomainTwo @"http://hls3.usmtd.ucloud.com.cn/live/%@/playlist.m3u8";
```

相关配置详见[https://docs.ucloud.cn/storage_cdn/ucdn/live\_stream](https://docs.ucloud.cn/storage_cdn/ucdn/live_stream)

<a name="4.2.3"></a>
#### 4.2.3 启动推流及状态回调处理

```
//配置SDK推流鉴权Key
[[CameraServer server] setSecretKey:AccessKey];

//配置推流地址、美颜滤镜
[[CameraServer server] configureCameraWithOutputUrl:path filter:originalFilters messageCallBack:^(UCloudCameraCode code, NSInteger arg1, NSInteger arg2, id data) {
                                            
                                            [weakSelf handlerMessageCallBackWithCode:code arg1:arg1 arg2:arg2 data:data weakSelf:weakSelf];
                                            
                                        } deviceBlock:^(AVCaptureDevice *dev) {
                                            
                                            [self handlerDeviceBlock:dev weakSelf:weakSelf];
                                            
                                        } cameraData:^CMSampleBufferRef(CMSampleBufferRef buffer) {
                                            //如果不需要裸流，不建议在这里执行操作，将增加额外的功耗
                                            return nil;
                                        }];
```
```
//推流端回调信息处理
- (void)handlerMessageCallBackWithCode:(UCloudCameraCode)code arg1:(NSInteger)arg1 arg2:(NSInteger)arg2 data:(id)data weakSelf:(ViewController *)weakSelf
{ 

 	if (code == UCloudCamera_Permission)
    {
        UIAlertView *alterView = [[UIAlertView alloc] initWithTitle:@"相机授权" message:@"没有权限访问您的相机，请在“设置－隐私－相机”中允许使用" delegate:nil cancelButtonTitle:@"取消" otherButtonTitles:nil, nil];
        [alterView show];
        weakSelf.recordBtn.enabled = YES;
    }
    else if (code == UCloudCamera_Micphone)
    {
        [[[UIAlertView alloc] initWithTitle:@"麦克风授权" message:@"没有权限访问您的麦克风，请在“设置－隐私－麦克风”中允许使用" delegate:nil cancelButtonTitle:@"取消" otherButtonTitles:nil, nil] show];
        weakSelf.recordBtn.enabled = YES;
    }
    else if (code == UCloudCamera_SecretkeyNil)
    {
        UIAlertView *alert = [[UIAlertView alloc] initWithTitle:@"Warning" message:@"密钥为空" delegate:self cancelButtonTitle:@"OK" otherButtonTitles:nil, nil];
        [alert show];
        [weakSelf setBtnStateInSel:1];
    }
    else if (code == UCloudCamera_AuthFail)
    {
        NSDictionary *dic = data;
        NSError *error = dic[@"error"];
        NSLog(@"errcode:%@\n msg:%@\n errdesc:%@", dic[@"retcode"], dic[@"message"], error.description);
        weakSelf.recordBtn.enabled = YES;
    }
    else if (code == UCloudCamera_PreviewOK)
    {
    	 //摄像头准备完成，开启预览
        [self.videoView removeFromSuperview];
        self.videoView = nil;
        [weakSelf startPreview];
    }
    else if (code == UCloudCamera_PublishOk)
    {
    	 //发布操作准备完成，详细代码可以参照sdk使用demo
        [[CameraServer server] cameraStart];
        [weakSelf setBtnStateInSel:3];
        weakSelf.recordBtn.enabled = YES;
        
        [weakSelf.filterManager setCurrentValue:weakSelf.filterValues];
    }
    else if (code == UCloudCamera_StartPublish)
    {
    	// 开始发布，详细代码可以参照sdk使用demo
    }
    else if (code == UCloudCamera_OUTPUT_ERROR)
    {
        // 推流出错，详细代码可以参照sdk使用demo
    }
    else if (code == UCloudCamera_BUFFER_OVERFLOW)
    {
        //当前上传网速不给力，详细代码可以参照sdk使用demo
    }
}

- (void)handlerDeviceBlock:(AVCaptureDevice *)dev weakSelf:(UIViewController *)weakSelf
{

}

```
```
//开启推流预览
- (void) startPreview
{
    UIView *cameraView = [[CameraServer server] getCameraView];
    cameraView.backgroundColor = [UIColor whiteColor];
    [self.view addSubview:cameraView];
    [self.view sendSubviewToBack:cameraView];
    self.videoView = cameraView;
}
```

<a name="4.2.4"></a>
#### 4.2.4 关闭采集推流
```
	[[CameraServer server] shutdown:^{
        if (weakSelf.videoView)
        {
            [weakSelf.videoView removeFromSuperview];
        }
        weakSelf.videoView = nil;
    }];
```

<a name="4.3"></a>
### 4.3 连麦解决方案

连麦解决方案是利用自身SDK采集音视频数据，通过声网SDK进行数据传输连麦，再通过自身SDK进行RTMP传输的，这里的连麦的意思是双方数据交互通信，而常用于直播APP的连麦是包括观众的观看的，所以还必须包括RTMP转发连麦数据。

连麦需要两至三台设备来做测试，两台设备作为主播与副主播做数据交互，一台作为观众；

主播将数据通过SDK的RTMP传输推流至服务器，服务器转发给观众端，副主播只需与主播进行连麦交互，无需发送RTMP数据给服务器。因此，主播的网络数据会比RTMP单路直播的时候会有所增加，主要增加的是与副主播连麦的数据。副主播的网络数据消耗在与主播的连麦中，而观众端在主播单播或者连麦的时候消耗的网络数据是一样的，不会因为连麦而消耗过多数据。

<a name="4.3.1"></a>
#### 4.3.1 引入相关库文件

将lib文件夹中libyuv*等加入到工程中，Agora文件夹中的库加入到工程中。并确保  
`Framework Search Paths`,`Header Search paths`,`Library Search Paths`相关的路径配置正确

<a name="4.3.2"></a>
#### 4.3.2 依赖库说明

添加连麦所需系统依赖库:  

| framework              |
| ---------------------- |
| CoreVideo.framework    |
| CoreTelephony.framework |
| libsqlite3.tbd |

<a name="4.3.3"></a>
#### 4.3.3 代码集成

将RTCSource文件夹导入至工程中，此文件夹中包含了两个类：UCDAgoraClient和UCDAgoraServiceKit：UCDAgoraClient主要是对连麦中的音视频数据，UCDAgoraServiceKit是对连麦的所有操作与处理；

##### 4.3.3.1 相关ID

UCDLiveDemoHeader.h文件中，RTMP推流AccessKey以及连麦RTCAPPid，请发邮件至[spt_sdk@ucloud.cn](mailto:sdk_spt@ucloud.cn)或联系客服、客户经理索取。

##### 4.3.3.2 推流设置
采集和推流设置请查看[推流库集成](#4.2)

##### 4.3.3.3 连麦设置
###### 引入头文件
```
#import "UCDAgoraClient.h"
#import "UCDAgoraServiceKit.h"
```
###### 连麦配置
```
- (void)setAgoraServiceKitConfiguration
{
	UCDAgoraServiceKit* _kit = [[UCDAgoraServiceKit alloc] initWithDefaultConfig];
    _kit.selfInFront = NO;
    _kit.agoraKit.videoProfile = AgoraRtc_VideoProfile_DEFAULT;
    //设置小窗口属性
    _kit.winRect = CGRectMake(0.6, 0.6, 0.3, 0.3);//设置小窗口属性
    _kit.rtcLayer = 1;//设置小窗口图层，设置为1
    
    //为小窗口增加圆角
    _kit.maskPicture = [[UCloudGPUImagePicture alloc] initWithImage:[UIImage imageNamed:@"rtcMask.png"]];
    
    __weak RTCLiveViewController *weak_demo = self;
    //kit回调，（option）
    _kit.onCallStart =^(int status){
        if(status == 200)
        {
            if([UIApplication sharedApplication].applicationState !=UIApplicationStateBackground)
            {
                NSLog(@"建立连接");
                [weak_demo status:@"rtcSt:与他人建立连麦"];
            }
        }
        NSLog(@"oncallstart:%d",status);
    };
    _kit.onCallStop = ^(int status){
        if(status == 200)
        {
            if([UIApplication sharedApplication].applicationState !=UIApplicationStateBackground)
            {
                NSLog(@"断开连接");
                [weak_demo status:@"rtcSt:离开房间成功"];
            }
        }
        NSLog(@"oncallstop:%d",status);
    };
    _kit.onChannelJoin = ^(int status){
        if(status == 200)
        {
            if([UIApplication sharedApplication].applicationState !=UIApplicationStateBackground)
            {
                NSLog(@"成功加入");
                [weak_demo status:@"rtcSt:进入房间成功"];
            }
        }
        NSLog(@"onChannelJoin:%d",status);
    };
}
```

###### 进入房间
```
/*
 @abstract 加入通道，房间号主播与辅主播要同一个房间号
 */
-(void)joinChannel:(NSString *)channelName;
```
```
-(void)joinChannel:(NSString *)channelName
{
    [self.liveEngine stopAudioModule];
    [_agoraKit joinChannel:channelName];
}
```
```
-(void)joinChannel:(NSString *)channelName
{
    __weak UCDAgoraClient* weak_kit = self;
    _internJoinChannelBlock=^(NSString* channel, NSUInteger uid, NSInteger elapsed){
        _joined = YES;
        NSLog(@"join channel success");
        if(weak_kit.joinChannelBlock)
            weak_kit.joinChannelBlock(channel,uid,elapsed);
    };
    //init rtcengine
    __weak UCDAgoraClient* weak_self = self;
    _rtcEngine = [AgoraRtcEngineKit sharedEngineWithAppId:_appId delegate:_delegate];
    NSLog(@"version is %@",[AgoraRtcEngineKit getSdkVersion]);
    if(!_rtcEngine){
        NSLog(@"rtc engine init fail");
        return;
    }
    [_rtcEngine enableVideo];
    [_rtcEngine setRecordingAudioFrameParametersWithSampleRate:44100 channel:1 mode:AgoraRtc_RawAudioFrame_OpMode_ReadOnly samplesPerCall:1024];
    [_rtcEngine adjustRecordingSignalVolume:100];
    [_rtcEngine setPlaybackAudioFrameParametersWithSampleRate:44100 channel:1 mode:AgoraRtc_RawAudioFrame_OpMode_ReadOnly samplesPerCall:1024];
    [_rtcEngine adjustPlaybackSignalVolume:100];
    
    //register rtcengine
    _audioFrameObserver = new AgoraAudioFrameObserver(weak_self);
    _videoFrameObserver = new AgoraVideoFrameObserver(weak_self);
    [self registerVideoPreprocessing:_rtcEngine];
    
    //init videoSource
    _videoSource = [[AgoraVideoSource alloc]init];
    
    //attach videoSource
    [_videoSource Attach];
    
    //设置video profile
    [_rtcEngine setVideoProfile:_videoProfile swapWidthAndHeight:YES];
    [_rtcEngine joinChannelByKey:nil channelName:channelName info:nil uid:0 joinSuccess:_internJoinChannelBlock];
    
}
```

###### 离开房间
```
/*
 @abstract 离开通道
 */
-(void)leaveChannel;
```
```
-(void)leaveChannel
{
    [_agoraKit leaveChannel];
   
}
```
```
-(void)leaveChannel
{
    if(_joined)
    {
        [_rtcEngine leaveChannel:_leaveChannelBlock];
        _joined = NO;
    }
    
    //clear local resource
    if(_videoSource)
    {
        [_videoSource Detach];
        _videoSource = nil;
    }
    
    
    if(_rtcEngine)
    {
        [self deregisterVideoPreprocessing:_rtcEngine];
        _rtcEngine = nil;
    }
    
    if(_audioFrameObserver)
    {
        delete _audioFrameObserver;
        _audioFrameObserver =nil;
    }
    
    if(_videoFrameObserver)
    {
        delete _videoFrameObserver;
        _videoFrameObserver = nil;
    }
}
```
###### rtmp推流
```
	// 连麦视频数据RTMP传输
	self.videoPreviewMixerCallback = ^(UCloudGPUImageOutput *output, CMTime timeinfo) {
        UCloudGPUImageFramebuffer *imageFramebuffer = output.framebufferForOutput;
        CVPixelBufferRef pixelBuffer = [imageFramebuffer pixelBuffer];
        [weakSelf.liveEngine pushPixelBuffer:pixelBuffer completion:nil];
    };
    self.videoOutputCallback = ^(CVPixelBufferRef pixelBuffer, CMTime timeInfo){
        [weakSelf.liveEngine pushPixelBuffer:pixelBuffer completion:nil];
    };
```

###### 连麦图层混合
```
- (void)setupRtcFilter:(UCloudGPUImageOutput<UCloudGPUImageInput> *)filter {
    
    _curfilter = filter;
    _filter = filter;
    if (_liveEngine.videoCamera == nil) {
        return;
    }
    // 采集的图像先经过前处理
    [_liveEngine.videoCamera removeAllTargets];
    UCloudGPUImageOutput *src = _liveEngine.videoCamera;
    
    if (filter)
    {
        [self.filter removeAllTargets];
        [src addTarget:self.filter];
        src = self.filter;
    }
    
    // 组装图层
    if (_rtcVideoInput)
    {
        [_rtcVideoInput removeAllTargets];
        if (!_selfInFront)//主播
        {
            [self setMixerMasterLayer:_cameraLayer];
            [self addInput:src ToMixerAt:_cameraLayer];
            if (_maskPicture) {
                [self Maskwith:_rtcVideoInput];
                [self addInput:_maskingFilter ToMixerAt:_rtcLayer Rect:_winRect];
            } else {
                [self addInput:_rtcVideoInput ToMixerAt:_rtcLayer Rect:_winRect];
            }
        }
        else{//辅播
            [self setMixerMasterLayer:self.rtcLayer];
            [self addInput:_rtcVideoInput  ToMixerAt:_cameraLayer];
            if (_maskPicture) {
                [self Maskwith:src];
                [self addInput:_maskingFilter ToMixerAt:_rtcLayer Rect:_winRect];
            } else {
                [self addInput:src ToMixerAt:_rtcLayer Rect:_winRect];
            }
        }
    } else {
        [self clearMixerLayer:_rtcLayer];
        [self clearMixerLayer:_cameraLayer];
        [self setMixerMasterLayer:_cameraLayer];
        [self addInput:src ToMixerAt:_cameraLayer];
    }
    
    //美颜后的图像，用于rtc发送
    if(_beautyOutput)
    {
        [_liveEngine.videoCamera addTarget:_beautyOutput];
        [_beautyOutput setInputRotation:kUCloudGPUImageRotateRightFlipVertical atIndex:0];
    }
    
    // 混合后的图像输出到预览和推流
    [self.videoMixer removeAllTargets];
    [self.videoMixer addTarget:(id<UCloudGPUImageInput>)[_liveEngine getCameraView]];
    
    [self.videoRtmpMixer removeAllTargets];
    [self.videoRtmpMixer addTarget:self.videoOutput];
    
    // 设置镜像
    UCloudGPUImageView *previewView = (UCloudGPUImageView *)[_liveEngine getCameraView];
    [previewView setInputRotation:kUCloudGPUImageFlipHorizonal atIndex:0];
    
    [self.videoRtmpMixer setVideoRotation:kUCloudGPUImageFlipHorizonal ofLayer:1];
}
```

###### 连麦相关回调

```
// 接收数据回调，放入videoinput里面
    _agoraKit.videoDataCallback=^(CVPixelBufferRef buf){
        [weak_kit defaultRtcVideoCallback:buf];
    };
    
    // 对方音频回调
    _agoraKit.remoteAudioDataCallback=^(void* buffer,int sampleRate,int len,int bytesPerSample,int channels,int64_t pts)
    {
        if (weak_kit.callstarted) {
            [weak_kit.liveEngine mixerAudioDataInBus:1 AudioData:[NSData  dataWithBytes:buffer length:len]];
        }
    };
    // 本地音频回调
    _agoraKit.localAudioDataCallback=^(void* buffer,int sampleRate,int len,int bytesPerSample,int channels,int64_t pts)
    {
        [weak_kit.liveEngine mixerAudioDataInBus:0 AudioData:[NSData dataWithBytes:buffer length:len]];
    };
```
```
#pragma AgoraRtcEngineDelegate

- (void)rtcEngine:(AgoraRtcEngineKit *)engine didOfflineOfUid:(NSUInteger)uid reason:(AgoraRtcUserOfflineReason)reason
{
    NSLog(@"对方下线了");
    if(_callstarted){
        [self stopRTCView];
        if(_onCallStop)
            _onCallStop(reason);
        _callstarted = NO;
    }
}

- (void)rtcEngine:(AgoraRtcEngineKit *)engine didJoinedOfUid:(NSUInteger)uid elapsed:(NSInteger)elapsed
{
    NSLog(@"对方上线了");
    if(!_callstarted)
    {
        [self startRtcView];
        if(_onCallStart)
            _onCallStart(200);
        _callstarted = YES;
    }
}

- (void)rtcEngine:(AgoraRtcEngineKit *)engine didOccurError:(AgoraRtcErrorCode)errorCode
{
    NSLog(@"rtcEngine didOccurError");
}

- (void)rtcEngine:(AgoraRtcEngineKit *)engine remoteVideoStats:(AgoraRtcRemoteVideoStats*)stats
{
//    NSLog(@"remotestats,width:%lu,height:%lu,fps:%lu,receivedBitrate:%lu",(unsigned long)stats.width,(unsigned long)stats.height,(unsigned long)stats.receivedFrameRate,(unsigned long)stats.receivedBitrate);
}
```

###### 清除副主播画面  
副主播demo中设置index为1，主播默认index为0

	UCloudGPUVideoMixer *vMixer[2] = {self.videoPreviewMixer, self.videoRtmpMixer};   
    for (int i = 0; i<2; ++i) {
        [vMixer[i]  clearVideoOfLayer:1];
    }


声网相关[API](https://document.agora.io/cn/1.13/api/live_video_ios.html#sharedenginewithappid)可自行查看修改

<a name="4.4"></a>
### 4.4 faceunity集成
<a name="4.4.1"></a>
#### 4.4.1 引入faceunity SDK
把lib 文件夹下 Faceunity和 FUAPIDemoBar.framework拖入 Xcode 工程中,并确保  
`Framework Search Paths`,`Header Search paths`,`Library Search Paths`相关的路径配置正确

<a name="4.4.2"></a>
#### 4.4.2 依赖库说明

添加faceunity所需系统依赖库:  

| framework              |
| ---------------------- |
| Accelerate.framework    |


<a name="4.4.3"></a>
#### 4.4.3 代码集成

将FaceUnity文件夹导入至工程中，

##### 4.4.3.1 faceunity SDK 鉴权文件
authpack.h文件是SDK鉴权文件,索取鉴权文件,请发邮件至[spt_sdk@ucloud.cn](mailto:sdk_spt@ucloud.cn)或联系客服、客户经理索取。
如果动态贴纸没有效果,同时控制台打印YOUR FACEUNITY LICENSE HAS EXPIRED!--证书到期,也请发邮件至[spt_sdk@ucloud.cn](mailto:sdk_spt@ucloud.cn)或联系客服、客户经理索取新的SDK鉴权文件。

<a name="4.4.3.2"></a>
##### 4.4.3.2 引入头文件
```
#import <FUAPIDemoBar/FUAPIDemoBar.h>
#import "FURenderer.h"
#include <sys/mman.h>
#include <sys/stat.h>
#import "authpack.h"
```
##### 4.4.3.3 初始化faceunity
```
 typeof(self) __weak weakself = self;
    dispatch_async(dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_DEFAULT, 0), ^{
         [weakself initFaceunity];
    });

- (void)initFaceunity
{
#warning faceunity全局只需要初始化一次
    
    static dispatch_once_t onceToken;
    dispatch_once(&onceToken, ^{
        
        int size = 0;
        
        void *v3 = [self mmap_bundle:@"v3.bundle" psize:&size];
        
#warning 这里新增了一个参数shouldCreateContext，设为YES的话，不用在外部设置context操作，我们会在内部创建并持有一个context。如果设置为YES,则需要调用FURenderer.h中的接口，不能再调用funama.h中的接口。
        
        [[FURenderer shareRenderer] setupWithData:v3 ardata:NULL authPackage:&g_auth_package authSize:sizeof(g_auth_package) shouldCreateContext:YES];
        
    });
    
#warning 开启多脸识别（最高可设为8，不过考虑到性能问题建议设为4以内）
    
    [FURenderer setMaxFaces:4];
    
    [self loadItem];
    [self loadFilter];
}

// 实现demo bar
- (void)setDemoBar:(FUAPIDemoBar *)demoBar
{
    _demoBar = demoBar;
    _demoBar.itemsDataSource = @[@"noitem", @"tiara", @"item0208", @"YellowEar", @"PrincessCrown", @"Mood" , @"Deer" , @"BeagleDog", @"item0501", @"item0210",  @"HappyRabbi", @"item0204", @"hartshorn", @"ColorCrown"];
    _demoBar.selectedItem = _demoBar.itemsDataSource[1];
    
    _demoBar.filtersDataSource = @[@"nature", @"delta", @"electric", @"slowlived", @"tokyo", @"warm"];
    _demoBar.selectedFilter = _demoBar.filtersDataSource[0];
    
    _demoBar.selectedBlur = 6;
    
    _demoBar.beautyLevel = 0.2;
    
    _demoBar.thinningLevel = 1.0;
    
    _demoBar.enlargingLevel = 0.5;
    
    _demoBar.faceShapeLevel = 0.5;
    
    _demoBar.faceShape = 3;
    
    _demoBar.redLevel = 0.5;
    
    _demoBar.delegate = self;
}

// 加载动态贴纸道具
- (void)loadItem
{
    if ([_demoBar.selectedItem isEqual: @"noitem"] || _demoBar.selectedItem == nil)
    {
        if (items[0] != 0) {
            NSLog(@"faceunity: destroy item");
            [FURenderer destroyItem:items[0]];
        }
        items[0] = 0;
        return;
    }
    
    int size = 0;
    
    // 先创建再释放可以有效缓解切换道具卡顿问题
    void *data = [self mmap_bundle:[_demoBar.selectedItem stringByAppendingString:@".bundle"] psize:&size];
    
    int itemHandle = [FURenderer createItemFromPackage:data size:size];
    
    if (items[0] != 0) {
        NSLog(@"faceunity: destroy item");
        [FURenderer destroyItem:items[0]];
    }
    
    items[0] = itemHandle;
    
    NSLog(@"faceunity: load item");
}
// 加载滤镜
- (void)loadFilter
{
    
    int size = 0;
    
    void *data = [self mmap_bundle:@"face_beautification.bundle" psize:&size];
    
    items[1] = [FURenderer createItemFromPackage:data size:size];
}
```
##### 4.4.3.4 faceunity动态贴纸渲染
```
  _ucdLiveEngine.videoProcessing = ^(CVPixelBufferRef pixelBuffer, CMTime timeInfo)
    {
        dispatch_async(dispatch_get_main_queue(), ^{
            if ([UIApplication sharedApplication].applicationState != UIApplicationStateActive) {
                return;
            }
        });
        
        if (!bInitFrontFlag) {
            
            weakself.kit.selfInFront = weakself.kit.selfInFront;
            bInitFrontFlag = YES;
        }
        
        
        //人脸跟踪
        int curTrack = [FURenderer isTracking];      
        #warning 如果需开启手势检测，请打开下方的注释
        
         if (items[2] == 0) {
            [weakself loadHeart];
         }
        
        /*设置美颜效果（滤镜、磨皮、美白、瘦脸、大眼....）*/
        [FURenderer itemSetParam:items[1] withName:@"cheek_thinning" value:@(self.demoBar.thinningLevel)]; //瘦脸
        [FURenderer itemSetParam:items[1] withName:@"eye_enlarging" value:@(self.demoBar.enlargingLevel)]; //大眼
        [FURenderer itemSetParam:items[1] withName:@"color_level" value:@(self.demoBar.beautyLevel)]; //美白
        [FURenderer itemSetParam:items[1] withName:@"filter_name" value:_demoBar.selectedFilter]; //滤镜
        [FURenderer itemSetParam:items[1] withName:@"blur_level" value:@(self.demoBar.selectedBlur)]; //磨皮
        [FURenderer itemSetParam:items[1] withName:@"face_shape" value:@(self.demoBar.faceShape)]; //瘦脸类型
        [FURenderer itemSetParam:items[1] withName:@"face_shape_level" value:@(self.demoBar.faceShapeLevel)]; //瘦脸等级
        [FURenderer itemSetParam:items[1] withName:@"red_level" value:@(self.demoBar.redLevel)]; //红润
        
        //Faceunity核心接口，将道具及美颜效果作用到图像中，执行完此函数pixelBuffer即包含美颜及贴纸效果
        
        [[FURenderer shareRenderer] renderPixelBuffer:pixelBuffer withFrameId:frameID items:items itemCount:3 flipx:YES];//flipx 参数设为YES可以使道具做水平方向的镜像翻转
        frameID += 1;
        
#warning 执行完上一步骤，即可将pixelBuffer绘制到屏幕上或推流到服务器进行直播
        //本地显示视频图像
        
     };
```
<a name="4.5"></a>
### 4.5 播放器接入
<a name="4.5.1"></a>
#### 4.5.1 引入静态库

播放器包含ffmpeg库，已知在含有ffmpeg的第三方库情况下无法正常运行,可以尝试在编译选项**Other linker Flags**中加入**-force_load**来解决冲突，但不推荐使用。Player文件夹放置的是直播云播放器库，（如果已经有播放器库，可以不添加，自行配置播放器）将Player直接拉进Xcode工程目录中

*Player文件夹中相关文件意义:

| 类文件                    | 描述           |
| ---------------------- | ------------ |
| UCloudMediaPlayer.h    | 播放器控制类       |
| UCloudMediaPlayback.h  | 播放器通知类       |
| libUCloudMediaPlayer.a | 播放器静态库       |
| UCloudPlayback.h       | 播放器播放类       |
| UCloudMediaModule.h    | 播放器显示控制类     |


<a name="4.4.2"></a>
#### 4.4.2 集成播放器

<a name="4.4.2.1"></a>
##### 4.4.2.1 引入头文件
```
#import "UCloudMediaPlayer.h"
```
<a name="4.4.2.2"></a>
##### 4.4.2.2 开始播放直播流
```
    self.mediaPlayer = [UCloudMediaPlayer ucloudMediaPlayer];
    self.mediaPlayer.videoToolboxEnabled = NO;//默认开启了videoToolbox，如果关闭的话设置NO
    if ([_playUrl.pathExtension hasSuffix:@"m3u8"]) {
        //HLS如果对累积延时没要求，建议把setCachedDuration设置为0(即关闭消除累积延时功能)，这样播放过程中卡顿率会更低
        _mediaPlayer.cachedDuration = 0;
        _mediaPlayer.bufferDuration = 3000;
    } else {
        _mediaPlayer.cachedDuration = 0;
        _mediaPlayer.bufferDuration = 0;
    }
    
    [self.mediaPlayer showMediaPlayer:_playUrl
                              urltype:UrlTypeLive
                                frame:self.view.frame
                                 view:self.sdlView
                           completion:^(NSInteger defaultNum, NSArray *data) {
                               //在此可以控制UI布局
                           }];
```
<a name="4.4.2.3"></a>
##### 4.4.2.3 关闭播放器
```
	[self.mediaPlayer.player.view removeFromSuperview];
    [self.mediaPlayer.player shutdown];
    self.mediaPlayer = nil;
```

##### 4.4.2.4 重启播放器
```
    [self.mediaPlayer.player.view removeFromSuperview];
    [self.mediaPlayer.player shutdown];
    self.mediaPlayer = nil;
    
    self.mediaPlayer = [UCloudMediaPlayer ucloudMediaPlayer];
    self.mediaPlayer.videoToolboxEnabled = NO;//默认开启了videoToolbox，如果关闭的话设置NO
    if ([_playUrl.pathExtension hasSuffix:@"m3u8"]) {
        //HLS如果对累积延时没要求，建议把setCachedDuration设置为0(即关闭消除累积延时功能)，这样播放过程中卡顿率会更低
        _mediaPlayer.cachedDuration = 0;
        _mediaPlayer.bufferDuration = 3000;
    } else {
        _mediaPlayer.cachedDuration = 0;
        _mediaPlayer.bufferDuration = 0;
    }
    
    [self.mediaPlayer showMediaPlayer:_playUrl
                              urltype:UrlTypeLive
                                frame:self.view.frame
                                 view:self.sdlView
                           completion:^(NSInteger defaultNum, NSArray *data) {
                               //在此可以控制UI布局
                           }];
```
##### 4.4.2.5 直播播放需要的注意的问题
             直播播放的过程中如果切换前后台会出现，播放画面卡顿的情况，为结局这个问题，当进入后台的时候做了断流处理，进入前台是重新拉 
             流
```
-(void) applicationDidEnterBackground
{
    UIApplication*  app =    [UIApplication sharedApplication];
    _bgTask = [app beginBackgroundTaskWithExpirationHandler:^{
       
        dispatch_async(dispatch_get_main_queue(), ^{
            
            if (_bgTask != UIBackgroundTaskInvalid) {
                [[UIApplication sharedApplication] endBackgroundTask:_bgTask];
                _bgTask = UIBackgroundTaskInvalid;;
            }
        });
    }];
    
    if (_bgTask == UIBackgroundTaskInvalid) {
        NSLog(@"failed to start background task!");
    }
    
    [self showLastVideoFrame];//保留最后一帧画面
    [self.mediaPlayer.player.view removeFromSuperview];
    [self.mediaPlayer.player shutdown];
    self.mediaPlayer = nil;
    
}
//因为进入后台后线程马上就停止工作，为了进入后台完成断流的工作，我们向系统后台申请了完成断流的_bgTask任务，完成任务，线程才停止工作
//结束_bgTask任务
-(void) applicationWillEnterForeground
{
    if (_bgTask!=UIBackgroundTaskInvalid) {
        [[UIApplication sharedApplication] endBackgroundTask:_bgTask];
        _bgTask = UIBackgroundTaskInvalid;
    }
    NSLog(@"******back to Forground");
    [self buildMediaPlayer:_playUrl];
    _retryConnectNumber = 3;
    
}
//如果进入前台时还没有结束_bgTask任务，我们先结束这个任务再进行重新拉流的工作
```
