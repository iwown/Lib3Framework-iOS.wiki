### Declare
This page details the SDK's output data format and can help you build your app better.

### Data Store date

As we said before, your bracelet may have been stored for several days, and you want to get the details of that data, not just the one shown on the dial.
The synchronization method used by the MidAutumn SDK is this:

- 1. Get data information
- 2. Select specific information as the parameter to synchronize data

The content of this chapter is about the first step, how to get information about the data.

First let us know a model object: **ZRDataInfo**. The model has two properties, *ddInfos* and *dataType*. More detail for *dataType* see as enum **ZRDIType**.

```
typedef enum {
    ZRDITypeNormalData = 0x00, //Normal data in Colorful Screen Band.
    ZRDITypeHbridHealth = 0x28, //0x28,0x29,0x51,0x53. Hbrid data for classical band.
    ZRDITypeNormalHealth = 0x61, //Normal health data for Watch
    ZRDITypeGNSSData = 0x62, // GNSS data in Watch
    ZRDITypeECGHealth = 0x64,// ECG data in Watch
    ZRDITypeEarPhoneData = 0x68
} ZRDIType;
``` 

The *ddInfos* is a NSArray contain **DDInfo** that expresses the serial number  and date information of data.

```
@interface DDInfo : NSObject

+ (instancetype)objectFrom:(DateDataInfo)ddInfo;
@property (nonatomic ,strong) NSDate *date;
@property (nonatomic ,assign) NSInteger seqStart;
@property (nonatomic ,assign) NSInteger seqEnd;

@end
```
Synchronous data info is obtained by the following method:
`- (void)updateNormalHealthDataInfo:(ZRDataInfo *)zrDInfo;`

### Black&White Bracelet Data

The bracelet build with Iwown Classic BLE Protocol. Samely as SDK 4.9.2. These bracelets have 3 or 4 types of data. Summary, Sports, Sleep and HeartRate. In MidAutumn, these data are inherited from the same data base class, **ZRHealthData**.

Synchronous data is obtained by the following method:
`- (void)updateNormalHealthData:(ZRHealthData *)zrhData;`

```
@interface ZRHealthData : NSObject

@property (nonatomic ,assign)HealthDataInfo hdInfo;
@property (strong ,nonatomic)NSDate *recordDate;
@property (class, copy ,nonatomic)NSString *dataFrom;
@property (nonatomic ,assign) int seq;

@property (nonatomic, strong)id data;

+ (id)objectFromDict:(NSDictionary *)dict;
@end
```

* Summary

Summary Data indicates the summary data of the current day. In the classic protocol, only steps, calorie and distance are valid, and other properties are for other protocols.

```
@interface ZRSummaryData : ZRHealthData
/**! Unit is meter*/
@property (nonatomic ,assign) float distance;
/**! Calorie , unit is kcal*/
@property (nonatomic ,assign) float calorie;
@property (nonatomic ,assign) int steps;

/**
 The training time for the day, Nil indicates that the current device does not have a training duration data for statistics. Please use updateNormalHealthData: to obtain the required data. different from 0
 */
@property (nonatomic ,strong) NSNumber *exerciseMinutes;

/**
 Like exerciseMinutes, which means sleep time, Nil indicates that the current device does not have a statistical value for the duration of sleep data, use updateNormalHealthData: to obtain the required data
 */
@property (nonatomic ,strong) NSNumber *sleepMinutes;

/**
 The value of the last detection of heart rate, Nil indicates that the current device does not have a recent average heart rate data, use updateNormalHealthData: to obtain the required data
 */
@property (nonatomic ,strong) NSNumber *heartRate;

@end
```

* Sports

The time-sharing motion information represented by Sports Data, which records the state of motion during a period of time, and the motion attributes during this period.

```
@interface ZRSportData : ZRHealthData
/**! Numbers of counting sports, like SD_SPORT_TYPE_ROPE_SKIPPING*/
@property (nonatomic ,assign) int countNumbers;
/**! Sport activity ,unit is minutes*/
@property (nonatomic ,assign) int activity;
/**! Calorie , unit is kcal*/
@property (nonatomic ,assign) float calorie;
@property (nonatomic ,assign) int steps;
/**! Unit is meter*/
@property (nonatomic ,assign) float distance;
@property (nonatomic ,strong) NSDate *start_time;
@property (nonatomic ,strong) NSDate *end_time;
@property (nonatomic ,assign) sd_sportType sportType;
/**! Mean heart rate per minute in segmented movement<##>*/
@property (nonatomic ,strong) NSArray *heartBeats;

/**
 maxSpm,avgSpm: 0 means not support
 maxHeart,avgHeart: 0 means do not got
 */
@property (nonatomic ,assign) int maxSpm;
@property (nonatomic ,assign) int avgSpm;
@property (nonatomic ,assign) int maxHeart;
@property (nonatomic ,assign) int avgHeart;

@end
```

