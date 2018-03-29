## Prerequisite for rendering In Video Offerwall List ads

In order to display video ads at a certain placement, following methods need to be called. In case you have two placements inside an application where you want to display ads, then the entire set of methods need to be called again with the new placement id.

### Step 1. PreLoad Video Ads
Publishers can pre-load the Video Ads to reduce the load time of the ads. 

Publisher needs to decide where to pre load the ads based on the users actions/events. 

Example 1- If a publisher wish to display the video ads on home screen of the application. In such cases, a publisher should pre-laod the video ads in application class or main activity or any event that occurs before the loading of home screen.

Example 2:- If a publisher wish to display ads once the user has finished editing a video or an image, in such cases publisher can do preloading of ads when the user has just started the editing event.


```Java
private void preLoadRequest() {
        TyrooVidAiSdk.preLoadAds(getApplicationContext(), "PLACEMENT_ID", "PACKAGE_NAME", true, new TyrooVidAiSdk.AdPreloadListener() {
            @Override
            public void onPreloadSuccess(String placementId) {
                Log.d(TAG, "onPreloadSuccess: "+placementId);
            }

            @Override
            public void onPreloadError(String errorMsg) {
                Log.e(TAG,"onPreloadError: "+errorMsg);
            }
        });
    }
```

### Step 2. Add AdView to the layout 
The first step toward displaying an In Feed carousel video ad, You need to add `com.tyroo.tva.sdk.AdView` element to your xml layout and later you have to pass the instance of this AdView layout class in `setAdViewLayout(adViewLayout)` method.

```xml
<com.tyroo.tva.sdk.AdView
        android:id="@+id/adView"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />
```


### Step 3: Create an instance of AdView

Open your Java Activity file and create an instance of `AdView`


```Java
import com.tyroo.tva.sdk.AdView;

.....

public class MainActivity extends AppCompatActivity implements TyrooVidAiSdk.TyrooAdListener {

private AdView adView;

.....

@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);
    adView = (AdView) findViewById(R.id.adView);
    initTyrooVidAiSdk();
}
```


### Step 4: Initialize Vid.AI SDK and Display Ads

After creating `AdView` instance, you need to initialize Vid.AI SDK before display ads. You need to create an instance of `TyrooVidAiSdk` class and implement `TyrooVidAiSdk.TyrooAdListener` in Activity or Fragment. A developer can decide whether he wants to use an `Activity` or `Fragment`.


Here is the example how you can initialize the Vid.ai SDK.

```java
import com.tyroo.tva.sdk.AdView;
import com.tyroo.tva.sdk.TyrooVidAiSdk;


public class MainActivity extends AppCompatActivity implements TyrooVidAiSdk.TyrooAdListener {

     private AdView adView;
     private TyrooVidAiSdk tyrooVidAiSdk;
    
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        adView = (AdView) findViewById(R.id.adView);
        initTyrooVidAiSdk();
    }

    private void initTyrooVidAiSdk() {
        try {
            tyrooVidAiSdk = TyrooVidAiSdk.initialize(getApplicationContext(), "PLACEMENT_ID", "PACKAGE_NAME", this);
            tyrooVidAiSdk.setAdViewLayout(adView); //AdView Layout parameter as object
            tyrooVidAiSdk.enableCaching(true); //set it true for preload videos file
            tyrooVidAiSdk.loadAds(); //
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    @Override
    public void onAdLoaded(String placementId) {
        Log.d(TAG, "onAdLoaded: " + placementId);
    }

    @Override
    public void onAdDisplayed() {
        Log.d(TAG, "onAdDisplayed");
    }

    @Override
    public void onAdOpened() {
        Log.d(TAG, "onAdOpened");
    }

    @Override
    public void onAdClosed() {
        Log.d(TAG, "onAdClosed");
    }

    @Override
    public void onAdCompleted() {
        Log.d(TAG, "onAdCompleted");
    }

    @Override
    public void onAdClicked() {
        Log.d(TAG, "onAdClicked");
    }

    @Override
    public void onAdLeftApplication() {
        Log.d(TAG, "onAdLeftApplication");
    }

    @Override
    public void onFailure(String errorMsg) {
        Log.e(TAG, "onFailure: " + errorMsg);
    }
}
 ```  


```Note: It’s important to use an Application Context instead of Activity context when calling TyrooVidAiSdk.initialize() method.```

### Step 5: Destroy SDK instance when user exits screen

You need to destroy SDK instance to prevent memory leaks whenever the user exits the ad screen.

```java
@Override
protected void onDestroy() {
	adView.removeAllViews();
	tyrooVidAiSdk.flush();
	super.onDestroy();
}
```

### TyrooVidAiSdk.TyrooAdListener Method Summary

TyrooAdListener interface has following callback methods:

```onAdLoaded(String placementId)```
> Called when integration success and ads received.

```onAdDisplayed()```
> This method is called when ads are successfully displayed on user screen.

```onAdOpened()```
> This method is Called when an ad opens and start playing on user screen.

```onAdClosed()```
> This method is called when ad disappear from user screen.

```onAdCompleted()```
> This method is called when ad played and successfully completed.

```onAdClicked()```
> Called when a click is recorded for an ad..

```onAdLeftApplication()```
> Called when an ad leaves the application (e.g., to go to the browser).

```onFailure(String errorMsg)```
> This method is called when a request to fetch ads fails. The status message indicating the reason for failure is available as parameters.
