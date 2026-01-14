# Stash Pay

This document provides a detailed guide on how to build an in-game native checkout popup that displays web-based payment pages within a mobile game, similar to how Apple Pay or Google Pay dialogs appear. This approach allows you to present web checkout flows without leaving the game context.

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Unity C# Wrapper](#unity-c-wrapper)
3. [iOS Native Implementation](#ios-native-implementation)
4. [Android Native Implementation](#android-native-implementation)
5. [JavaScript Bridge](#javascript-bridge)
6. [Card Presentation Mode](#card-presentation-mode)
7. [Popup Presentation Mode](#popup-presentation-mode)
8. [Gesture and Drag Handling](#gesture-and-drag-handling)
9. [Purchase State Lock](#purchase-state-lock)
10. [Device and Orientation Handling](#device-and-orientation-handling)
11. [Theming](#theming)
12. [Build Configuration](#build-configuration)

---

## Architecture Overview

The system uses three layers that communicate bidirectionally:

```
Unity (C#)  <-->  Native (iOS/Android)  <-->  Web Content (JavaScript)
```

**Unity to Native Communication:**
- iOS: P/Invoke with DllImport to call extern C functions
- Android: JNI via AndroidJavaClass/AndroidJavaObject

**Native to Unity Communication:**
- Both platforms use UnitySendMessage to invoke methods on a MonoBehaviour

**JavaScript to Native Communication:**
- iOS: WKScriptMessageHandler receives postMessage calls
- Android: @JavascriptInterface annotated methods receive direct calls

**Native to JavaScript Communication:**
- Both platforms inject JavaScript via evaluateJavaScript

---

## Unity C# Wrapper

### Singleton MonoBehaviour

```csharp
using System;
using UnityEngine;
using System.Runtime.InteropServices;
using AOT;

public class StashPayCard : MonoBehaviour
{
    private static StashPayCard _instance;
    
    public static StashPayCard Instance
    {
        get
        {
            if (_instance == null)
            {
                GameObject go = new GameObject("StashPayCard");
                _instance = go.AddComponent<StashPayCard>();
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
        }
    }
}
```

### Events

```csharp
public event Action OnSafariViewDismissed;
public event Action OnPaymentSuccess;
public event Action OnPaymentFailure;
public event Action<string> OnOptinResponse;
public event Action<double> OnPageLoaded;
public event Action<string, Exception> OnNativeException;
```

### iOS P/Invoke Declarations

```csharp
#if UNITY_IOS && !UNITY_EDITOR
    private delegate void SafariViewDismissedCallback();
    private delegate void PaymentSuccessCallback();
    private delegate void PaymentFailureCallback();
    private delegate void OptinResponseCallback(string optinType);
    private delegate void PageLoadedCallback(double loadTimeMs);
    
    [DllImport("__Internal")]
    private static extern void _StashPayCardOpenCheckoutInSafariVC(string url);
    
    [DllImport("__Internal")]
    private static extern void _StashPayCardOpenPopup(string url);
    
    [DllImport("__Internal")]
    private static extern void _StashPayCardOpenPopupWithSize(
        string url, 
        float portraitWidth, 
        float portraitHeight, 
        float landscapeWidth, 
        float landscapeHeight
    );
    
    [DllImport("__Internal")]
    private static extern void _StashPayCardSetSafariViewDismissedCallback(
        SafariViewDismissedCallback callback
    );
    
    [DllImport("__Internal")]
    private static extern void _StashPayCardSetPaymentSuccessCallback(
        PaymentSuccessCallback callback
    );
    
    [DllImport("__Internal")]
    private static extern void _StashPayCardSetPaymentFailureCallback(
        PaymentFailureCallback callback
    );
    
    [DllImport("__Internal")]
    private static extern void _StashPayCardSetCardConfigurationWithWidth(
        float heightRatio, 
        float verticalPosition, 
        float widthRatio
    );
    
    [DllImport("__Internal")]
    private static extern void _StashPayCardResetPresentationState();
    
    [DllImport("__Internal")]
    private static extern bool _StashPayCardIsCurrentlyPresented();
#endif
```

### Android JNI Wrapper

```csharp
#if UNITY_ANDROID && !UNITY_EDITOR
    private AndroidJavaClass androidPlugin;
    private AndroidJavaObject androidPluginInstance;
    
    private void InitializeAndroidPlugin()
    {
        if (androidPlugin == null)
        {
            try
            {
                androidPlugin = new AndroidJavaClass("com.stash.popup.StashPayCardPlugin");
                androidPluginInstance = androidPlugin.CallStatic<AndroidJavaObject>("getInstance");
            }
            catch (Exception e)
            {
                Debug.LogError($"StashPayCard: Failed to initialize Android plugin: {e.Message}");
            }
        }
    }
#endif
```

### Opening Checkout

```csharp
public void OpenCheckout(
    string url, 
    Action dismissCallback = null, 
    Action successCallback = null, 
    Action failureCallback = null)
{
    if (string.IsNullOrEmpty(url)) return;

    if (!url.StartsWith("http://") && !url.StartsWith("https://"))
    {
        url = "https://" + url;
    }

    OnSafariViewDismissed = dismissCallback;
    OnPaymentSuccess = successCallback;
    OnPaymentFailure = failureCallback;

#if UNITY_ANDROID && !UNITY_EDITOR
    InitializeAndroidPlugin();
    if (androidPluginInstance != null)
    {
        try
        {
            androidPluginInstance.Call("setCardConfiguration", 
                _cardHeightRatio, _cardVerticalPosition, _cardWidthRatio);
            androidPluginInstance.Call("openCheckout", url);
        }
        catch (Exception e)
        {
            HandleNativeException("OpenCheckout", e);
            Application.OpenURL(url);
        }
    }
    
#elif UNITY_IOS && !UNITY_EDITOR
    try
    {
        ApplyCardConfiguration();
        _StashPayCardSetSafariViewDismissedCallback(OnIOSSafariViewDismissed);
        _StashPayCardSetPaymentSuccessCallback(OnIOSPaymentSuccess);
        _StashPayCardSetPaymentFailureCallback(OnIOSPaymentFailure);
        _StashPayCardOpenCheckoutInSafariVC(url);
    }
    catch (Exception e)
    {
        HandleNativeException("OpenCheckout", e);
        Application.OpenURL(url);
    }
#else
    Application.OpenURL(url);
#endif
}
```

### iOS Static Callbacks with MonoPInvokeCallback

```csharp
#if UNITY_IOS && !UNITY_EDITOR
    [MonoPInvokeCallback(typeof(SafariViewDismissedCallback))]
    private static void OnIOSSafariViewDismissed()
    {
        Instance?.OnSafariViewDismissed?.Invoke();
    }
    
    [MonoPInvokeCallback(typeof(PaymentSuccessCallback))]
    private static void OnIOSPaymentSuccess()
    {
        Instance?.OnPaymentSuccess?.Invoke();
    }
    
    [MonoPInvokeCallback(typeof(PaymentFailureCallback))]
    private static void OnIOSPaymentFailure()
    {
        Instance?.OnPaymentFailure?.Invoke();
    }
    
    [MonoPInvokeCallback(typeof(OptinResponseCallback))]
    private static void OnIOSOptinResponse(string optinType)
    {
        Instance?.OnOptinResponse?.Invoke(optinType);
    }
#endif
```

### Android Callback Methods

```csharp
#if UNITY_ANDROID && !UNITY_EDITOR
    // Called by native via UnitySendMessage("StashPayCard", "OnAndroidPaymentSuccess", "")
    public void OnAndroidPaymentSuccess(string message)
    {
        OnPaymentSuccess?.Invoke();
    }
    
    public void OnAndroidPaymentFailure(string message)
    {
        OnPaymentFailure?.Invoke();
    }
    
    public void OnAndroidDialogDismissed(string message)
    {
        OnSafariViewDismissed?.Invoke();
    }
    
    public void OnAndroidOptinResponse(string optinType)
    {
        OnOptinResponse?.Invoke(optinType);
    }
    
    public void OnAndroidPageLoaded(string loadTimeMs)
    {
        if (double.TryParse(loadTimeMs, out double loadTime))
        {
            OnPageLoaded?.Invoke(loadTime);
        }
    }
#endif
```

### Configuration Properties

```csharp
private float _cardHeightRatio = 0.6f;
private float _cardVerticalPosition = 1.0f;
private float _cardWidthRatio = 1.0f;

public float CardHeightRatio
{
    get { return _cardHeightRatio; }
    set 
    { 
        _cardHeightRatio = Mathf.Clamp01(value);
        ApplyCardConfiguration();
    }
}

public float CardVerticalPosition
{
    get { return _cardVerticalPosition; }
    set 
    { 
        _cardVerticalPosition = Mathf.Clamp01(value);
        ApplyCardConfiguration();
    }
}

public float CardWidthRatio
{
    get { return _cardWidthRatio; }
    set 
    { 
        _cardWidthRatio = Mathf.Clamp01(value);
        ApplyCardConfiguration();
    }
}

private void ApplyCardConfiguration()
{
#if UNITY_ANDROID && !UNITY_EDITOR
    InitializeAndroidPlugin();
    androidPluginInstance?.Call("setCardConfiguration", 
        _cardHeightRatio, _cardVerticalPosition, _cardWidthRatio);
#elif UNITY_IOS && !UNITY_EDITOR
    _StashPayCardSetCardConfigurationWithWidth(
        _cardHeightRatio, _cardVerticalPosition, _cardWidthRatio);
#endif
}
```

---

## iOS Native Implementation

### Header and Imports

```objective-c
// StashPayCardURLHandler.mm

#import <Foundation/Foundation.h>
#import <SafariServices/SafariServices.h>
#import <WebKit/WebKit.h>
#import <QuartzCore/QuartzCore.h>
#import <objc/runtime.h>

extern void UnityPause(int pause);
extern void UnityResume(void);
```

### Callback Type Definitions

```objective-c
typedef void (*SafariViewDismissedCallback)();
typedef void (*PaymentSuccessCallback)();
typedef void (*PaymentFailureCallback)();
typedef void (*OptinResponseCallback)(const char* optinType);
typedef void (*PageLoadedCallback)(double loadTimeMs);
typedef void (*NativeErrorCallback)(const char* operation, const char* errorMessage);

SafariViewDismissedCallback _safariViewDismissedCallback = NULL;
PaymentSuccessCallback _paymentSuccessCallback = NULL;
PaymentFailureCallback _paymentFailureCallback = NULL;
OptinResponseCallback _optinResponseCallback = NULL;
PageLoadedCallback _pageLoadedCallback = NULL;
```

### Global State Variables

```objective-c
BOOL _callbackWasCalled = NO;
BOOL _isCardCurrentlyPresented = NO;
BOOL _paymentSuccessHandled = NO;
BOOL _unityWasPaused = NO;

static CGFloat _cardHeightRatio = 0.4;
static CGFloat _cardVerticalPosition = 1.0;
static CGFloat _cardWidthRatio = 1.0;

static BOOL _usePopupPresentation = NO;
static BOOL _isCardExpanded = NO;

static const CGFloat kSpringDampingDefault = 0.85f;
static const CGFloat kAnimationDurationDefault = 0.4f;
static const CGFloat kCornerRadiusDefault = 20.0f;
static const CGFloat kDragTrayHeight = 44.0f;
```

### Extern C Functions (Called from Unity)

```objective-c
extern "C" {
    
void _StashPayCardSetSafariViewDismissedCallback(SafariViewDismissedCallback callback) {
    _safariViewDismissedCallback = callback;
}

void _StashPayCardSetPaymentSuccessCallback(PaymentSuccessCallback callback) {
    _paymentSuccessCallback = callback;
}

void _StashPayCardSetPaymentFailureCallback(PaymentFailureCallback callback) {
    _paymentFailureCallback = callback;
}

void _StashPayCardSetOptinResponseCallback(OptinResponseCallback callback) {
    _optinResponseCallback = callback;
}

void _StashPayCardSetCardConfigurationWithWidth(
    float heightRatio, 
    float verticalPosition, 
    float widthRatio) 
{
    _cardHeightRatio = heightRatio;
    _cardVerticalPosition = verticalPosition;
    _cardWidthRatio = widthRatio;
}

void _StashPayCardOpenCheckoutInSafariVC(const char* url) {
    NSString* urlString = [NSString stringWithUTF8String:url];
    _usePopupPresentation = NO;
    
    dispatch_async(dispatch_get_main_queue(), ^{
        [[StashPayCardSafariDelegate sharedInstance] openCardWithURL:urlString];
    });
}

void _StashPayCardOpenPopup(const char* url) {
    NSString* urlString = [NSString stringWithUTF8String:url];
    _usePopupPresentation = YES;
    _useCustomPopupSize = NO;
    
    dispatch_async(dispatch_get_main_queue(), ^{
        [[StashPayCardSafariDelegate sharedInstance] openPopupWithURL:urlString];
    });
}

void _StashPayCardOpenPopupWithSize(
    const char* url,
    float portraitWidthMultiplier,
    float portraitHeightMultiplier,
    float landscapeWidthMultiplier,
    float landscapeHeightMultiplier) 
{
    NSString* urlString = [NSString stringWithUTF8String:url];
    _usePopupPresentation = YES;
    _useCustomPopupSize = YES;
    _customPortraitWidthMultiplier = portraitWidthMultiplier;
    _customPortraitHeightMultiplier = portraitHeightMultiplier;
    _customLandscapeWidthMultiplier = landscapeWidthMultiplier;
    _customLandscapeHeightMultiplier = landscapeHeightMultiplier;
    
    dispatch_async(dispatch_get_main_queue(), ^{
        [[StashPayCardSafariDelegate sharedInstance] openPopupWithURL:urlString];
    });
}

bool _StashPayCardIsCurrentlyPresented() {
    return _isCardCurrentlyPresented;
}

void _StashPayCardResetPresentationState() {
    dispatch_async(dispatch_get_main_queue(), ^{
        [[StashPayCardSafariDelegate sharedInstance] cleanupCardInstance];
    });
}

} // extern "C"
```

### Safari Delegate Singleton

```objective-c
@interface StashPayCardSafariDelegate : NSObject <SFSafariViewControllerDelegate, 
    UIGestureRecognizerDelegate, WKScriptMessageHandler>

+ (instancetype)sharedInstance;

@property (nonatomic, copy) void (^safariViewDismissedCallback)(void);
@property (nonatomic, strong) UIViewController *currentPresentedVC;
@property (nonatomic, strong) UIWindow *portraitWindow;
@property (nonatomic, strong) UIWindow *previousKeyWindow;
@property (nonatomic, strong) UIView *dragTrayView;
@property (nonatomic, assign) CGFloat initialY;
@property (nonatomic, assign) BOOL isPurchaseProcessing;

@end

@implementation StashPayCardSafariDelegate

+ (instancetype)sharedInstance {
    static StashPayCardSafariDelegate *sharedInstance = nil;
    static dispatch_once_t onceToken;
    dispatch_once(&onceToken, ^{
        sharedInstance = [[StashPayCardSafariDelegate alloc] init];
    });
    return sharedInstance;
}
```

### Creating the Card Window

```objective-c
- (void)openCardWithURL:(NSString *)urlString {
    // Reset state
    _callbackWasCalled = NO;
    _paymentSuccessHandled = NO;
    _isCardExpanded = NO;
    
    // Save current key window
    self.previousKeyWindow = [UIApplication sharedApplication].keyWindow;
    
    // Create new window above Unity
    CGRect screenBounds = [UIScreen mainScreen].bounds;
    self.portraitWindow = [[UIWindow alloc] initWithFrame:screenBounds];
    self.portraitWindow.windowLevel = UIWindowLevelAlert;
    self.portraitWindow.backgroundColor = [UIColor clearColor];
    
    // Create orientation-locked view controller
    OrientationLockedViewController *containerVC = [[OrientationLockedViewController alloc] init];
    containerVC.view.backgroundColor = [UIColor clearColor];
    
    // Calculate card frame
    CGFloat width = screenBounds.size.width * _cardWidthRatio;
    CGFloat height = screenBounds.size.height * _cardHeightRatio;
    CGFloat x = (screenBounds.size.width - width) / 2;
    CGFloat y = screenBounds.size.height * _cardVerticalPosition - height;
    
    containerVC.view.frame = CGRectMake(x, y, width, height);
    containerVC.customFrame = containerVC.view.frame;
    
    // Add semi-transparent overlay
    UIView *overlayView = [[UIView alloc] initWithFrame:screenBounds];
    overlayView.backgroundColor = [UIColor colorWithWhite:0.0 alpha:0.0];
    overlayView.tag = 9999;
    
    UITapGestureRecognizer *tapGesture = [[UITapGestureRecognizer alloc] 
        initWithTarget:self 
        action:@selector(overlayTapped:)];
    [overlayView addGestureRecognizer:tapGesture];
    
    // Create WKWebView
    WKWebViewConfiguration *config = [[WKWebViewConfiguration alloc] init];
    WKUserContentController *contentController = [[WKUserContentController alloc] init];
    
    // Add message handlers
    [contentController addScriptMessageHandler:self name:@"stashPaymentSuccess"];
    [contentController addScriptMessageHandler:self name:@"stashPaymentFailure"];
    [contentController addScriptMessageHandler:self name:@"stashPurchaseProcessing"];
    [contentController addScriptMessageHandler:self name:@"stashOptin"];
    [contentController addScriptMessageHandler:self name:@"stashExpand"];
    [contentController addScriptMessageHandler:self name:@"stashCollapse"];
    
    // Inject JavaScript SDK
    NSString *sdkScript = [self getJavaScriptSDKScript];
    WKUserScript *script = [[WKUserScript alloc] 
        initWithSource:sdkScript 
        injectionTime:WKUserScriptInjectionTimeAtDocumentStart 
        forMainFrameOnly:YES];
    [contentController addUserScript:script];
    
    config.userContentController = contentController;
    
    WKWebView *webView = [[WKWebView alloc] 
        initWithFrame:containerVC.view.bounds 
        configuration:config];
    webView.autoresizingMask = UIViewAutoresizingFlexibleWidth | UIViewAutoresizingFlexibleHeight;
    webView.backgroundColor = [UIColor clearColor];
    webView.scrollView.backgroundColor = [UIColor clearColor];
    webView.alpha = 0.0; // Start invisible, show after load
    
    // Configure delegates
    WebViewLoadDelegate *loadDelegate = [[WebViewLoadDelegate alloc] 
        initWithWebView:webView 
        loadingView:loadingView];
    webView.navigationDelegate = loadDelegate;
    
    WebViewUIDelegate *uiDelegate = [[WebViewUIDelegate alloc] init];
    webView.UIDelegate = uiDelegate;
    
    // Store delegates to prevent deallocation
    objc_setAssociatedObject(containerVC, "webViewDelegate", loadDelegate, 
        OBJC_ASSOCIATION_RETAIN_NONATOMIC);
    objc_setAssociatedObject(containerVC, "webViewUIDelegate", uiDelegate, 
        OBJC_ASSOCIATION_RETAIN_NONATOMIC);
    
    // Add views
    [containerVC.view addSubview:webView];
    
    // Create drag tray
    self.dragTrayView = [self createDragTray:width];
    [containerVC.view addSubview:self.dragTrayView];
    
    // Apply corner radius
    containerVC.view.layer.cornerRadius = kCornerRadiusDefault;
    containerVC.view.clipsToBounds = YES;
    
    // Setup window hierarchy
    UIViewController *rootVC = [[UIViewController alloc] init];
    rootVC.view.backgroundColor = [UIColor clearColor];
    [rootVC.view addSubview:overlayView];
    [rootVC.view addSubview:containerVC.view];
    
    self.portraitWindow.rootViewController = rootVC;
    self.currentPresentedVC = containerVC;
    
    [self.portraitWindow makeKeyAndVisible];
    _isCardCurrentlyPresented = YES;
    
    // Load URL with theme parameter
    NSString *themedURL = appendThemeQueryParameter(urlString);
    NSURL *url = [NSURL URLWithString:themedURL];
    [webView loadRequest:[NSURLRequest requestWithURL:url]];
    
    // Animate in
    [self animateCardIn:containerVC overlayView:overlayView];
}
```

### Slide-Up Animation

```objective-c
- (void)animateCardIn:(UIViewController *)containerVC overlayView:(UIView *)overlayView {
    // Start position: below screen
    CGRect startFrame = containerVC.view.frame;
    startFrame.origin.y = [UIScreen mainScreen].bounds.size.height;
    containerVC.view.frame = startFrame;
    
    [UIView animateWithDuration:kAnimationDurationDefault
                          delay:0
         usingSpringWithDamping:kSpringDampingDefault
          initialSpringVelocity:0
                        options:UIViewAnimationOptionCurveEaseOut
                     animations:^{
        containerVC.view.frame = ((OrientationLockedViewController *)containerVC).customFrame;
        overlayView.backgroundColor = [UIColor colorWithWhite:0.0 alpha:0.3];
    } completion:nil];
}
```

### Creating the Drag Tray

```objective-c
- (UIView *)createDragTray:(CGFloat)cardWidth {
    DragTrayView *tray = [[DragTrayView alloc] initWithFrame:
        CGRectMake(0, 0, cardWidth, kDragTrayHeight)];
    tray.backgroundColor = [UIColor clearColor];
    tray.tag = 8888;
    
    // Create handle
    UIView *handle = [[UIView alloc] initWithFrame:CGRectMake(
        (cardWidth / 2) - 18, 8, 36, 5)];
    handle.backgroundColor = [UIColor colorWithRed:0.82 green:0.82 blue:0.84 alpha:1.0];
    handle.layer.cornerRadius = 2.5;
    handle.tag = 8889;
    [tray addSubview:handle];
    
    // Add pan gesture
    UIPanGestureRecognizer *panGesture = [[UIPanGestureRecognizer alloc] 
        initWithTarget:self 
        action:@selector(handleDragTrayPanGesture:)];
    panGesture.delegate = self;
    [tray addGestureRecognizer:panGesture];
    
    return tray;
}
```

### WKScriptMessageHandler Implementation

```objective-c
- (void)userContentController:(WKUserContentController *)userContentController 
      didReceiveScriptMessage:(WKScriptMessage *)message {
    
    NSString *name = message.name;
    
    if ([name isEqualToString:@"stashPaymentSuccess"]) {
        if (_paymentSuccessHandled) return;
        _paymentSuccessHandled = YES;
        self.isPurchaseProcessing = NO;
        
        dispatch_async(dispatch_get_main_queue(), ^{
            if (_paymentSuccessCallback != NULL) {
                _paymentSuccessCallback();
            }
            [self dismissWithAnimation:^{
                [self cleanupCardInstance];
            }];
        });
    }
    else if ([name isEqualToString:@"stashPaymentFailure"]) {
        if (_paymentSuccessHandled) return;
        _paymentSuccessHandled = YES;
        self.isPurchaseProcessing = NO;
        
        dispatch_async(dispatch_get_main_queue(), ^{
            if (_paymentFailureCallback != NULL) {
                _paymentFailureCallback();
            }
            [self dismissWithAnimation:^{
                [self cleanupCardInstance];
            }];
        });
    }
    else if ([name isEqualToString:@"stashPurchaseProcessing"]) {
        self.isPurchaseProcessing = YES;
    }
    else if ([name isEqualToString:@"stashOptin"]) {
        NSString *optinType = @"";
        if ([message.body isKindOfClass:[NSString class]]) {
            optinType = (NSString *)message.body;
        }
        
        dispatch_async(dispatch_get_main_queue(), ^{
            if (_optinResponseCallback != NULL) {
                _optinResponseCallback([optinType UTF8String]);
            }
            [self dismissWithAnimation:^{
                [self cleanupCardInstance];
            }];
        });
    }
    else if ([name isEqualToString:@"stashExpand"]) {
        [self expandCardToFullScreen];
    }
    else if ([name isEqualToString:@"stashCollapse"]) {
        [self collapseCardToOriginal];
    }
}
```

### Dismiss Animation

```objective-c
- (void)dismissWithAnimation:(void (^)(void))completion {
    if (!self.currentPresentedVC) {
        if (completion) completion();
        return;
    }
    
    CGRect screenBounds = [UIScreen mainScreen].bounds;
    CGFloat dismissY = screenBounds.size.height;
    
    OrientationLockedViewController *containerVC = 
        (OrientationLockedViewController *)self.currentPresentedVC;
    UIView *overlayView = [self.portraitWindow.rootViewController.view viewWithTag:9999];
    
    containerVC.skipLayoutDuringInitialSetup = YES;
    
    CGFloat animationDuration = _usePopupPresentation ? 0.18 : 0.25;
    
    [UIView animateWithDuration:animationDuration 
                          delay:0 
                        options:UIViewAnimationOptionCurveEaseInOut 
                     animations:^{
        if (_usePopupPresentation) {
            containerVC.view.alpha = 0.0;
            containerVC.view.transform = CGAffineTransformMakeScale(0.9, 0.9);
        } else {
            CGRect frame = containerVC.view.frame;
            frame.origin.y = dismissY;
            containerVC.view.frame = frame;
        }
        
        if (overlayView) {
            overlayView.backgroundColor = [UIColor colorWithWhite:0.0 alpha:0.0];
        }
    } completion:^(BOOL finished) {
        containerVC.skipLayoutDuringInitialSetup = NO;
        if (completion) completion();
    }];
}
```

### Cleanup

```objective-c
- (void)cleanupCardInstance {
    // Remove message handlers
    if (self.currentPresentedVC) {
        for (UIView *subview in self.currentPresentedVC.view.subviews) {
            if ([subview isKindOfClass:[WKWebView class]]) {
                WKWebView *webView = (WKWebView *)subview;
                [webView stopLoading];
                webView.navigationDelegate = nil;
                webView.UIDelegate = nil;
                
                WKUserContentController *controller = 
                    webView.configuration.userContentController;
                [controller removeScriptMessageHandlerForName:@"stashPaymentSuccess"];
                [controller removeScriptMessageHandlerForName:@"stashPaymentFailure"];
                [controller removeScriptMessageHandlerForName:@"stashPurchaseProcessing"];
                [controller removeScriptMessageHandlerForName:@"stashOptin"];
                [controller removeScriptMessageHandlerForName:@"stashExpand"];
                [controller removeScriptMessageHandlerForName:@"stashCollapse"];
                [controller removeAllUserScripts];
                
                [webView loadHTMLString:@"" baseURL:nil];
                [webView removeFromSuperview];
                break;
            }
        }
    }
    
    // Remove drag tray
    if (self.dragTrayView) {
        [self.dragTrayView removeFromSuperview];
        self.dragTrayView = nil;
    }
    
    // Hide window
    if (self.portraitWindow) {
        self.portraitWindow.hidden = YES;
        self.portraitWindow.rootViewController = nil;
        
        if (self.previousKeyWindow) {
            [self.previousKeyWindow makeKeyAndVisible];
            self.previousKeyWindow = nil;
        }
        
        self.portraitWindow = nil;
    }
    
    // Resume Unity if paused
    if (_unityWasPaused) {
        UnityResume();
        _unityWasPaused = NO;
    }
    
    // Reset state
    self.currentPresentedVC = nil;
    self.isPurchaseProcessing = NO;
    _isCardExpanded = NO;
    _isCardCurrentlyPresented = NO;
    _usePopupPresentation = NO;
    _callbackWasCalled = NO;
    _paymentSuccessHandled = NO;
}
```

---

## Android Native Implementation

### Plugin Singleton Class

```java
package com.stash.popup;

import android.app.Activity;
import android.app.Dialog;
import android.content.Intent;
import android.graphics.Color;
import android.graphics.Outline;
import android.graphics.drawable.GradientDrawable;
import android.os.Handler;
import android.os.Looper;
import android.util.DisplayMetrics;
import android.util.Log;
import android.view.Gravity;
import android.view.View;
import android.view.ViewGroup;
import android.view.ViewOutlineProvider;
import android.view.Window;
import android.view.WindowManager;
import android.webkit.JavascriptInterface;
import android.webkit.WebChromeClient;
import android.webkit.WebSettings;
import android.webkit.WebView;
import android.webkit.WebViewClient;
import android.widget.FrameLayout;
import android.widget.ProgressBar;
import com.unity3d.player.UnityPlayer;

public class StashPayCardPlugin {
    private static final String TAG = "StashPayCard";
    private static StashPayCardPlugin instance;
    
    private Dialog currentDialog;
    private WebView webView;
    private FrameLayout currentContainer;
    private ProgressBar loadingIndicator;
    
    private float cardHeightRatio = 0.6f;
    private boolean isCurrentlyPresented;
    private boolean paymentSuccessHandled;
    private boolean isPurchaseProcessing;
    private boolean usePopupPresentation;
    
    public static StashPayCardPlugin getInstance() {
        if (instance == null) {
            instance = new StashPayCardPlugin();
        }
        return instance;
    }
    
    private StashPayCardPlugin() {}
```

### Opening Checkout

```java
public void openCheckout(String url) {
    try {
        usePopupPresentation = false;
        openURLInternal(url);
    } catch (Exception e) {
        Log.e(TAG, "Error in openCheckout: " + e.getMessage(), e);
        cleanupAllViews();
    }
}

public void openPopup(String url) {
    try {
        usePopupPresentation = true;
        openURLInternal(url);
    } catch (Exception e) {
        Log.e(TAG, "Error in openPopup: " + e.getMessage(), e);
        cleanupAllViews();
    }
}

private void openURLInternal(String url) {
    Activity activity = UnityPlayer.currentActivity;
    if (activity == null || url == null || url.isEmpty()) {
        Log.e(TAG, "Invalid activity or URL");
        return;
    }

    if (!url.startsWith("http://") && !url.startsWith("https://")) {
        url = "https://" + url;
    }

    // Append theme parameter
    url = StashWebViewUtils.appendThemeQueryParameter(url, 
        StashWebViewUtils.isDarkTheme(activity));

    final String finalUrl = url;

    activity.runOnUiThread(() -> {
        if (usePopupPresentation) {
            createAndShowPopupDialog(finalUrl, activity);
        } else {
            launchPortraitActivity(finalUrl, activity);
        }
    });
}
```

### Launching Card Activity (Portrait-Locked)

```java
private void launchPortraitActivity(String url, Activity activity) {
    android.view.Display display = activity.getWindowManager().getDefaultDisplay();
    int rotation = display.getRotation();
    boolean isLandscape = (rotation == Surface.ROTATION_90 || rotation == Surface.ROTATION_270);
    
    Intent intent = new Intent();
    intent.setClassName(activity, "com.stash.popup.StashPayCardPortraitActivity");
    intent.putExtra("url", url);
    intent.putExtra("initialURL", url);
    intent.putExtra("cardHeightRatio", cardHeightRatio);
    intent.putExtra("usePopup", usePopupPresentation);
    intent.putExtra("wasLandscape", isLandscape);
    intent.addFlags(Intent.FLAG_ACTIVITY_NO_ANIMATION | Intent.FLAG_ACTIVITY_REORDER_TO_FRONT);
    
    activity.startActivity(intent);
    activity.overridePendingTransition(0, 0);
    isCurrentlyPresented = true;
}
```

### Creating Popup Dialog

```java
private void createAndShowPopupDialog(String url, final Activity activity) {
    cleanupAllViews();
    paymentSuccessHandled = false;

    currentDialog = new Dialog(activity, android.R.style.Theme_Translucent_NoTitleBar_Fullscreen);
    currentDialog.requestWindowFeature(Window.FEATURE_NO_TITLE);

    // Main frame with dim background
    FrameLayout mainFrame = new FrameLayout(activity);
    mainFrame.setBackgroundColor(Color.parseColor("#20000000"));
    
    // Tap outside to dismiss
    mainFrame.setOnClickListener(v -> {
        if (!isPurchaseProcessing && currentDialog != null && currentDialog.isShowing()) {
            currentDialog.dismiss();
        }
    });
    
    // Calculate dimensions
    int[] dimensions = calculatePopupDimensions(activity);
    
    // Create container
    currentContainer = new FrameLayout(activity);
    FrameLayout.LayoutParams containerParams = new FrameLayout.LayoutParams(
        dimensions[0], dimensions[1]);
    containerParams.gravity = Gravity.CENTER;
    currentContainer.setLayoutParams(containerParams);
    
    // Apply rounded corners
    GradientDrawable popupBg = new GradientDrawable();
    popupBg.setColor(StashWebViewUtils.getThemeBackgroundColor(activity));
    float radius = StashWebViewUtils.dpToPx(activity, 12);
    popupBg.setCornerRadius(radius);
    currentContainer.setBackground(popupBg);
    
    // Apply elevation
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.LOLLIPOP) {
        currentContainer.setElevation(StashWebViewUtils.dpToPx(activity, 24));
        currentContainer.setOutlineProvider(new ViewOutlineProvider() {
            @Override
            public void getOutline(View view, Outline outline) {
                outline.setRoundRect(0, 0, view.getWidth(), view.getHeight(), radius);
            }
        });
        currentContainer.setClipToOutline(true);
    }
    
    // Create WebView
    webView = new WebView(activity);
    FrameLayout.LayoutParams webViewParams = new FrameLayout.LayoutParams(
        FrameLayout.LayoutParams.MATCH_PARENT, 
        FrameLayout.LayoutParams.MATCH_PARENT);
    webView.setLayoutParams(webViewParams);
    currentContainer.addView(webView);
    
    setupPopupWebView(webView, url, activity);
    
    // Prevent clicks on container from dismissing
    currentContainer.setOnClickListener(v -> {});
    
    mainFrame.addView(currentContainer);
    currentDialog.setContentView(mainFrame);

    // Configure window
    Window window = currentDialog.getWindow();
    if (window != null) {
        window.setLayout(ViewGroup.LayoutParams.MATCH_PARENT, 
            ViewGroup.LayoutParams.MATCH_PARENT);
        window.setBackgroundDrawableResource(android.R.color.transparent);
        window.addFlags(WindowManager.LayoutParams.FLAG_DIM_BEHIND);
        WindowManager.LayoutParams params = window.getAttributes();
        params.dimAmount = 0.3f;
        window.setAttributes(params);
    }
    
    // Dismiss listener
    currentDialog.setOnDismissListener(dialog -> {
        if (!paymentSuccessHandled) {
            StashUnityBridge.sendDialogDismissed();
        }
        cleanupAllViews();
        isCurrentlyPresented = false;
    });
    
    // Prevent dismissal during processing
    currentDialog.setCanceledOnTouchOutside(!isPurchaseProcessing);
    currentDialog.setCancelable(!isPurchaseProcessing);
    
    currentDialog.show();
    animateFadeIn();
    isCurrentlyPresented = true;
}
```

### WebView Configuration

```java
private void setupPopupWebView(WebView webView, String url, final Activity activity) {
    StashWebViewUtils.configureWebViewSettings(webView, 
        StashWebViewUtils.isDarkTheme(activity));
    
    webView.setWebViewClient(new WebViewClient() {
        @Override
        public void onPageStarted(WebView view, String url, android.graphics.Bitmap favicon) {
            super.onPageStarted(view, url, favicon);
            pageLoadStartTime = System.currentTimeMillis();
            showLoadingIndicator(activity);
            injectStashSDKFunctions();
        }
        
        @Override
        public void onPageFinished(WebView view, String url) {
            super.onPageFinished(view, url);
            
            if (pageLoadStartTime > 0) {
                long loadTimeMs = System.currentTimeMillis() - pageLoadStartTime;
                StashUnityBridge.sendPageLoaded(loadTimeMs);
                pageLoadStartTime = 0;
            }
            
            injectStashSDKFunctions();
            view.postDelayed(() -> {
                hideLoadingIndicator(activity);
                view.setVisibility(View.VISIBLE);
            }, 300);
        }
    });
    
    webView.setWebChromeClient(new WebChromeClient());
    webView.addJavascriptInterface(new StashJavaScriptInterface(), "StashAndroid");
    webView.setVerticalScrollBarEnabled(false);
    webView.setHorizontalScrollBarEnabled(false);
    webView.setBackgroundColor(Color.TRANSPARENT);
    webView.loadUrl(url);
}
```

### JavaScript Interface

```java
private class StashJavaScriptInterface {
    @JavascriptInterface
    public void onPaymentSuccess() {
        if (paymentSuccessHandled) return;
        paymentSuccessHandled = true;
        isPurchaseProcessing = false;

        new Handler(Looper.getMainLooper()).post(() -> {
            StashUnityBridge.sendPaymentSuccess();
            dismissCurrentDialog();
        });
    }
    
    @JavascriptInterface
    public void onPaymentFailure() {
        if (paymentSuccessHandled) return;
        paymentSuccessHandled = true;
        isPurchaseProcessing = false;
        
        new Handler(Looper.getMainLooper()).post(() -> {
            StashUnityBridge.sendPaymentFailure();
            dismissCurrentDialog();
        });
    }
    
    @JavascriptInterface
    public void onPurchaseProcessing() {
        isPurchaseProcessing = true;
        new Handler(Looper.getMainLooper()).post(() -> {
            if (currentDialog != null && currentDialog.isShowing()) {
                currentDialog.setCanceledOnTouchOutside(false);
                currentDialog.setCancelable(false);
            }
        });
    }
    
    @JavascriptInterface
    public void setPaymentChannel(String optinType) {
        new Handler(Looper.getMainLooper()).post(() -> {
            StashUnityBridge.sendOptInResponse(optinType != null ? optinType : "");
            dismissCurrentDialog();
        });
    }
    
    @JavascriptInterface
    public void expand() {
        // Expand card implementation
    }
    
    @JavascriptInterface
    public void collapse() {
        // Collapse card implementation
    }
}
```

### Unity Bridge

```java
package com.stash.popup;

import android.util.Log;
import com.unity3d.player.UnityPlayer;

public class StashUnityBridge {
    private static final String TAG = "StashUnityBridge";
    private static final String UNITY_GAME_OBJECT = "StashPayCard";

    public static final String MSG_ON_PAYMENT_SUCCESS = "OnAndroidPaymentSuccess";
    public static final String MSG_ON_PAYMENT_FAILURE = "OnAndroidPaymentFailure";
    public static final String MSG_ON_OPTIN_RESPONSE = "OnAndroidOptinResponse";
    public static final String MSG_ON_DIALOG_DISMISSED = "OnAndroidDialogDismissed";
    public static final String MSG_ON_PAGE_LOADED = "OnAndroidPageLoaded";

    public static void sendMessage(String methodName, String message) {
        try {
            UnityPlayer.UnitySendMessage(UNITY_GAME_OBJECT, methodName, 
                message != null ? message : "");
        } catch (Exception e) {
            Log.e(TAG, "Failed to send Unity message: " + methodName);
        }
    }

    public static void sendPaymentSuccess() {
        sendMessage(MSG_ON_PAYMENT_SUCCESS, "");
    }

    public static void sendPaymentFailure() {
        sendMessage(MSG_ON_PAYMENT_FAILURE, "");
    }

    public static void sendOptInResponse(String optinType) {
        sendMessage(MSG_ON_OPTIN_RESPONSE, optinType);
    }

    public static void sendDialogDismissed() {
        sendMessage(MSG_ON_DIALOG_DISMISSED, "");
    }

    public static void sendPageLoaded(long loadTimeMs) {
        sendMessage(MSG_ON_PAGE_LOADED, String.valueOf(loadTimeMs));
    }
}
```

### WebView Utilities

```java
package com.stash.popup;

import android.app.Activity;
import android.content.Context;
import android.content.res.Configuration;
import android.graphics.Color;
import android.net.Uri;
import android.os.Build;
import android.util.DisplayMetrics;
import android.webkit.CookieManager;
import android.webkit.WebSettings;
import android.webkit.WebView;

public class StashWebViewUtils {
    public static final String COLOR_BACKGROUND_DIM = "#20000000";
    public static final String COLOR_DARK_BG = "#1C1C1E";
    
    public static final String JS_SDK_SCRIPT = "(function() {" +
        "  window.stash_sdk = window.stash_sdk || {};" +
        "  window.stash_sdk.onPaymentSuccess = function(data) {" +
        "    try { StashAndroid.onPaymentSuccess(); } catch(e) {}" +
        "  };" +
        "  window.stash_sdk.onPaymentFailure = function(data) {" +
        "    try { StashAndroid.onPaymentFailure(); } catch(e) {}" +
        "  };" +
        "  window.stash_sdk.onPurchaseProcessing = function(data) {" +
        "    try { StashAndroid.onPurchaseProcessing(); } catch(e) {}" +
        "  };" +
        "  window.stash_sdk.setPaymentChannel = function(optinType) {" +
        "    try { StashAndroid.setPaymentChannel(optinType || ''); } catch(e) {}" +
        "  };" +
        "  window.stash_sdk.expand = function() {" +
        "    try { StashAndroid.expand(); } catch(e) {}" +
        "  };" +
        "  window.stash_sdk.collapse = function() {" +
        "    try { StashAndroid.collapse(); } catch(e) {}" +
        "  };" +
        "})();";

    public static boolean isDarkTheme(Context context) {
        if (context == null) return false;
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
            int nightModeFlags = context.getResources().getConfiguration().uiMode 
                & Configuration.UI_MODE_NIGHT_MASK;
            return nightModeFlags == Configuration.UI_MODE_NIGHT_YES;
        }
        return false;
    }

    public static int dpToPx(Context context, int dp) {
        return Math.round(dp * context.getResources().getDisplayMetrics().density);
    }

    public static boolean isTablet(Activity activity) {
        DisplayMetrics metrics = activity.getResources().getDisplayMetrics();
        int smallerDimension = Math.min(metrics.widthPixels, metrics.heightPixels);
        float smallerDp = smallerDimension / metrics.density;
        return smallerDp >= 600;
    }

    public static void configureWebViewSettings(WebView webView, boolean isDarkTheme) {
        WebSettings settings = webView.getSettings();
        settings.setAllowFileAccess(false);
        settings.setAllowContentAccess(false);
        settings.setJavaScriptEnabled(true);
        settings.setDomStorageEnabled(true);
        settings.setLoadWithOverviewMode(true);
        settings.setUseWideViewPort(true);
        settings.setBuiltInZoomControls(false);
        settings.setDisplayZoomControls(false);
        settings.setSupportZoom(false);
        
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.LOLLIPOP) {
            CookieManager.getInstance().setAcceptThirdPartyCookies(webView, true);
        }
        CookieManager.getInstance().setAcceptCookie(true);
        
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
            settings.setForceDark(isDarkTheme ? 
                WebSettings.FORCE_DARK_ON : WebSettings.FORCE_DARK_OFF);
        }
    }

    public static String appendThemeQueryParameter(String url, boolean isDarkTheme) {
        if (url == null || url.isEmpty()) return url;
        
        Uri uri = Uri.parse(url);
        Uri.Builder builder = uri.buildUpon();
        builder.appendQueryParameter("theme", isDarkTheme ? "dark" : "light");
        return builder.build().toString();
    }

    public static int getThemeBackgroundColor(Context context) {
        return isDarkTheme(context) ? Color.parseColor(COLOR_DARK_BG) : Color.WHITE;
    }
}
```

---

## JavaScript Bridge

### iOS JavaScript SDK Script

```objective-c
- (NSString *)getJavaScriptSDKScript {
    return @"(function() {"
        "  window.stash_sdk = window.stash_sdk || {};"
        "  window.stash_sdk.onPaymentSuccess = function(data) {"
        "    window.webkit.messageHandlers.stashPaymentSuccess.postMessage(data || '');"
        "  };"
        "  window.stash_sdk.onPaymentFailure = function(data) {"
        "    window.webkit.messageHandlers.stashPaymentFailure.postMessage(data || '');"
        "  };"
        "  window.stash_sdk.onPurchaseProcessing = function(data) {"
        "    window.webkit.messageHandlers.stashPurchaseProcessing.postMessage(data || '');"
        "  };"
        "  window.stash_sdk.setPaymentChannel = function(channelType) {"
        "    window.webkit.messageHandlers.stashOptin.postMessage(channelType || '');"
        "  };"
        "  window.stash_sdk.expand = function() {"
        "    window.webkit.messageHandlers.stashExpand.postMessage('');"
        "  };"
        "  window.stash_sdk.collapse = function() {"
        "    window.webkit.messageHandlers.stashCollapse.postMessage('');"
        "  };"
        "})();";
}
```

### Web Page Usage

```html
<!DOCTYPE html>
<html>
<head>
    <title>Checkout</title>
</head>
<body>
    <button onclick="completePayment()">Complete Payment</button>
    <button onclick="cancelPayment()">Cancel</button>
    
    <script>
        function completePayment() {
            // Mark as processing first
            if (window.stash_sdk && window.stash_sdk.onPurchaseProcessing) {
                window.stash_sdk.onPurchaseProcessing();
            }
            
            // Simulate payment processing
            setTimeout(() => {
                if (window.stash_sdk && window.stash_sdk.onPaymentSuccess) {
                    window.stash_sdk.onPaymentSuccess({ orderId: '12345' });
                }
            }, 2000);
        }
        
        function cancelPayment() {
            if (window.stash_sdk && window.stash_sdk.onPaymentFailure) {
                window.stash_sdk.onPaymentFailure({ reason: 'User cancelled' });
            }
        }
        
        function selectPaymentChannel(channel) {
            // channel = 'stash_pay' or 'native_iap'
            if (window.stash_sdk && window.stash_sdk.setPaymentChannel) {
                window.stash_sdk.setPaymentChannel(channel);
            }
        }
    </script>
</body>
</html>
```

---

## Card Presentation Mode

### iPhone Card Layout

```objective-c
// Calculate frame for bottom-aligned card
CGRect screenBounds = [UIScreen mainScreen].bounds;
CGFloat width = screenBounds.size.width * _cardWidthRatio;
CGFloat height = screenBounds.size.height * _cardHeightRatio;
CGFloat x = (screenBounds.size.width - width) / 2;
CGFloat y = screenBounds.size.height * _cardVerticalPosition - height;

if (y < 0) y = 0;

// Round only top corners
UIBezierPath *path = [UIBezierPath bezierPathWithRoundedRect:bounds
    byRoundingCorners:UIRectCornerTopLeft | UIRectCornerTopRight
    cornerRadii:CGSizeMake(kCornerRadiusDefault, kCornerRadiusDefault)];
CAShapeLayer *maskLayer = [[CAShapeLayer alloc] init];
maskLayer.path = path.CGPath;
containerVC.view.layer.mask = maskLayer;
```

### iPad Card Layout

```objective-c
CGSize calculateiPadCardSize(CGRect screenBounds) {
    // Always use landscape dimensions for consistent size
    CGFloat landscapeWidth = fmax(screenBounds.size.width, screenBounds.size.height);
    CGFloat landscapeHeight = fmin(screenBounds.size.width, screenBounds.size.height);
    
    // 3:4 aspect ratio
    CGFloat targetAspectRatio = 0.75;
    
    // 80% of width, 75% of height
    CGFloat maxCardWidth = landscapeWidth * 0.8;
    CGFloat maxCardHeight = landscapeHeight * 0.75;
    
    CGFloat cardWidth, cardHeight;
    
    if (maxCardWidth / targetAspectRatio <= maxCardHeight) {
        cardWidth = maxCardWidth;
        cardHeight = cardWidth / targetAspectRatio;
    } else {
        cardHeight = maxCardHeight;
        cardWidth = cardHeight * targetAspectRatio;
    }
    
    return CGSizeMake(cardWidth, cardHeight);
}

// Center on screen, round all corners
CGSize cardSize = calculateiPadCardSize(screenBounds);
CGFloat x = (screenBounds.size.width - cardSize.width) / 2;
CGFloat y = (screenBounds.size.height - cardSize.height) / 2;
```

---

## Popup Presentation Mode

### Popup Dimension Calculation

```java
private int[] calculatePopupDimensions(Activity activity) {
    DisplayMetrics metrics = activity.getResources().getDisplayMetrics();
    boolean isLandscape = activity.getResources().getConfiguration().orientation 
        == Configuration.ORIENTATION_LANDSCAPE;
    
    int smallerDimension = Math.min(metrics.widthPixels, metrics.heightPixels);
    boolean isTablet = StashWebViewUtils.isTablet(activity);
    
    int baseSize = Math.max(
        isTablet ? dpToPx(activity, 400) : dpToPx(activity, 300),
        Math.min(dpToPx(activity, 500), (int)(smallerDimension * (isTablet ? 0.5f : 0.75f)))
    );
    
    float widthMultiplier = isLandscape ? 1.2275445f : 1.0285f;
    float heightMultiplier = isLandscape ? 1.1385f : 1.485f;

    int popupWidth = (int)(baseSize * widthMultiplier);
    int popupHeight = (int)(baseSize * heightMultiplier);

    return new int[]{popupWidth, popupHeight};
}
```

### Orientation Change Handling

```java
private class PopupOrientationListener implements ViewTreeObserver.OnGlobalLayoutListener {
    private final Activity activity;
    private int lastOrientation = Configuration.ORIENTATION_UNDEFINED;

    @Override
    public void onGlobalLayout() {
        if (currentContainer != null && currentDialog != null && currentDialog.isShowing()) {
            int currentOrientation = activity.getResources().getConfiguration().orientation;
            
            if (currentOrientation != lastOrientation) {
                lastOrientation = currentOrientation;
                
                int[] newDimensions = calculatePopupDimensions(activity);
                FrameLayout.LayoutParams params = 
                    (FrameLayout.LayoutParams) currentContainer.getLayoutParams();
                
                // Animate resize
                currentContainer.animate()
                    .scaleX(0.95f)
                    .scaleY(0.95f)
                    .setDuration(100)
                    .withEndAction(() -> {
                        params.width = newDimensions[0];
                        params.height = newDimensions[1];
                        currentContainer.setLayoutParams(params);
                        currentContainer.animate()
                            .scaleX(1.0f)
                            .scaleY(1.0f)
                            .setDuration(200)
                            .start();
                    })
                    .start();
            }
        }
    }
}
```

---

## Gesture and Drag Handling

### iOS Pan Gesture Handler

```objective-c
- (void)handleDragTrayPanGesture:(UIPanGestureRecognizer *)gesture {
    if (self.isPurchaseProcessing) return;
    
    UIView *cardView = self.currentPresentedVC.view;
    CGPoint translation = [gesture translationInView:self.portraitWindow];
    CGPoint velocity = [gesture velocityInView:self.portraitWindow];
    
    switch (gesture.state) {
        case UIGestureRecognizerStateBegan:
            self.initialY = cardView.frame.origin.y;
            break;
            
        case UIGestureRecognizerStateChanged: {
            CGFloat newY = self.initialY + translation.y;
            CGFloat minY = 0;
            CGFloat maxY = [UIScreen mainScreen].bounds.size.height - 100;
            
            // Clamp with rubber band effect at top
            if (newY < minY) {
                newY = minY - (minY - newY) * 0.3;
            }
            
            CGRect newFrame = cardView.frame;
            newFrame.origin.y = MAX(newY, -50);
            cardView.frame = newFrame;
            
            // Update overlay opacity
            UIView *overlay = [self.portraitWindow.rootViewController.view viewWithTag:9999];
            CGFloat progress = MAX(0, MIN(1, (newY - self.initialY) / 200.0));
            overlay.backgroundColor = [UIColor colorWithWhite:0.0 alpha:0.3 * (1 - progress)];
            break;
        }
            
        case UIGestureRecognizerStateEnded:
        case UIGestureRecognizerStateCancelled: {
            CGFloat dismissThreshold = [UIScreen mainScreen].bounds.size.height * 0.25;
            CGFloat currentY = cardView.frame.origin.y;
            CGFloat dragDistance = currentY - self.initialY;
            
            BOOL shouldDismiss = (dragDistance > dismissThreshold) || (velocity.y > 1000);
            
            if (shouldDismiss) {
                [self dismissWithAnimation:^{
                    [self cleanupCardInstance];
                    [self callUnityCallbackOnce];
                }];
            } else {
                // Snap back
                [UIView animateWithDuration:0.3
                                      delay:0
                     usingSpringWithDamping:0.8
                      initialSpringVelocity:0
                                    options:UIViewAnimationOptionCurveEaseOut
                                 animations:^{
                    cardView.frame = ((OrientationLockedViewController *)self.currentPresentedVC).customFrame;
                    UIView *overlay = [self.portraitWindow.rootViewController.view viewWithTag:9999];
                    overlay.backgroundColor = [UIColor colorWithWhite:0.0 alpha:0.3];
                } completion:nil];
            }
            break;
        }
        default:
            break;
    }
}
```

### Android Drag Touch Listener

```java
private class DragHandleTouchListener implements View.OnTouchListener {
    private float initialY;
    private float initialTranslationY;
    private boolean isDragging;
    
    @Override
    public boolean onTouch(View v, MotionEvent event) {
        if (cardContainer == null || isPurchaseProcessing) return false;
        
        switch (event.getAction()) {
            case MotionEvent.ACTION_DOWN:
                initialY = event.getRawY();
                initialTranslationY = cardContainer.getTranslationY();
                isDragging = false;
                return true;
            
            case MotionEvent.ACTION_MOVE:
                float deltaY = event.getRawY() - initialY;
                
                if (Math.abs(deltaY) > dpToPx(10)) {
                    isDragging = true;
                    
                    if (deltaY > 0) {
                        // Dragging down
                        float newTranslationY = initialTranslationY + deltaY;
                        cardContainer.setTranslationY(newTranslationY);
                        
                        // Fade out as dragging
                        DisplayMetrics metrics = getResources().getDisplayMetrics();
                        float progress = Math.min(deltaY / metrics.heightPixels, 1.0f);
                        cardContainer.setAlpha(1.0f - (progress * 0.5f));
                    } else if (!isExpanded) {
                        // Dragging up - scale feedback for expand
                        float dragProgress = Math.min(
                            Math.abs(deltaY) / dpToPx(100), 1.0f);
                        cardContainer.setScaleX(1.0f + (dragProgress * 0.02f));
                        cardContainer.setScaleY(1.0f + (dragProgress * 0.02f));
                    }
                }
                return true;
            
            case MotionEvent.ACTION_UP:
            case MotionEvent.ACTION_CANCEL:
                if (isDragging) {
                    float finalDeltaY = event.getRawY() - initialY;
                    DisplayMetrics metrics = getResources().getDisplayMetrics();
                    
                    if (finalDeltaY > 0) {
                        int dismissThreshold = (int)(metrics.heightPixels * 0.25f);
                        if (finalDeltaY > dismissThreshold) {
                            animateDismiss();
                        } else {
                            animateSnapBack();
                        }
                    } else if (!isExpanded && Math.abs(finalDeltaY) > dpToPx(80)) {
                        animateExpand();
                    } else {
                        animateSnapBack();
                    }
                }
                return true;
        }
        return false;
    }
}
```

---

## Purchase State Lock

### Preventing Dismissal During Processing

When payment is being processed, all dismissal mechanisms must be disabled:

```java
// Android - Lock dialog
@JavascriptInterface
public void onPurchaseProcessing() {
    isPurchaseProcessing = true;
    new Handler(Looper.getMainLooper()).post(() -> {
        if (currentDialog != null && currentDialog.isShowing()) {
            currentDialog.setCanceledOnTouchOutside(false);
            currentDialog.setCancelable(false);
        }
    });
}

// In drag handler
if (isPurchaseProcessing) {
    return false; // Ignore all drag gestures
}

// In back button handler
@Override
public void onBackPressed() {
    if (isPurchaseProcessing) {
        return; // Ignore back button
    }
    dismissWithAnimation();
}
```

```objective-c
// iOS - Lock gestures
- (void)handleDragTrayPanGesture:(UIPanGestureRecognizer *)gesture {
    if (self.isPurchaseProcessing) return;
    // ... rest of gesture handling
}

- (void)overlayTapped:(UITapGestureRecognizer *)gesture {
    if (self.isPurchaseProcessing) return;
    // ... dismiss logic
}
```

---

## Device and Orientation Handling

### iOS Device Detection

```objective-c
BOOL isRunningOniPad() {
    UIDevice *currentDevice = [UIDevice currentDevice];
    return (currentDevice.userInterfaceIdiom == UIUserInterfaceIdiomPad);
}
```

### iOS Orientation Control

```objective-c
@implementation OrientationLockedViewController

- (UIInterfaceOrientationMask)supportedInterfaceOrientations {
    if (isRunningOniPad()) {
        return UIInterfaceOrientationMaskAll;
    }
    
    if (_usePopupPresentation) {
        return UIInterfaceOrientationMaskAll;
    }
    
    // Card mode on iPhone - lock to current
    UIInterfaceOrientation current = 
        [[UIApplication sharedApplication] statusBarOrientation];
    return (1 << current);
}

- (BOOL)shouldAutorotate {
    if (isRunningOniPad()) return YES;
    return _usePopupPresentation;
}

@end
```

### Android Orientation Lock

```java
// In StashPayCardPortraitActivity.onCreate
boolean isTablet = StashWebViewUtils.isTablet(this);

if (usePopup) {
    setRequestedOrientation(ActivityInfo.SCREEN_ORIENTATION_FULL_SENSOR);
} else if (!isTablet) {
    setRequestedOrientation(ActivityInfo.SCREEN_ORIENTATION_PORTRAIT);
}
// Tablets allow full rotation
```

---

## Theming

### iOS Theme Detection and Application

```objective-c
NSString* appendThemeQueryParameter(NSString* url) {
    NSString *theme = @"light";
    
    if (@available(iOS 13.0, *)) {
        UIUserInterfaceStyle style = 
            [UITraitCollection currentTraitCollection].userInterfaceStyle;
        if (style == UIUserInterfaceStyleDark) {
            theme = @"dark";
        }
    }
    
    NSString *separator = [url containsString:@"?"] ? @"&" : @"?";
    return [NSString stringWithFormat:@"%@%@theme=%@", url, separator, theme];
}

UIColor* getSystemBackgroundColor(void) {
    if (@available(iOS 13.0, *)) {
        UIUserInterfaceStyle style = 
            [UITraitCollection currentTraitCollection].userInterfaceStyle;
        return (style == UIUserInterfaceStyleDark) ? 
            [UIColor blackColor] : [UIColor systemBackgroundColor];
    }
    return [UIColor whiteColor];
}
```

### Android Theme Detection

```java
public static boolean isDarkTheme(Context context) {
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
        int nightModeFlags = context.getResources().getConfiguration().uiMode 
            & Configuration.UI_MODE_NIGHT_MASK;
        return nightModeFlags == Configuration.UI_MODE_NIGHT_YES;
    }
    return false;
}

// Apply forced dark mode to WebView (API 29+)
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
    settings.setForceDark(isDarkTheme ? 
        WebSettings.FORCE_DARK_ON : WebSettings.FORCE_DARK_OFF);
}
```

---

## Build Configuration

### iOS Post-Processor (Unity Editor Script)

```csharp
using UnityEditor;
using UnityEditor.Callbacks;
using UnityEditor.iOS.Xcode;
using System.IO;

public class AddWebKitFramework
{
    [PostProcessBuild(1)]
    public static void OnPostProcessBuild(BuildTarget target, string path)
    {
        if (target != BuildTarget.iOS) return;
        
        string projectPath = PBXProject.GetPBXProjectPath(path);
        PBXProject project = new PBXProject();
        project.ReadFromFile(projectPath);
        
        string mainTargetGuid = project.GetUnityMainTargetGuid();
        string frameworkTargetGuid = project.GetUnityFrameworkTargetGuid();
        
        // Add WebKit framework
        project.AddFrameworkToProject(mainTargetGuid, "WebKit.framework", false);
        project.AddFrameworkToProject(frameworkTargetGuid, "WebKit.framework", false);
        
        // Add SafariServices for fallback
        project.AddFrameworkToProject(mainTargetGuid, "SafariServices.framework", false);
        project.AddFrameworkToProject(frameworkTargetGuid, "SafariServices.framework", false);
        
        project.WriteToFile(projectPath);
    }
}
```

### Android Manifest Permissions

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    
    <application>
        <activity
            android:name="com.stash.popup.StashPayCardPortraitActivity"
            android:theme="@style/Theme.Translucent.NoTitleBar.Fullscreen"
            android:configChanges="orientation|screenSize|keyboardHidden"
            android:windowSoftInputMode="adjustResize" />
    </application>
</manifest>
```

### Android Gradle Dependencies (if using Chrome Custom Tabs fallback)

```gradle
dependencies {
    implementation 'androidx.browser:browser:1.4.0'
}
```

---

This document provides the complete technical reference for implementing a native checkout popup system. Each code snippet can be adapted to specific project requirements while maintaining the core architecture and communication patterns.
