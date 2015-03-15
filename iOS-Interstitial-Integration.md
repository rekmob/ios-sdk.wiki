###1) Download rekmob ios sdk

It includes **RekmobCore.framework** and **RekmobCoreResources.bundle**
> To download: https://rekmob.s3.amazonaws.com/sdk/latest-ios.zip

### 2) Download Google Mobile Ad Sdk
It includes **GoogleMobileAds.framework**
> To download: https://developers.google.com/mobile-ads-sdk/download#downloadios

### 3) Copy 3 files into your project then add to your project
```
RekmobCore.framework
RekmobCoreResources.bundle
GoogleMobileAds.framework
```
1- Copy 3 files into your project
![Copied to the project](http://rekmob.s3.amazonaws.com/rekmobWiki/ios/img/ss1.png)

2- Then right click your project and add them
![Added to the project](http://rekmob.s3.amazonaws.com/rekmobWiki/ios/img/ss2.png)

3- Choose the 3 files under your project
![Added to the project](http://rekmob.s3.amazonaws.com/rekmobWiki/ios/img/ss3.png)


### 4) Add "-ObjC" to "Other Linker Flags" in current target's Build Settings 

 ![-ObjC added](http://rekmob.s3.amazonaws.com/rekmobWiki/ios/img/ss4.png)

### 5) Add listed frameworks to targets "Linked Frameworks and Libraries" under "General" section

```
AdSupport.framework
CoreGraphics.framework
CoreLocation.framework
CoreTelephony.framework
EventKit.framework
EventKitUI.framework
Foundation.framework
MediaPlayer.framework
QuartzCore.framework
StoreKit.framework†
SystemConfiguration.framework
UIKit.framework
AudioToolbox.framework
AVFoundation.framework  
```
![Add frameworks](http://rekmob.s3.amazonaws.com/rekmobWiki/ios/img/ss5.png)

Then group all frameworks
![Group frameworks](http://rekmob.s3.amazonaws.com/rekmobWiki/ios/img/ss6.png)

# Now lets show an interstitial ad 

### 1) Open your UIViewController.h file and change like below
```
#import "RekmobCore/RekmobInterstitialAdController.h"

@interface ViewController : UIViewController <RekmobInterstitialAdControllerDelegate>
```

![Code preview](http://rekmob.s3.amazonaws.com/rekmobWiki/ios/img/ss11.png)
###2) Open you UIViewController.m file and follow the below steps

- Add a property for the interstitial ad view
```
@property (nonatomic, retain) RekmobInterstitialAdController *interstitial;
```


- Call this code block inside or after -(void)viewDidLoad

```
- (void)viewDidLoad {
    [super viewDidLoad];
       
    [self loadInterstitial];
}

- (void)loadInterstitial {
    self.interstitial = [RekmobInterstitialAdController                   interstitialAdControllerForAdUnitId:@"iOS_INTERSTITIAL_TEST_KEY"];
    self.interstitial.delegate = self;
    [self.interstitial loadAd];
}

- (void)interstitialDidLoadAd:(RekmobInterstitialAdController *)interstitial{
    if( interstitial.ready ){
        [interstitial showFromViewController:self];
    }
}

```

![Code preview](http://rekmob.s3.amazonaws.com/rekmobWiki/ios/img/ss12.png)



That is OK!

![That is it!](http://rekmob.s3.amazonaws.com/rekmobWiki/ios/img/ss13.png)
