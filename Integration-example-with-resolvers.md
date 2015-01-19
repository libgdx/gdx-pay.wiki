Integration example with resolvers

hi and welcome to gdx-pay :)

in my game TankWar (available on ouya and amazon fire tv box/stick) i designed it this way:
i have only 1 IAP product that simply is a "buy the full version" ENTITLEMENT item (it makes multiplayer available)

the purchaseObserver goes into the main game-class Tanks.java:

[code]	public PurchaseManagerConfig purchaseManagerConfig;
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
	};[/code]


this code is in main class Tanks.java too and checks the purchases.... and if a purchase was made... this code sends a message to the gamescreen to reload the full version:
[code]	protected boolean checkTransaction (String ID) {
		boolean returnbool = false;

		if (productID_TANKWAR_MULTIPLAYER.equals(ID)) {
			PeDialogEvent purchasedmultiplayerEvent = new PeDialogEvent();
			purchasedmultiplayerEvent.setType(PeDialogEvent.Type.purchasedDualPlayer);
			notify(purchasedmultiplayerEvent);
			returnbool = true;
		}
		return returnbool;
	}[/code]

last but not least i create the config in the main-class too, because the config is not platform-specific (my IAP items are named the same on all platforms):

[code]	public Tanks () {
		super();

		// ---- IAP: define products ---------------------
		purchaseManagerConfig = new PurchaseManagerConfig();
		purchaseManagerConfig.addOffer(new Offer().setType(OfferType.ENTITLEMENT).setIdentifier(productID_TANKWAR_MULTIPLAYER));
	}[/code]


now if you want to target multiple platforms (which should be your reason to use gdx-pay :) then you should at first have an interface or abstract class that defines how your "platformResolvers" should work. in my case i implemented an abstract class because there is lots to do that is not platform specific. i implemented it a bit different then the wiki says because i had some troubles with nullpointer. so i implemented it in a way that you can either set a purchasemanager manually or just let it NULL and ten PurchaseSystem.getManager() will be called (which should bind the correct manager via reflection in the background):

[code]public abstract class PlatformResolver {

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
[/code]

now you implement the concrete platformresolvers for the platforms you want to target. it works like this: it takes the pre-build purchase-config from the main game.class object and adds the platform-specific Store-Key (if this is needed). then it calls the initializeIAP method of the abstract super-class PlatformResolver to let it install the manager with the enhanced config. in this case it will be called with purchasemanager = null .... so the PurchaseSystem will detect and add the manager automatically via reflection.
this is my AndroidResolver for Google play:

[code]public class AndroidResolver extends PlatformResolver {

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
}[/code]

for a comparison.... this is my OUYAResolver:

[code]public class OUYAResolver extends PlatformResolver {
	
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
	}[/code]


the last thing you will have to do is to bind the correct platform resolver to you game:
i do it manually.... my main game-class defines static ints for the platform i want to target:

[code]// ----- app stores -------------------------
	public static final int APPSTORE_UNDEFINED = 0;
	public static final int APPSTORE_GOOGLE = 1;
	public static final int APPSTORE_OUYA = 2;
	public static final int APPSTORE_AMAZON = 3;
	public static final int APPSTORE_DESKTOP = 4;

	public static final int ISAPPSTORE = APPSTORE_GOOGLE;[/code]

now my AndroidLauncher handles the concrete binding in onCreate():

[code]	@Override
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
	}[/code]


now you are done :)
remember to set the correct KEYS! and you will have to build your own checkTransaction method.
and notice that there are two ways for purchases:
1. a direct purchase
2. an indirect purchase via purchase-restore that checks if the user has purchased the product in the past

Ahhh... last but not least you will have to call the methods....:
- in my LoadingScreen i call in the constructor:
    game.getPlatformResolver().requestPurchaseRestore();	//---- check for purchases
- in my gameScreen you can buy the full version:
    game.getPlatformResolver().requestPurchase(Tanks.productID_TANKWAR_MULTIPLAYER);

hope this helps people && good luck

phil