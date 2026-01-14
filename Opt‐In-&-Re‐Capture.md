# Stash Opt-In & Re‐Capture Flow

This document provides a detailed guide on implementing an opt-in flow that allows players to choose their preferred payment method (alternative payment such as Stash Pay vs. native in-app purchases). This includes how preferences are stored, synchronized, and used to route purchases, as well as strategies for recapturing players who initially declined.

---

## Table of Contents

1. [Overview](#overview)
2. [Opening the Opt-In Popup](#opening-the-opt-in-popup)
3. [JavaScript SDK Integration](#javascript-sdk-integration)
4. [Handling the Response](#handling-the-response)
5. [Storing the Preference](#storing-the-preference)
6. [Backend Synchronization](#backend-synchronization)
7. [Purchase Routing](#purchase-routing)
8. [Recapture Strategies](#recapture-strategies)

---

## Overview

The opt-in flow is a decision point where players choose how they want to pay for in-game purchases. The two options are:

**Alternative Payment (stash_pay):** Purchases go through a web-based checkout system. This typically means lower platform fees for the developer, which can translate to savings for players or better margins for the business.

**Native IAP (native_iap):** Standard App Store or Google Play in-app purchases. This is what players are familiar with - their payment method is already on file, and purchases are one-tap.

The opt-in flow is critical because it determines the path every future purchase takes. A well-designed opt-in maximizes conversion to alternative payment while respecting player choice.

### Flow Summary

1. Game opens a popup with the opt-in URL
2. Player sees a web page explaining the options
3. Player taps their choice
4. Web page calls the JavaScript SDK
5. Native layer receives the selection
6. Native sends callback to Unity
7. Unity saves the preference locally
8. Unity syncs the preference to the backend
9. Future purchases route based on this preference

---

## Opening the Opt-In Popup

The opt-in uses the popup presentation mode - a centered modal dialog rather than a bottom sheet. This focuses the player's attention on the decision.

### Basic Implementation

Before opening the popup, subscribe to the event that will receive the player's choice:

```csharp
public class OptInManager : MonoBehaviour
{
    // Your opt-in URL - get this from Stash Studio
    private const string OPT_IN_URL = "https://store.yourgame.com/pay/channel-selection";
    
    private void Start()
    {
        // Subscribe BEFORE opening the popup
        StashPayCard.Instance.OnOptinResponse += HandleOptinResponse;
        StashPayCard.Instance.OnSafariViewDismissed += HandlePopupDismissed;
    }
    
    private void OnDestroy()
    {
        // Always clean up subscriptions
        if (StashPayCard.Instance != null)
        {
            StashPayCard.Instance.OnOptinResponse -= HandleOptinResponse;
            StashPayCard.Instance.OnSafariViewDismissed -= HandlePopupDismissed;
        }
    }
    
    public void ShowOptIn()
    {
        StashPayCard.Instance.OpenPopup(OPT_IN_URL);
    }
}
```

### Custom Sizing

The popup size can be customized for different content needs. Size is specified as multipliers applied to a base size calculated from screen dimensions.

```csharp
public void ShowOptInWithCustomSize()
{
    var customSize = new PopupSizeConfig
    {
        // Portrait orientation - taller than wide
        portraitWidthMultiplier = 0.9f,   // 90% of base width
        portraitHeightMultiplier = 0.8f,  // 80% of base height
        
        // Landscape orientation - wider than tall
        landscapeWidthMultiplier = 0.6f,
        landscapeHeightMultiplier = 0.85f
    };
    
    StashPayCard.Instance.OpenPopup(
        OPT_IN_URL,
        dismissCallback: null,
        successCallback: null,
        failureCallback: null,
        customSize: customSize
    );
}
```

The base size calculation adapts to phone vs tablet:

- **Phone:** `min(500, screenSmallestDimension * 0.75)`
- **Tablet:** `min(500, screenSmallestDimension * 0.50)`

So on a phone with a 393pt narrow dimension, base size would be `393 * 0.75 = 295pt`. With a portrait height multiplier of 1.5, final height would be `295 * 1.5 = 442pt`.

### When to Show Opt-In

The timing of the opt-in affects conversion rates. Common trigger points:

**First purchase intent** - When the player first taps a purchasable item, show opt-in before showing the store:

```csharp
public void OnPurchaseButtonTapped(string itemId)
{
    if (!HasPaymentPreference())
    {
        // First time - show opt-in first
        _pendingItemId = itemId;
        ShowOptIn();
    }
    else
    {
        // Already has preference - go straight to purchase
        InitiatePurchase(itemId);
    }
}

private void HandleOptinResponse(string channel)
{
    SavePreference(channel);
    
    // Continue with the pending purchase
    if (!string.IsNullOrEmpty(_pendingItemId))
    {
        InitiatePurchase(_pendingItemId);
        _pendingItemId = null;
    }
}
```

**After tutorial** - When engagement is high but before spending patterns are established.

**In settings** - A "Payment method" option lets players change their preference anytime.

---

## JavaScript SDK Integration

The opt-in web page communicates player choice back to the game through the JavaScript SDK. The native layer injects this SDK when the page loads.

### What Gets Injected

The native code injects a script that creates `window.stash_sdk`:

```javascript
// Injected by native layer at document start
(function() {
    window.stash_sdk = window.stash_sdk || {};
    
    window.stash_sdk.setPaymentChannel = function(channelType) {
        // iOS: Call message handler
        // window.webkit.messageHandlers.stashOptin.postMessage(channelType);
        
        // Android: Call JavaScript interface
        // StashAndroid.setPaymentChannel(channelType);
    };
})();
```

The actual implementation differs by platform, but from JavaScript's perspective, you just call the function.

### Opt-In Page Structure

A basic opt-in page structure:

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>Payment Options</title>
</head>
<body>
    <div class="container">
        <h1>How would you like to pay?</h1>
        
        <!-- Alternative payment option - make this stand out -->
        <button id="stash-option" onclick="selectStashPay()">
            <div class="option-title">Direct Payment</div>
            <div class="option-subtitle">Save up to 20% on all purchases</div>
        </button>
        
        <!-- Native IAP option -->
        <button id="native-option" onclick="selectNativeIAP()">
            <div class="option-title">App Store</div>
            <div class="option-subtitle">Standard in-app purchases</div>
        </button>
    </div>
    
    <script>
        function selectStashPay() {
            callSDK('stash_pay');
        }
        
        function selectNativeIAP() {
            callSDK('native_iap');
        }
        
        function callSDK(channel) {
            if (window.stash_sdk && window.stash_sdk.setPaymentChannel) {
                window.stash_sdk.setPaymentChannel(channel);
            } else {
                // Fallback for browser testing
                console.log('Would select: ' + channel);
                alert('Selected: ' + channel);
            }
        }
    </script>
</body>
</html>
```

### The Two Channel Values

The SDK expects one of two string values:

| Value | Meaning |
|-------|---------|
| `stash_pay` | Player chose alternative payment |
| `native_iap` | Player chose native in-app purchases |

These strings are passed through to Unity exactly as sent. Normalize them on the Unity side.

---

## Handling the Response

When the player makes a selection, the web page calls the SDK, which triggers a callback to Unity. The popup automatically dismisses after the selection.

### Two Possible Outcomes

The popup can end in two ways, each triggering a different event:

**OnOptinResponse** - The player made a selection. The parameter is the channel they chose.

**OnSafariViewDismissed** - The player closed the popup without selecting (tapped outside, swiped down, etc.). No selection was made.

```csharp
private void HandleOptinResponse(string channel)
{
    // Player made a choice
    Debug.Log($"Player selected: {channel}");
    
    // Normalize to uppercase for consistent storage
    string normalizedChannel = channel.ToUpper(); // "STASH_PAY" or "NATIVE_IAP"
    
    // Save the preference
    SavePaymentPreference(normalizedChannel);
}

private void HandlePopupDismissed()
{
    // Player dismissed without choosing
    Debug.Log("Opt-in dismissed without selection");
    
    // This is NOT an explicit decline - player might not have understood
    // Track for analytics but don't treat as "no"
    TrackEvent("optin_dismissed");
    
    // Don't show again immediately - they closed it for a reason
    // But DO consider recapture later
}
```

### Important Distinction

The difference between these outcomes matters for recapture logic:

- **OnOptinResponse with "native_iap"** = Player explicitly chose native IAP. Respect this choice - they understood the options and said no.

- **OnSafariViewDismissed** = Player closed without choosing. They might reconsider later. This is a candidate for recapture.

---

## Storing the Preference

The payment preference must be stored locally for immediate access. When the player tries to buy something, you need to route them instantly - you can't wait for a network call.

### Using PlayerPrefs

Unity's PlayerPrefs is the simplest option for storing small values:

```csharp
public static class PaymentPreferenceManager
{
    private const string PREF_KEY_CHANNEL = "PaymentMethod";
    private const string PREF_KEY_TIMESTAMP = "PaymentMethodTimestamp";
    
    public const string CHANNEL_STASH_PAY = "STASH_PAY";
    public const string CHANNEL_NATIVE_IAP = "NATIVE_IAP";
    
    /// <summary>
    /// Saves the player's payment channel preference
    /// </summary>
    public static void SavePreference(string channel)
    {
        // Normalize to uppercase
        string normalized = channel?.ToUpper() ?? CHANNEL_NATIVE_IAP;
        
        PlayerPrefs.SetString(PREF_KEY_CHANNEL, normalized);
        PlayerPrefs.SetString(PREF_KEY_TIMESTAMP, DateTime.UtcNow.ToString("o"));
        PlayerPrefs.Save();  // Force immediate write
        
        Debug.Log($"Saved payment preference: {normalized}");
    }
    
    /// <summary>
    /// Gets the stored preference, or null if none set
    /// </summary>
    public static string GetPreference()
    {
        if (!PlayerPrefs.HasKey(PREF_KEY_CHANNEL))
        {
            return null;  // No preference set yet
        }
        
        return PlayerPrefs.GetString(PREF_KEY_CHANNEL);
    }
    
    /// <summary>
    /// Returns true if player has opted into alternative payment
    /// </summary>
    public static bool IsStashPayEnabled()
    {
        return GetPreference() == CHANNEL_STASH_PAY;
    }
    
    /// <summary>
    /// Returns true if any preference has been set
    /// </summary>
    public static bool HasPreference()
    {
        return PlayerPrefs.HasKey(PREF_KEY_CHANNEL);
    }
    
    /// <summary>
    /// Clears the stored preference (for settings or testing)
    /// </summary>
    public static void ClearPreference()
    {
        PlayerPrefs.DeleteKey(PREF_KEY_CHANNEL);
        PlayerPrefs.DeleteKey(PREF_KEY_TIMESTAMP);
        PlayerPrefs.Save();
    }
}
```

### Why Local Storage First

You might wonder why we store locally instead of just using the backend. Two reasons:

1. **Speed** - When the player taps "Buy", you need to route them immediately. A network round-trip would add latency.

2. **Offline support** - Players might be offline or have spotty connection. Local storage works regardless.

The backend sync is for persistence and analytics, not for the real-time purchase flow.

---

## Backend Synchronization

While local storage handles the immediate need, syncing to the backend provides:

- **Cross-device persistence** - Preference survives app reinstall
- **Server-side routing** - Some architectures need the backend to know
- **Analytics** - Track opt-in rates, A/B test results, etc.

### Sync After Saving Locally

Immediately after saving locally, kick off the backend sync:

```csharp
private void HandleOptinResponse(string channel)
{
    // Save locally first (fast, reliable)
    PaymentPreferenceManager.SavePreference(channel);
    
    // Then sync to backend (async, may fail)
    StartCoroutine(SyncPreferenceToBackend(channel));
}
```

### Backend Sync Implementation

```csharp
private IEnumerator SyncPreferenceToBackend(string channel)
{
    string playerId = GetPlayerId();
    string endpoint = $"https://api.yourgame.com/v1/players/{playerId}/payment-preference";
    
    // Build request body
    var body = new PreferenceSyncRequest
    {
        channel = channel.ToLower(),
        timestamp = DateTime.UtcNow.ToString("o"),
        source = GetOptInSource(),  // e.g., "first_purchase", "settings"
        platform = GetPlatform(),   // "ios" or "android"
        appVersion = Application.version
    };
    
    string json = JsonUtility.ToJson(body);
    
    using (UnityWebRequest request = new UnityWebRequest(endpoint, "POST"))
    {
        request.uploadHandler = new UploadHandlerRaw(Encoding.UTF8.GetBytes(json));
        request.downloadHandler = new DownloadHandlerBuffer();
        request.SetRequestHeader("Content-Type", "application/json");
        request.SetRequestHeader("Authorization", $"Bearer {GetAuthToken()}");
        request.timeout = 10;
        
        yield return request.SendWebRequest();
        
        if (request.result == UnityWebRequest.Result.Success)
        {
            Debug.Log("Preference synced to backend");
        }
        else
        {
            Debug.LogWarning($"Sync failed: {request.error}");
            // Queue for retry
            QueueForRetry(channel);
        }
    }
}

[Serializable]
private class PreferenceSyncRequest
{
    public string channel;
    public string timestamp;
    public string source;
    public string platform;
    public string appVersion;
}
```

### Handling Sync Failures

Network requests fail. Handle this gracefully with retry logic:

```csharp
private void QueueForRetry(string channel)
{
    // Store pending sync in PlayerPrefs
    PlayerPrefs.SetString("PendingPreferenceSync", channel);
    PlayerPrefs.Save();
}

private void OnApplicationStart()
{
    // Check for pending syncs on every app start
    if (PlayerPrefs.HasKey("PendingPreferenceSync"))
    {
        string pendingChannel = PlayerPrefs.GetString("PendingPreferenceSync");
        StartCoroutine(RetrySync(pendingChannel));
    }
}

private IEnumerator RetrySync(string channel)
{
    yield return SyncPreferenceToBackend(channel);
    
    // If successful, the sync clears PendingPreferenceSync
    // If not, it gets queued again
}
```

The key insight: the local preference works regardless of sync status. Sync is best-effort. Don't block the player on it.

---

## Purchase Routing

With the preference stored, you can route purchases to the appropriate system.

### Basic Routing Logic

```csharp
public class PurchaseManager : MonoBehaviour
{
    public void InitiatePurchase(string itemId, string price)
    {
        string preference = PaymentPreferenceManager.GetPreference();
        
        if (preference == PaymentPreferenceManager.CHANNEL_STASH_PAY)
        {
            // Route to Stash Pay checkout
            StartCoroutine(InitiateStashPayCheckout(itemId, price));
        }
        else
        {
            // Route to native IAP (default if no preference or native selected)
            InitiateNativeIAP(itemId);
        }
    }
}
```

### No Preference = Native IAP

If the player hasn't set a preference (GetPreference returns null), default to native IAP. This is the safer choice because:

- It's what players expect from a mobile game
- It doesn't require showing opt-in mid-purchase
- It works everywhere

```csharp
public void InitiatePurchase(string itemId, string price)
{
    string preference = PaymentPreferenceManager.GetPreference();
    
    // STASH_PAY requires explicit opt-in
    // Null or NATIVE_IAP both go to native
    bool useStashPay = preference == PaymentPreferenceManager.CHANNEL_STASH_PAY;
    
    if (useStashPay)
    {
        StartCoroutine(InitiateStashPayCheckout(itemId, price));
    }
    else
    {
        InitiateNativeIAP(itemId);
    }
}
```

### Eligibility Checks

Not all purchases can go through alternative payment. Check eligibility first:

```csharp
private bool CanUseStashPay(string itemId)
{
    // Region check - Stash Pay may not be available everywhere
    if (!IsStashPayRegion())
    {
        return false;
    }
    
    // Item restrictions - subscriptions often must use native IAP
    if (IsSubscription(itemId))
    {
        return false;
    }
    
    // Platform policy - some items may be restricted
    if (IsNativeIAPOnly(itemId))
    {
        return false;
    }
    
    return true;
}

public void InitiatePurchase(string itemId, string price)
{
    string preference = PaymentPreferenceManager.GetPreference();
    bool useStashPay = preference == PaymentPreferenceManager.CHANNEL_STASH_PAY;
    
    // Even if they opted in, check if this specific purchase can use it
    if (useStashPay && !CanUseStashPay(itemId))
    {
        useStashPay = false;
    }
    
    if (useStashPay)
    {
        StartCoroutine(InitiateStashPayCheckout(itemId, price));
    }
    else
    {
        InitiateNativeIAP(itemId);
    }
}
```

### Stash Pay Checkout Flow

When routing to Stash Pay, generate a checkout URL and open the checkout card:

```csharp
private IEnumerator InitiateStashPayCheckout(string itemId, string price)
{
    // First, generate a checkout URL from your backend
    string checkoutUrl = null;
    yield return GenerateCheckoutUrl(itemId, price, url => checkoutUrl = url);
    
    if (string.IsNullOrEmpty(checkoutUrl))
    {
        Debug.LogError("Failed to generate checkout URL");
        // Fallback to native IAP
        InitiateNativeIAP(itemId);
        yield break;
    }
    
    // Open the checkout card (not popup - card is for checkout)
    StashPayCard.Instance.OpenCheckout(
        checkoutUrl,
        dismissCallback: () => OnCheckoutDismissed(itemId),
        successCallback: () => OnPaymentSuccess(itemId),
        failureCallback: () => OnPaymentFailed(itemId)
    );
}

private void OnPaymentSuccess(string itemId)
{
    // IMPORTANT: Always verify on backend before granting items
    // The client callback is just for UX, not for trust
    StartCoroutine(VerifyAndGrantItems(itemId));
}
```

---

## Recapture Strategies

Recapture is the process of re-presenting the opt-in to players who didn't select alternative payment initially. The goal is to convert more players over time without being annoying.

### Who to Recapture

There are two groups of players without alternative payment enabled:

**Soft declines** - Players who dismissed the popup without choosing. They might not have understood, might have been distracted, or might reconsider with better messaging.

**Hard declines** - Players who explicitly chose native IAP. They understood the choice and said no. Be very careful about recapturing these players - they made a decision.

Track these separately:

```csharp
[Serializable]
public class RecaptureState
{
    public int attemptCount;           // How many times we've shown recapture
    public string lastAttemptDate;     // When was the last attempt
    public bool explicitlyDeclined;    // Did they pick native IAP explicitly?
}
```

When the opt-in result comes in:

```csharp
private void HandleOptinResponse(string channel)
{
    if (channel.ToUpper() == "NATIVE_IAP")
    {
        // Explicit decline - mark it
        RecaptureState state = LoadRecaptureState();
        state.explicitlyDeclined = true;
        SaveRecaptureState(state);
    }
    
    SavePaymentPreference(channel);
}

private void HandlePopupDismissed()
{
    // Soft decline - don't mark as explicit
    // They're still a recapture candidate
}
```

### Recapture Eligibility

Before showing recapture, check eligibility:

```csharp
public static bool ShouldShowRecapture()
{
    // Already using Stash Pay - no need
    if (PaymentPreferenceManager.IsStashPayEnabled())
    {
        return false;
    }
    
    RecaptureState state = LoadRecaptureState();
    
    // Explicitly declined - respect their choice
    if (state.explicitlyDeclined)
    {
        return false;
    }
    
    // Too many attempts already
    if (state.attemptCount >= 5)  // Max attempts
    {
        return false;
    }
    
    // Cooldown period not elapsed
    if (!string.IsNullOrEmpty(state.lastAttemptDate))
    {
        DateTime lastAttempt = DateTime.Parse(state.lastAttemptDate);
        TimeSpan elapsed = DateTime.UtcNow - lastAttempt;
        
        if (elapsed.TotalDays < 7)  // 7-day cooldown
        {
            return false;
        }
    }
    
    return true;
}
```

### Recapture Triggers

Show recapture at specific moments when context is favorable:

**Returning after absence** - Player comes back after a week away. Fresh perspective.

```csharp
private void OnApplicationStart()
{
    DateTime? lastSession = GetLastSessionDate();
    
    if (lastSession.HasValue)
    {
        TimeSpan absence = DateTime.UtcNow - lastSession.Value;
        
        if (absence.TotalDays >= 7 && ShouldShowRecapture())
        {
            ShowRecapture("returning_player");
        }
    }
    
    SaveSessionDate();
}
```

**After native purchases** - Player has bought things before via native IAP. They're a spender.

```csharp
private void OnNativePurchaseCompleted()
{
    int purchaseCount = IncrementNativePurchaseCount();
    
    // After 3 native purchases, they're clearly willing to spend
    if (purchaseCount >= 3 && ShouldShowRecapture())
    {
        // Small delay so the purchase feels complete
        StartCoroutine(ShowRecaptureDelayed("post_native_purchase", 2f));
    }
}
```

**Before large purchase** - Player is about to spend significant money. Savings matter more.

```csharp
public void OnPurchaseButtonTapped(string itemId, float price)
{
    // For expensive items, remind them about savings
    if (price >= 9.99f && ShouldShowRecapture())
    {
        // Show recapture with this purchase's potential savings
        ShowRecaptureWithContext("large_purchase", price);
    }
    else
    {
        InitiatePurchase(itemId);
    }
}
```

### Recording Recapture Attempts

Every recapture attempt should be tracked:

```csharp
private void ShowRecapture(string trigger)
{
    // Record the attempt
    RecaptureState state = LoadRecaptureState();
    state.attemptCount++;
    state.lastAttemptDate = DateTime.UtcNow.ToString("o");
    SaveRecaptureState(state);
    
    // Track for analytics
    TrackEvent("recapture_shown", new Dictionary<string, object>
    {
        { "trigger", trigger },
        { "attempt_number", state.attemptCount }
    });
    
    // Subscribe to response
    StashPayCard.Instance.OnOptinResponse += OnRecaptureResponse;
    StashPayCard.Instance.OnSafariViewDismissed += OnRecaptureDismissed;
    
    // Show the popup
    string recaptureUrl = GetRecaptureUrl(trigger);
    StashPayCard.Instance.OpenPopup(recaptureUrl);
}

private void OnRecaptureResponse(string channel)
{
    StashPayCard.Instance.OnOptinResponse -= OnRecaptureResponse;
    StashPayCard.Instance.OnSafariViewDismissed -= OnRecaptureDismissed;
    
    if (channel.ToUpper() == "NATIVE_IAP")
    {
        // They explicitly declined this time
        RecaptureState state = LoadRecaptureState();
        state.explicitlyDeclined = true;
        SaveRecaptureState(state);
    }
    
    SavePaymentPreference(channel);
    
    TrackEvent("recapture_result", new Dictionary<string, object>
    {
        { "channel", channel },
        { "converted", channel.ToUpper() == "STASH_PAY" }
    });
}

private void OnRecaptureDismissed()
{
    StashPayCard.Instance.OnOptinResponse -= OnRecaptureResponse;
    StashPayCard.Instance.OnSafariViewDismissed -= OnRecaptureDismissed;
    
    // Still not an explicit decline
    TrackEvent("recapture_dismissed", null);
}
```

### Recapture Content

The recapture message should be different from the initial opt-in:

- **Acknowledge familiarity** - "We've improved our direct payment..."
- **Show concrete savings** - "You've spent $30 - you could have saved $6"
- **New value props** - Mention features added since they last saw it
- **Keep it short** - They've seen this before, don't repeat everything

Consider different URLs for different triggers so the backend can serve appropriate content:

```csharp
private string GetRecaptureUrl(string trigger)
{
    string baseUrl = "https://store.yourgame.com/pay/recapture";
    
    var parameters = new List<string>
    {
        $"player_id={GetPlayerId()}",
        $"trigger={trigger}",
        $"attempt={GetRecaptureAttemptCount()}"
    };
    
    // Personalization: show their potential savings
    int totalSpent = GetTotalNativeSpend();
    if (totalSpent > 0)
    {
        int potentialSavings = (int)(totalSpent * 0.2);  // 20% savings
        parameters.Add($"savings={potentialSavings}");
    }
    
    return baseUrl + "?" + string.Join("&", parameters);
}
```

### Don't Be Annoying

The cardinal rule of recapture: don't annoy players. Annoyed players churn.

Rules to follow:

1. **Maximum attempts** - Stop after 3-5 tries. They're not interested.
2. **Cooldown between attempts** - At least 7 days between recaptures.
3. **One per session** - Never show recapture twice in one session.
4. **Respect explicit decline** - If they chose native IAP, stop asking.
5. **Don't interrupt gameplay** - Show during natural pauses only.
6. **Provide escape** - Always let them dismiss easily.

```csharp
public static class RecaptureRules
{
    public const int MaxAttempts = 5;
    public const int CooldownDays = 7;
    
    private static bool _shownThisSession = false;
    
    public static bool CanShowRecapture()
    {
        if (_shownThisSession)
        {
            return false;  // Once per session max
        }
        
        return ShouldShowRecapture();  // Full eligibility check
    }
    
    public static void RecordShown()
    {
        _shownThisSession = true;
    }
    
    public static void ResetSession()
    {
        _shownThisSession = false;
    }
}
```

---

## Summary

The opt-in flow is a critical conversion point that determines how players pay for purchases. The key principles:

1. **Store locally first** - The preference must be available instantly for purchase routing. Don't depend on network.

2. **Sync to backend** - For persistence, analytics, and server-side logic, but treat as best-effort.

3. **Route based on preference** - Check the stored preference before every purchase and send to the appropriate system.

4. **Distinguish decline types** - Explicit "no" (chose native IAP) vs dismissal without choosing. Recapture the latter, respect the former.

5. **Recapture thoughtfully** - Target the right players, at the right moments, with the right message, and respect limits.

6. **Don't be annoying** - The goal is conversion, not irritation. Annoyed players churn.

The opt-in is not a one-time event but an ongoing relationship with the player. Some will convert immediately, some over time, and some never. Respect their choice while optimizing for those who might change their mind.