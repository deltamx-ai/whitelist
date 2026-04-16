# Capacitor Sandboxed WebView Plugin — Whitelist for Native Functions

## Architecture Overview

```
┌─────────────────────────────────────┐
│  Main Capacitor WebView             │
│  (your app - full plugin access)    │
│         │                           │
│    InAppBrowser.open()              │
│         ▼                           │
│  ┌──────────────────────────────┐   │
│  │ Second WebView (your site)   │   │
│  │ (full or partial access)     │   │
│  │        │                     │   │
│  │   open third-party site      │   │
│  │        ▼                     │   │
│  │ ┌────────────────────────┐   │   │
│  │ │ Third WebView          │   │   │
│  │ │ (SANDBOXED - whitelist │   │   │
│  │ │  controlled access)    │   │   │
│  │ └────────────────────────┘   │   │
│  └──────────────────────────────┘   │
└─────────────────────────────────────┘
```

The standard InAppBrowser does **not** inject the Capacitor bridge, so by default third-party sites can't call native plugins at all. If you want to **selectively expose** some plugins to the third webview, you need a custom native plugin that:

1. Creates a managed WKWebView (iOS) / WebView (Android)
2. Injects a **sandboxed bridge** that only exposes whitelisted plugin methods
3. Proxies allowed calls back to the real Capacitor plugin layer

---

## Step 1: Define the whitelist config (TypeScript)

```typescript
// src/plugins/sandboxed-webview/definitions.ts
export interface SandboxedWebViewPlugin {
  open(options: SandboxedWebViewOptions): Promise<void>;
  close(): Promise<void>;
}

export interface SandboxedWebViewOptions {
  url: string;
  /** Plugin methods the third-party site CAN access */
  allowedPlugins: PluginPermission[];
}

export interface PluginPermission {
  /** Plugin name, e.g. "Geolocation", "Camera" */
  plugin: string;
  /** Specific methods allowed. Empty = all methods of this plugin */
  methods?: string[];
}

// Usage example:
// SandboxedWebView.open({
//   url: 'https://third-party.com',
//   allowedPlugins: [
//     { plugin: 'Geolocation', methods: ['getCurrentPosition'] },
//     // Camera is NOT listed → blocked
//     // Filesystem is NOT listed → blocked
//   ]
// });
```

---

## Step 2: Register the plugin (TypeScript)

```typescript
// src/plugins/sandboxed-webview/index.ts
import { registerPlugin } from '@capacitor/core';
import type { SandboxedWebViewPlugin } from './definitions';

const SandboxedWebView = registerPlugin<SandboxedWebViewPlugin>('SandboxedWebView');
export * from './definitions';
export { SandboxedWebView };
```

---

## Step 3: iOS Native Plugin (Swift)

