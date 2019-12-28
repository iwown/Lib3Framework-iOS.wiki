# ProtoBuf协议iOS蓝牙SDK操作说明

## 接入说明
* 1.请将Products文件夹下的**BLEMidAutumn.framework**文件拷贝到自己的project工程中，如果你的项目使用CocoaPods，也可以使用`pod 'BLE3Framework', '~> 5.3.3'`

* 2.添加Protobuf,在你没有使用CocoaPods时，你需要手动添加Protobuf依赖。将SDK包中的**Protobuf.zip**源码解压后拖入项目中。并在*target->Build Phases->Compile Sources*中为不支持ARC的文件添加`-fno-objc-arc`Flags。

* 3.在程序中通过`#import <BLEMidAutumn/BLEMidAutumn.h>`导入SDK，使用`[BLEAutumn midAutumn:BLEProtocol_Any]`初始化对象，并通过以下代码设置搜索和连接的代理。

	```OC
	self.bleAutumn = [BLEAutumn midAutumn:BLEProtocol_Any];
	self.bleAutumn.discoverDelegate = self;
	self.bleAutumn.connectDelegate = self;
	```

## 扫描连接

* 4.通过`[self.bleAutumn startScan];`开启搜索，当SDK搜索到设备时，会在下面的委托方法里返回。默认搜索的超时时间是6s，早期SDK的版本可能是10s，超时会回调`solsticeStopScan`方法。

	```OC
	- (void)solsticeDidDiscoverDeviceWithMAC:(ZRBlePeripheral *)iwDevice {
	    //Some Code
	}
	```
	
* 5.搜索到你的设备后，可以通过`[self.bleAutumn bindDevice:device];`发起连接，如果之前已经绑定过，也可以通过`[self.bleAutumn reConnectDevice]`方法发起重连，重连有时会因为蓝牙底层的原因导致失败，这时请通过`[self.bleAutumn unbind];`断开连接重试。连接成功会回调

	```OC
	- (void)solsticeDidConnectDevice:(ZRBlePeripheral *)device {
	 	 self.bleSolstice = [self.bleAutumn solstice];
	    [self.bleAutumn registerSolsticeEquinox:self];
	}
	```
这里两句代码，第一句是用来初始化**Solstice**对象，第二句代码`[self.bleAutumn registerSolsticeEquinox:self];`用于注册**Equinox**代理。在SDK中，**Solstice**是用来和指定外设通信的SDK对象，相当于App的代理，**Equinox**是SDK和App通信的代理，这里注册*Equinox*以确保App有办法收到来自SDK的回调。

## APP读写设置
- 有了上边注册**Equinox**委托的步骤之后，SDK会在一系列通信完成后回调`readRequiredInfoAfterConnect`函数，搜到他之后，代表你可以执行一些想要的操作。通常可能是读取设备信息和电量。

	```OC
	 //读取设备信息
    [self.bleSolstice readDeviceInfo];
    //读取电量
    [self.bleSolstice readDeviceBattery];
	```
**注意：**App和外设的通信都是通过*Solstice*转发的。

- 读取设备信息的结果通过`readResponseFromDevice`函数返回，其他有返回值的操作类似:
	
	```OC
	- (void)readResponseFromDevice:(ZRReadResponse *)response {
	    switch (response.cmdResponse) {
	        case CMD_RESPONSE_DEVICE_GET_INFORMATION:
	        case CMD_RESPONSE_DEVICE_GET_BATTERY:
	        {
	            ZRDeviceInfo *deviceInfo = response.data;
	            dispatch_async(dispatch_get_main_queue(), ^{
	                [[NSNotificationCenter defaultCenter]postNotificationName:@"GetDeviceInfo" object:deviceInfo];
	            });
	        }
	            break;
	        case CMD_RESPONSE_DEVICE_MANUFACTURE_DATE:
	        {
	            NSLog(@"%@",response.data);
	        }
	            break;
	            
	        default:
	            break;
	    }
	}
	```
 
- **设置时间**

	```OC
	//设置时间 当前系统的实时时间
	- (void)syscTimeAtOnce;
	//设置任意时间
	- (void)syscTime:(NSDate *)date
	```

