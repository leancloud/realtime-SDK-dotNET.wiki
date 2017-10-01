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

## 替换内置类库

下面给出使用 [https://github.com/sta/websocket-sharp](https://github.com/sta/websocket-sharp) 替换 [https://github.com/NVentimiglia/Websockets.PCL](https://github.com/NVentimiglia/Websockets.PCL) 在 Windows 运行时上自定义 websocket 的代码：

```cs
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using WebSocketSharp;
using UnityEngine;


namespace LeanCloud.Demo
{
    public class MyWebSocketClient : IWebSocketClient
    {
        WebSocket ws;
        public bool IsOpen
        {
            get
            {
                if (ws == null) { return false; }
                return ws.IsAlive;
            }
        }

        public event Action<int, string, string> OnClosed;
        public event Action<string> OnError;
        public event Action<string> OnLog;
        public event Action<string> OnMessage;
        public event Action OnOpened;

        public void Close()
        {
            ws.CloseAsync();
            ws.OnOpen -= OnOpen;
            ws.OnMessage -= OnWebSokectMessage;
            ws.OnClose -= OnClose;
        }

        public void Open(string url, string protocol = null)
        {
            ws = new WebSocket(url);
            ws.OnOpen += OnOpen;
            ws.OnMessage += OnWebSokectMessage;
            ws.OnClose += OnClose;
            ws.ConnectAsync();
        }

        private void OnClose(object sender, CloseEventArgs e)
        {
            AVRealtime.PrintLog("Unity websocket closed without parameters.");
            if (this.OnClosed != null)
                this.OnClosed(e.Code, e.Reason, "");
        }

        private void OnWebSokectMessage(object sender, MessageEventArgs e)
        {
            if (this.OnMessage != null)
                this.OnMessage(e.Data);
        }

        private void OnOpen(object sender, EventArgs e)
        {
            if (this.OnOpened != null)
                this.OnOpened();
        }

        public void Send(string message)
        {
            if (this.IsOpen)
            {
                ws.SendAsync(message, (b) =>
                {

                });
            }

        }
    }
}

```

使用它的代码如下：

```cs
AVRealtime realtime; = new AVRealtime(new AVRealtime.Configuration()
{
    ApplicationId = "",
    ApplicationKey = "",
    WebSocketClient = new MyWebSocketClient()
});
```

这样就可以避免某一些特殊的平台因为 websocket 类库不支持而导致无法使用 LeanCloud 的问题了。







