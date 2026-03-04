# JSBridge原理
JSBridge 是 Hybrid 应用中的核心机制，它充当了 JavaScript 运行环境（WebView） 与 原生代码（Native，即 iOS/Android 系统层） 之间的通信桥梁。其核心目标就是实现 双向调用：
- JavaScript 调用 Native（简称 Js -> Native）
- Native 调用 JavaScript（简称 Native -> Js）

## 一、Js 调用 Native 的原理
JavaScript 运行在 WebView 的沙箱环境中，无法直接访问系统能力（如摄像头、蓝牙等），所以需要一种方式让 Js 代码能“穿透”到 Native 层。主要有两种主流的实现方式：

### 拦截 URL Scheme（适用于早期及兼容性方案）
原理：
在 WebView 中发起的网络请求（如 location.href、iframe.src、Ajax）都会被 Native 层的拦截器捕获。Native 可以解析 URL 中的参数，识别出这是 Js 想要发起的调用。

步骤：
Js 创建一个隐藏的 iframe，将其 src 设置为一个自定义的 URL，例如：
```js
var iframe = document.createElement('iframe');
iframe.style.display = 'none';
iframe.src = 'jsbridge://methodName?param1=value1&param2=value2';
document.documentElement.appendChild(iframe);
setTimeout(function() { document.documentElement.removeChild(iframe); }, 0);
```
Native 层（iOS 的 UIWebViewDelegate 或 Android 的 WebViewClient）会拦截这次请求，解析 URL 的 scheme（jsbridge://）、host（methodName）和 query 参数。
Native 执行对应的方法（如打开摄像头），然后将结果通过 Native 调用 Js 的方式返回。

优点：兼容性极好（所有 WebView 都支持拦截请求）。
缺点：URL 长度有限制，且因为是网络请求，性能稍差；只能使用 get 方式传递简单字符串参数。

### 注入 JavaScript API（现代主流方案）
原理：
Native 在 WebView 初始化时，向 window 对象上注入一个全局对象（如 window.NativeBridge），该对象的属性或方法实际上是由 Native 实现的。Js 直接调用这些方法，Native 就能在方法被调用时收到通知。

步骤：

Android（4.4+）：使用 addJavascriptInterface 注解将一个 Java 对象注入到 WebView 的 Js 上下文中。
```java
webView.addJavascriptInterface(new NativeBridge(), "NativeBridge");

public class NativeBridge {
    @JavascriptInterface
    public void openCamera(String params) {
        // 原生代码实现
    }
}
```
Js 调用：window.NativeBridge.openCamera('{...}')

iOS（7+）：使用 JavaScriptCore 框架（或后来的 WKWebView 的 WKScriptMessageHandler）。

```swift
// 使用 JavaScriptCore
JSContext *context = [webView valueForKeyPath:@"documentView.webView.mainFrame.javaScriptContext"];
context[@"NativeBridge"] = ^(JSValue *params) {
  // 原生代码实现
};
```
Js 调用：NativeBridge('{...}') 或通过对象属性调用。


优点：调用直接、高效，可以传递复杂对象（会自动序列化）。
缺点：Android 4.2 以下版本有安全漏洞（需配合 @JavascriptInterface 限制），iOS 7 以下不支持 JavaScriptCore，但目前已基本无影响。

## 二、Native 调用 Js 的原理
Native 调用 Js 相对简单，因为 WebView 提供了直接执行 Js 代码的能力。

### Android 方案
- loadUrl（旧式）：
```java
webView.loadUrl("javascript:alert('hello')");
```
缺点：无法获取执行结果，且会刷新页面（实际不会，但会引起视觉闪烁）。

- evaluateJavascript（Android 4.4+）：
```java
webView.evaluateJavascript("javascript:callback(123)", new ValueCallback<String>() {
    @Override
    public void onReceiveValue(String value) {
        // 接收 Js 返回值
    }
});
```

### iOS 方案
- UIWebView：
```
NSString *result = [webView stringByEvaluatingJavaScriptFromString:@"callback(123)"];
```

- WKWebView：
```swift
webView.evaluateJavaScript("callback(123)") { (result, error) in
  // 处理返回值
}
```
通过以上方法，Native 可以直接调用预先在 Js 中定义好的函数，并传递参数。

## 三、双向调用的通信协议设计
为了实现复杂的异步调用和回调，单纯的单向调用还不够。通常 JSBridge 会设计一套 消息队列 + 回调 ID 的机制。

### Js 调用 Native 并接收回调的流程
假设 Js 需要调用 Native 的 takePhoto 方法，并在拍照完成后获得照片数据。

Js 端逻辑：

维护一个自增的 callbackId 和一个回调函数映射表 responseCallbacks。

调用时生成一个唯一 callbackId，将回调函数存入映射表。

构造消息对象 { handler: 'takePhoto', data: {...}, callbackId: 123 }，通过注入的 API 或 URL 发送给 Native。

Native 处理完成后，调用 Js 的某个全局方法（如 window._handleMessageFromNative），并携带同样的 callbackId 和结果数据。

Js 根据 callbackId 从映射表中取出回调函数并执行。


Native 端逻辑：

解析 Js 传来的消息，根据 handler 执行对应的原生操作。

操作完成后，构造响应消息 { callbackId: 123, data: {...} }，通过 evaluateJavascript 调用 Js 的 window._handleMessageFromNative(response)。

这样就完成了一次带回调的 Js->Native 调用。

### Native 主动调用 Js 并接收回调
同理，Native 也可以主动调用 Js 方法，Js 执行后通过上述机制将结果返回给 Native。

## 四、整体工作流程示例
假设我们有一个 JSBridge 库，初始化后：

Native 注入 Bridge 对象
Native 在 WebView 加载完成后，向 window 注入一个对象，例如 window.JSBridge，该对象有一个 callNative 方法。

Js 注册 Native 方法
Js 调用 JSBridge.registerHandler('takePhoto', callback) 来注册一个处理函数（这个函数实际上是在 Js 端等待 Native 调用的，或者是用来接收 Native 返回结果的）。

Js 调用 Native 方法
Js 调用 JSBridge.callNative('takePhoto', { quality: 80 }, function(result) { console.log(result); })。

callNative 内部生成一个回调 ID，将回调函数存入映射表。

通过 window.JSBridge.callNative 直接调用 Native 注入的方法（参数中包含 callbackId）。

Native 端收到调用，执行对应原生代码，完成后通过 evaluateJavascript 调用 Js 的 JSBridge._handleMessageFromNative，传入 callbackId 和数据。

Js 端的 _handleMessageFromNative 根据 callbackId 找到回调并执行。

Native 主动调用 Js 方法
Native 直接执行 evaluateJavascript 调用 Js 中注册的函数，或者通过 JSBridge 的类似机制进行调用。

## 五、总结
JSBridge 的核心原理可以概括为：

Js -> Native：

注入 API：Native 向 Js 上下文注入全局对象/方法，Js 直接调用。

拦截 URL：Js 发起自定义 URL 请求，Native 拦截解析。

Native -> Js：

直接通过 WebView 的 evaluateJavascript 执行 Js 代码。

通信协议：

通过 callbackId 实现异步回调，保证调用的结果能够正确返回。