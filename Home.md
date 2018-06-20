### Introduction
This SDK work for Special BLE device designed by [iwown team](http://api6.iwown.com/devcenter/home.html). You may use it for change data between the BLE Peripheral and iOS app nothing more in detail for the hex data.

### Quick Start

* Use CocoaPods 
`pod 'BLE3Framework', '~> 5.0.2'`

* OR
 Find the file named *BLEMidAutumn.framework*, drag into your project folder.

![Find Framework](http://wechat.iwown.com/html/sdkdocs/sdk5_img/findSDK.png)

### Used With Device 

* Initinal with MidAutumn

```
        self.bleAutumn = [BLEAutumn midAutumn:BLEProtocol_Any];
        self.bleAutumn.discoverDelegate = self;
        self.bleAutumn.connectDelegate = self;
```
Note this *BLEProtocol_Any*, which means that the protocol type is not specified. MidAutumn will automatically identify the protocol type based on the service uuid of different devices after the device is connected. Of course, if you explicitly know the protocol type of your device, you can also specify it, which can save MidAutumn a little time

* Search Device & Stop
Use *[self.bleAutumn startScan];* for search devices which in broadcast state, get the devices in callback methods *\- (void)solsticeDidDiscoverDeviceWithMAC:(ZRBlePeripheral \*)iwDevice* You can also specify a search duration, which is 10 seconds without specifying  