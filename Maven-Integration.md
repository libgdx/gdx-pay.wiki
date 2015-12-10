### Maven Integration

Please note gdx-pay comes in two flavors:

* *Proper Integration*: if you use the dependencies as listed below, you will have to manually add dependent jars/etc. to your project. E.g. Android needs the OpenIAB-dependency (Google, Amazon, etc.) and OUYA-sdk.jar added manually...
* *Easy Integration*: if you don't like to add extra dependencies manually, use  `<classifier>library</classifier>` for fat-jars which already include everything. In that case you won't need to search & add anything else.


#### Client-Side API

In your **core project** you use (for the latest version, check the vdx-pay github homepage; might not be 0.6.0 anymore):
```xml
<dependency>
  <groupId>com.badlogicgames.gdxpay</groupId>
  <artifactId>gdx-pay-client</artifactId>
  <version>0.6.0</version>
</dependency>
```

In your **Android project** you use:
```xml
<dependency>
  <groupId>com.badlogicgames.gdxpay</groupId>
  <artifactId>gdx-pay-android</artifactId>
  <version>0.6.0</version>
</dependency>
<dependency>
  <groupId>com.badlogicgames.gdxpay</groupId>
  <artifactId>gdx-pay-android-openiab</artifactId>
  <version>0.6.0</version>
</dependency>
<dependency>
  <groupId>com.badlogicgames.gdxpay</groupId>
  <artifactId>gdx-pay-android-ouya</artifactId>
  <version>0.6.0</version>
</dependency>
```
Please note, that you will need to add the ouya-sdk.jar manually, also reference the OpenIAB dependency unless you use the `<classifier>library</classifier>` and all the jars are already wired in.

In your **iOS project** you use:
```xml
<dependency>
  <groupId>com.badlogicgames.gdxpay</groupId>
  <artifactId>gdx-pay-iosrobovm-apple</artifactId>
  <version>0.6.0</version>
</dependency>
```

In your **Desktop project** you use:
```xml
<dependency>
  <groupId>com.badlogicgames.gdxpay</groupId>
  <artifactId>gdx-pay-desktop-apple</artifactId>
  <version>0.6.0</version>
</dependency>
```

In your **GWT project** you use:
```xml
<dependency>
  <groupId>com.badlogicgames.gdxpay</groupId>
  <artifactId>gdx-pay-gwt-googlewallet</artifactId>
  <version>0.6.0</version>
</dependency>
```

#### Server-Side API (Optional)

```xml
<dependency>
  <groupId>com.badlogicgames.gdxpay</groupId>
  <artifactId>gdx-pay</artifactId>
  <version>0.6.0</version>
</dependency>
<dependency>
  <groupId>com.badlogicgames.gdxpay</groupId>
  <artifactId>gdx-pay-server</artifactId>
  <version>0.6.0</version>
</dependency>
```