- **设置心率报警**
	
	```OC
	- (void)setEHRWParam:(ZREHRWP *)ehrwp;
	```

- **设置用户信息**

	```OC
	 ZRPersonal *zrp = [ZRPersonal defaultModel];
    [[BLEShareInstance shareInstance].bleSolstice setPersonalInfo:zrp];
	```

- **设置运动目标**

	```OC
	- (void)setTargetOnceDay:(ZRTargetOnceDay *)target;
	
	```

- **设置GPS经纬度海拔**

	```OC
	- (void)setGNSSParameter:(ZRGnssParam *)gp;
	```

- **设置血压校准参数**
	
	```OC
	// 通过 setPersonalInfo:方法，参数如下:
	/\*\*! systolic pressure By Band 收缩压，手环测结果\*/
	@property (nonatomic ,assign) NSUInteger syoicPsureBand;
	/\*\*! diastolic pressure By Band 舒张压\*/
	@property (nonatomic ,assign) NSUInteger dsoicPsureBand;

	/\*\*! systolic pressure By Sphygmomanometer 收缩压，血压计测结果\*/
	@property (nonatomic ,assign) NSUInteger syoicPsureSmeter;
	/\*\*! diastolic pressure By Sphygmomanometer*/
	@property (nonatomic ,assign) NSUInteger dsoicPsureSmeter;
	
	```

- **设置消息免打扰**
	
	```OC
	//设置勿扰模式
	- (void)setDNDMode:(ZRDNDModel *)dndModel;
	```

- **设置消息通知黑名单**

	```OC
	//iOS通过Apple的ANCS实现消息推送，手环通过订阅系统的ANCS通知来获取消息，App并不参与其中。消息可以通过设置指定应用(如Wechat)的黑名单实现消息过滤。
	- (void)addSpecialList:(NSArray <ZRRoll *>*)sLists;
	- (void)clearAllLists;
	```

- **设置天气**

	```OC
	- (void)setWeatherUnit:(NSInteger)unit;
	- (void)set24Weathers:(ZR24Weather *)weather;
	```

- **添加闹钟和日程**
	
	```OC
	- (void)setAlarmClocks:(NSArray<ZRClock *> *)clockModels andSchedules:(NSArray<ZRSchedule *> *)schedules;
	```

- **设置久坐提醒**

	```OC
	- (void)setSedentary:(ZRSedentary *)sedentaryModel;
	```

- **设置语言**

	- (void)setDeviceOption:(ZRHWOption *)deOption;
		
	```OC
	typedef enum{
	    braceletLanguageDefault = 0, //default is english equal @code braceletLanguageEnglish
	    braceletLanguageEnglish = braceletLanguageDefault,// some smartband did not support it ,use braceletLanguageDefault if you don't want set in simple chinese.
	    braceletLanguageSimpleChinese = 1,
	    braceletLanguageItalian = 2,
	    braceletLanguageJapanese = 3,
	    braceletLanguageFrench = 4,
	    braceletLanguageGerman = 5,
	    braceletLanguagePortugal = 6,
	    braceletLanguageSpanish = 7,
	    braceletLanguageRussian = 8,
	    braceletLanguageKorean = 9,
	    braceletLanguageArabic = 10,
	    braceletLanguageVietnamese = 11,
	    braceletLanguagePolish = 12,
	    braceletLanguageRomanian = 13,
	    braceletLanguageSwedish = 14,
	    braceletLanguageThai = 15,
	    braceletLanguageTurkish = 16,
	    braceletLanguageSimpleMarkings = 0xff, //This setting means no char ,all information replaced by figure. show simple icon only.
	}braceletLanguage;
	
	@property (nonatomic ,assign) braceletLanguage language;

	```

