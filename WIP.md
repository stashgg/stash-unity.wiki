# Building Native WebView Plugins for Unity

This comprehensive tutorial teaches you how to build native iOS and Android plugins for Unity from scratch. You'll learn to create a payment checkout system using native WebViews, but the techniques apply to any Unity-native integration.

**What you'll build:** A complete native plugin system that displays web content in native dialogs with bidirectional communication between Unity, native code, and JavaScript.

**No repository required:** This tutorial is completely self-contained. You'll write every file from scratch.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Architecture Overview](#architecture-overview)
3. [Project Setup](#project-setup)
4. [Building the iOS Plugin](#building-the-ios-plugin)
5. [Building the Android Plugin](#building-the-android-plugin)
6. [Creating the Unity Wrapper](#creating-the-unity-wrapper)
7. [Testing Your Plugin](#testing-your-plugin)
8. [Troubleshooting](#troubleshooting)

---

## Prerequisites

### What You Need to Know

- **C#** - Unity scripting (intermediate level)
- **Objective-C/C++** - iOS development (basic level)
- **Java** - Android development (basic level)
- **Unity Native Plugins** - Understanding of P/Invoke and JNI (we'll cover this)

### Required Software

#### General
- **Unity 2019.4+** (LTS version recommended)
- A code editor (Visual Studio Code, JetBrains Rider, or similar)

#### For iOS Development
- **macOS** (iOS plugins can only be built on Mac)
- **Xcode 12.0+** with Command Line Tools
- Valid Apple Developer account (for device testing)

#### For Android Development
- **Android Studio** or Android Command Line Tools
- **Android SDK API 21+** (Android 5.0 Lollipop or higher)
- **Java Development Kit (JDK) 8 or 11**

### Optional but Helpful
- Git for version control
- Android device or emulator for testing
- iOS device for testing (simulator works for basic testing)

---

## Architecture Overview

We'll build a three-layer architecture that enables seamless communication between Unity, native platforms, and web content.

### The Three Layers

```
┌─────────────────────────────────────────────────────────────┐
│                     Layer 1: Unity (C#)                     │
│                                                             │
│  • Game logic and UI                                        │
│  • Cross-platform wrapper class                            │
│  • Event-based callback system                             │
└──────────────────────┬──────────────────────────────────────┘
                       │
            ┌──────────┴──────────┐
            │                     │
┌───────────▼─────────┐  ┌────────▼──────────────┐
│  Layer 2: iOS       │  │  Layer 2: Android     │
│  (Objective-C++)    │  │  (Java)               │
│                     │  │                       │
│  • Native UI        │  │  • Native UI          │
│  • WebView setup    │  │  • WebView setup      │
│  • Gesture handling │  │  • Gesture handling   │
└─────────┬───────────┘  └────────┬──────────────┘
          │                       │
┌─────────▼───────────────────────▼──────────────┐
│         Layer 3: Web Content (JavaScript)      │
│                                                 │
│  • Payment UI (or any web content)             │
│  • JavaScript SDK (window.stash_sdk)           │
│  • Communicates back to native layer           │
└─────────────────────────────────────────────────┘
```

### Communication Patterns

#### 1. Unity → Native Code

**iOS:** Platform Invoke (P/Invoke)
```csharp
[DllImport("__Internal")]
private static extern void openWebView(string url);
```

**Android:** Java Native Interface (JNI)
```csharp
AndroidJavaObject plugin = new AndroidJavaClass("com.example.Plugin")
    .CallStatic<AndroidJavaObject>("getInstance");
plugin.Call("openWebView", url);
```

#### 2. Native Code → Unity

Both platforms use `UnitySendMessage()`:
```csharp
// Unity receives this
public void OnNativeCallback(string message) {
    Debug.Log("Received: " + message);
}
```

**iOS sends:**
```objective-c
UnitySendMessage("GameObjectName", "OnNativeCallback", "Success");
```

**Android sends:**
```java
UnityPlayer.UnitySendMessage("GameObjectName", "OnNativeCallback", "Success");
```

#### 3. JavaScript → Native Code

**iOS:** WKWebView message handlers
```javascript
window.webkit.messageHandlers.myHandler.postMessage('data');
```

**Android:** JavaScript Interface
```javascript
window.AndroidInterface.myMethod('data');
```

### Why Native Plugins?

1. **Security:** Native WebViews leverage OS-level security (Keychain, KeyStore)
2. **Performance:** Hardware-accelerated rendering, separate memory management
3. **Platform Features:** Access to Apple Pay, Google Pay, biometric auth, etc.
4. **Web Standards:** Full support for modern JavaScript, CSS, and WebGL
5. **Compliance:** Proper certificate validation and sandboxing

---

## Project Setup

### Step 1: Create Unity Project Structure

Create a new Unity project or use an existing one. Create this folder structure:

```
Assets/
  Plugins/
    iOS/                    # iOS native code
    Android/                # Android native code
  Scripts/
    NativeWebView/          # Unity C# wrapper
  Editor/
    PostProcessors/         # Build automation scripts
```

Create these folders in Unity:

1. Right-click in Project window → **Create > Folder**
2. Name it `Plugins`
3. Repeat to create the full structure

### Step 2: Understanding the Build Flow

**When you build for iOS or Android:**

1. Unity copies plugin files to the build output
2. Post-processor scripts run automatically
3. Native code gets compiled by Xcode (iOS) or Gradle (Android)
4. Final app includes both Unity and native code

**You'll create:**
- ✅ Native plugin files (iOS: `.mm`, Android: `.java`)
- ✅ Unity wrapper (C# `.cs` file)
- ✅ Post-processor scripts (C# editor scripts)

Let's start building!

---

## Building the iOS Plugin

The iOS plugin uses Objective-C++ (`.mm` file extension) and communicates with Unity via P/Invoke. We'll build a native WebView dialog that can display web content and communicate back to Unity.

### Step 1: Create the iOS Plugin File

In Unity, navigate to `Assets/Plugins/iOS/` and create a new file named `WebViewPlugin.mm`.

**How to create the file:**
1. Create the file in your text editor
2. Save it as `WebViewPlugin.mm` in `Assets/Plugins/iOS/`
3. Back in Unity, the file should appear with an iOS icon

### Step 2: Write the Complete iOS Implementation

Copy this complete implementation into `WebViewPlugin.mm`:

```objective-c
//
//  WebViewPlugin.mm
//  Unity iOS Native WebView Plugin
//
//  This plugin displays web content in a native WKWebView with
//  bidirectional communication between Unity, native code, and JavaScript.
//

#import <Foundation/Foundation.h>
#import <UIKit/UIKit.h>
#import <WebKit/WebKit.h>
#import <SafariServices/SafariServices.h>

// Unity callback function (sends messages from native to Unity)
extern "C" void UnitySendMessage(const char* obj, const char* method, const char* msg);

// Global state management
static UIWindow* g_webViewWindow = nil;
static UIViewController* g_webViewVC = nil;
static WKWebView* g_webView = nil;
static NSString* g_unityGameObjectName = @"WebViewBridge";

#pragma mark - WebView Message Handler

// This class receives messages from JavaScript running in the WebView
@interface WebViewMessageHandler : NSObject <WKScriptMessageHandler>
@end

@implementation WebViewMessageHandler

- (void)userContentController:(WKUserContentController *)userContentController 
      didReceiveScriptMessage:(WKScriptMessage *)message {
    
    NSString* messageName = message.name;
    NSString* messageBody = @"";
    
    if ([message.body isKindOfClass:[NSString class]]) {
        messageBody = (NSString*)message.body;
    }
    
    // Route messages back to Unity based on handler name
    if ([messageName isEqualToString:@"onSuccess"]) {
        UnitySendMessage([g_unityGameObjectName UTF8String], "OnWebViewSuccess", [messageBody UTF8String]);
    }
    else if ([messageName isEqualToString:@"onFailure"]) {
        UnitySendMessage([g_unityGameObjectName UTF8String], "OnWebViewFailure", [messageBody UTF8String]);
    }
    else if ([messageName isEqualToString:@"onMessage"]) {
        UnitySendMessage([g_unityGameObjectName UTF8String], "OnWebViewMessage", [messageBody UTF8String]);
    }
}

@end

#pragma mark - Helper Functions

// Get the Unity view controller (where Unity is rendering)
static UIViewController* GetUnityViewController() {
    UIViewController* rootVC = [UIApplication sharedApplication].keyWindow.rootViewController;
    return rootVC;
}

// Clean up existing WebView and window
static void CleanupWebView() {
    if (g_webView != nil) {
        [g_webView stopLoading];
        [g_webView removeFromSuperview];
        g_webView = nil;
    }
    
    if (g_webViewVC != nil) {
        [g_webViewVC dismissViewControllerAnimated:NO completion:nil];
        g_webViewVC = nil;
    }
    
    if (g_webViewWindow != nil) {
        g_webViewWindow.hidden = YES;
        g_webViewWindow = nil;
    }
}

#pragma mark - Unity-Callable Functions (Extern C)

// These functions can be called from Unity C# code via P/Invoke

extern "C" {
    
    // Opens a WebView in a centered dialog
    void _OpenWebView(const char* url) {
        NSString* urlString = [NSString stringWithUTF8String:url];
        
        dispatch_async(dispatch_get_main_queue(), ^{
            @try {
                // Clean up any existing WebView
                CleanupWebView();
                
                // Create a new UIWindow above Unity's window
                CGRect screenBounds = [[UIScreen mainScreen] bounds];
                g_webViewWindow = [[UIWindow alloc] initWithFrame:screenBounds];
                g_webViewWindow.windowLevel = UIWindowLevelAlert;
                g_webViewWindow.backgroundColor = [[UIColor blackColor] colorWithAlphaComponent:0.5];
                
                // Create view controller for the window
                g_webViewVC = [[UIViewController alloc] init];
                g_webViewVC.view.backgroundColor = [UIColor clearColor];
                g_webViewWindow.rootViewController = g_webViewVC;
                [g_webViewWindow makeKeyAndVisible];
                
                // Create WKWebView configuration
                WKWebViewConfiguration* config = [[WKWebViewConfiguration alloc] init];
                WKUserContentController* contentController = [[WKUserContentController alloc] init];
                
                // Add message handlers (JavaScript can call these)
                WebViewMessageHandler* messageHandler = [[WebViewMessageHandler alloc] init];
                [contentController addScriptMessageHandler:messageHandler name:@"onSuccess"];
                [contentController addScriptMessageHandler:messageHandler name:@"onFailure"];
                [contentController addScriptMessageHandler:messageHandler name:@"onMessage"];
                
                config.userContentController = contentController;
                
                // Inject JavaScript SDK at document start
                NSString* jsSDK = @
                    "window.unity_sdk = {"
                    "    sendSuccess: function(msg) {"
                    "        window.webkit.messageHandlers.onSuccess.postMessage(msg || '');"
                    "    },"
                    "    sendFailure: function(msg) {"
                    "        window.webkit.messageHandlers.onFailure.postMessage(msg || '');"
                    "    },"
                    "    sendMessage: function(msg) {"
                    "        window.webkit.messageHandlers.onMessage.postMessage(msg || '');"
                    "    }"
                    "};";
                
                WKUserScript* script = [[WKUserScript alloc] 
                    initWithSource:jsSDK 
                    injectionTime:WKUserScriptInjectionTimeAtDocumentStart 
                    forMainFrameOnly:YES];
                [contentController addUserScript:script];
                
                // Create the WebView (centered, 80% of screen size)
                CGFloat width = screenBounds.size.width * 0.8;
                CGFloat height = screenBounds.size.height * 0.8;
                CGFloat x = (screenBounds.size.width - width) / 2;
                CGFloat y = (screenBounds.size.height - height) / 2;
                
                CGRect webViewFrame = CGRectMake(x, y, width, height);
                g_webView = [[WKWebView alloc] initWithFrame:webViewFrame configuration:config];
                g_webView.layer.cornerRadius = 12.0;
                g_webView.clipsToBounds = YES;
                
                // Add to view hierarchy
                [g_webViewVC.view addSubview:g_webView];
                
                // Load the URL
                NSURLRequest* request = [NSURLRequest requestWithURL:[NSURL URLWithString:urlString]];
                [g_webView loadRequest:request];
                
                // Animate in
                g_webView.alpha = 0.0;
                g_webView.transform = CGAffineTransformMakeScale(0.9, 0.9);
                [UIView animateWithDuration:0.3 animations:^{
                    g_webView.alpha = 1.0;
                    g_webView.transform = CGAffineTransformIdentity;
                }];
                
            } @catch (NSException* exception) {
                NSLog(@"Error opening WebView: %@", exception.reason);
                UnitySendMessage([g_unityGameObjectName UTF8String], "OnWebViewError", 
                    [[exception reason] UTF8String]);
                CleanupWebView();
            }
        });
    }
    
    // Closes and cleans up the WebView
    void _CloseWebView() {
        dispatch_async(dispatch_get_main_queue(), ^{
            if (g_webView != nil) {
                // Animate out
                [UIView animateWithDuration:0.25 animations:^{
                    g_webView.alpha = 0.0;
                    g_webView.transform = CGAffineTransformMakeScale(0.9, 0.9);
                } completion:^(BOOL finished) {
                    CleanupWebView();
                    UnitySendMessage([g_unityGameObjectName UTF8String], "OnWebViewClosed", "");
                }];
            }
        });
    }
    
    // Check if WebView is currently shown
    bool _IsWebViewOpen() {
        return g_webView != nil && g_webViewWindow != nil;
    }
    
    // Set the Unity GameObject name that receives callbacks
    void _SetGameObjectName(const char* name) {
        g_unityGameObjectName = [NSString stringWithUTF8String:name];
    }
    
} // extern "C"
```

### Step 3: Understanding the iOS Code

Let's break down what this code does:

#### The `@interface WebViewMessageHandler`

This class receives messages from JavaScript:

```objective-c
- (void)userContentController:(WKUserContentController *)userContentController 
      didReceiveScriptMessage:(WKScriptMessage *)message {
    // JavaScript called window.webkit.messageHandlers.onSuccess.postMessage(...)
    // We receive it here and forward to Unity
    UnitySendMessage("WebViewBridge", "OnWebViewSuccess", messageBody);
}
```

#### The Extern C Functions

These functions are exported so Unity can call them via P/Invoke:

```objective-c
extern "C" {
    void _OpenWebView(const char* url) {
        // Unity calls this to open the WebView
    }
    
    void _CloseWebView() {
        // Unity calls this to close the WebView
    }
}
```

#### The JavaScript SDK Injection

We inject JavaScript at document load:

```javascript
window.unity_sdk = {
    sendSuccess: function(msg) {
        window.webkit.messageHandlers.onSuccess.postMessage(msg || '');
    }
};
```

Web pages can now call: `window.unity_sdk.sendSuccess("Payment completed!")`

### Step 4: Create the iOS Build Post-Processor

iOS builds require additional frameworks to be linked. We'll automate this with a post-processor script.

In Unity, create a new C# script in `Assets/Editor/PostProcessors/` named `iOSWebViewPostProcessor.cs`:

```csharp
//
//  iOSWebViewPostProcessor.cs
//  Automatically adds required iOS frameworks after Unity builds
//

```csharp
using System.IO;
using UnityEditor;
using UnityEditor.Callbacks;
using UnityEngine;

#if UNITY_IOS
using UnityEditor.iOS.Xcode;
#endif

public class iOSWebViewPostProcessor
{
    // This runs automatically after iOS build completes
    [PostProcessBuild(1)]
    public static void OnPostProcessBuild(BuildTarget buildTarget, string buildPath)
    {
#if UNITY_IOS
        if (buildTarget == BuildTarget.iOS)
        {
            Debug.Log("[iOS Post-Processor] Adding WebKit frameworks...");
            
            // Get the pbxproj file path
            string projectPath = Path.Combine(buildPath, "Unity-iPhone.xcodeproj/project.pbxproj");
            
            if (!File.Exists(projectPath))
            {
                Debug.LogError("[iOS Post-Processor] Could not find Xcode project at: " + projectPath);
                return;
            }
            
            // Read the Xcode project
            PBXProject project = new PBXProject();
            project.ReadFromFile(projectPath);
            
            // Get target GUIDs (Unity 2019.3+ uses two targets)
            string mainTargetGuid = project.GetUnityMainTargetGuid();
            string frameworkTargetGuid = project.GetUnityFrameworkTargetGuid();
            
            // Add required frameworks
            project.AddFrameworkToProject(mainTargetGuid, "WebKit.framework", false);
            project.AddFrameworkToProject(frameworkTargetGuid, "WebKit.framework", false);
            project.AddFrameworkToProject(mainTargetGuid, "SafariServices.framework", false);
            project.AddFrameworkToProject(frameworkTargetGuid, "SafariServices.framework", false);
            
            // Enable Objective-C exceptions (required for @try/@catch blocks)
            project.AddBuildProperty(mainTargetGuid, "GCC_ENABLE_OBJC_EXCEPTIONS", "YES");
            project.AddBuildProperty(frameworkTargetGuid, "GCC_ENABLE_OBJC_EXCEPTIONS", "YES");
            
            // Save the modified project
            File.WriteAllText(projectPath, project.WriteToString());
            
            Debug.Log("[iOS Post-Processor] Successfully added WebKit frameworks");
        }
#endif
    }
}
```

**What this script does:**

1. **Runs automatically** after every iOS build
2. **Modifies the Xcode project** to link WebKit and SafariServices frameworks
3. **Enables Objective-C exceptions** for error handling
4. **Saves changes** back to the project file

### Step 5: Verify iOS Build

Let's verify everything works:

1. **In Unity, build for iOS:**
   ```
   File > Build Settings > iOS > Build
   ```

2. **Check the console:** You should see:
   ```
   [iOS Post-Processor] Adding WebKit frameworks...
   [iOS Post-Processor] Successfully added WebKit frameworks
   ```

3. **Open the generated Xcode project:**
   ```bash
   open <YourBuildPath>/Unity-iPhone.xcodeproj
   ```

4. **Verify frameworks in Xcode:**
   - Select **Unity-iPhone** target
   - Go to **Build Phases → Link Binary With Libraries**
   - Confirm you see:
     - `WebKit.framework`
     - `SafariServices.framework`

5. **Verify your plugin file:**
   - In Xcode's Project Navigator, look under **Libraries**
   - Find `WebViewPlugin.mm`

✅ **iOS plugin complete!** The native code will compile when you build in Xcode.

---

## Building the Android Plugin

The Android plugin uses Java and communicates with Unity via JNI (Java Native Interface). We'll create a Dialog-based WebView that displays web content.

### Step 1: Create the Android Plugin File

In Unity, navigate to `Assets/Plugins/Android/` and create a new file named `WebViewPlugin.java`.

**How to create the file:**
1. Create a text file named `WebViewPlugin.java`
2. Save it in `Assets/Plugins/Android/`
3. In Unity, select the file and in the Inspector:
   - Check **"Android"** under "Select platforms for plugin"
   - Set CPU to **"Any CPU"**

### Step 2: Write the Complete Android Implementation

Copy this complete implementation into `WebViewPlugin.java`:

```java
//
//  WebViewPlugin.java
//  Unity Android Native WebView Plugin
//
//  This plugin displays web content in a native Android Dialog with
//  bidirectional communication between Unity, native code, and JavaScript.
//

package com.unity.webview;

import android.app.Activity;
import android.app.Dialog;
import android.graphics.Color;
import android.graphics.drawable.ColorDrawable;
import android.os.Handler;
import android.os.Looper;
import android.util.DisplayMetrics;
import android.util.Log;
import android.view.Gravity;
import android.view.View;
import android.view.ViewGroup;
import android.view.Window;
import android.webkit.JavascriptInterface;
import android.webkit.WebChromeClient;
import android.webkit.WebSettings;
import android.webkit.WebView;
import android.webkit.WebViewClient;
import android.widget.FrameLayout;
import com.unity3d.player.UnityPlayer;

public class WebViewPlugin {
    
    private static final String TAG = "WebViewPlugin";
    private static final String UNITY_GAME_OBJECT = "WebViewBridge";
    
    // Singleton instance
    private static WebViewPlugin instance;
    
    // UI components
    private Dialog currentDialog;
    private WebView webView;
    
    // State
    private boolean isOpen = false;
    
    /**
     * Gets the singleton instance of the plugin
     */
    public static WebViewPlugin getInstance() {
        if (instance == null) {
            instance = new WebViewPlugin();
        }
        return instance;
    }
    
    /**
     * Private constructor (singleton pattern)
     */
    private WebViewPlugin() {
        Log.d(TAG, "WebViewPlugin initialized");
    }
    
    /**
     * Opens a WebView dialog with the specified URL
     * Called from Unity via JNI
     */
    public void openWebView(final String url) {
        final Activity activity = UnityPlayer.currentActivity;
        
        if (activity == null) {
            Log.e(TAG, "Unity activity is null!");
            sendMessageToUnity("OnWebViewError", "Activity is null");
            return;
        }
        
        // Must run on UI thread
        activity.runOnUiThread(new Runnable() {
            @Override
            public void run() {
                try {
                    // Close any existing dialog
                    closeWebView();
                    
                    // Create the dialog
                    createDialog(activity, url);
                    
                } catch (Exception e) {
                    Log.e(TAG, "Error opening WebView: " + e.getMessage(), e);
                    sendMessageToUnity("OnWebViewError", e.getMessage());
                }
            }
        });
    }
    
    /**
     * Closes the WebView dialog
     * Called from Unity via JNI
     */
    public void closeWebView() {
        final Activity activity = UnityPlayer.currentActivity;
        
        if (activity == null) return;
        
        activity.runOnUiThread(new Runnable() {
            @Override
            public void run() {
                try {
                    if (currentDialog != null && currentDialog.isShowing()) {
                        currentDialog.dismiss();
                    }
                    cleanup();
                } catch (Exception e) {
                    Log.e(TAG, "Error closing WebView: " + e.getMessage(), e);
                }
            }
        });
    }
    
    /**
     * Checks if WebView is currently open
     * Called from Unity via JNI
     */
    public boolean isWebViewOpen() {
        return isOpen && currentDialog != null && currentDialog.isShowing();
    }
    
    /**
     * Creates and shows the dialog with WebView
     */
    private void createDialog(Activity activity, String url) {
        // Create fullscreen transparent dialog
        currentDialog = new Dialog(activity, android.R.style.Theme_Translucent_NoTitleBar_Fullscreen);
        currentDialog.requestWindowFeature(Window.FEATURE_NO_TITLE);
        
        // Create main container
        FrameLayout mainContainer = new FrameLayout(activity);
        mainContainer.setBackgroundColor(Color.argb(128, 0, 0, 0)); // Semi-transparent black
        
        // Click outside to dismiss
        mainContainer.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                closeWebView();
            }
        });
        
        // Create WebView container (centered, 80% of screen)
        DisplayMetrics metrics = activity.getResources().getDisplayMetrics();
        int width = (int)(metrics.widthPixels * 0.8);
        int height = (int)(metrics.heightPixels * 0.8);
        
        FrameLayout webViewContainer = new FrameLayout(activity);
        FrameLayout.LayoutParams containerParams = new FrameLayout.LayoutParams(width, height);
        containerParams.gravity = Gravity.CENTER;
        webViewContainer.setLayoutParams(containerParams);
        webViewContainer.setBackgroundColor(Color.WHITE);
        
        // Rounded corners (API 21+)
        if (android.os.Build.VERSION.SDK_INT >= android.os.Build.VERSION_CODES.LOLLIPOP) {
            webViewContainer.setElevation(24);
            webViewContainer.setOutlineProvider(android.view.ViewOutlineProvider.BOUNDS);
            webViewContainer.setClipToOutline(true);
        }
        
        // Prevent clicks from passing through to mainContainer
        webViewContainer.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                // Do nothing - prevents dismissing when clicking on WebView
            }
        });
        
        // Create WebView
        webView = new WebView(activity);
        setupWebView(webView, url);
        
        // Add WebView to container
        FrameLayout.LayoutParams webViewParams = new FrameLayout.LayoutParams(
            FrameLayout.LayoutParams.MATCH_PARENT,
            FrameLayout.LayoutParams.MATCH_PARENT
        );
        webView.setLayoutParams(webViewParams);
        webViewContainer.addView(webView);
        
        // Add container to main layout
        mainContainer.addView(webViewContainer);
        
        // Set dialog content
        currentDialog.setContentView(mainContainer);
        
        // Configure dialog window
        Window window = currentDialog.getWindow();
        if (window != null) {
            window.setLayout(ViewGroup.LayoutParams.MATCH_PARENT, ViewGroup.LayoutParams.MATCH_PARENT);
            window.setBackgroundDrawable(new ColorDrawable(Color.TRANSPARENT));
        }
        
        // Set dismiss listener
        currentDialog.setOnDismissListener(new android.content.DialogInterface.OnDismissListener() {
            @Override
            public void onDismiss(android.content.DialogInterface dialog) {
                sendMessageToUnity("OnWebViewClosed", "");
                cleanup();
            }
        });
        
        // Show dialog
        currentDialog.show();
        isOpen = true;
        
        // Animate in
        animateIn(webViewContainer);
    }
    
    /**
     * Configures the WebView with proper settings
     */
    private void setupWebView(WebView webView, String url) {
        // Enable JavaScript
        WebSettings settings = webView.getSettings();
        settings.setJavaScriptEnabled(true);
        settings.setDomStorageEnabled(true);
        settings.setLoadWithOverviewMode(true);
        settings.setUseWideViewPort(true);
        
        // Add JavaScript interface for Unity communication
        webView.addJavascriptInterface(new WebViewJavaScriptInterface(), "UnityAndroid");
        
        // Set WebView clients
        webView.setWebViewClient(new WebViewClient() {
            @Override
            public void onPageFinished(WebView view, String url) {
                super.onPageFinished(view, url);
                // Inject JavaScript SDK
                injectJavaScriptSDK(view);
            }
        });
        
        webView.setWebChromeClient(new WebChromeClient());
        
        // Load URL
        webView.loadUrl(url);
    }
    
    /**
     * Injects JavaScript SDK into the WebView
     */
    private void injectJavaScriptSDK(WebView view) {
        String jsSDK = 
            "window.unity_sdk = {" +
            "  sendSuccess: function(msg) {" +
            "    UnityAndroid.onSuccess(msg || '');" +
            "  }," +
            "  sendFailure: function(msg) {" +
            "    UnityAndroid.onFailure(msg || '');" +
            "  }," +
            "  sendMessage: function(msg) {" +
            "    UnityAndroid.onMessage(msg || '');" +
            "  }" +
            "};";
        
        view.evaluateJavascript(jsSDK, null);
    }
    
    /**
     * Animates the WebView container in
     */
    private void animateIn(final View view) {
        view.setAlpha(0f);
        view.setScaleX(0.9f);
        view.setScaleY(0.9f);
        
        view.animate()
            .alpha(1f)
            .scaleX(1f)
            .scaleY(1f)
            .setDuration(300)
            .start();
    }
    
    /**
     * Cleans up resources
     */
    private void cleanup() {
        if (webView != null) {
            webView.stopLoading();
            webView.destroy();
            webView = null;
        }
        
        currentDialog = null;
        isOpen = false;
    }
    
    /**
     * Sends a message to Unity
     */
    private void sendMessageToUnity(final String method, final String message) {
        new Handler(Looper.getMainLooper()).post(new Runnable() {
            @Override
            public void run() {
                try {
                    UnityPlayer.UnitySendMessage(UNITY_GAME_OBJECT, method, message);
                } catch (Exception e) {
                    Log.e(TAG, "Error sending message to Unity: " + e.getMessage());
                }
            }
        });
    }
    
    /**
     * JavaScript Interface - receives calls from JavaScript in WebView
     */
    private class WebViewJavaScriptInterface {
        
        @JavascriptInterface
        public void onSuccess(String message) {
            Log.d(TAG, "JavaScript called onSuccess: " + message);
            sendMessageToUnity("OnWebViewSuccess", message);
            closeWebView();
        }
        
        @JavascriptInterface
        public void onFailure(String message) {
            Log.d(TAG, "JavaScript called onFailure: " + message);
            sendMessageToUnity("OnWebViewFailure", message);
            closeWebView();
        }
        
        @JavascriptInterface
        public void onMessage(String message) {
            Log.d(TAG, "JavaScript called onMessage: " + message);
            sendMessageToUnity("OnWebViewMessage", message);
        }
    }
}
```

### Step 3: Understanding the Android Code

Let's break down the key parts:

#### Singleton Pattern

```java
public static WebViewPlugin getInstance() {
    if (instance == null) {
        instance = new WebViewPlugin();
    }
    return instance;
}
```

Unity calls `getInstance()` via JNI to get the plugin instance.

#### JavaScript Interface

This class receives calls from JavaScript:

```java
private class WebViewJavaScriptInterface {
    @JavascriptInterface
    public void onSuccess(String message) {
        // JavaScript called UnityAndroid.onSuccess(...)
        sendMessageToUnity("OnWebViewSuccess", message);
    }
}
```

The `@JavascriptInterface` annotation exposes methods to JavaScript.

#### Unity Communication

```java
UnityPlayer.UnitySendMessage(UNITY_GAME_OBJECT, method, message);
```

This sends messages from Android native code back to Unity.

#### JavaScript SDK Injection

```java
String jsSDK = 
    "window.unity_sdk = {" +
    "  sendSuccess: function(msg) {" +
    "    UnityAndroid.onSuccess(msg || '');" +
    "  }" +
    "};";

view.evaluateJavascript(jsSDK, null);
```

Web pages can call: `window.unity_sdk.sendSuccess("Done!")`

### Step 4: Android Build Verification

Let's verify the Android plugin is properly set up:

1. **In Unity, select `WebViewPlugin.java` in the Project window**

2. **In the Inspector, verify:**
   - ✅ "Select platforms for plugin" → **Android is checked**
   - ✅ "CPU" is set to **Any CPU**

3. **Build for Android:**
   ```
   File > Build Settings > Android > Build
   ```

4. **Check for errors:** If Unity builds successfully, your Java plugin is included!

**Note:** Unlike iOS, Android doesn't need a post-processor for this simple plugin. The Java file is automatically compiled and included in the APK/AAB.

### Step 5: Add Internet Permission (Required)

WebViews need internet access. Create an Android manifest file:

1. **Create** `Assets/Plugins/Android/AndroidManifest.xml`

2. **Add this content:**

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    
    <!-- Required for WebView to load content -->
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    
    <application>
        <!-- Unity will merge this with the main manifest -->
    </application>
</manifest>
```

**Important:** Unity automatically merges this manifest with the main app manifest during build.

✅ **Android plugin complete!** The Java code will compile when you build the APK/AAB.

---

#### Popup Presentation (Android)

The popup uses a fullscreen `Dialog` with transparent background:

```java
// Create dialog
Dialog dialog = new Dialog(activity, 
    android.R.style.Theme_Translucent_NoTitleBar_Fullscreen);

// Create container
FrameLayout container = new FrameLayout(activity);
FrameLayout.LayoutParams params = new FrameLayout.LayoutParams(width, height);
params.gravity = Gravity.CENTER;

// Create WebView
WebView webView = new WebView(activity);
container.addView(webView);

// Configure rounded corners
GradientDrawable background = new GradientDrawable();
background.setCornerRadius(dpToPx(20));
container.setBackground(background);
```

**Key features:**
- Full rotation support via `ViewTreeObserver.OnGlobalLayoutListener`
- Animated resize on orientation change
- Dismissible via tap-outside (unless purchase is processing)

#### Checkout Card Presentation (Android)

The checkout card uses a separate `Activity` for better gesture handling:

```java
// Launch Activity
Intent intent = new Intent(activity, 
    "com.stash.popup.StashPayCardPortraitActivity");
intent.putExtra("url", url);
intent.putExtra("cardHeightRatio", 0.68f);
activity.startActivity(intent);
```

**Phone behavior:**
- Forced portrait orientation (`SCREEN_ORIENTATION_PORTRAIT`)
- Bottom-aligned card
- Slide-up animation from bottom
- Drag gestures for dismiss/expand

**Tablet behavior:**
- Full sensor rotation (`SCREEN_ORIENTATION_FULL_SENSOR`)
- Centered card (70% width, max 600dp)
- Fade-in animation
- UI recreation in `onConfigurationChanged()` for seamless rotation

### Step 5: Android JavaScript Bridge

The native code injects JavaScript via `addJavascriptInterface()`:

```java
// Add JavaScript interface
webView.addJavascriptInterface(new StashJavaScriptInterface(), "StashAndroid");

// Inject SDK functions
String jsScript = 
    "window.stash_sdk = {" +
    "  onPaymentSuccess: function() {" +
    "    StashAndroid.onPaymentSuccess();" +
    "  }," +
    "  onPaymentFailure: function() {" +
    "    StashAndroid.onPaymentFailure();" +
    "  }," +
    "  setPaymentChannel: function(type) {" +
    "    StashAndroid.setPaymentChannel(type);" +
    "  }" +
    "};";

webView.evaluateJavascript(jsScript, null);
```

The `StashJavaScriptInterface` class handles JavaScript calls:

```java
private class StashJavaScriptInterface {
    @JavascriptInterface
    public void onPaymentSuccess() {
        StashUnityBridge.sendPaymentSuccess();
        dismissCurrentDialog();
    }
    
    @JavascriptInterface
    public void onPaymentFailure() {
        StashUnityBridge.sendPaymentFailure();
        dismissCurrentDialog();
    }
}
```

---

## Creating the Unity Wrapper

Now we'll create the C# script that ties everything together. This script provides a clean API and handles platform-specific calls.

### Step 1: Create the Unity Bridge Script

In Unity, create a new C# script in `Assets/Scripts/NativeWebView/` named `WebViewBridge.cs`.

### Step 2: Write the Complete Unity Wrapper

Copy this complete implementation into `WebViewBridge.cs`:

```csharp
//
//  WebViewBridge.cs
//  Cross-platform Unity wrapper for native WebView plugins
//
//  This script provides a unified C# API that works across iOS,
//  Android, and Unity Editor (with simulation).
//

using System;
using System.Runtime.InteropServices;
using UnityEngine;
using AOT;

namespace NativeWebView
{
    /// <summary>
    /// Cross-platform native WebView bridge for Unity
    /// </summary>
    public class WebViewBridge : MonoBehaviour
    {
        #region Singleton
        
        private static WebViewBridge _instance;
        
        public static WebViewBridge Instance
        {
            get
            {
                if (_instance == null)
                {
                    GameObject go = new GameObject("WebViewBridge");
                    _instance = go.AddComponent<WebViewBridge>();
                    DontDestroyOnLoad(go);
                }
                return _instance;
            }
        }
        
        private void Awake()
        {
            if (_instance == null)
            {
                _instance = this;
                DontDestroyOnLoad(gameObject);
            }
            else if (_instance != this)
            {
                Destroy(gameObject);
                return;
            }
            
            // Set the GameObject name for native callbacks
            gameObject.name = "WebViewBridge";
            
#if UNITY_IOS && !UNITY_EDITOR
            _SetGameObjectName("WebViewBridge");
#endif
        }
        
        #endregion
        
        #region Events
        
        /// <summary>
        /// Fired when the WebView is closed
        /// </summary>
        public event Action OnClosed;
        
        /// <summary>
        /// Fired when JavaScript calls unity_sdk.sendSuccess()
        /// </summary>
        public event Action<string> OnSuccess;
        
        /// <summary>
        /// Fired when JavaScript calls unity_sdk.sendFailure()
        /// </summary>
        public event Action<string> OnFailure;
        
        /// <summary>
        /// Fired when JavaScript calls unity_sdk.sendMessage()
        /// </summary>
        public event Action<string> OnMessage;
        
        /// <summary>
        /// Fired when an error occurs
        /// </summary>
        public event Action<string> OnError;
        
        #endregion
        
        #region Public API
        
        /// <summary>
        /// Opens a native WebView with the specified URL
        /// </summary>
        /// <param name="url">URL to load in the WebView</param>
        public void OpenWebView(string url)
        {
            if (string.IsNullOrEmpty(url))
            {
                Debug.LogError("[WebViewBridge] URL cannot be null or empty");
                OnError?.Invoke("URL cannot be null or empty");
                return;
            }
            
            // Ensure URL has a protocol
            if (!url.StartsWith("http://") && !url.StartsWith("https://"))
            {
                url = "https://" + url;
            }
            
            Debug.Log($"[WebViewBridge] Opening WebView: {url}");
            
#if UNITY_IOS && !UNITY_EDITOR
            // iOS implementation via P/Invoke
            _OpenWebView(url);
            
#elif UNITY_ANDROID && !UNITY_EDITOR
            // Android implementation via JNI
            try
            {
                AndroidJavaClass pluginClass = new AndroidJavaClass("com.unity.webview.WebViewPlugin");
                AndroidJavaObject pluginInstance = pluginClass.CallStatic<AndroidJavaObject>("getInstance");
                pluginInstance.Call("openWebView", url);
            }
            catch (Exception e)
            {
                Debug.LogError($"[WebViewBridge] Android error: {e.Message}");
                OnError?.Invoke(e.Message);
            }
            
#elif UNITY_EDITOR
            // Editor simulation
            Debug.Log($"[WebViewBridge] EDITOR MODE: Would open WebView with URL: {url}");
            Debug.Log("[WebViewBridge] Native WebViews don't work in Editor. Build to device to test.");
            
            // Simulate immediate success for testing
            StartCoroutine(SimulateEditorBehavior());
#else
            Debug.LogWarning("[WebViewBridge] Platform not supported");
            OnError?.Invoke("Platform not supported");
#endif
        }
        
        /// <summary>
        /// Closes the currently open WebView
        /// </summary>
        public void CloseWebView()
        {
            Debug.Log("[WebViewBridge] Closing WebView");
            
#if UNITY_IOS && !UNITY_EDITOR
            _CloseWebView();
            
#elif UNITY_ANDROID && !UNITY_EDITOR
            try
            {
                AndroidJavaClass pluginClass = new AndroidJavaClass("com.unity.webview.WebViewPlugin");
                AndroidJavaObject pluginInstance = pluginClass.CallStatic<AndroidJavaObject>("getInstance");
                pluginInstance.Call("closeWebView");
            }
            catch (Exception e)
            {
                Debug.LogError($"[WebViewBridge] Android error: {e.Message}");
            }
            
#elif UNITY_EDITOR
            Debug.Log("[WebViewBridge] EDITOR MODE: WebView closed");
#endif
        }
        
        /// <summary>
        /// Checks if a WebView is currently open
        /// </summary>
        public bool IsWebViewOpen()
        {
#if UNITY_IOS && !UNITY_EDITOR
            return _IsWebViewOpen();
            
#elif UNITY_ANDROID && !UNITY_EDITOR
            try
            {
                AndroidJavaClass pluginClass = new AndroidJavaClass("com.unity.webview.WebViewPlugin");
                AndroidJavaObject pluginInstance = pluginClass.CallStatic<AndroidJavaObject>("getInstance");
                return pluginInstance.Call<bool>("isWebViewOpen");
            }
            catch (Exception e)
            {
                Debug.LogError($"[WebViewBridge] Android error: {e.Message}");
                return false;
            }
            
#else
            return false;
#endif
        }
        
        #endregion
        
        #region iOS P/Invoke Declarations
        
#if UNITY_IOS && !UNITY_EDITOR
        [DllImport("__Internal")]
        private static extern void _OpenWebView(string url);
        
        [DllImport("__Internal")]
        private static extern void _CloseWebView();
        
        [DllImport("__Internal")]
        private static extern bool _IsWebViewOpen();
        
        [DllImport("__Internal")]
        private static extern void _SetGameObjectName(string name);
#endif
        
        #endregion
        
        #region Native Callbacks (Called by iOS/Android)
        
        // These methods are called by native code via UnitySendMessage()
        // They must be public and match the method names in native code
        
        public void OnWebViewClosed(string message)
        {
            Debug.Log("[WebViewBridge] WebView closed");
            OnClosed?.Invoke();
        }
        
        public void OnWebViewSuccess(string message)
        {
            Debug.Log($"[WebViewBridge] Success: {message}");
            OnSuccess?.Invoke(message);
        }
        
        public void OnWebViewFailure(string message)
        {
            Debug.Log($"[WebViewBridge] Failure: {message}");
            OnFailure?.Invoke(message);
        }
        
        public void OnWebViewMessage(string message)
        {
            Debug.Log($"[WebViewBridge] Message: {message}");
            OnMessage?.Invoke(message);
        }
        
        public void OnWebViewError(string message)
        {
            Debug.LogError($"[WebViewBridge] Error: {message}");
            OnError?.Invoke(message);
        }
        
        #endregion
        
        #region Editor Simulation
        
#if UNITY_EDITOR
        private System.Collections.IEnumerator SimulateEditorBehavior()
        {
            // Simulate a 2-second delay, then call success
            yield return new WaitForSeconds(2f);
            
            Debug.Log("[WebViewBridge] EDITOR SIMULATION: Calling OnSuccess");
            OnSuccess?.Invoke("Simulated success in editor");
            
            yield return new WaitForSeconds(1f);
            
            Debug.Log("[WebViewBridge] EDITOR SIMULATION: Calling OnClosed");
            OnClosed?.Invoke();
        }
#endif
        
        #endregion
        
        #region Cleanup
        
        private void OnDestroy()
        {
            // Clean up events
            OnClosed = null;
            OnSuccess = null;
            OnFailure = null;
            OnMessage = null;
            OnError = null;
        }
        
        #endregion
    }
}
```

### Step 3: Understanding the Unity Code

#### Singleton Pattern

This ensures only one instance exists:

```csharp
public static WebViewBridge Instance
{
    get
    {
        if (_instance == null)
        {
            // Create GameObject with component
            GameObject go = new GameObject("WebViewBridge");
            _instance = go.AddComponent<WebViewBridge>();
            DontDestroyOnLoad(go); // Persists across scenes
        }
        return _instance;
    }
}
```

#### Platform-Specific Compilation

The `#if` directives compile different code for each platform:

```csharp
#if UNITY_IOS && !UNITY_EDITOR
    // This code only compiles for iOS builds
    _OpenWebView(url);
    
#elif UNITY_ANDROID && !UNITY_EDITOR
    // This code only compiles for Android builds
    pluginInstance.Call("openWebView", url);
    
#elif UNITY_EDITOR
    // This code only runs in Unity Editor
    Debug.Log("Editor simulation");
#endif
```

#### iOS P/Invoke

```csharp
[DllImport("__Internal")]
private static extern void _OpenWebView(string url);
```

- `[DllImport("__Internal")]` tells Unity to look for this function in the native iOS code
- Function names must match exactly between C# and Objective-C
- Unity automatically marshals strings and basic types

#### Android JNI

```csharp
AndroidJavaClass pluginClass = new AndroidJavaClass("com.unity.webview.WebViewPlugin");
AndroidJavaObject pluginInstance = pluginClass.CallStatic<AndroidJavaObject>("getInstance");
pluginInstance.Call("openWebView", url);
```

- `AndroidJavaClass` wraps a Java class
- `CallStatic<T>()` calls static methods (returns T)
- `Call()` calls instance methods
- Package name must match: `com.unity.webview.WebViewPlugin`

#### Native → Unity Callbacks

Native code calls these public methods via `UnitySendMessage()`:

```csharp
public void OnWebViewSuccess(string message)
{
    // Called by: UnitySendMessage("WebViewBridge", "OnWebViewSuccess", "data")
    OnSuccess?.Invoke(message); // Trigger C# event
}
```

**Requirements:**
- Methods must be `public`
- GameObject name must match ("WebViewBridge")
- Method name must match exactly

#### Event-Based API

Users subscribe to events instead of polling:

```csharp
WebViewBridge.Instance.OnSuccess += (message) => {
    Debug.Log("Success: " + message);
};

WebViewBridge.Instance.OpenWebView("https://example.com");
```

### Step 4: Create a Test Script

Let's create a simple test script to try our plugin. Create `WebViewTest.cs`:

```csharp
using UnityEngine;
using NativeWebView;

public class WebViewTest : MonoBehaviour
{
    private void Start()
    {
        // Subscribe to events
        WebViewBridge.Instance.OnSuccess += HandleSuccess;
        WebViewBridge.Instance.OnFailure += HandleFailure;
        WebViewBridge.Instance.OnClosed += HandleClosed;
        WebViewBridge.Instance.OnError += HandleError;
    }
    
    // Call this from a UI button or in Update()
    public void OpenTestWebView()
    {
        WebViewBridge.Instance.OpenWebView("https://example.com");
    }
    
    public void CloseWebView()
    {
        WebViewBridge.Instance.CloseWebView();
    }
    
    private void HandleSuccess(string message)
    {
        Debug.Log($"WebView Success: {message}");
        // Handle successful result
    }
    
    private void HandleFailure(string message)
    {
        Debug.Log($"WebView Failure: {message}");
        // Handle failure
    }
    
    private void HandleClosed()
    {
        Debug.Log("WebView was closed");
    }
    
    private void HandleError(string error)
    {
        Debug.LogError($"WebView Error: {error}");
    }
    
    private void OnDestroy()
    {
        // Clean up event subscriptions
        if (WebViewBridge.Instance != null)
        {
            WebViewBridge.Instance.OnSuccess -= HandleSuccess;
            WebViewBridge.Instance.OnFailure -= HandleFailure;
            WebViewBridge.Instance.OnClosed -= HandleClosed;
            WebViewBridge.Instance.OnError -= HandleError;
        }
    }
}
```

**Usage:**
1. Attach this script to any GameObject in your scene
2. Call `OpenTestWebView()` from a UI button or keyboard input
3. Watch the console for log messages

---

## Testing Your Plugin

Now let's test everything we've built on actual devices.

### Testing in Unity Editor

The plugin includes basic editor simulation for development.

#### Step 1: Create a Test Scene

1. **Create a new scene:** `File > New Scene`
2. **Add a Canvas:** `GameObject > UI > Canvas`
3. **Add a Button:** Right-click Canvas > `UI > Button`
4. **Add the test script:**
   - Create an empty GameObject: `GameObject > Create Empty`
   - Name it "WebViewTester"
   - Add the `WebViewTest` component to it

5. **Wire up the button:**
   - Select the Button
   - In the Inspector, find **Button (Script) > On Click ()**
   - Click the `+` button
   - Drag the "WebViewTester" GameObject to the object field
   - Select `WebViewTest > OpenTestWebView()`

6. **Press Play** and click the button

**What happens in Editor:**
- The console shows: "EDITOR MODE: Would open WebView with URL..."
- After 2 seconds, simulated success callback fires
- Check the console for all log messages

**Editor Limitations:**
- No actual WebView rendering
- Only simulation/logging
- Build to device for real testing

### Testing on iOS Devices

#### Step 1: Build for iOS in Unity

1. **Go to Build Settings:** `File > Build Settings`
2. **Switch to iOS:** Select **iOS** and click **Switch Platform** (if needed)
3. **Player Settings:** Click **Player Settings** button
   - Set **Company Name** and **Product Name**
   - Set a unique **Bundle Identifier** (e.g., `com.yourcompany.webviewtest`)
4. **Build:** Click **Build** and choose an output folder (e.g., `iOS_Build`)
5. **Wait:** Unity generates the Xcode project

#### Step 2: Open and Configure in Xcode

```bash
# Open the generated project
open iOS_Build/Unity-iPhone.xcodeproj
```

1. **Select Unity-iPhone target** in the Project Navigator
2. **Go to Signing & Capabilities tab**
3. **Team:** Select your Apple Developer Team
4. **Check:** "Automatically manage signing"

#### Step 3: Build and Run on Device

1. **Connect your iPhone or iPad** via USB
2. **Select your device** in Xcode's scheme selector (top toolbar)
3. **Build and Run:** Press **⌘R** or click the Play button
4. **Trust Certificate:** If prompted on device, go to Settings > General > Device Management and trust your developer certificate

#### Step 4: Test the Plugin

Once the app launches:

1. **Tap the button** you created
2. **Observe:** A centered WebView dialog should appear with `example.com` loaded
3. **Test dismissal:** Tap outside the WebView (on the dimmed background)
4. **Check console in Xcode:** Look for log messages from the plugin

#### Step 5: Test JavaScript Communication

To test the JavaScript bridge:

1. **Create a simple test HTML file** and host it somewhere (or use JSFiddle)
2. **Add this JavaScript** to the page:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Unity WebView Test</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            padding: 20px;
            text-align: center;
        }
        button {
            padding: 15px 30px;
            font-size: 18px;
            margin: 10px;
            cursor: pointer;
        }
    </style>
</head>
<body>
    <h1>Unity WebView Test</h1>
    <p>Click buttons to test Unity communication:</p>
    
    <button onclick="testSuccess()">Send Success</button>
    <button onclick="testFailure()">Send Failure</button>
    <button onclick="testMessage()">Send Message</button>
    
    <div id="status"></div>
    
    <script>
        function testSuccess() {
            document.getElementById('status').innerText = 'Sending success...';
            window.unity_sdk.sendSuccess('Payment completed!');
        }
        
        function testFailure() {
            document.getElementById('status').innerText = 'Sending failure...';
            window.unity_sdk.sendFailure('Payment failed!');
        }
        
        function testMessage() {
            document.getElementById('status').innerText = 'Sending message...';
            window.unity_sdk.sendMessage('Custom message from web');
        }
        
        // Check if SDK is available
        window.onload = function() {
            if (window.unity_sdk) {
                document.getElementById('status').innerText = '✅ Unity SDK detected!';
            } else {
                document.getElementById('status').innerText = '❌ Unity SDK not found';
            }
        };
    </script>
</body>
</html>
```

3. **Update your test script** to open this URL
4. **Click the buttons** on the web page
5. **Verify** Unity receives the messages (check Xcode console)

### Testing on Android Devices

#### Step 1: Build for Android in Unity

1. **Go to Build Settings:** `File > Build Settings`
2. **Switch to Android:** Select **Android** and click **Switch Platform** (if needed)
3. **Player Settings:** Click **Player Settings** button
   - Set **Company Name** and **Product Name**
   - Set a unique **Package Name** (e.g., `com.yourcompany.webviewtest`)
   - Set **Minimum API Level** to **21** or higher
4. **Build:** Click **Build And Run** (or just **Build**)
5. **Wait:** Unity builds the APK/AAB

#### Step 2: Install and Run

**Option A: Build And Run (Recommended)**
- Connect Android device via USB
- Enable **Developer Options** and **USB Debugging** on device
- Click **Build And Run** in Unity
- Unity installs and launches automatically

**Option B: Manual Installation**
```bash
# Install the APK
adb install <BuildPath>/YourApp.apk

# Launch the app
adb shell monkey -p com.yourcompany.webviewtest -c android.intent.category.LAUNCHER 1
```

#### Step 3: Test the Plugin

Once the app launches:

1. **Tap the button** you created
2. **Observe:** A centered WebView dialog should appear with `example.com` loaded
3. **Test dismissal:** Tap outside the WebView (on the dimmed background)
4. **Check Android logs:** See "Debug with Logcat" below

#### Step 4: Test JavaScript Communication

Use the same test HTML file from the iOS section, or create a simpler test:

1. **Host the test HTML** somewhere accessible
2. **Update WebViewTest.cs** to use that URL
3. **Rebuild and run**
4. **Click buttons on the web page**
5. **Verify** Unity receives messages (check Logcat)

#### Step 5: Debug with Logcat

Monitor logs in real-time while your app runs:

```bash
# Filter for your plugin logs
adb logcat -s WebViewPlugin:D Unity:D

# Or view all logs
adb logcat

# Clear logs first (optional)
adb logcat -c
```

**What to look for:**
```
D/WebViewPlugin: WebViewPlugin initialized
D/WebViewPlugin: JavaScript called onSuccess: Payment completed!
D/Unity: [WebViewBridge] Success: Payment completed!
```

### Testing Checklist

Use this to verify your plugin works correctly:

#### iOS Tests
- [ ] WebView dialog appears centered
- [ ] WebView loads the URL correctly
- [ ] WebView has rounded corners and shadow
- [ ] Tap outside dimmed area closes WebView
- [ ] `OnClosed` event fires when dismissed
- [ ] JavaScript can call `window.unity_sdk.sendSuccess()`
- [ ] Unity receives the message via `OnSuccess` event
- [ ] JavaScript can call other SDK methods (sendFailure, sendMessage)
- [ ] WebView animates in smoothly
- [ ] WebView animates out on close
- [ ] No crashes or console errors

#### Android Tests
- [ ] WebView dialog appears centered
- [ ] WebView loads the URL correctly
- [ ] WebView has proper styling
- [ ] Tap outside dimmed area closes WebView
- [ ] `OnClosed` event fires when dismissed
- [ ] JavaScript can call `window.unity_sdk.sendSuccess()`
- [ ] Unity receives the message via `OnSuccess` event
- [ ] JavaScript can call other SDK methods (sendFailure, sendMessage)
- [ ] WebView animates in smoothly
- [ ] No crashes or Logcat errors
- [ ] Works on different Android versions (test on API 21+)

#### Cross-Platform Tests
- [ ] Same API works on both platforms
- [ ] Events fire consistently
- [ ] Error handling works (try invalid URLs)
- [ ] Multiple open/close cycles work
- [ ] Memory doesn't leak (open/close repeatedly)

---

## Troubleshooting

### Common iOS Issues

#### Issue: "Undefined symbol" or linker errors in Xcode

**Symptoms:** Build fails with errors like `Undefined symbol: _OpenWebView`

**Cause:** WebKit framework not linked, or post-processor didn't run.

**Solution:**
1. Verify `iOSWebViewPostProcessor.cs` is in `Assets/Editor/PostProcessors/`
2. Rebuild from Unity and check console for post-processor messages
3. In Xcode, manually verify frameworks:
   - Select Unity-iPhone target
   - Build Phases → Link Binary With Libraries
   - Add `WebKit.framework` and `SafariServices.framework` if missing
4. Clean Build Folder in Xcode (⇧⌘K) and rebuild

#### Issue: WebView appears but shows blank white screen

**Cause:** URL is HTTP (not HTTPS) and App Transport Security blocks it.

**Solution for Development:**
1. Open `Info.plist` in Xcode (in Unity-iPhone group)
2. Add new row: `App Transport Security Settings` (Dictionary)
3. Add child: `Allow Arbitrary Loads` = `YES` (Boolean)
4. Rebuild

**Solution for Production:**
- Use HTTPS URLs only
- Configure specific ATS exceptions for your domains

#### Issue: No callbacks firing from WebView to Unity

**Symptoms:** WebView opens, but `OnSuccess`/`OnFailure` never triggers

**Cause:** GameObject name mismatch or event not subscribed.

**Solution:**
1. Verify GameObject name is exactly `"WebViewBridge"` (case-sensitive)
2. Check event subscription happens before calling `OpenWebView()`:
   ```csharp
   WebViewBridge.Instance.OnSuccess += HandleSuccess; // Subscribe first
   WebViewBridge.Instance.OpenWebView(url); // Then open
   ```
3. Check Xcode console for `UnitySendMessage` calls
4. Ensure your GameObject with the script isn't destroyed between scenes

#### Issue: Crash when opening WebView

**Cause:** Called from background thread or during scene transition.

**Solution:**
- Always call from main thread
- Don't call during scene loading
- Add null checks:
  ```csharp
  if (WebViewBridge.Instance != null)
  {
      WebViewBridge.Instance.OpenWebView(url);
  }
  ```

### Common Android Issues

#### Issue: "ClassNotFoundException: com.unity.webview.WebViewPlugin"

**Symptoms:** App crashes immediately when calling OpenWebView

**Cause:** Java file not included in build.

**Solution:**
1. Select `WebViewPlugin.java` in Unity Project window
2. Check Inspector → **Platform settings:**
   - ✅ "Android" must be checked
   - ✅ "CPU" should be "Any CPU"
3. If meta file is missing, right-click file → **Reimport**
4. Rebuild APK

#### Issue: WebView is blank or page won't load

**Cause:** Missing internet permission.

**Solution:**
1. Verify `AndroidManifest.xml` exists in `Assets/Plugins/Android/`
2. Ensure it contains:
   ```xml
   <uses-permission android:name="android.permission.INTERNET" />
   ```
3. Rebuild and reinstall APK
4. Check Logcat for errors:
   ```bash
   adb logcat -s WebViewPlugin:E chromium:E
   ```

#### Issue: Crash with "android.webkit.WebView cannot be cast to android.view.View"

**Cause:** WebView not initialized on UI thread.

**Solution:**
- This shouldn't happen with the provided code, but if you modify it:
- Always create/modify WebViews on `activity.runOnUiThread()`

#### Issue: JavaScript calls don't reach Unity

**Symptoms:** Buttons on web page don't trigger Unity callbacks

**Cause:** JavaScript interface not properly set up or wrong method names.

**Solution:**
1. Check Logcat for JavaScript errors:
   ```bash
   adb logcat -s chromium:E
   ```
2. Verify JavaScript is calling: `UnityAndroid.onSuccess(msg)` (not `unity_sdk`)
3. Check that `@JavascriptInterface` annotation is present on methods
4. Test with simple alert first:
   ```javascript
   alert("Test"); // Should work if JS is running
   window.unity_sdk.sendSuccess("test"); // Then test Unity bridge
   ```

### Common Unity Issues

#### Issue: "DllNotFoundException" on iOS

**Symptoms:** Exception when calling `_OpenWebView()`

**Cause:** Running in Unity Editor (not on device).

**Solution:**
- This is expected! Editor simulation should run instead
- Build to actual iOS device to test native code
- Check that `#if UNITY_IOS && !UNITY_EDITOR` is correct

#### Issue: Events fire multiple times

**Symptoms:** `OnSuccess` callback happens twice or more

**Cause:** Multiple event subscriptions without unsubscription.

**Solution:**
```csharp
private void Start()
{
    // Unsubscribe first (in case of scene reload)
    WebViewBridge.Instance.OnSuccess -= HandleSuccess;
    // Then subscribe
    WebViewBridge.Instance.OnSuccess += HandleSuccess;
}

private void OnDestroy()
{
    // Always unsubscribe
    if (WebViewBridge.Instance != null)
    {
        WebViewBridge.Instance.OnSuccess -= HandleSuccess;
    }
}
```

#### Issue: "NullReferenceException" when accessing Instance

**Cause:** Accessing during static initialization or from background thread.

**Solution:**
- Access `WebViewBridge.Instance` only from main thread
- Access after `Awake()` has run
- Add null checks if calling from uncertain contexts

---

## Advanced Topics

### Customizing the WebView Appearance

You can modify the native code to customize how the WebView looks:

#### iOS: Change Dialog Size

In `WebViewPlugin.mm`, find:

```objective-c
CGFloat width = screenBounds.size.width * 0.8;  // Change 0.8 to adjust
CGFloat height = screenBounds.size.height * 0.8; // Change 0.8 to adjust
```

#### Android: Change Dialog Size

In `WebViewPlugin.java`, find:

```java
int width = (int)(metrics.widthPixels * 0.8);  // Change 0.8 to adjust
int height = (int)(metrics.heightPixels * 0.8); // Change 0.8 to adjust
```

#### iOS: Change Corner Radius

```objective-c
g_webView.layer.cornerRadius = 12.0; // Change radius here
```

#### Android: Change Background Color

```java
webViewContainer.setBackgroundColor(Color.WHITE); // Change to any color
```

### Adding More JavaScript Functions

You can extend the JavaScript SDK to add custom functionality:

#### Add to iOS (WebViewPlugin.mm):

```objective-c
// 1. Add message handler
[contentController addScriptMessageHandler:messageHandler name:@"myCustom"];

// 2. Add to JavaScript SDK
"myCustomFunc: function(data) {"
"    window.webkit.messageHandlers.myCustom.postMessage(data);"
"},"

// 3. Handle in WebViewMessageHandler
if ([messageName isEqualToString:@"myCustom"]) {
    UnitySendMessage([g_unityGameObjectName UTF8String], "OnCustomCallback", [messageBody UTF8String]);
}
```

#### Add to Android (WebViewPlugin.java):

```java
// 1. Add to JavaScript SDK injection
"myCustomFunc: function(data) {" +
"  UnityAndroid.onCustom(data);" +
"},"

// 2. Add to WebViewJavaScriptInterface
@JavascriptInterface
public void onCustom(String data) {
    sendMessageToUnity("OnCustomCallback", data);
}
```

#### Add to Unity (WebViewBridge.cs):

```csharp
// 1. Add event
public event Action<string> OnCustom;

// 2. Add callback method
public void OnCustomCallback(string data)
{
    OnCustom?.Invoke(data);
}
```

### Supporting Multiple WebViews

To support multiple WebViews simultaneously, you'll need to:

1. **Change singleton to manager pattern** in Unity
2. **Track multiple native instances** with unique IDs
3. **Pass instance ID** in all native calls
4. **Route callbacks** based on instance ID

This is more advanced - the current implementation supports one WebView at a time.

---

## Conclusion

Congratulations! You've built a complete native WebView plugin system for Unity that works on both iOS and Android. This tutorial taught you:

✅ **Native iOS development** with Objective-C++ and WKWebView  
✅ **Native Android development** with Java and Android WebView  
✅ **Unity native plugins** using P/Invoke (iOS) and JNI (Android)  
✅ **JavaScript bridges** for web-to-native communication  
✅ **Build automation** with Unity post-processors  
✅ **Cross-platform APIs** using C# conditional compilation  

### What You Built

- A **reusable plugin system** you can adapt for any WebView need
- **Bidirectional communication** between Unity, native code, and JavaScript
- **Production-ready code** with error handling and cleanup
- **Cross-platform abstraction** with a single Unity API

### Next Steps

- **Customize the appearance** to match your app's design
- **Add more JavaScript functions** for your specific needs
- **Implement additional features** like:
  - File upload support
  - Screenshot capture
  - Cookie management
  - Custom headers
- **Publish your plugin** to help other developers!

### Real-World Applications

This plugin architecture works for:
- Payment checkout flows (Stripe, PayPal, etc.)
- OAuth login (Google, Facebook, etc.)
- Web-based mini-games or content
- Terms of service / privacy policy displays
- Customer support chat widgets
- Any web content in your game!

### Resources

- **Unity Manual:** [Native Plugins](https://docs.unity3d.com/Manual/NativePlugins.html)
- **iOS:** [WKWebView Documentation](https://developer.apple.com/documentation/webkit/wkwebview)
- **Android:** [WebView Guide](https://developer.android.com/develop/ui/views/layout/webapps/webview)
- **Example Implementation:** [Stash Unity SDK](https://github.com/stashgg/stash-unity)

---

## Support

If you found this tutorial helpful, consider:
- ⭐ Starring the repository
- 📧 Sharing it with other Unity developers
- 💬 Contributing improvements

**Questions or Issues?** 
- Check the troubleshooting section above
- Review Unity forums for native plugin help
- Study the complete Stash SDK implementation for advanced examples

---

*Tutorial created for Unity developers building native integrations. No repository required - build everything from scratch!*