```swift
// ios/App/App/SandboxedWebViewPlugin.swift

import Capacitor
import WebKit

@objc(SandboxedWebViewPlugin)
public class SandboxedWebViewPlugin: CAPPlugin, WKScriptMessageHandler {

    private var sandboxedWebView: WKWebView?
    private var allowedPlugins: [[String: Any]] = []

    @objc func open(_ call: CAPPluginCall) {
        guard let urlString = call.getString("url"),
              let url = URL(string: urlString) else {
            call.reject("Invalid URL")
            return
        }

        // Parse the whitelist
        self.allowedPlugins = call.getArray("allowedPlugins", [String: Any].self) ?? []

        DispatchQueue.main.async {
            self.createSandboxedWebView(url: url)
            call.resolve()
        }
    }

    @objc func close(_ call: CAPPluginCall) {
        DispatchQueue.main.async {
            self.sandboxedWebView?.removeFromSuperview()
            self.sandboxedWebView = nil
            call.resolve()
        }
    }

    private func createSandboxedWebView(url: URL) {
        let config = WKWebViewConfiguration()
        let contentController = WKUserContentController()

        // Inject the sandboxed bridge JS
        let bridgeScript = WKUserScript(
            source: generateBridgeJS(),
            injectionTime: .atDocumentStart,
            forMainFrameOnly: true
        )
        contentController.addUserScript(bridgeScript)

        // Listen for plugin calls from the sandboxed webview
        contentController.add(self, name: "sandboxedBridge")

        config.userContentController = contentController

        guard let parentView = self.bridge?.viewController?.view else { return }

        let webView = WKWebView(frame: parentView.bounds, configuration: config)
        webView.autoresizingMask = [.flexibleWidth, .flexibleHeight]
        parentView.addSubview(webView)

        webView.load(URLRequest(url: url))
        self.sandboxedWebView = webView
    }

    /// Generate JS that exposes only whitelisted plugins
    private func generateBridgeJS() -> String {
        // Build the whitelist lookup in JS
        var allowedMap = "{"
        for entry in allowedPlugins {
            guard let pluginName = entry["plugin"] as? String else { continue }
            if let methods = entry["methods"] as? [String] {
                let methodsStr = methods.map { "\"\($0)\"" }.joined(separator: ",")
                allowedMap += "\"\(pluginName)\":[\(methodsStr)],"
            } else {
                allowedMap += "\"\(pluginName)\":\"*\","  // all methods allowed
            }
        }
        allowedMap += "}"

        return """
        (function() {
            const ALLOWED = \(allowedMap);

            const pendingCalls = {};
            let callId = 0;

            // Create a fake Capacitor-like API
            window.Capacitor = {
                Plugins: new Proxy({}, {
                    get: function(target, pluginName) {
                        return new Proxy({}, {
                            get: function(target, methodName) {
                                return function(options) {
                                    return new Promise(function(resolve, reject) {
                                        // Check whitelist
                                        const allowed = ALLOWED[pluginName];
                                        if (!allowed) {
                                            reject(new Error(
                                                'Plugin ' + pluginName + ' is not available'
                                            ));
                                            return;
                                        }
                                        if (allowed !== '*'
                                            && allowed.indexOf(methodName) === -1) {
                                            reject(new Error(
                                                'Method ' + pluginName + '.'
                                                + methodName + ' is not available'
                                            ));
                                            return;
                                        }

                                        // Send to native
                                        const id = ++callId;
                                        pendingCalls[id] = { resolve: resolve, reject: reject };

                                        window.webkit.messageHandlers.sandboxedBridge.postMessage({
                                            callId: id,
                                            plugin: pluginName,
                                            method: methodName,
                                            options: options || {}
                                        });
                                    });
                                };
                            }
                        });
                    }
                }),
                isNativePlatform: function() { return true; }
            };

            // Native calls this to return results
            window.__sandboxedBridgeCallback = function(callId, success, data) {
                const pending = pendingCalls[callId];
                if (!pending) return;
                delete pendingCalls[callId];
                if (success) {
                    pending.resolve(data);
                } else {
                    pending.reject(new Error(data.message || 'Plugin call failed'));
                }
            };
        })();
        """
    }

    // MARK: - WKScriptMessageHandler

    public func userContentController(
        _ userContentController: WKUserContentController,
        didReceive message: WKScriptMessage
    ) {
        guard message.name == "sandboxedBridge",
              let body = message.body as? [String: Any],
              let callId = body["callId"] as? Int,
              let pluginName = body["plugin"] as? String,
              let methodName = body["method"] as? String else {
            return
        }

        let options = body["options"] as? [String: Any] ?? [:]

        // Double-check whitelist on native side (defense in depth)
        guard isAllowed(plugin: pluginName, method: methodName) else {
            sendCallback(callId: callId, success: false,
                         data: ["message": "Permission denied: \(pluginName).\(methodName)"])
            return
        }

        // Forward to the real Capacitor plugin
        guard let bridge = self.bridge,
              let plugin = bridge.plugin(withName: pluginName) else {
            sendCallback(callId: callId, success: false,
                         data: ["message": "Plugin \(pluginName) not found"])
            return
        }

        let selector = NSSelectorFromString("\(methodName):")
        guard plugin.responds(to: selector) else {
            sendCallback(callId: callId, success: false,
                         data: ["message": "Method \(methodName) not found"])
            return
        }

        // Create a CAPPluginCall that proxies the result back
        let proxyCall = CAPPluginCall(
            callbackId: "sandboxed-\(callId)",
            options: options,
            success: { [weak self] result in
                self?.sendCallback(callId: callId, success: true,
                                   data: result?.data ?? [:])
            },
            error: { [weak self] error in
                self?.sendCallback(callId: callId, success: false,
                                   data: ["message": error?.localizedDescription ?? "Unknown error"])
            }
        )

        plugin.perform(selector, with: proxyCall)
    }

    private func isAllowed(plugin: String, method: String) -> Bool {
        for entry in allowedPlugins {
            guard let name = entry["plugin"] as? String, name == plugin else { continue }
            if let methods = entry["methods"] as? [String] {
                return methods.contains(method)
            }
            return true // no methods restriction = all allowed
        }
        return false
    }

    private func sendCallback(callId: Int, success: Bool, data: [String: Any]) {
        guard let jsonData = try? JSONSerialization.data(withJSONObject: data),
              let jsonStr = String(data: jsonData, encoding: .utf8) else {
            return
        }

        let js = "window.__sandboxedBridgeCallback(\(callId), \(success), \(jsonStr));"
        DispatchQueue.main.async {
            self.sandboxedWebView?.evaluateJavaScript(js, completionHandler: nil)
        }
    }
}
```