- **设置距离,温度,时间,日期格式**

	- (void)setDeviceOption:(ZRHWOption *)deOption;
	
	```OC
	typedef enum{
	    UnitTypeInternational = 0, // International units ,like km、meter、kg .国际制单位，如，千米 、米 、千克。
	    UnitTypeEnglish            // Imperial units ,like feet、inch、pound .国际制单位，如，英尺 、英寸 、磅。
	}UnitType;
	@property (nonatomic ,assign) UnitType unitType;
	
	typedef enum{
	    TimeFlag24Hour = 0,
	    TimeFlag12Hour
	}TimeFlag;
	@property (nonatomic ,assign) TimeFlag timeFlag;
	
	//日期格式。 0表示 月月／日日 ，1表示 日日／月月.默认是0
	@property (nonatomic, assign) NSInteger dateFormatter;
	
	```

- **设置自动心率**

	```OC
	@property (nonatomic, assign) BOOL autoHeartRate;
	
	```

- **设置自动运动**

	```OC
	@property (nonatomic ,assign) BOOL autoSport;
		
	```

- **设置翻腕亮屏**

	```OC
	@property (nonatomic ,assign) BOOL wristSwitch;
	@property (nonatomic, assign) NSInteger wristBlightStart;
	@property (nonatomic, assign) NSInteger wristBlightEnd;
	```

- **设置亮屏持续时长**

    - (void)setDeviceOption:(ZRHWOption *)deOption;
      
    ```OC
      /**
       * Bright screen duration unit:s ; 亮屏持续时长 单位：s
       */
      @property (nonatomic, assign) NSUInteger bsDuration;

    ```



- **设置电机震动**

	```OC
	/** Set the vibration mode*/
	- (void)setMotors:(NSArray<ZRMotor *> *)motors;
	/**! Experience the vibration<##>*/
	- (void)feelMotor:(ZRMotor *)motor;
	```

- **设置智拍**

	```OC
	//进入智拍模式
	[self setKeyNotify: BKN_SET_SmartPhoto];
	//恢复正常模式
   [self setKeyNotify:BKN_SET_Normal];
	//获取智拍事件
	- (void)responseKeyNotify:(BKeyNotify)bkn {
    switch (bkn) {
        case BKN_GET_SmartPhoto:
            [self notifyToTakePicture];
            break;
        default:
            break;
    	}
	}
	```

## 同步数据

1. 先获取index table
2. 根据index table中的startSeq和endSeq进行历史数据同步.

- **读取数据IndexTable**

	```OC
	//获取健康数据Info
	[[BLEShareInstance shareInstance].bleSolstice getDataStoreDate];
	
	//回调函数
	- (void)updateNormalHealthDataInfo:(ZRDataInfo *)zrDInfo {
	    NSLog(@"%s,zrDInfo = %@",__FUNCTION__,zrDInfo);
	    if (zrDInfo.dataType == ZRDITypeNormalHealth) {
	        self.dInfo61Arr = zrDInfo.ddInfos;
	    } else if (zrDInfo.dataType == ZRDITypeGNSSData) {
	        self.dInfo62Arr = zrDInfo.ddInfos;
	    } else if(zrDInfo.dataType == ZRDITypeHbridHealth ||
	             zrDInfo.dataType == ZRDITypeNormalData){
	        [self updateDataDate:zrDInfo];
	    } else if (zrDInfo.dataType == ZRDITypeECGHealth) {
	        self.dInfo64Arr = zrDInfo.ddInfos;
	    }
	}
	```

