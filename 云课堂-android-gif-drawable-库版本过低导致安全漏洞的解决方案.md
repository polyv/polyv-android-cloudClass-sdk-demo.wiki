在某些安全漏洞检测中，会发现云课堂存在 android-gif-drawable 版本过低导致的安全漏洞问题。为了修复该问题，开发者可以参考以下方案处理。

#### 解决方案

将原有的 android-gif-drawable 库直接升级为1.2.18 版本。

**注：开发者需设置minSdkVersion>=17**

具体步骤如下：
1. 打开commonui/build.gradule依赖文件，修改如下：

```
dependencies{
    //1. 排除android-gif-drawable
    api (''com.easefun.polyv:polyvSDKCloudClass:0.16.3'){
    
          exclude group:'pl.droidsonroids.gif',module:'android-gif-drawable'
    }
    //2. 添加1.2.18 的android-gif-drawable 依赖
   api 'pl.droidsonroids.gif',module:'android-gif-drawable:1.2.18'
}
```



