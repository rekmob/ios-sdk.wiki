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

# Now lets add an ad 

### 1) Open your UIViewController.h file and change like below
```
#import <RekmobCore/RekmobCore.h>

@interface ViewController : UIViewController <RekmobAdViewDelegate>
```

![Code preview](http://rekmob.s3.amazonaws.com/rekmobWiki/ios/img/ss8.png)
###2) Open you UIViewController.m file and follow the below steps

- Add a property for the ad view
```
@property (nonatomic, retain) RekmobAdView *adView;
```


- Call this code block inside or after -(void)viewDidLoad

```
self.adView = [[RekmobAdView alloc] initWithAdUnitId:@"iOS_BANNER_TEST_KEY" size:REKMOB_BANNER_SIZE];

self.adView.delegate = self;
self.adView.frame = CGRectMake(0,self.view.bounds.size.height - REKMOB_BANNER_SIZE.height, REKMOB_BANNER_SIZE.width, REKMOB_BANNER_SIZE.height);

[self.view addSubview:self.adView];
[self.adView loadAd];
```

- add a method which returns the UIViewController where the add will be placed in
```
-(UIViewController *)viewControllerForPresentingModalView{
  return self;
}
```
![Code preview](http://rekmob.s3.amazonaws.com/rekmobWiki/ios/img/ss9.png)




That is OK!

![That is it!](http://rekmob.s3.amazonaws.com/rekmobWiki/ios/img/ss10.png)

