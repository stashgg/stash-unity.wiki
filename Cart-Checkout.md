# Cart Checkout Integration

This document outlines a plan for implementing a multi-item cart system that integrates with the Stash backend and uses the native checkout popup for payment. Players can browse your in-game store, add multiple items to a cart, and complete a single checkout for all items.

---

## Table of Contents

1. [Overview](#overview)
2. [Architecture](#architecture)
3. [Cart Data Model](#cart-data-model)
4. [Local Cart Manager](#local-cart-manager)
5. [Backend Cart Synchronization](#backend-cart-synchronization)
6. [In-Game Cart UI](#in-game-cart-ui)
7. [Checkout Flow](#checkout-flow)
8. [Cart Persistence and Edge Cases](#cart-persistence-and-edge-cases)
9. [API Reference](#api-reference)

---

## Overview

The cart checkout flow differs from single-item purchases in several ways:

**Single-Item Purchase:**
1. Player taps "Buy" on an item
2. Game generates checkout URL for that item
3. Checkout popup opens immediately
4. Player completes payment
5. Item is granted

**Cart Purchase:**
1. Player browses store and adds items to cart
2. Cart state is maintained across browsing
3. Player reviews cart contents
4. Player taps "Checkout"
5. Game sends cart to Stash backend
6. Backend generates checkout URL for entire cart
7. Checkout popup opens
8. Player completes single payment for all items
9. All items are granted

The cart approach has advantages for players (bundle items, single transaction) and for your business (higher average order value, reduced payment processing per item).

### Key Components

The implementation requires four main components:

| Component | Responsibility |
|-----------|----------------|
| **Local Cart Manager** | In-memory cart state, add/remove/update items, quantity management |
| **Backend Sync** | Push cart to Stash API, receive cart ID and checkout URL |
| **Cart UI** | Visual representation of cart, item list, totals, checkout button |
| **Checkout Integration** | Open native popup with cart checkout URL, handle callbacks |

---

## Architecture

The cart system uses a "local-first, sync-on-checkout" architecture. This provides responsive UI while ensuring the backend is the source of truth for the actual purchase.

```
┌─────────────────────────────────────────────────────────────────┐
│                         Unity Game                              │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────┐ │
│  │  Store UI       │───▶│  Cart Manager   │───▶│  Cart UI    │ │
│  │  (browse items) │    │  (local state)  │    │  (review)   │ │
│  └─────────────────┘    └────────┬────────┘    └──────┬──────┘ │
│                                  │                     │        │
│                                  ▼                     ▼        │
│                         ┌─────────────────────────────────────┐ │
│                         │         Checkout Button             │ │
│                         └────────────────┬────────────────────┘ │
│                                          │                      │
└──────────────────────────────────────────┼──────────────────────┘
                                           │
                                           ▼
                              ┌────────────────────────┐
                              │     Stash Backend      │
                              │                        │
                              │  POST /cart/checkout   │
                              │  - Receive cart items  │
                              │  - Validate inventory  │
                              │  - Calculate totals    │
                              │  - Return checkout URL │
                              └───────────┬────────────┘
                                          │
                                          ▼
                              ┌────────────────────────┐
                              │   Native Checkout      │
                              │   Popup (WebView)      │
                              │                        │
                              │  - Display cart        │
                              │  - Collect payment     │
                              │  - Confirm purchase    │
                              └───────────┬────────────┘
                                          │
                                          ▼
                              ┌────────────────────────┐
                              │   Payment Callbacks    │
                              │                        │
                              │  - OnPaymentSuccess    │
                              │  - Grant all items     │
                              │  - Clear local cart    │
                              └────────────────────────┘
```

### Why Local-First?

The cart is managed locally until checkout for several reasons:

1. **Responsiveness** - Adding/removing items is instant, no network latency
2. **Offline browsing** - Players can build a cart without connectivity
3. **Reduced API calls** - One sync at checkout instead of per-action
4. **Simpler state** - No need to handle backend sync failures during browsing

The tradeoff is that prices/availability are validated at checkout time, not when adding. This is acceptable because:
- Most shopping sessions are short (minutes, not hours)
- Checkout validation catches any issues
- Players see accurate totals before payment

---

## Cart Data Model

The cart needs to track items with their quantities and metadata for display.

### Cart Item Structure

```csharp
[Serializable]
public class CartItem
{
    /// <summary>
    /// Unique identifier for the product (matches your catalog)
    /// </summary>
    public string productId;
    
    /// <summary>
    /// Quantity of this item in cart
    /// </summary>
    public int quantity;
    
    /// <summary>
    /// Display name for UI
    /// </summary>
    public string displayName;
    
    /// <summary>
    /// Price per unit in cents (or smallest currency unit)
    /// </summary>
    public int unitPriceCents;
    
    /// <summary>
    /// Currency code (e.g., "USD", "EUR")
    /// </summary>
    public string currencyCode;
    
    /// <summary>
    /// URL or asset path for item thumbnail
    /// </summary>
    public string thumbnailUrl;
    
    /// <summary>
    /// When this item was added (for sorting, expiration)
    /// </summary>
    public string addedAt;
    
    /// <summary>
    /// Any offer/discount code applied to this item
    /// </summary>
    public string offerCode;
    
    /// <summary>
    /// Computed total for this line item
    /// </summary>
    public int LineTotalCents => unitPriceCents * quantity;
}
```

### Cart Container

```csharp
[Serializable]
public class Cart
{
    /// <summary>
    /// List of items in the cart
    /// </summary>
    public List<CartItem> items = new List<CartItem>();
    
    /// <summary>
    /// When the cart was last modified
    /// </summary>
    public string lastModified;
    
    /// <summary>
    /// Player ID this cart belongs to
    /// </summary>
    public string playerId;
    
    /// <summary>
    /// Session ID for tracking (optional)
    /// </summary>
    public string sessionId;
    
    /// <summary>
    /// Total number of items (sum of quantities)
    /// </summary>
    public int TotalItemCount => items.Sum(i => i.quantity);
    
    /// <summary>
    /// Subtotal before any cart-level discounts
    /// </summary>
    public int SubtotalCents => items.Sum(i => i.LineTotalCents);
    
    /// <summary>
    /// Check if cart has any items
    /// </summary>
    public bool IsEmpty => items.Count == 0;
}
```

### Why Track Price Locally?

You might wonder why we store `unitPriceCents` in the cart item when the backend has the real price. Two reasons:

1. **Display consistency** - The price shown when adding should match what's shown in cart
2. **Change detection** - At checkout, we can alert if prices changed since adding

The backend is still authoritative - if prices changed, the checkout page shows current prices and the player can choose to proceed or not.

---

## Local Cart Manager

The cart manager is a singleton that handles all cart operations. It maintains the cart in memory and persists to local storage.

### Basic Structure

```csharp
public class CartManager : MonoBehaviour
{
    private static CartManager _instance;
    public static CartManager Instance => _instance;
    
    private Cart _cart;
    
    // Events for UI updates
    public event Action<Cart> OnCartUpdated;
    public event Action<CartItem> OnItemAdded;
    public event Action<string> OnItemRemoved;
    
    private void Awake()
    {
        if (_instance != null && _instance != this)
        {
            Destroy(gameObject);
            return;
        }
        
        _instance = this;
        DontDestroyOnLoad(gameObject);
        
        // Load persisted cart on startup
        LoadCartFromStorage();
    }
    
    public Cart GetCart()
    {
        return _cart;
    }
}
```

### Adding Items

When the player taps "Add to Cart" on a store item:

```csharp
/// <summary>
/// Adds an item to the cart. If already present, increments quantity.
/// </summary>
/// <param name="product">The product to add</param>
/// <param name="quantity">How many to add (default 1)</param>
/// <returns>The updated cart item</returns>
public CartItem AddItem(CatalogProduct product, int quantity = 1)
{
    if (quantity <= 0)
    {
        Debug.LogWarning("Cannot add zero or negative quantity");
        return null;
    }
    
    // Check if item already in cart
    CartItem existingItem = _cart.items.Find(i => i.productId == product.id);
    
    if (existingItem != null)
    {
        // Increment quantity
        existingItem.quantity += quantity;
        existingItem.addedAt = DateTime.UtcNow.ToString("o"); // Update timestamp
        
        Debug.Log($"Updated {product.displayName} quantity to {existingItem.quantity}");
    }
    else
    {
        // Add new item
        CartItem newItem = new CartItem
        {
            productId = product.id,
            quantity = quantity,
            displayName = product.displayName,
            unitPriceCents = product.priceCents,
            currencyCode = product.currencyCode,
            thumbnailUrl = product.thumbnailUrl,
            addedAt = DateTime.UtcNow.ToString("o"),
            offerCode = product.activeOfferCode
        };
        
        _cart.items.Add(newItem);
        existingItem = newItem;
        
        Debug.Log($"Added {product.displayName} to cart");
        OnItemAdded?.Invoke(newItem);
    }
    
    _cart.lastModified = DateTime.UtcNow.ToString("o");
    
    // Persist and notify
    SaveCartToStorage();
    OnCartUpdated?.Invoke(_cart);
    
    return existingItem;
}
```

### Removing Items

```csharp
/// <summary>
/// Removes an item entirely from the cart
/// </summary>
public bool RemoveItem(string productId)
{
    CartItem item = _cart.items.Find(i => i.productId == productId);
    
    if (item == null)
    {
        Debug.LogWarning($"Item {productId} not in cart");
        return false;
    }
    
    _cart.items.Remove(item);
    _cart.lastModified = DateTime.UtcNow.ToString("o");
    
    SaveCartToStorage();
    OnCartUpdated?.Invoke(_cart);
    OnItemRemoved?.Invoke(productId);
    
    Debug.Log($"Removed {item.displayName} from cart");
    return true;
}

/// <summary>
/// Decrements quantity by 1. Removes item if quantity reaches 0.
/// </summary>
public bool DecrementItem(string productId)
{
    CartItem item = _cart.items.Find(i => i.productId == productId);
    
    if (item == null)
    {
        return false;
    }
    
    item.quantity--;
    
    if (item.quantity <= 0)
    {
        return RemoveItem(productId);
    }
    
    _cart.lastModified = DateTime.UtcNow.ToString("o");
    SaveCartToStorage();
    OnCartUpdated?.Invoke(_cart);
    
    return true;
}
```

### Setting Exact Quantity

For cart UI with quantity inputs:

```csharp
/// <summary>
/// Sets the exact quantity for an item. Removes if quantity is 0.
/// </summary>
public bool SetItemQuantity(string productId, int quantity)
{
    if (quantity < 0)
    {
        Debug.LogWarning("Cannot set negative quantity");
        return false;
    }
    
    if (quantity == 0)
    {
        return RemoveItem(productId);
    }
    
    CartItem item = _cart.items.Find(i => i.productId == productId);
    
    if (item == null)
    {
        Debug.LogWarning($"Item {productId} not in cart");
        return false;
    }
    
    item.quantity = quantity;
    _cart.lastModified = DateTime.UtcNow.ToString("o");
    
    SaveCartToStorage();
    OnCartUpdated?.Invoke(_cart);
    
    return true;
}
```

### Clearing the Cart

```csharp
/// <summary>
/// Removes all items from the cart
/// </summary>
public void ClearCart()
{
    _cart.items.Clear();
    _cart.lastModified = DateTime.UtcNow.ToString("o");
    
    SaveCartToStorage();
    OnCartUpdated?.Invoke(_cart);
    
    Debug.Log("Cart cleared");
}
```

### Local Persistence

The cart should survive app restarts. Use PlayerPrefs or a file for persistence:

```csharp
private const string CART_STORAGE_KEY = "StashCart";

private void SaveCartToStorage()
{
    try
    {
        string json = JsonUtility.ToJson(_cart);
        PlayerPrefs.SetString(CART_STORAGE_KEY, json);
        PlayerPrefs.Save();
    }
    catch (Exception e)
    {
        Debug.LogError($"Failed to save cart: {e.Message}");
    }
}

private void LoadCartFromStorage()
{
    _cart = new Cart();
    _cart.playerId = GetCurrentPlayerId();
    
    if (!PlayerPrefs.HasKey(CART_STORAGE_KEY))
    {
        return; // Fresh cart
    }
    
    try
    {
        string json = PlayerPrefs.GetString(CART_STORAGE_KEY);
        Cart loadedCart = JsonUtility.FromJson<Cart>(json);
        
        // Validate the cart belongs to current player
        if (loadedCart.playerId != _cart.playerId)
        {
            Debug.Log("Cart belongs to different player, starting fresh");
            ClearStoredCart();
            return;
        }
        
        // Check for expired cart (e.g., older than 7 days)
        if (!string.IsNullOrEmpty(loadedCart.lastModified))
        {
            DateTime lastModified = DateTime.Parse(loadedCart.lastModified);
            if ((DateTime.UtcNow - lastModified).TotalDays > 7)
            {
                Debug.Log("Cart expired, starting fresh");
                ClearStoredCart();
                return;
            }
        }
        
        _cart = loadedCart;
        Debug.Log($"Loaded cart with {_cart.TotalItemCount} items");
    }
    catch (Exception e)
    {
        Debug.LogError($"Failed to load cart: {e.Message}");
        ClearStoredCart();
    }
}

private void ClearStoredCart()
{
    PlayerPrefs.DeleteKey(CART_STORAGE_KEY);
    PlayerPrefs.Save();
}
```

---

## Backend Cart Synchronization

When the player is ready to checkout, the cart is sent to the Stash backend to generate a checkout URL.

### Checkout Request

The Stash API endpoint for generating a cart checkout URL would accept the cart contents and return a URL. Based on the [Stash API documentation](https://docs.stash.gg/api), this would follow the pattern of the "Generate quick pay URL" endpoint but for multiple items.

```csharp
[Serializable]
public class CartCheckoutRequest
{
    /// <summary>
    /// Player identifier
    /// </summary>
    public string player_id;
    
    /// <summary>
    /// List of items to purchase
    /// </summary>
    public List<CartCheckoutItem> items;
    
    /// <summary>
    /// Currency for the transaction
    /// </summary>
    public string currency;
    
    /// <summary>
    /// Optional: metadata for tracking
    /// </summary>
    public CartMetadata metadata;
}

[Serializable]
public class CartCheckoutItem
{
    public string product_id;
    public int quantity;
    
    // Optional: include offer code for item-specific discounts
    public string offer_code;
}

[Serializable]
public class CartMetadata
{
    public string session_id;
    public string source;        // Where the checkout started (e.g., "cart_page", "quick_buy")
    public string platform;      // "ios" or "android"
    public string app_version;
}
```

### Checkout Response

The backend validates the cart and returns a checkout URL:

```csharp
[Serializable]
public class CartCheckoutResponse
{
    /// <summary>
    /// URL to open in the checkout popup
    /// </summary>
    public string checkout_url;
    
    /// <summary>
    /// Unique identifier for this checkout session
    /// </summary>
    public string checkout_id;
    
    /// <summary>
    /// Validated cart with current prices
    /// </summary>
    public ValidatedCart cart;
    
    /// <summary>
    /// Time until this checkout URL expires
    /// </summary>
    public int expires_in_seconds;
}

[Serializable]
public class ValidatedCart
{
    public List<ValidatedCartItem> items;
    public int subtotal_cents;
    public int discount_cents;
    public int total_cents;
    public string currency;
}

[Serializable]
public class ValidatedCartItem
{
    public string product_id;
    public string display_name;
    public int quantity;
    public int unit_price_cents;
    public int line_total_cents;
    public bool price_changed;        // True if price differs from what was in cart
    public bool availability_changed; // True if item is now unavailable
}
```

### Making the API Call

```csharp
public class CartCheckoutService
{
    private const string CHECKOUT_ENDPOINT = "https://api.stash.gg/v1/cart/checkout";
    
    /// <summary>
    /// Sends cart to backend and retrieves checkout URL
    /// </summary>
    public IEnumerator GenerateCheckoutUrl(Cart cart, Action<CartCheckoutResponse> onSuccess, Action<string> onError)
    {
        // Build request
        CartCheckoutRequest request = new CartCheckoutRequest
        {
            player_id = GetPlayerId(),
            currency = GetPlayerCurrency(),
            items = cart.items.Select(i => new CartCheckoutItem
            {
                product_id = i.productId,
                quantity = i.quantity,
                offer_code = i.offerCode
            }).ToList(),
            metadata = new CartMetadata
            {
                session_id = GetSessionId(),
                source = "cart_page",
                platform = GetPlatform(),
                app_version = Application.version
            }
        };
        
        string json = JsonUtility.ToJson(request);
        
        using (UnityWebRequest webRequest = new UnityWebRequest(CHECKOUT_ENDPOINT, "POST"))
        {
            webRequest.uploadHandler = new UploadHandlerRaw(Encoding.UTF8.GetBytes(json));
            webRequest.downloadHandler = new DownloadHandlerBuffer();
            webRequest.SetRequestHeader("Content-Type", "application/json");
            webRequest.SetRequestHeader("Authorization", $"Bearer {GetAuthToken()}");
            webRequest.timeout = 15;
            
            yield return webRequest.SendWebRequest();
            
            if (webRequest.result != UnityWebRequest.Result.Success)
            {
                string error = ParseErrorMessage(webRequest);
                Debug.LogError($"Checkout request failed: {error}");
                onError?.Invoke(error);
                yield break;
            }
            
            try
            {
                string responseJson = webRequest.downloadHandler.text;
                CartCheckoutResponse response = JsonUtility.FromJson<CartCheckoutResponse>(responseJson);
                
                // Check for validation issues
                if (HasValidationIssues(response.cart))
                {
                    // Some items changed - let caller decide how to handle
                    Debug.LogWarning("Cart has validation issues");
                }
                
                onSuccess?.Invoke(response);
            }
            catch (Exception e)
            {
                onError?.Invoke($"Failed to parse response: {e.Message}");
            }
        }
    }
    
    private bool HasValidationIssues(ValidatedCart cart)
    {
        return cart.items.Any(i => i.price_changed || i.availability_changed);
    }
}
```

### Handling Validation Issues

When prices or availability changed since the player added items:

```csharp
public class CheckoutController : MonoBehaviour
{
    private CartCheckoutService _checkoutService = new CartCheckoutService();
    
    public void StartCheckout()
    {
        Cart cart = CartManager.Instance.GetCart();
        
        if (cart.IsEmpty)
        {
            ShowMessage("Your cart is empty");
            return;
        }
        
        ShowLoadingIndicator();
        StartCoroutine(_checkoutService.GenerateCheckoutUrl(
            cart,
            OnCheckoutUrlReceived,
            OnCheckoutError
        ));
    }
    
    private void OnCheckoutUrlReceived(CartCheckoutResponse response)
    {
        HideLoadingIndicator();
        
        // Check for changes
        var changedItems = response.cart.items.Where(i => i.price_changed).ToList();
        var unavailableItems = response.cart.items.Where(i => i.availability_changed).ToList();
        
        if (unavailableItems.Any())
        {
            // Some items no longer available - must remove them
            ShowUnavailableItemsDialog(unavailableItems, () =>
            {
                // Remove unavailable items from local cart
                foreach (var item in unavailableItems)
                {
                    CartManager.Instance.RemoveItem(item.product_id);
                }
                
                // Retry checkout with remaining items
                if (!CartManager.Instance.GetCart().IsEmpty)
                {
                    StartCheckout();
                }
            });
            return;
        }
        
        if (changedItems.Any())
        {
            // Prices changed - ask player to confirm
            ShowPriceChangeDialog(changedItems, response.cart.total_cents, () =>
            {
                // Player accepted new prices - proceed
                OpenCheckoutPopup(response.checkout_url, response.checkout_id);
            });
            return;
        }
        
        // No issues - proceed to checkout
        OpenCheckoutPopup(response.checkout_url, response.checkout_id);
    }
    
    private void OnCheckoutError(string error)
    {
        HideLoadingIndicator();
        ShowMessage($"Checkout failed: {error}");
    }
}
```

---

## In-Game Cart UI

The cart needs a UI for players to review and manage their items before checkout.

### Cart UI Components

A complete cart UI has these elements:

1. **Cart Icon/Badge** - Shows item count, always visible while shopping
2. **Cart Panel** - Full list of items with quantities and prices
3. **Item Row** - Individual item with image, name, quantity controls, line total
4. **Summary Section** - Subtotal, discounts, total
5. **Checkout Button** - Initiates the checkout flow
6. **Empty State** - Shown when cart has no items

### Cart Icon with Badge

Show a persistent cart icon while the player browses:

```csharp
public class CartBadge : MonoBehaviour
{
    [SerializeField] private Text _countText;
    [SerializeField] private GameObject _badgeContainer;
    
    private void OnEnable()
    {
        CartManager.Instance.OnCartUpdated += UpdateBadge;
        UpdateBadge(CartManager.Instance.GetCart());
    }
    
    private void OnDisable()
    {
        if (CartManager.Instance != null)
        {
            CartManager.Instance.OnCartUpdated -= UpdateBadge;
        }
    }
    
    private void UpdateBadge(Cart cart)
    {
        int count = cart.TotalItemCount;
        
        // Hide badge when empty
        _badgeContainer.SetActive(count > 0);
        
        // Show count (cap at 99+)
        _countText.text = count > 99 ? "99+" : count.ToString();
    }
}
```

### Cart Panel

The main cart view with all items:

```csharp
public class CartPanel : MonoBehaviour
{
    [SerializeField] private Transform _itemsContainer;
    [SerializeField] private CartItemRow _itemRowPrefab;
    [SerializeField] private GameObject _emptyState;
    [SerializeField] private Text _subtotalText;
    [SerializeField] private Text _totalText;
    [SerializeField] private Button _checkoutButton;
    
    private List<CartItemRow> _itemRows = new List<CartItemRow>();
    
    private void OnEnable()
    {
        CartManager.Instance.OnCartUpdated += RefreshCart;
        RefreshCart(CartManager.Instance.GetCart());
    }
    
    private void OnDisable()
    {
        if (CartManager.Instance != null)
        {
            CartManager.Instance.OnCartUpdated -= RefreshCart;
        }
    }
    
    private void RefreshCart(Cart cart)
    {
        // Clear existing rows
        foreach (var row in _itemRows)
        {
            Destroy(row.gameObject);
        }
        _itemRows.Clear();
        
        // Show empty state or items
        _emptyState.SetActive(cart.IsEmpty);
        _checkoutButton.interactable = !cart.IsEmpty;
        
        if (cart.IsEmpty)
        {
            _subtotalText.text = "";
            _totalText.text = "";
            return;
        }
        
        // Create item rows
        foreach (var item in cart.items)
        {
            CartItemRow row = Instantiate(_itemRowPrefab, _itemsContainer);
            row.Setup(item);
            _itemRows.Add(row);
        }
        
        // Update totals
        _subtotalText.text = FormatPrice(cart.SubtotalCents, cart.items[0].currencyCode);
        _totalText.text = FormatPrice(cart.SubtotalCents, cart.items[0].currencyCode);
    }
    
    private string FormatPrice(int cents, string currency)
    {
        float dollars = cents / 100f;
        return $"{currency} {dollars:F2}";
    }
    
    public void OnCheckoutButtonClicked()
    {
        FindObjectOfType<CheckoutController>().StartCheckout();
    }
}
```

### Cart Item Row

Individual item in the cart list:

```csharp
public class CartItemRow : MonoBehaviour
{
    [SerializeField] private Image _thumbnail;
    [SerializeField] private Text _nameText;
    [SerializeField] private Text _unitPriceText;
    [SerializeField] private Text _quantityText;
    [SerializeField] private Text _lineTotalText;
    [SerializeField] private Button _incrementButton;
    [SerializeField] private Button _decrementButton;
    [SerializeField] private Button _removeButton;
    
    private CartItem _item;
    
    public void Setup(CartItem item)
    {
        _item = item;
        
        _nameText.text = item.displayName;
        _unitPriceText.text = FormatPrice(item.unitPriceCents);
        _quantityText.text = item.quantity.ToString();
        _lineTotalText.text = FormatPrice(item.LineTotalCents);
        
        // Load thumbnail
        StartCoroutine(LoadThumbnail(item.thumbnailUrl));
        
        // Setup buttons
        _incrementButton.onClick.AddListener(OnIncrement);
        _decrementButton.onClick.AddListener(OnDecrement);
        _removeButton.onClick.AddListener(OnRemove);
    }
    
    private void OnIncrement()
    {
        CartManager.Instance.AddItem(GetProductFromItem(_item), 1);
    }
    
    private void OnDecrement()
    {
        CartManager.Instance.DecrementItem(_item.productId);
    }
    
    private void OnRemove()
    {
        CartManager.Instance.RemoveItem(_item.productId);
    }
    
    private string FormatPrice(int cents)
    {
        return $"${cents / 100f:F2}";
    }
    
    private IEnumerator LoadThumbnail(string url)
    {
        if (string.IsNullOrEmpty(url)) yield break;
        
        using (UnityWebRequest request = UnityWebRequestTexture.GetTexture(url))
        {
            yield return request.SendWebRequest();
            
            if (request.result == UnityWebRequest.Result.Success)
            {
                Texture2D texture = DownloadHandlerTexture.GetContent(request);
                _thumbnail.sprite = Sprite.Create(
                    texture,
                    new Rect(0, 0, texture.width, texture.height),
                    new Vector2(0.5f, 0.5f)
                );
            }
        }
    }
}
```

### "Add to Cart" Animation

When adding items, provide visual feedback:

```csharp
public class AddToCartFeedback : MonoBehaviour
{
    [SerializeField] private RectTransform _cartIcon;
    [SerializeField] private RectTransform _flyingItemPrefab;
    
    public void AnimateAddToCart(RectTransform itemSource, Sprite itemSprite)
    {
        // Create flying item
        RectTransform flyingItem = Instantiate(_flyingItemPrefab, transform);
        flyingItem.position = itemSource.position;
        flyingItem.GetComponent<Image>().sprite = itemSprite;
        
        // Animate to cart icon
        StartCoroutine(AnimateFlyToCart(flyingItem));
    }
    
    private IEnumerator AnimateFlyToCart(RectTransform item)
    {
        Vector3 startPos = item.position;
        Vector3 endPos = _cartIcon.position;
        Vector3 startScale = item.localScale;
        Vector3 endScale = Vector3.one * 0.3f;
        
        float duration = 0.5f;
        float elapsed = 0f;
        
        while (elapsed < duration)
        {
            elapsed += Time.deltaTime;
            float t = elapsed / duration;
            
            // Ease out curve
            float eased = 1 - Mathf.Pow(1 - t, 3);
            
            // Arc path
            Vector3 midPoint = Vector3.Lerp(startPos, endPos, 0.5f) + Vector3.up * 100;
            Vector3 a = Vector3.Lerp(startPos, midPoint, eased);
            Vector3 b = Vector3.Lerp(midPoint, endPos, eased);
            item.position = Vector3.Lerp(a, b, eased);
            
            // Scale down
            item.localScale = Vector3.Lerp(startScale, endScale, eased);
            
            yield return null;
        }
        
        // Pulse cart icon
        StartCoroutine(PulseCartIcon());
        
        Destroy(item.gameObject);
    }
    
    private IEnumerator PulseCartIcon()
    {
        Vector3 originalScale = _cartIcon.localScale;
        Vector3 pulseScale = originalScale * 1.2f;
        
        float duration = 0.15f;
        
        // Scale up
        float elapsed = 0f;
        while (elapsed < duration)
        {
            elapsed += Time.deltaTime;
            _cartIcon.localScale = Vector3.Lerp(originalScale, pulseScale, elapsed / duration);
            yield return null;
        }
        
        // Scale down
        elapsed = 0f;
        while (elapsed < duration)
        {
            elapsed += Time.deltaTime;
            _cartIcon.localScale = Vector3.Lerp(pulseScale, originalScale, elapsed / duration);
            yield return null;
        }
        
        _cartIcon.localScale = originalScale;
    }
}
```

---

## Checkout Flow

Once the checkout URL is obtained, open the native popup and handle the result.

### Opening the Checkout

```csharp
public class CheckoutController : MonoBehaviour
{
    private string _currentCheckoutId;
    
    private void Start()
    {
        // Subscribe to payment callbacks
        StashPayCard.Instance.OnPaymentSuccess += OnPaymentSuccess;
        StashPayCard.Instance.OnPaymentFailure += OnPaymentFailure;
        StashPayCard.Instance.OnSafariViewDismissed += OnCheckoutDismissed;
    }
    
    private void OpenCheckoutPopup(string checkoutUrl, string checkoutId)
    {
        _currentCheckoutId = checkoutId;
        
        // Open the checkout card (not popup - checkout uses card presentation)
        StashPayCard.Instance.OpenCheckout(checkoutUrl);
    }
    
    private void OnPaymentSuccess()
    {
        Debug.Log($"Payment succeeded for checkout {_currentCheckoutId}");
        
        // IMPORTANT: Verify on backend before granting items
        StartCoroutine(VerifyAndGrantItems(_currentCheckoutId));
    }
    
    private void OnPaymentFailure()
    {
        Debug.Log($"Payment failed for checkout {_currentCheckoutId}");
        
        // Show error, cart remains intact for retry
        ShowMessage("Payment failed. Your items are still in your cart.");
    }
    
    private void OnCheckoutDismissed()
    {
        Debug.Log("Checkout dismissed without completing");
        
        // Cart remains intact - player can try again
    }
}
```

### Verifying and Granting Items

Never trust the client callback alone. Verify with your backend:

```csharp
private IEnumerator VerifyAndGrantItems(string checkoutId)
{
    ShowLoadingIndicator("Verifying purchase...");
    
    // Call your backend to verify the purchase
    string endpoint = $"https://api.yourgame.com/purchases/{checkoutId}/verify";
    
    using (UnityWebRequest request = UnityWebRequest.Get(endpoint))
    {
        request.SetRequestHeader("Authorization", $"Bearer {GetAuthToken()}");
        request.timeout = 10;
        
        yield return request.SendWebRequest();
        
        HideLoadingIndicator();
        
        if (request.result != UnityWebRequest.Result.Success)
        {
            // Verification failed - don't grant items
            ShowMessage("Unable to verify purchase. Please contact support.");
            yield break;
        }
        
        PurchaseVerification verification = JsonUtility.FromJson<PurchaseVerification>(
            request.downloadHandler.text
        );
        
        if (verification.status != "completed")
        {
            ShowMessage("Purchase is still processing. Items will be granted shortly.");
            yield break;
        }
        
        // Purchase verified - grant items
        foreach (var item in verification.items)
        {
            GrantItem(item.product_id, item.quantity);
        }
        
        // Clear the cart - purchase complete
        CartManager.Instance.ClearCart();
        
        // Show success
        ShowPurchaseSuccessScreen(verification);
    }
}

[Serializable]
private class PurchaseVerification
{
    public string status;
    public List<PurchasedItem> items;
    public int total_cents;
}

[Serializable]
private class PurchasedItem
{
    public string product_id;
    public int quantity;
}
```

---

## Cart Persistence and Edge Cases

Several edge cases need handling for a robust cart system.

### Cart Expiration

Carts shouldn't live forever. Expired carts might reference discontinued items or outdated prices.

```csharp
private const int CART_EXPIRY_DAYS = 7;

private void LoadCartFromStorage()
{
    // ... load cart ...
    
    // Check expiration
    if (!string.IsNullOrEmpty(cart.lastModified))
    {
        DateTime lastModified = DateTime.Parse(cart.lastModified);
        TimeSpan age = DateTime.UtcNow - lastModified;
        
        if (age.TotalDays > CART_EXPIRY_DAYS)
        {
            Debug.Log("Cart expired, clearing");
            ClearCart();
            ShowMessage("Your cart was cleared because it was inactive for too long.");
        }
    }
}
```

### Player Switching

If a different player logs in, their cart should load instead:

```csharp
public void OnPlayerLoggedIn(string playerId)
{
    Cart currentCart = LoadCartFromStorage();
    
    if (currentCart.playerId != playerId)
    {
        // Different player - archive old cart, load new player's cart
        ArchiveCart(currentCart);
        LoadCartForPlayer(playerId);
    }
}

private void ArchiveCart(Cart cart)
{
    // Store with player-specific key
    string key = $"StashCart_{cart.playerId}";
    string json = JsonUtility.ToJson(cart);
    PlayerPrefs.SetString(key, json);
    PlayerPrefs.Save();
}

private void LoadCartForPlayer(string playerId)
{
    string key = $"StashCart_{playerId}";
    
    if (PlayerPrefs.HasKey(key))
    {
        string json = PlayerPrefs.GetString(key);
        _cart = JsonUtility.FromJson<Cart>(json);
    }
    else
    {
        _cart = new Cart { playerId = playerId };
    }
    
    OnCartUpdated?.Invoke(_cart);
}
```

### Maximum Items

Prevent excessively large carts:

```csharp
private const int MAX_CART_ITEMS = 50;
private const int MAX_ITEM_QUANTITY = 99;

public CartItem AddItem(CatalogProduct product, int quantity = 1)
{
    // Check item quantity limit
    CartItem existing = _cart.items.Find(i => i.productId == product.id);
    int newQuantity = (existing?.quantity ?? 0) + quantity;
    
    if (newQuantity > MAX_ITEM_QUANTITY)
    {
        ShowMessage($"Maximum quantity per item is {MAX_ITEM_QUANTITY}");
        return existing;
    }
    
    // Check total items limit
    if (existing == null && _cart.items.Count >= MAX_CART_ITEMS)
    {
        ShowMessage($"Cart can hold up to {MAX_CART_ITEMS} different items");
        return null;
    }
    
    // ... proceed with add ...
}
```

### Offline Handling

The cart works offline, but checkout requires connectivity:

```csharp
public void StartCheckout()
{
    if (Application.internetReachability == NetworkReachability.NotReachable)
    {
        ShowMessage("Checkout requires an internet connection");
        return;
    }
    
    // Proceed with checkout...
}
```

### Abandoned Cart Recovery

Track abandoned carts for analytics and potential win-back:

```csharp
public void OnApplicationPause(bool paused)
{
    if (paused && !CartManager.Instance.GetCart().IsEmpty)
    {
        // App going to background with items in cart
        TrackEvent("cart_abandoned", new Dictionary<string, object>
        {
            { "item_count", _cart.TotalItemCount },
            { "total_cents", _cart.SubtotalCents }
        });
        
        // Schedule a local notification reminder (optional)
        ScheduleCartReminderNotification();
    }
}

private void ScheduleCartReminderNotification()
{
    // Schedule for 24 hours later
    NotificationManager.Schedule(
        "Your cart is waiting!",
        "You have items waiting in your cart. Complete your purchase now!",
        TimeSpan.FromHours(24)
    );
}
```

---

## API Reference

Based on the [Stash API documentation](https://docs.stash.gg/api), here are the relevant endpoints for cart checkout integration.

### Existing Endpoints

| Endpoint | Purpose |
|----------|---------|
| **GET /catalog** | Retrieve product catalog for populating store and cart item details |
| **GET /offers/{id}** | Get offer details including discounts applicable to cart items |
| **POST /payments/register** | Register a payment intent (Step 1 of purchase flow) |
| **POST /payments/{id}/confirm** | Confirm payment completion (Step 2A) |
| **POST /payments/{id}/cancel** | Cancel a pending payment (Step 2B) |
| **GET /payments/{id}** | Get payment status for verification |

### Proposed Cart Endpoints

For cart functionality, additional endpoints would be needed:

**POST /cart/checkout**

Generate a checkout URL for a cart of items.

Request:
```json
{
  "player_id": "player_123",
  "currency": "USD",
  "items": [
    { "product_id": "gem_pack_100", "quantity": 2 },
    { "product_id": "gold_pack_500", "quantity": 1, "offer_code": "SUMMER20" }
  ],
  "metadata": {
    "session_id": "sess_abc",
    "source": "cart_page",
    "platform": "ios"
  }
}
```

Response:
```json
{
  "checkout_url": "https://checkout.stash.gg/cart/chk_xyz...",
  "checkout_id": "chk_xyz123",
  "cart": {
    "items": [
      {
        "product_id": "gem_pack_100",
        "display_name": "100 Gems",
        "quantity": 2,
        "unit_price_cents": 499,
        "line_total_cents": 998,
        "price_changed": false,
        "availability_changed": false
      },
      {
        "product_id": "gold_pack_500",
        "display_name": "500 Gold",
        "quantity": 1,
        "unit_price_cents": 799,
        "line_total_cents": 799,
        "price_changed": false,
        "availability_changed": false
      }
    ],
    "subtotal_cents": 1797,
    "discount_cents": 160,
    "total_cents": 1637,
    "currency": "USD"
  },
  "expires_in_seconds": 3600
}
```

**GET /cart/{checkout_id}/status**

Check status of a cart checkout (for polling/verification).

Response:
```json
{
  "checkout_id": "chk_xyz123",
  "status": "completed",
  "payment_id": "pay_abc456",
  "items": [
    { "product_id": "gem_pack_100", "quantity": 2, "granted": true },
    { "product_id": "gold_pack_500", "quantity": 1, "granted": true }
  ],
  "completed_at": "2024-01-15T10:30:00Z"
}
```

---

## Summary

Implementing cart checkout involves:

1. **Local cart state** - Responsive in-memory cart with persistence
2. **Clean cart API** - Add, remove, update, clear operations
3. **Rich cart UI** - Item list, quantities, totals, animations
4. **Backend sync at checkout** - Send cart, validate, get checkout URL
5. **Validation handling** - Price changes, unavailable items
6. **Native popup integration** - Reuse existing checkout card
7. **Verification and fulfillment** - Verify on backend, grant items, clear cart

The key insight is that the cart is local-first for responsiveness, but the backend is authoritative for the actual transaction. This provides the best user experience while maintaining purchase integrity.