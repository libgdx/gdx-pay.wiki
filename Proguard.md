Users may find that the proguard settings defined in the readme are insufficient, in which case I found the following to work:

	-keep class com.android.vending.billing.**
	-keep class com.amazon.** {*;}
	-keep class com.sec.android.iap.**
	-keep class com.nokia.payment.iap.aidl.**
	-keep class org.onepf.oms.appstore.**
	-dontwarn org.onepf.oms.appstore.**

	-keep public class com.badlogic.gdx.Gdx {
	  public protected *;
	}

	-keep public class com.badlogic.gdx.Application {
	  public protected *;
	}

	-keep public class com.badlogic.gdx.pay.android.IAP {
	  public protected *;
	}

	-keep public class com.badlogic.gdx.backends.android.AndroidEventListener {
	  public protected *;
	}

	-keep public class com.badlogic.gdx.backends.android.AndroidApplication {
	  public protected *;
	}

	-keep public class com.badlogic.gdx.pay.android.openiab.PurchaseManagerAndroidOpenIAB {
	  public protected *;
	}

       -keep public class com.badlogic.gdx.pay.android.googleplay.AndroidGooglePlayPurchaseManager {
          public protected *;
       }



If this configuration still doesn't work, you can use the following:

    -keep class com.badlogic.** {*;}

However, this is not recommended as it prevents proguard from obfuscating all of libGDX.