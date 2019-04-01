### Introduction
This SDK work for Special BLE device designed by [iwown team](http://api6.iwown.com/devcenter/home.html). You may use it for change data between the BLE Peripheral and iOS app nothing more in detail for the hex data.

### Quick Start

* Use CocoaPods 
`pod 'BLE3Framework', '~> 5.0.2'`

* OR
 Find the file named **BLEMidAutumn.framework** and protobuf_lib file **Protobuf**, drag into your project folder, Protobuf does not support ARC, please join the Compile Sources tag "-fno-objc-arc".

![Find Framework](http://wechat.iwown.com/html/sdkdocs/sdk5_img/findSDK.png)

### Glossary

**MidAutumn:**  *Instance of Class BLEAutumn. The top administrator of the SDK, instantiating the CBCenterManager, managing search, connections and bindings, holding the Solstice object*

**Solstice:** *Instance of Class who implement BLESolstice protocol, there are multiple such classes in the SDK, each corresponds to a different device Bluetooth protocol*

**BLEquinox:** *Solstice commissioned protocol for external communications*

### Used With Device 

* Initinal with MidAutumn

```
        self.bleAutumn = [BLEAutumn midAutumn:BLEProtocol_Any];
        self.bleAutumn.discoverDelegate = self;
        self.bleAutumn.connectDelegate = self;
```
Note this *BLEProtocol_Any*, which means that the protocol type is not specified. MidAutumn will automatically identify the protocol type based on the service uuid of different devices after the device is connected. Of course, if you explicitly know the protocol type of your device, you can also specify it, which can save MidAutumn a little time.

* Search Device & Stop

Use *[self.bleAutumn startScan];* for search devices which in broadcast state, get the devices in callback methods *\- (void)solsticeDidDiscoverDeviceWithMAC:(ZRBlePeripheral \*)iwDevice*. You can also specify a search duration, which is 10 seconds without specifying，after timeout, you can get *\- (void)solsticeStopScan* callback.

* Connect & Reconnect

Use *[self.bleAutumn bindDevice:device];* to connect the device you want to communicate with. After connected done, you can get it in method *\- (void)solsticeDidConnectDevice:(ZRBlePeripheral \*)device*
Reconnect can use method *[self.bleAutumn reConnectDevice]*

* Handshake

After the connection is established, the SDK needs to handshake with the device to ensure that the communication can proceed smoothly. This process is done automatically by the SDK.

* Read Device Infomation 

Before exchanging data with the device, you definitely want to know some information about the device, more than the information obtained from the ad package, like mac address, device model (product serial number) and  more. You are advised to do something in the callback method `- (void)readRequiredInfoAfterConnect`, such as *[self.bleSolstice readDeviceInfo]* . Soon got the response in method *\- (void)readResponseFromDevice:*

* Sync Data 

The fastest way to get data is:

`[[BLEShareInstance shareInstance].bleSolstice startSpecialData:SD_TYPE_DATA_SUMMARY];`

Then you might got the data by the *\- (void)updateNormalHealthData:(ZRHealthData \*)zrhData* method.

But the data you want is usually not just these, it will definitely be divided into sports, heart rate, sleep, etc. And the data is not just today, it may be within 1 week. You need to put some effort into the code.

Use `- (void)getDataStoreDate;` got data infomation in *\- (void)updateNormalHealthDataInfo:(ZRDataInfo \*)zrDInfo*. Then use 

`- (void)startSpecialData:(SD_TYPE)sdType withDate:(NSDate *)date startSeq:(NSInteger)startSeq endSeq:(NSInteger)endSeq;` 

method to send cmd for detail data you want, for details on this part, you can see how the Demo app does it.

* Device Option Setting

	*\- (void)setDeviceOption:(ZRHWOption \*)deOption;*
	Normal method for set device option ,such as language、unit 、time formater etc.
	
	*\- (void)setCustomOptions:(ZRCOption \*)cOption;*
	Used for special requirements for custom firmware.
	
	*\- (void)setEarPhoneDeviceOption:(ZRHWOption \*)deOption;*
	Used for R series ear phone.
	
* User Info Setting

	*\- (void)setPersonalInfo:(ZRPersonal \*)personalModel;*

* Sports Target

	*\- (void)setTargetOnceDay:(ZRTargetOnceDay \*)target;*
	
	*\- (void)setEHRWParam:(ZREHRWP \*)ehrwp;*

* Message Push & Black lists

	*\- (void)pushStr:(NSString \*)str* 
	
	Push string to display on the bracelet.

	`- (void)setMessagePush:(ZRMesgPush *)messagePush`
	
	Setting for BLEProtocol_colorful.
	
	`- (void)addSpecialList:(NSArray <ZRRoll *>*)sLists;`
	
	Support on BLEProtocol_watch.

* Sedentary && Motor Control

	*\- (void)setSedentary:(ZRSedentary \*)sedentaryModel*
	
	*\- (void)setMotors:(NSArray<ZRMotor \*> \*)motors*

* Clock & Schedule

	`- (void)setAlarmClocks:(NSArray<ZRClock *> *)clockModels andSchedules:(NSArray<ZRSchedule *> *)schedules;`
	
	BLEProtocol_colorful only supports this method, this method is also compatible with other types of protocols. 

* Weather
	
 	*\- (void)setWeather:(ZRWeather \*)weather*
 	
 	Set the weather and temperature displayed on the dial, the most common way.
 	
 	*\- (void)setWeatherUnit:(NSInteger)unit*
 	
 	Only supported by the BLEProtocol_colorful,
	
	*\- (void)set24Weathers:(ZR24Weather \*)weather*
	
	Cache time-sharing weather conditions, the device can be refreshed according to time changes, reducing the risk that the display time is too long and the weather displayed by the device is invalid.

* Contacts

	V7 voice bracelet features

* BLE Log

 **声明:** 蓝牙日志的解读需要ZR蓝牙协议的文档，如果你没有阅读文档的权限，身边也没有可以阅读此文档的人，那么写日志对你来说不是必要的。
 
 Return a file path for BLE log, you are expected return a file path type txt. like this:
 
```
 NSString *documentsPath =[NSString stringWithFormat:@"%@/Documents", NSHomeDirectory()];
 NSString *testPath = [documentsPath stringByAppendingPathComponent:@"BLE.txt"];
 return testPath;
```

* Device Firmware Upgrade

	Different hardware devices have different implementations because of different implementation schemes. For details, please use [Iwown DFU Assistant] (https://github.com/xuezou/DFUAssistant).

* Epo For Gps Watch

	*\- (void)setGNSSParameter:(ZRGnssParam \*)gp;*
	
	This command helps the watch to quickly locate by sending assisted positioning information to the watch.
	
	EPO is an auxiliary positioning method of MTK. Its principle is to send GPS star map to the watch through file method. The watch relies on the analysis of the change of the star map to achieve fast and accurate positioning.

### Thanks

Thanks for your reading.