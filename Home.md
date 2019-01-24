### 概述

polyv-android-cloudClass-sdk-demo 是一款云课堂教学的demo示例演示。用户可以高度定制化以及二次开发。项目的特色是包含了视频教学直播、ppt在线演示同步播放以及教学连麦功能、同时还集成了在线聊天以及直播回放的功能。非常适合直播视频教学的应用场景。

### 阅读对象

本文档为技术文档，需要阅读者：

- 具有基本的 Android 开发能力
- 准备接入polyv云课堂直播或已经接入云课堂直播的用户

### 开发准备

#### 开发设备及系统

- 设备要求：搭载 Android 系统的设备
- 系统要求：Android 4.1.0(API 16) 及其以上

#### 前置条件

- 账号要求：需要有polyv官方的直播账号
- 通过官网申请并已开通直播权限

#### 混淆配置
为了保证正常使用 SDK ，请在 proguard-rules.pro 文件中添加以下代码： 

```
-keepclassmembers class fqcn.of.javascript.interface.for.Webview {
   public *;
}
-keepclassmembers class * extends android.webkit.WebViewClient {
    public void *(android.webkit.WebView, java.lang.String, android.graphics.Bitmap);
    public boolean *(android.webkit.WebView, java.lang.String);
}
-keepclassmembers class * extends android.webkit.WebViewClient {
    public void *(android.webkit.WebView, jav.lang.String);
}
#----------------------------------------------------------------------------
-keep class com.easefun.polyv.cloudclass.config.PolyvLiveSDKClient {*;}
-keep class com.easefun.polyv.businesssdk.vodplayer.PolyvVodSDKClient {*;}
-keep class com.easefun.polyv.businesssdk.model.** {*;}
-keep class com.easefun.polyv.businesssdk.sub.danmaku.entity.** {*;}
-keep class com.easefun.polyv.businesssdk.vodplayer.question.model.** {*;}
-keep class com.easefun.polyv.cloudclass.chat.** {*;}
-keep class com.easefun.polyv.cloudclass.model.** {*;}
-keep class com.easefun.polyv.linkmic.model.** {*;}
-keep class tv.danmaku.** {*;}
-keep class io.agora.** {*;}
```






#### 依赖配置

   正确的使用云课堂SDK，需要做如下依赖配置：

`api 'com.easefun.polyv:polyvSDKCloudClass:0.2.0'` 

#### 项目权限配置

​    需要配置以下权限，才能正常的使用云课堂的相关功能：

```
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<!--连麦-->
<uses-permission android:name="android.permission.RECORD_AUDIO" />
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS" />
```

### 快速开始

####    直播：

​     进行直播，需要用户提供channelid，以及再官网上注册的vip账号的相关信息（包含 userid，观看者id）

```  PolyvBaseVideoParams polyvBaseVideoParams = new          PolyvBaseVideoParams(channelId, userId, "123");   
polyvBaseVideoParams.buildOptions(PolyvBaseVideoParams.WAIT_AD, true)        .buildOptions(PolyvBaseVideoParams.MARQUEE, true);  PolyvCloudClassVideoView.playByMode(polyvBaseVideoParams,PolyvPlayOption.PLAYMODE_LIVE);
```

PolyvCloudClassVideoView 是直播播放的播放器view ，用户可以通过布局或者是new的方式创建实例

#### 回放：

用户回放播放视频，需要视频的点播vid，以及观看者的id

```
PolyvBaseVideoParams polyvBaseVideoParams = new PolyvBaseVideoParams(videoId//videoId, "123");

PolyvVodVideoView.playByMode(polyvBaseVideoParams, PolyvPlayOption.PLAYMODE_VOD);
```
PolyvVodVideoView是点播播放的播放器view ，用户可以通过布局或者是new的方式创建实例

#### 连麦：

```
PolyvLinkMicWrapper.getInstance().init(context);
PolyvLinkMicWrapper.getInstance().intialConfig(channelId);
PolyvLinkMicWrapper.getInstance().joinChannel(channelId);
```
#### 聊天室：

```
//创建
PolyvChatManager chatManager = new PolyvChatManager();
//添加连接状态监听器
chatManager.addConnectStatusListener(PolyvConnectStatusListener);
//添加信息监听器
chatManager.addNewMessageListener(new <font color="#dd0000">PolyvNewMessageListener2</font>() {
    @Override
    public void onNewMessage(String message, String event, String socketListen) {
        if (PolyvChatManager.SE_CUSTOMMESSAGE.equals(socketListen)) {
            //自定义信息
        } else {
            //非自定义信息
        }        
    }

    @Override
    public void onDestroy() {
    }
});
//登录
chatManager.login(userId, roomId, nickName);
//退出时需要销毁
chatManager.destroy();
```






