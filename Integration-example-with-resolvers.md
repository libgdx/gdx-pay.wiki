Integration example with resolvers

this is a guide for integrating gdx-pay in your libgdx project.
in this example we have only 1 IAP product that simply is a "buy the full version" ENTITLEMENT item.

check the sources here:
[https://bitbucket.org/just4phil/gdxpayexample/src](https://bitbucket.org/just4phil/gdxpayexample/src)

the purchaseObserver goes into the main game-class (core-project):
```java
	public PurchaseManagerConfig purchaseManagerConfig;
	public PurchaseObserver purchaseObserver = new PurchaseObserver() {

		@Override
		public void handleRestore (Transaction[] transactions) {
			for (int i = 0; i < transactions.length; i++) {
				if (checkTransaction(transactions[i].getIdentifier()) == true) break;
			}
		}

		@Override
		public void handleRestoreError (Throwable e) {
			// getPlatformResolver().showToast("PurchaseObserver: handleRestoreError!");
			Gdx.app.log("ERROR", "PurchaseObserver: handleRestoreError!: " + e.getMessage());
			throw new GdxRuntimeException(e);
		}

		@Override
		public void handleInstall () {
			// getPlatformResolver().showToast("PurchaseObserver: installed successfully...");
			Gdx.app.log("handleInstall: ", "successfully..");
		}

		@Override
		public void handleInstallError (Throwable e) {
			// getPlatformResolver().showToast("PurchaseObserver: handleInstallError!");
			Gdx.app.log("ERROR", "PurchaseObserver: handleInstallError!: " + e.getMessage());
			throw new GdxRuntimeException(e);
		}

		@Override
		public void handlePurchase (Transaction transaction) {
			checkTransaction(transaction.getIdentifier());
		}

		@Override
		public void handlePurchaseError (Throwable e) {
			if (e.getMessage().equals("There has been a Problem with your Internet connection. Please try again later")) {	

				// this check is needed because user-cancel is a handlePurchaseError too)
				// getPlatformResolver().showToast("handlePurchaseError: " + e.getMessage());
			}
			throw new GdxRuntimeException(e);
		}

		@Override
		public void handlePurchaseCanceled () {
		}
	};
```

this code is in the main class too (core-project) and checks the purchases.... and if a purchase was made... this code sends a message to the gamescreen to reload the full version (you will have to put your own logic here!!):
```java
	protected boolean checkTransaction (String ID) {
		boolean returnbool = false;
		if (productID_TANKWAR_MULTIPLAYER.equals(ID)) {
			PeDialogEvent purchasedmultiplayerEvent = new PeDialogEvent();
			purchasedmultiplayerEvent.setType(PeDialogEvent.Type.purchasedDualPlayer);
			notify(purchasedmultiplayerEvent);
			returnbool = true;
		}
		return returnbool;
	}
```
last but not least we create the config in the main-class too, because in this example the config is not platform-specific (IAP items are named the same on all platforms):
```java
	public Tanks () {
		super();

		// ---- IAP: define products ---------------------
		purchaseManagerConfig = new PurchaseManagerConfig();
		purchaseManagerConfig.addOffer(new Offer().setType(OfferType.ENTITLEMENT).setIdentifier(productID_TANKWAR_MULTIPLAYER));
	}
```

now if you want to target multiple platforms (which should be your reason to use gdx-pay :) then you should at first have an interface or abstract class that defines how your "platformResolvers" should work. in this case we implement an abstract class because there is lots to do that is not platform specific. i implement it a bit different then the wiki says because i had some troubles with nullpointer. so i implemented it in a way that you can either set a purchasemanager manually or just let it NULL and the PurchaseSystem.getManager() will be called (which should bind the correct manager via reflection in the background):
```java
public abstract class PlatformResolver {

	protected PurchaseManager mgr;

	public PlatformResolver () { 	}

	public void initializeIAP (PurchaseManager mgr, PurchaseObserver purchaseObserver, PurchaseManagerConfig config) {

		this.mgr = mgr;

		// set and install the manager manually
		if (mgr != null) {
			PurchaseSystem.setManager(mgr);
			PurchaseSystem.install(purchaseObserver, config);
		} else {
			Gdx.app.log("", "gdx-pay: initializeIAP(): purchaseManager == null => call PurchaseSystem.hasManager()");
			if (PurchaseSystem.hasManager()) { // install and get the manager automatically via reflection
				this.mgr = PurchaseSystem.getManager();
				PurchaseSystem.install(purchaseObserver, config); // install the observer
				Gdx.app.log("", "gdx-pay: installed manager: " + this.mgr.toString());
			}
		}
	}

	public void requestPurchase (String productString) {
		// if (PurchaseSystem.hasManager()) {
		if (mgr != null) {
			PurchaseSystem.purchase(productString);
			Gdx.app.log("gdx-pay", "PurchaseSystem.purchase");
		} else {
			Gdx.app.log("ERROR", "gdx-pay: requestPurchase(): purchaseManager == null");
		}
	}

	public void requestPurchaseRestore () {
		// if (PurchaseSystem.hasManager()) {
		if (mgr != null) {
			PurchaseSystem.purchaseRestore();
		} else {
			Gdx.app.log("ERROR", "gdx-pay: requestPurchaseRestore(): purchaseManager == null");
		}
	}

	public PurchaseManager getPurchaseManager () {
		return mgr;
	}
}
```
now we implement the concrete platformresolvers for the platforms we want to target (in the specific libgdx-projects). it works like this: it takes the pre-build purchase-config from the main game.class object and adds the platform-specific stuff (for ex. Store-Key if this is needed). then it calls the initializeIAP method of the abstract super-class PlatformResolver to let it install the manager with the enhanced config. in this case it will be called with purchasemanager = null .... so the PurchaseSystem will detect and add the manager automatically via reflection.
this is the AndroidResolver for Google play:
```java
public class AndroidResolver extends PlatformResolver {

	private final static String GOOGLEKEY = "..............................";
	static final int RC_REQUEST = 10001;	// (arbitrary) request code for the purchase flow
    
	public AndroidApplication androidApplication;
	public Tanks tanks;
	
	public AndroidResolver(Tanks tanks, AndroidApplication androidApplication) {
		super(tanks);
		this.tanks = tanks;
		this.androidApplication = androidApplication;
		
		PurchaseManagerConfig config = tanks.purchaseManagerConfig;
		config.addStoreParam(PurchaseManagerConfig.STORE_NAME_ANDROID_GOOGLE, GOOGLEKEY);
		
		initializeIAP(null, tanks.purchaseObserver, config);	
	}
}
```
for a comparison.... this is an OUYAResolver:
```java
	public class OUYAResolver extends PlatformResolver {
	
	//--------------- OUYA IN APP PURCH. -----------------------------------
	static final String OUYA_DEVELOPER_ID = ".................";		
        private final static String KEYPATH = "IAP/ouyakey.der";

        AndroidApplication androidApplication;

     
	public OUYAResolver(Tanks tanks, AndroidApplication androidApplication) {
		super(tanks);
		 
		this.androidApplication = androidApplication;
		
		PurchaseManagerConfig config = tanks.purchaseManagerConfig;
		config.addStoreParam(
				PurchaseManagerConfig.STORE_NAME_ANDROID_OUYA, 
				new Object[] { OUYA_DEVELOPER_ID, KEYPATH });
		
		initializeIAP(null, tanks.purchaseObserver, config);	
	}
```

the last thing we will have to do is to bind the correct platform resolver to our game:
here we do it manually.... the main game-class defines static ints for the platforms we want to target:
```java
	// ----- app stores -------------------------
	public static final int APPSTORE_UNDEFINED = 0;
	public static final int APPSTORE_GOOGLE = 1;
	public static final int APPSTORE_OUYA = 2;
	public static final int APPSTORE_AMAZON = 3;
	public static final int APPSTORE_DESKTOP = 4;

	public static final int ISAPPSTORE = APPSTORE_GOOGLE;
```
now our AndroidLauncher handles the concrete binding in onCreate():
```java
	@Override
	protected void onCreate (Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
		
		AndroidApplicationConfiguration config = new AndroidApplicationConfiguration();	
		Tanks tanks = new Tanks();
		initialize(tanks, config);
	
		//===== detect operating system and Configure platform dependent code ==========================	

		if(Tanks.ISAPPSTORE == Tanks.APPSTORE_OUYA) {
			Game.setPlatformResolver(new OUYAResolver(tanks, this));
		}
		else if(Tanks.ISAPPSTORE == Tanks.APPSTORE_GOOGLE) {
			Game.setPlatformResolver(new AndroidResolver(tanks, this));
		}
		else if(Tanks.ISAPPSTORE == Tanks.APPSTORE_AMAZON) {
			Game.setPlatformResolver(new AmazonFireResolver(tanks, this));
		}
	}
```

the getters and setters for the plaformResolver belong to you main game class. check here:
[https://bitbucket.org/just4phil/gdxpayexample/src/....](https://bitbucket.org/just4phil/gdxpayexample/src/bb586690e7121c04809d0b4440a28ed75f170569/core/src/com/mygdx/game/GdxPayExample.java?at=master)

now we are done :)
remember to set the correct KEYS! and you will have to build your own checkTransaction method.
and notice that there are two ways for purchases:
* a direct purchase
* an indirect purchase via purchase-restore that checks if the user has purchased the product in the past

last but not least you will have to call the methods somewhere:
* in the LoadingScreen constructor we can check for purchases of the user in the past:
    game.getPlatformResolver().requestPurchaseRestore();
* in the gameScreen we can let the user buy the full version:
    game.getPlatformResolver().requestPurchase(Tanks.productID_TANKWAR_MULTIPLAYER);

Please note that the Apple iOS Store has a special requirement:
Apps for the iOS Store should not call PurchaseSystem.restore() directly. Restoring purchases shall only be called when a user explicitly requests it. In your application add a [Restore Purchases] button which in turn will call this method. If you don't provide a button for purchase restores in your iOS apps, they will be rejected!

hope this helps people && good luck

phil