- **同步数据**

	```OC
	//同步实时数据
	[[BLEShareInstance shareInstance].bleSolstice startSpecialData:SD_TYPE_DATA_SUMMARY];

	//同步指定类型历史的数据
    SD_TYPE type = SD_TYPE_ECG;
   [[BLEShareInstance shareInstance].bleSolstice startSpecialData:type withDate:dInfo.date startSeq:dInfo.seqStart endSeq:dInfo.seqEnd];
	
	//回调函数
	- (void)updateNormalHealthData:(ZRHealthData *)zrhData {
	    HealthDataInfo hdInfo = zrhData.hdInfo;
	    switch (hdInfo.hdType) {
	        case HDTypeSummary:
	        {
	            ZRSummaryData *data = (ZRSummaryData *)zrhData;
	            NSLog(@"Summary data :%@",data);
	        }
	            break;
	        case HDTypeHealthMinute:
	        {
	        }
	            break;
	        case HDTypeECG:
	        {
	            
	        }
	            break;
	        default:
	            break;
	    }
	}
	```
    
    - **同步实时Sensor数据**

     ```OC
     //开始同步实时数据 PS：需要什么数据，数组就加什么type
     [[BLEShareInstance shareInstance].bleSolstice startReadRealTimeDataWithTypes:@[@(RealTime_ECG), @(RealTime_PPG)]];
     
     //停止同步实时数据 PS：同步数据时传什么types，停止的时候也要传什么types
     [[BLEShareInstance shareInstance].bleSolstice stopReadRealTimeDataWithTypes:@[@(RealTime_ECG), @(RealTime_PPG)]];


     //回调函数 
     - (void)responseOfRealTimeSensorData:(ZRSensorDataModel *)sData {
         switch (sData.sType) {
             case RealTime_ECG:
             {
                 
             }
                 break;
             case RealTime_PPG:
             {
             
             }
                 break;
             case RealTime_MAG:
             {
                 
             }
                 break;
            case RealTime_GYRO:
            {
                
            }
                break;
            
             default:
                 break;
         }
     }
     ```
     

## **AGPS升级**
* 仅仅支持GPS功能的设备支持AGPS升级,其他设备不支持.不同平台的设备方式不同，这里用于ProtoBuf协议的文件升级

	```OC
	//函数声明
	/****
	 fuF.fd = (FUType)[dict[@"fd"] integerValue];
	 fuF.fileName = dict[@"fileName"];
	 fuF.fileSize = (uint32_t)[dict[@"fileSize"] integerValue];
	 fuF.fileCrc32 = (uint32_t)[dict[@"fileCrc32"] integerValue];
	 fuF.fileOffset = (uint32_t)[dict[@"fileOffset"] integerValue];
	 fuF.crc32AtOffset = (uint32_t)[dict[@"crc32AtOffset"] integerValue];
	 */
	- (void)pbFileUpdateInit:(NSDictionary *)dict;
	
	/****
	 dataR.fd = (FUType)[dataDict[@"fd"] integerValue];
	 dataR.fileOffset = (uint32_t)[dataDict[@"fileOffset"] integerValue];
	 dataR.crc32AtOffset = (uint32_t)[dataDict[@"crc32AtOffset"] integerValue];
	 dataR.buf = dataDict[@"buf"];
	 */
	- (void)pbFileUpdateData:(NSDictionary *)dict;
	/**! 0-GPS, 1-FONT*/
	- (void)pbFileUpdateExit:(NSInteger)fd;

	//函数回调
	#pragma mark- PB_FileUpdate
	- (void)pbFileUpdateDesc:(NSDictionary *)fileDesc;
	/**!
	 type : 0-GPS, 1-FONT
	 status : 0-isOK, 1-Error ,2-Error
	 error : nil mean successful
	 */
	- (void)pbFileUpdateInit:(NSInteger)type andStatus:(NSInteger)status andError:(NSError *)error;
	
	/**!
	 FUDataResponse_Status_Ok = 0,
	 FUDataResponse_Status_ErrorParams = 1,
	 FUDataResponse_Status_ErrorOffsetMismatch = 2,
	 FUDataResponse_Status_ErrorCrc32Mismatch = 3,
	 FUDataResponse_Status_ErrorInner = 4,
	 */
	- (void)pbFileUpdateData:(NSInteger)type andStatus:(NSInteger)status andFileOfSet:(NSInteger)fileOfSet andCrc32AtFileOfSet:(NSInteger)crc32 andError:(NSError *)error;
	
	- (void)pbFileUpdateExitStatus:(NSInteger)status;	
	```

## 固件升级
  - 本协议固件升级采用的是**Nordic DFU**方案，参考示例代码**DFU**模块。更多关于固件升级的详细内容可以查看[DFU Assistant](https://github.com/iwown/DFUAssistant).


## 工具类方法
 - ecg滤波
 ```OC
 /**
  * ecg滤波
  * @param ecgArray ECG原始数据
  * @return 滤波之后的结果
 */
 + (NSArray *)filterEcgData:(NSArray *)ecgArray;
 
 ```
