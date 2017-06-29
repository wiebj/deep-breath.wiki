## Measurement
Measurement specifies air quality measurement results provided by users. It includes the id, timestamp, source, contributed user, indoor location, measurement results. 
**Minimum Data Design**
```
{
  "_id" : ObjectId("591e978be49b6f1030f85bd9"), 
  "timestamp" : "Mon May 08 03:47:00 EDT 2017",
  "shopId" : "B000A9JIRR",
  "location" : "116.336152,40.029801", 
  "buildingId" : "bld001", 
  "floor" : 2,
  "address" : "清河中街68号华润五彩城2期6层L655(近橡树湾、力度家园)", 
  "cityname" : "北京市"，     //城市名称
  "pname" : "北京市",         //省名称
  "adname" : "海淀区",
  "name" : "眉州东坡酒楼(华润五彩城)",
  "type" : "餐饮服务;中餐厅;四川菜(川菜)", //optional
  "userId" : "WIE0", 
  "img_path" : "/var/www/img/Chrysanthemum6755be7994005b8c.jpg" //optional
  "pa" : 0.03,
  "pm25" : 30,
  "pm10" : 30,
  "rh" : 50,
  "temp" : 26,
} 
```   
**Current data in Mongo DB**
```
{
  "_id" : ObjectId("591e978be49b6f1030f85bd9"),
  "address" : "清河中街68号华润五彩城2期6层L655(近橡树湾、力度家园)",
  "distance" : "281",
  "biz_ext" : [],
  "pname" : "北京市",
  "importance" : [],
  "biz_type" : "diner",
  "cityname" : "北京市",
  "type" : "餐饮服务;中餐厅;四川菜(川菜)",
  "userId" : "WIE0",
  "measurement" : [{
      "unit" : "cm",
      "metrics" : "pm25",
      "value" : 64
    }],
  "typecode" : "050102",
  "shopinfo" : "0",
  "poiweight" : [],
  "adname" : "海淀区",
  "name" : "眉州东坡酒楼(华润五彩城)",
  "floor" : 2,
  "img_path" : "/var/www/img/Chrysanthemum6755be7994005b8c.jpg"
  "location" : {
    "lng" : 116.336152,
    "lat" : 40.029801
  },
  "tel" : "010-82810962;4008527527",
  "shopid" : [],
  "id" : "B000A9JIRR",
  "timestamp" : "Mon May 08 03:47:00 EDT 2017"
} 
```
**Original Design**
```
{
    "id": "b7fad9e0-2bb5-11e7-93ae-92361f002671",
    "timestamp": "1495158657",
    "userId": "dp001",
    "location": {
        "lan": 116.335305,
        "lng": 40.030085,
        "indoor": {
            "lan": 116.335305,
            "lng": 40.030085
        },
        "shopid": "B000AA1UZV",
        "typecode": "050106",
        "address": "清河中街68号华润·五彩城东区F5层L562",
        "name_cn": "外婆家(五彩城店)"
    },
    "measurement": [
        {
            "metrics": "pm25",
            "value": 10,
            "unit": "cm"
        },
        {
            "metrics": "pm10",
            "value": 0.1,
            "unit": "ug/m3"
        },
        {
            "metrics": "pa",
            "value": 10,
            "unit": "mg/m3"
        },
        {
            "metrics": "temp",
            "value": 23,
            "unit": "C"
        },
        {
            "metrics": "rh",
            "value": 23,
            "unit": "%"
        }
    ]
}
```
## Building
Building specifies a list of buildings which contain shops. 

```
{
  "_id" : ObjectId("591e978be49b6f1030f85bd9"), 
  "buildingId" : "bld001",
  "location" : "116.336152,40.029801", 
  "address" : "清河中街68号华润五彩城", 
  "pname" : "北京市", 
  "cityname" : "北京市", 
  "adname" : "海淀区",
  "name" : "华润五彩城",
  "pcode" : "110000",
  "citycode" : "010",
  "adcode" : "110108",
} 
```
## User
User specifies users in Deep Breading system who provide and/or consume air quality measurement results. 
```
{
    "userId": "dp001",
    "name": "WIE",
    "email": "wie_bj@ieee.org",
    "password": "1234546",
    "type": "individual",
    "register-time": "1493292468",
    "last-login-time": "1493292468",
    "credit": 100,
    "contribution": 10,
    "we-chat-id": "WIE-BJ"
}
```