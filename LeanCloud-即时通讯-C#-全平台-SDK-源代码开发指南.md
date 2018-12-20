## 通讯协议

[avoscloud-push/doc](https://github.com/leancloud/avoscloud-push/tree/develop/push-server/doc)

## 项目划分

### LeanCloud.Realtime.NetCore.sln 开发便捷

在 Mac OS 上使用 Visual Studio for Mac 打开 `/LeanCloud.Realtime/LeanCloud.Realtime.NetCore.sln` 可以比较方便地在 Mac OS 上开发。

### LeanCloud.Realtime.sln 包含其他平台的源码和编译环境

`LeanCloud.Realtime.sln` 包含如下几个平台：

项目名称|文件名称|对应平台
--|--|--
LeanCloud.Realtime.Portable|LeanCloud.Realtime.Portable.csproj|Windows Classical Desktop & WPF
LeanCloud.Realtime.Unity.NetFx35 |LeanCloud.Realtime.Unity.NetFx35.csproj|Unity Mono 3.5 以下
LeanCloud.Realtime.Unity| LeanCloud.Realtime.Unity.csproj | Unity Mono 4.5 以上


### 如何实现一套代码支持所有 C# 运行时

使用的基本技巧如下：

1. 共同的类库例如 System 直接使用源码文件的共享
2. 如果出现了某一个内置的类库在 Unity 上没有，而在 Portable 上有，则使用[预编译符号](https://docs.microsoft.com/zh-cn/dotnet/csharp/language-reference/preprocessor-directives/preprocessor-if)
3. 如果上述 2 解决不了，那就采用定义一个统一的接口，然后让不同平台实现对应的接口参考：[realtime-SDK-dotNET/LeanCloud.Realtime/Internal/WebSocket/](https://github.com/leancloud/realtime-SDK-dotNET/tree/master/LeanCloud.Realtime/Internal/WebSocket)


## 文件夹和文件的划分

1. `Internal` 默认包含的是不对开发者提供的内部访问类，例如一些拓展方法和 App Router 等内部逻辑需要用到的自定义类型
2. `Public` 默认包含的就是 SDK 提供的开发者可以直接调用和访问的类型以及方法

## 类型描述

### 公开类型

类名|功能|
--|--
AVRealtime|长连接管理类，初始化类
AVIMClient|客户端对象
AVIMConversation|对话类
AVIMConversationQuery|对话查询类
IAVIMMessage|标准消息接口，所有消息都必须实现这个接口
AVIMMessage|内置的消息基类，并不是所有消息都必须继承自它，但是它满足大部分需求
AVIMTypedMessage|内置的多媒体消息基类
AVIMTextMessage|内置文本消息类，包含一个字符串的消息
AVIMImageMessage|内置的图片消息类
AVIMAudioMessage|内置的语音文件消息类
AVIMVideoMessage|内置的视频文件消息类
AVIMLocationMessage|内置的地理位置消息类
AVIMFileMessage|内置的文件消息
IAVIMListener|监听通讯协议的 op 和 cmd 字段，用这俩字段来区分实时通信协议的接口

### 私有类型

按照文件夹的名字有如下定义：


`Command` 文件夹下所有的类型都是针对通讯协议的操作，例如 `MessageCommand` 就是发消息的时候，需要实例化的类型，然后在 `AVIMCommandRunner` 调用 `RunCommandAsync` 就可以发送一条消息了。以此类推，其他的带有 `Command` 后缀的都是针对通讯协议的封装。

`DateEngine` 是封装了一些拓展方法针对字典，时间等类型的拓展使用。

`Message` 里面是消息子类化的实现，与 `AVObject` 的子类化差不多。

`Router` 里面是针对 RTM Router 的实现，每一个 App 去请求 RTM Router 才能获得正确的 WebSocket 地址，SDK 去建立与这个地址的长连接。

`Timer` 针对所有平台实现的统一的定时器类，用来做心跳包发送的。

`WebSocket` 文件夹里面定义了一个标准的 WebSocket 的接口和不同平台的实现。


### 架构设计

架构上有一些还没有优化的地方，例如 AVRealtime 这个对象实际上可以隐藏掉，初始化应该依赖于存储的初始化即可，现在缺乏更新的动力，因为用户量较少。

另外从严格意义上说：

1. 依赖注入是会经常看见的一种方式，例如 `AVIMCommandRunner` 的构造函数就一定需要传入一个 `IWebSocketClient` 的实例。
2. 分层上只要区分内部类和公开类就可以，SDK 的内部无需太多层级，从用户输入到发送到服务端一般只有三层：用户输入 -> 公开类  -> 私有类型 -> 服务端

### 待完善的地方

1. 自动重连是个很麻烦的问题，Unity 适配的设备太多，尤其是当前依赖的 WebSocket 库本身也不完善。
2. AVRealtime 对象可以考虑移除，或者隐藏，初始化全都走 AVClient 的初始化
3. 本地消息缓存没有做，但是游戏里面一般都会有消息缓存，因为消息的数量在游戏当中太大， 完全依赖服务端每次更新去拉取还是不太好用。
4. **C# 所有的通讯协议并没有使用 Protobuf**
5. ReactiveX 和 Builder 模式的支持没做完（Builder 模式可以参考 `AVIMConversationBuilder`）


## 发布流程

1. 打开[https://leansdk.visualstudio.com/LeanCloud-dotNet-SDK/_build?definitionId=11](https://leansdk.visualstudio.com/LeanCloud-dotNet-SDK/_build?definitionId=11)

2. 找到 [Realtime-Unity-Github](https://leansdk.visualstudio.com/LeanCloud-dotNet-SDK/_build?definitionId=11) 和 [Realtime-Nuget](https://leansdk.visualstudio.com/LeanCloud-dotNet-SDK/_build?definitionId=18)

[Realtime-Unity-Github] 是给 Unity 使用的即时通信 SDK，它会将 SDK 包含的 Dlls 发布到[leancloud/realtime-SDK-dotNET/releases](https://github.com/leancloud/realtime-SDK-dotNET/releases)

而 [Realtime-Nuget](https://leansdk.visualstudio.com/LeanCloud-dotNet-SDK/_build?definitionId=18) 则会将 SDK 发布到微软的 Nuget 上