---

## Step 4: Android Native Plugin (Kotlin)

```kotlin
// android/app/src/main/java/com/yourapp/SandboxedWebViewPlugin.kt

package com.yourapp

import android.webkit.JavascriptInterface
import android.webkit.WebView
import android.webkit.WebViewClient
import com.getcapacitor.*
import com.getcapacitor.annotation.CapacitorPlugin
import org.json.JSONArray
import org.json.JSONObject

@CapacitorPlugin(name = "SandboxedWebView")
class SandboxedWebViewPlugin : Plugin() {

    private var sandboxedWebView: WebView? = null
    private var allowedPlugins: MutableList<PluginPermission> = mutableListOf()

    data class PluginPermission(
        val plugin: String,
        val methods: List<String>?  // null = all methods allowed
    )

    @PluginMethod
    fun open(call: PluginCall) {
        val url = call.getString("url") ?: run {
            call.reject("URL required")
            return
        }

        // Parse whitelist
        allowedPlugins.clear()
        val allowedArray = call.getArray("allowedPlugins", JSONArray())
        for (i in 0 until allowedArray.length()) {
            val obj = allowedArray.getJSONObject(i)
            val pluginName = obj.getString("plugin")
            val methods = if (obj.has("methods")) {
                val arr = obj.getJSONArray("methods")
                (0 until arr.length()).map { arr.getString(it) }
            } else null
            allowedPlugins.add(PluginPermission(pluginName, methods))
        }

        activity.runOnUiThread {
            createSandboxedWebView(url)
            call.resolve()
        }
    }

    @PluginMethod
    fun close(call: PluginCall) {
        activity.runOnUiThread {
            sandboxedWebView?.let {
                (it.parent as? android.view.ViewGroup)?.removeView(it)
                it.destroy()
            }
            sandboxedWebView = null
            call.resolve()
        }
    }

    private fun createSandboxedWebView(url: String) {
        val webView = WebView(activity)
        webView.settings.javaScriptEnabled = true
        webView.settings.domStorageEnabled = true

        // Add the sandboxed bridge interface
        webView.addJavascriptInterface(
            SandboxedBridgeInterface(),
            "SandboxedNativeBridge"
        )

        webView.webViewClient = object : WebViewClient() {
            override fun onPageStarted(
                view: WebView?,
                url: String?,
                favicon: android.graphics.Bitmap?
            ) {
                super.onPageStarted(view, url, favicon)
                // Inject bridge JS before page scripts run
                view?.evaluateJavascript(generateBridgeJS(), null)
            }
        }

        activity.addContentView(
            webView,
            android.widget.FrameLayout.LayoutParams(
                android.widget.FrameLayout.LayoutParams.MATCH_PARENT,
                android.widget.FrameLayout.LayoutParams.MATCH_PARENT
            )
        )

        webView.loadUrl(url)
        sandboxedWebView = webView
    }

    private fun generateBridgeJS(): String {
        val allowedJson = JSONObject()
        for (perm in allowedPlugins) {
            if (perm.methods != null) {
                allowedJson.put(perm.plugin, JSONArray(perm.methods))
            } else {
                allowedJson.put(perm.plugin, "*")
            }
        }

        return """
        (function() {
            var ALLOWED = $allowedJson;
            var pendingCalls = {};
            var callId = 0;

            window.Capacitor = {
                Plugins: new Proxy({}, {
                    get: function(t, pluginName) {
                        return new Proxy({}, {
                            get: function(t, methodName) {
                                return function(options) {
                                    return new Promise(function(resolve, reject) {
                                        var allowed = ALLOWED[pluginName];
                                        if (!allowed) {
                                            reject(new Error(pluginName + ' is not available'));
                                            return;
                                        }
                                        if (allowed !== '*'
                                            && allowed.indexOf(methodName) === -1) {
                                            reject(new Error(
                                                pluginName + '.' + methodName
                                                + ' is not available'
                                            ));
                                            return;
                                        }
                                        var id = ++callId;
                                        pendingCalls[id] = {resolve: resolve, reject: reject};
                                        SandboxedNativeBridge.postMessage(JSON.stringify({
                                            callId: id,
                                            plugin: pluginName,
                                            method: methodName,
                                            options: options || {}
                                        }));
                                    });
                                };
                            }
                        });
                    }
                }),
                isNativePlatform: function() { return true; }
            };

            window.__sandboxedBridgeCallback = function(callId, success, data) {
                var p = pendingCalls[callId];
                if (!p) return;
                delete pendingCalls[callId];
                if (success) p.resolve(data);
                else p.reject(new Error(data.message || 'Plugin call failed'));
            };
        })();
        """
    }

    inner class SandboxedBridgeInterface {
        @JavascriptInterface
        fun postMessage(messageJson: String) {
            val msg = JSONObject(messageJson)
            val callId = msg.getInt("callId")
            val pluginName = msg.getString("plugin")
            val methodName = msg.getString("method")
            val options = msg.optJSONObject("options") ?: JSONObject()

            // Double-check whitelist on native side
            if (!isAllowed(pluginName, methodName)) {
                sendCallback(callId, false,
                    JSONObject().put("message", "Permission denied"))
                return
            }

            // Forward to real Capacitor plugin via the bridge
            val plugin = bridge.getPlugin(pluginName)
            if (plugin == null) {
                sendCallback(callId, false,
                    JSONObject().put("message", "Plugin not found"))
                return
            }

            // Build a PluginCall and invoke
            val savedCall = PluginCall(
                bridge.msgHandler, pluginName, callId.toString(),
                JSObject.fromJSONObject(options)
            )

            // Handle result via callback
            savedCall.setKeepAlive(false)
            plugin.instance.handle(savedCall)
        }
    }

    private fun isAllowed(plugin: String, method: String): Boolean {
        return allowedPlugins.any { perm ->
            perm.plugin == plugin && (perm.methods == null || method in perm.methods)
        }
    }

    private fun sendCallback(callId: Int, success: Boolean, data: JSONObject) {
        activity.runOnUiThread {
            sandboxedWebView?.evaluateJavascript(
                "window.__sandboxedBridgeCallback($callId, $success, $data);",
                null
            )
        }
    }
}
```