* Sleep

The sleep data belongs to a contiguous group, and the elements in the group are the objects of ZRSleepData.

```
@interface ZRSleepData : ZRHealthData
@property (nonatomic ,assign) SleepType sleep_type;
/**! The same state duration ,unit is minutes*/
@property (nonatomic ,assign) int activity;

/**
 Here for the introduction of the concept of sleep data, each group of data contains such content, the first data sleepType 1, followed by a fixed effective sleep data (sleepType == 3 | sleepType == 4), and finally A data sleepType is 2 (that means the end of the normal, this sleep data is valid) or 5 (that this is a place data, for example, put the bracelet on the table, may produce such data, the algorithm that this is not valid Sleep data, which is disturbing information), some bracelet will produce sleepType == 6 data that awake, you can also use the interval between the two groups that awake
 sleep_enter : The start of the group is one minute, the date and start_time are the same
 sleep_exit : Similar to sleep_enter.
 mode : 2 or 5.
 */
@property (nonatomic ,assign) int sleep_enter;
@property (nonatomic ,assign) int sleep_exit;
@property (nonatomic ,assign) int mode;

@property (nonatomic ,strong) NSDate *start_time;
@property (nonatomic ,strong) NSDate *end_time;
@end
```


* HeartRate

Time-sharing heart rate is very simple, each value represents the average heart rate of a minute.

```
@interface ZRHRateHoursData : ZRHealthData

/**
 Hour in one day ,ranger is 0-23. When it is 8, the value of detaildata belongs to 8: 00-9: 00
 */
@property (nonatomic ,assign) int hours;

/**
 The 60 values in the array represent the average heart rate per minute.
 */
@property (strong ,nonatomic)NSArray *detailData;

@end
```

### Colorful Band Data
The bracelet build with ZhiGe BLE Protocol. These bracelets have 5 types of data. Summary, Step, Sports, Sleep and HeartRate. In MidAutumn, these data are inherited from the same data base class, **ZRHealthData**.

Synchronous data is obtained by the following method:
`- (void)updateNormalHealthData:(ZRHealthData *)zrhData;`

```
@interface ZRHealthData : NSObject

@property (nonatomic ,assign)HealthDataInfo hdInfo;
@property (strong ,nonatomic)NSDate *recordDate;
@property (class, copy ,nonatomic)NSString *dataFrom;
@property (nonatomic ,assign) int seq;

@property (nonatomic, strong)id data;

+ (id)objectFromDict:(NSDictionary *)dict;
@end
```

* Summary

Summary Data indicates the summary data of the current day. In the ZhiGe protocol, steps, calorie distance,  exerciseMinutes, sleepMinutes and heartRate are valid.

```
@interface ZRSummaryData : ZRHealthData
/**! Unit is meter*/
@property (nonatomic ,assign) float distance;
/**! Calorie , unit is kcal*/
@property (nonatomic ,assign) float calorie;
@property (nonatomic ,assign) int steps;

/**
The training time for the day, Nil indicates that the current device does not have a training duration data for statistics. Please use updateNormalHealthData: to obtain the required data. different from 0
*/
@property (nonatomic ,strong) NSNumber *exerciseMinutes;

/**
Like exerciseMinutes, which means sleep time, Nil indicates that the current device does not have a statistical value for the duration of sleep data, use updateNormalHealthData: to obtain the required data
*/
@property (nonatomic ,strong) NSNumber *sleepMinutes;

/**
The value of the last detection of heart rate, Nil indicates that the current device does not have a recent average heart rate data, use updateNormalHealthData: to obtain the required data
*/
@property (nonatomic ,strong) NSNumber *heartRate;

@end
```

* Steps

The stepArr array has 1440 elements, each value represents the steps of a minute.

```
@interface ZRStepData : ZRHealthData

@property (nonatomic ,strong)NSArray *stepArr;
@end
```

* Sports

The time-sharing motion information represented by Sports Data, which records the state of motion during a period of time, and the motion attributes during this period.

```
@interface ZRSportData : ZRHealthData
/**! Numbers of counting sports, like SD_SPORT_TYPE_ROPE_SKIPPING*/
@property (nonatomic ,assign) int countNumbers;
/**! Sport activity ,unit is minutes*/
@property (nonatomic ,assign) int activity;
/**! Calorie , unit is kcal*/
@property (nonatomic ,assign) float calorie;
@property (nonatomic ,assign) int steps;
/**! Unit is meter*/
@property (nonatomic ,assign) float distance;
@property (nonatomic ,strong) NSDate *start_time;
@property (nonatomic ,strong) NSDate *end_time;
@property (nonatomic ,assign) sd_sportType sportType;
/**! Mean heart rate per minute in segmented movement*/
@property (nonatomic ,strong) NSArray *heartBeats;

/**
maxSpm,avgSpm: 0 means not support
maxHeart,avgHeart: 0 means do not got
*/
@property (nonatomic ,assign) int maxSpm;
@property (nonatomic ,assign) int avgSpm;
@property (nonatomic ,assign) int maxHeart;
@property (nonatomic ,assign) int avgHeart;

@end
```

