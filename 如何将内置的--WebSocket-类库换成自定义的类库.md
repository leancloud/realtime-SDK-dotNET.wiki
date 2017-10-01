首先，针对 C# 能用的 WebSocket 客户端类库比较流行的有如下几种：

- [https://github.com/sta/websocket-sharp](https://github.com/sta/websocket-sharp)
- [https://github.com/NVentimiglia/Websockets.PCL](https://github.com/NVentimiglia/Websockets.PCL)
- [https://github.com/kerryjiang/WebSocket4Net](https://github.com/kerryjiang/WebSocket4Net)

而为了统一，当前 SDK 内部为了统一，在非 Unity 运行时上选择[https://github.com/NVentimiglia/Websockets.PCL](https://github.com/NVentimiglia/Websockets.PCL) 作为内置的类库，而在 Unity 上选择 [https://github.com/sta/websocket-sharp](https://github.com/sta/websocket-sharp)，但是也都提供给开发者替换自定义 websocket 的方法。

支持的平台\类库|websocket-sharp|Websockets.PCL|WebSocket4Net
--|--|--|--
Winodws XP | ✅   | ❌  | ✅ 
Windows 7 | ✅  | ❌  | ✅ 
Windows 8 | ✅ | ✅ | ✅
Windows 8.1 | ✅ | ✅ | ✅
Windows 10 | ✅ | ✅ | ✅
Unity3D | ✅ | ❌ | ✅

## 替换成自定义的 websocket 方法如下：