---

## Step 5: Usage from your app

```typescript
import { SandboxedWebView } from './plugins/sandboxed-webview';

// Open a third-party site with restricted access
await SandboxedWebView.open({
  url: 'https://third-party-site.com',
  allowedPlugins: [
    // Only allow geolocation (getCurrentPosition only, not watchPosition)
    { plugin: 'Geolocation', methods: ['getCurrentPosition'] },
    // Allow all Device plugin methods
    { plugin: 'Device' },
    // Everything else (Camera, Filesystem, etc.) is BLOCKED
  ]
});

// Later, close it
await SandboxedWebView.close();
```

---

## Key Design Decisions

| Concern              | How it's handled                                                                                          |
| -------------------- | --------------------------------------------------------------------------------------------------------- |
| **Defense in depth** | Whitelist checked in JS (fast reject) AND on native side (can't bypass)                                   |
| **No bridge leak**   | Third webview gets a *fake* `window.Capacitor` with only proxied methods — never touches the real bridge  |
| **Blocked = clean error** | Blocked calls reject with a clear error, not a silent failure                                        |
| **Extensible**       | Add new plugins to the whitelist array without changing native code                                        |

---

## Alternative: Zero native access

If the third-party site should have **zero** native access, just use the standard InAppBrowser — it doesn't inject the Capacitor bridge at all:

```typescript
import { InAppBrowser } from '@capacitor/inappbrowser';

// This webview has NO Capacitor access by default
await InAppBrowser.open({ url: 'https://third-party.com' });
```

The custom plugin approach above is only needed when you want **partial** access (some plugins yes, others no).