* Sleep

The sleep data belongs to a contiguous group, and the elements in the group are the objects of ZRSleepData.

```
@interface ZRSleepData : ZRHealthData
@property (nonatomic ,assign) SleepType sleep_type;
/**! The same state duration ,unit is minutes*/
@property (nonatomic ,assign) int activity;

/**
Here for the introduction of the concept of sleep data, each group of data contains such content, the first data sleepType 1, followed by a fixed effective sleep data (sleepType == 3 | sleepType == 4), and finally A data sleepType is 2 (that means the end of the normal, this sleep data is valid) or 5 (that this is a place data, for example, put the bracelet on the table, may produce such data, the algorithm that this is not valid Sleep data, which is disturbing information), some bracelet will produce sleepType == 6 data that awake, you can also use the interval between the two groups that awake
sleep_enter : The start of the group is one minute, the date and start_time are the same
sleep_exit : Similar to sleep_enter.
mode : 2 or 5.
*/
@property (nonatomic ,assign) int sleep_enter;
@property (nonatomic ,assign) int sleep_exit;
@property (nonatomic ,assign) int mode;

@property (nonatomic ,strong) NSDate *start_time;
@property (nonatomic ,strong) NSDate *end_time;
@end
```

* HeartRate

Time-sharing heart rate is very simple, each value represents the average heart rate of a minute.

```
@interface ZRHRateHoursData : ZRHealthData

/**
Hour in one day ,ranger is 0-23. When it is 8, the value of detaildata belongs to 8: 00-9: 00
*/
@property (nonatomic ,assign) int hours;

/**
The 60 values in the array represent the average heart rate per minute.
*/
@property (strong ,nonatomic)NSArray *detailData;

@end
```



### Data For Watch
The bracelet build with Iwown MTK BLE Protocol. These bracelets have 5 types of data. 61Data, 62Data, 63Data, ECGData and 68Data. In MidAutumn, these Data Info are **ZRDataInfo**,  and these detail data are inherited from the same data base class, **ZRHealthData**.

Data information is obtained by the following method:
`- (void)updateNormalHealthDataInfo:(ZRDataInfo *)zrDInfo;`

```
@interface ZRDataInfo : NSObject

@property (nonatomic ,strong) NSArray <DDInfo *> *ddInfos;
@property (nonatomic ,assign) NSUInteger dataType;

+ (instancetype)zrDataInfoFromDateStoreInfo:(DateStoreInfo)dsInfo;
+ (instancetype)zrDataInfoFromTDateStoreInfo:(TDateStoreInfo)tdsInfo;
+ (instancetype)zrDataInfoFromZRHealthData:(NSDictionary *)dataDict;

- (NSArray <NSDate *>*)getDateArray;

@end
```


Synchronous data is obtained by the following method:
`- (void)updateNormalHealthData:(ZRHealthData *)zrhData;`

```
@interface ZRHealthData : NSObject

@property (nonatomic ,assign)HealthDataInfo hdInfo;
@property (strong ,nonatomic)NSDate *recordDate;
@property (class, copy ,nonatomic)NSString *dataFrom;
@property (nonatomic ,assign) int seq;

@property (nonatomic, strong)id data;

+ (id)objectFromDict:(NSDictionary *)dict;
@end
```

* Summary

Summary Data indicates the summary data of the current day. In the classic protocol, steps, calorie, distance and data are valid, and other properties are for other protocols.

```
@interface ZRSummaryData : ZRHealthData
/**! Unit is meter*/
@property (nonatomic ,assign) float distance;
/**! Calorie , unit is kcal*/
@property (nonatomic ,assign) float calorie;
@property (nonatomic ,assign) int steps;

/**
The training time for the day, Nil indicates that the current device does not have a training duration data for statistics. Please use updateNormalHealthData: to obtain the required data. different from 0
*/
@property (nonatomic ,strong) NSNumber *exerciseMinutes;

/**
Like exerciseMinutes, which means sleep time, Nil indicates that the current device does not have a statistical value for the duration of sleep data, use updateNormalHealthData: to obtain the required data
*/
@property (nonatomic ,strong) NSNumber *sleepMinutes;

/**
The value of the last detection of heart rate, Nil indicates that the current device does not have a recent average heart rate data, use updateNormalHealthData: to obtain the required data
*/
@property (nonatomic ,strong) NSNumber *heartRate;

@end
```



### Data For Earphone

### Sync Progress

`- (void)updateDataProgress:(NSInteger)progress;`

### Time Out

`- (void)responseOfGetDataTimeOutWithDataType:(NSInteger)type;`
