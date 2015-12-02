# Welcome to gdx-pay - the libgdx in-app-purchasing API

To get started, see the readme at the bottom of the [opening page](https://github.com/libgdx/gdx-pay).

Please feel free to add your best-practices for integrating gdx-pay in libgdx-projects.

***

## things we will describe (when we have time to ;)
* PurchaseObserver: is the listener that reacts to purchases and purchase restores

* PurchaseManagerConfig: configures the purchaseManager with products (offers) and store-parameters
  * List<Offer>: the IAP products of your app 
  * Map<String, Object> storeParams: for storeName, storeKeys, etc.

* Offer: defines a single IAP product
  * OfferType 
  * String identifier

Note: There is a specialty about Offers:
if you use OpenIAB in the backend (thats the case for most stores except OUYA) then you must define your offers per store like this:
  * offer.putIdentifierForStore(PurchaseManagerConfig.STORE_NAME_ANDROID_GOOGLE, productID_TANKWAR_MULTIPLAYER);

if you use a none openIAB backend (like OUYA or a self coded purchasemanager) then you must use:
  * offer.setIdentifier(productID_TANKWAR_MULTIPLAYER);

i would recommend to set both values.

* OfferType
  * CONSUMABLE: can be purchased multiple times and diminishes once used 
  * ENTITLEMENT: can only be purchased once (e.g. one time upgrade)
  * SUBSCRIPTION: entitlements that are bound by a period of time. Renew automatically at the end of the time period

* Transaction: is what you get back into the purchaseObserver when a purchase has happened or purchases have been restored
  * String identifier
  * String storeName
  * String orderId
  * String requestId
  * String userId
  * Date purchaseTime
  * String purchaseText
  * int purchaseCost
  * String purchaseCostCurrency
  * Date reversalTime
  * String reversalText
  * String transactionData
  * String transactionDataSignature

* Information: these are additional informations about the products your app offers
  * localName
  * localDescription
  * localPricing