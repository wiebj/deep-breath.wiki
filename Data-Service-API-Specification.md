# GetBuilding: Get building id given shop info
### ``` /getBuilding?jsonString={} ```
### Method: ``` Get ```
### Request body: 
```
{
  "location" : "116.336152,40.029801", 
  "address" : "清河中街68号华润五彩城2期6层L655(近橡树湾、力度家园)", //mandatory
  "pname" : "北京市", //mandatory
  "cityname" : "北京市", //mandatory
  "adname" : "海淀区", //mandatory
  "name" : "眉州东坡酒楼(华润五彩城)"
}
```
### Response Body 
for a building matched: 
```
{
  "location" : "116.336152,40.029801", 
  "buildingid" : "bld001", 
  "address" : "清河中街68号", 
  "pname" : "北京市", 
  "cityname" : "北京市", //mandatory
  "adname" : "海淀区",
  "name" : "华润五彩城"
}
```
for no building matched: 
```
{
  "buildingid" : "000000"
}
```

API Deployment: 
``` 
http://9.186.91.114:8080/deep-breathing-ds/getBuilding?jsonString={   "location" : "116.336152,40.029801",    "address" : "清河中街68号华润五彩城2期6层L655(近橡树湾、力度家园)",    "pname" : "北京市",  "cityname" : "北京市",     "adname" : "海淀区",   "name" : "眉州东坡酒楼(华润五彩城)" }
```
Response Example:
```
{"location":"40.030202,116.334441","buildingId":"bld000001","address":"清河中街68号","pname":"北京市","cityname" : "北京市","adname":"海淀区","name":"华润·五彩城"}
```

# Get Averaged Measurements given filtered conditions (by adname, by building, by building&floor, by shopid)
### ``` /deep_breathing/Measurement/_search?jsonString={} ```
### Method: ``` POST```
### Request body: 
```
{
    "query": {
        "bool": {
            "must": [
                {
                    "match": {
                        "cityname": "北京市"
                    }
                },
                {
                    "match": {
                        "pname": "北京市"
                    }
                },
                {
                    "match": {
                        "adname": "海淀区"
                    }
                },
                {
                    "range": {
                        "timestamp": {
                            "gte": "now-30d",
                            "lte": "now"
                        }
                    }
                }
            ]
        }
    },
    "aggs": {
        "pm25_avg": {
            "avg": {
                "field": "pm25"
            }
        },
        "pm10_avg": {
            "avg": {
                "field": "pm10"
            }
        },
        "temp_avg": {
            "avg": {
                "field": "temp"
            }
        },
        "floor_avg": {
            "avg": {
                "field": "floor"
            }
        },
        "pa_avg": {
            "avg": {
                "field": "pa"
            }
        },
        "rh_avg": {
            "avg": {
                "field": "rh"
            }
        }
    }
}
```
### Response Body 

```
{

    "took": 6,
    "timed_out": false,
    "_shards": {
        "total": 5,
        "successful": 5,
        "failed": 0
    },
    "hits": {
        "total": 8,
        "max_score": 2.983148,
        "hits": [
            {
                "_index": "deep_breathing",
                "_type": "Measurement",
                "_id": "594cb20aa59c53b8fb7f2ddb",
                "_score": 2.983148,
                "_source": {
                    "type": "餐饮服务;中餐厅;浙江菜",
                    "temp": 16,
                    "pm10": 80,
                    "floor": 5,
                    "timestamp": "2017-06-23T06:15:38.651000",
                    "cityname": "北京市",
                    "shopId": "B000AA1UZV",
                    "userId": "u909804",
                    "pa": 0.09,
                    "pname": "北京市",
                    "location": "40.030091,116.335255",
                    "img_path": "",
                    "address": "清河中街68号华润·五彩城东区F5层L562",
                    "adname": "海淀区",
                    "_class": "com.ibm.domain.Measurement",
                    "rh": 40,
                    "buildingId": "B000A8UU5X",
                    "pm25": 10,
                    "name": "外婆家(五彩城店)"
                }
            }
            ,
            {
                "_index": "deep_breathing",
                "_type": "Measurement",
                "_id": "595c7f2ee4b0507e9c3d0a81",
                "_score": 2.983148,
                "_source": {
                    "type": "餐饮服务;快餐厅;肯德基",
                    "temp": 24,
                    "pm10": 12,
                    "floor": 1,
                    "timestamp": "2017-07-05T05:54:54.979000",
                    "cityname": "北京市",
                    "shopId": "B0FFGYN56S",
                    "userId": "u65169",
                    "pa": 0.983,
                    "pname": "北京市",
                    "location": "40.030434,116.332335",
                    "img_path": "",
                    "address": "清河中街68号华润·五彩城西区F1层L104",
                    "adname": "海淀区",
                    "_class": "com.ibm.domain.Measurement",
                    "rh": 32,
                    "buildingId": "B000A8UU5X",
                    "pm25": 135,
                    "name": "肯德基(华润·五彩城西区)"
                }
            }
            ,
            {
                "_index": "deep_breathing",
                "_type": "Measurement",
                "_id": "5950beebe4b054788b4017fa",
                "_score": 2.6806302,
                "_source": {
                    "name": "ochirly(华润·五彩城东区)",
                    "floor": 3,
                    "timestamp": "2017-06-26T07:59:39.457000",
                    "cityname": "北京市",
                    "shopId": "B0FFHXS84D",
                    "img_path": "",
                    "pname": "北京市",
                    "location": "40.030183,116.334294",
                    "address": "清河中街68号华润·五彩城东区F3层L365",
                    "adname": "海淀区",
                    "_class": "com.ibm.domain.Measurement",
                    "type": "购物服务;服装鞋帽皮具店;品牌服装店",
                    "buildingId": "B000A8UU5X",
                    "pm25": 44,
                    "userId": "u909804"
                }
            }
            ,
            {
                "_index": "deep_breathing",
                "_type": "Measurement",
                "_id": "594cb29ca59c53b8fb7f2ddc",
                "_score": 2.6806302,
                "_source": {
                    "type": "餐饮服务;中餐厅;浙江菜",
                    "temp": 13,
                    "pm10": 40,
                    "floor": 5,
                    "timestamp": "2017-06-23T06:18:04.223000",
                    "cityname": "北京市",
                    "shopId": "A000XXAQSD",
                    "userId": "u909804",
                    "pa": 0.09,
                    "pname": "北京市",
                    "location": "40.030091,116.335255",
                    "img_path": "",
                    "address": "清河中街68号华润·五彩城东区F5层L562",
                    "adname": "海淀区",
                    "_class": "com.ibm.domain.Measurement",
                    "rh": 20,
                    "buildingId": "B000A8UU5X",
                    "pm25": 50,
                    "name": "外婆家(五彩城店)"
                }
            }
            ,
            {
                "_index": "deep_breathing",
                "_type": "Measurement",
                "_id": "594cb1e9a59c53b8fb7f2dda",
                "_score": 2.6497598,
                "_source": {
                    "type": "餐饮服务;中餐厅;浙江菜",
                    "temp": 26,
                    "pm10": 50,
                    "floor": 5,
                    "timestamp": "2017-06-23T06:15:05.715000",
                    "cityname": "北京市",
                    "shopId": "B000AA1UZV",
                    "userId": "u909804",
                    "pa": 0.03,
                    "pname": "北京市",
                    "location": "40.030091,116.335255",
                    "img_path": "",
                    "address": "清河中街68号华润·五彩城东区F5层L562",
                    "adname": "海淀区",
                    "_class": "com.ibm.domain.Measurement",
                    "rh": 50,
                    "buildingId": "B000A8UU5X",
                    "pm25": 50,
                    "name": "外婆家(五彩城店)"
                }
            }
            ,
            {
                "_index": "deep_breathing",
                "_type": "Measurement",
                "_id": "5950b9c4e4b054788b4017f8",
                "_score": 2.209681,
                "_source": {
                    "type": "购物服务;家居建材市场;家具城",
                    "temp": 22,
                    "pm10": 13,
                    "floor": 5,
                    "timestamp": "2017-06-26T07:37:40.426000",
                    "cityname": "北京市",
                    "shopId": "B0FFG2WGSL",
                    "userId": "u909804",
                    "pa": 0.02,
                    "pname": "北京市",
                    "location": "40.030145,116.335121",
                    "img_path": "",
                    "address": "清河中街68号华润五彩城东区5层",
                    "adname": "海淀区",
                    "_class": "com.ibm.domain.Measurement",
                    "rh": 50,
                    "buildingId": "B000A8UU5X",
                    "pm25": 50,
                    "name": "一花一叶(五彩城店)"
                }
            }
            ,
            {
                "_index": "deep_breathing",
                "_type": "Measurement",
                "_id": "5950be6ce4b054788b4017f9",
                "_score": 2.209681,
                "_source": {
                    "type": "餐饮服务;中餐厅;四川菜(川菜)",
                    "temp": 30,
                    "pm10": 38,
                    "floor": 5,
                    "timestamp": "2017-06-26T07:57:32.488000",
                    "cityname": "北京市",
                    "shopId": "B000A9JIRR",
                    "userId": "u909804",
                    "pa": 0.02,
                    "pname": "北京市",
                    "location": "40.029801,116.336152",
                    "img_path": "",
                    "address": "清河中街68号华润五彩城2期6层L655(近橡树湾、力度家园)",
                    "adname": "海淀区",
                    "_class": "com.ibm.domain.Measurement",
                    "rh": 40,
                    "buildingId": "B000A8UU5X",
                    "pm25": 66,
                    "name": "眉州东坡酒楼(华润五彩城)"
                }
            }
            ,
            {
                "_index": "deep_breathing",
                "_type": "Measurement",
                "_id": "595c7f34e4b0507e9c3d0a82",
                "_score": 2.209681,
                "_source": {
                    "type": "餐饮服务;快餐厅;肯德基",
                    "temp": 24,
                    "pm10": 12,
                    "floor": 1,
                    "timestamp": "2017-07-05T05:55:00.513000",
                    "cityname": "北京市",
                    "shopId": "B0FFGYN56S",
                    "userId": "u65169",
                    "pa": 0.98,
                    "pname": "北京市",
                    "location": "40.030434,116.332335",
                    "img_path": "",
                    "address": "清河中街68号华润·五彩城西区F1层L104",
                    "adname": "海淀区",
                    "_class": "com.ibm.domain.Measurement",
                    "rh": 32,
                    "buildingId": "B000A8UU5X",
                    "pm25": 135,
                    "name": "肯德基(华润·五彩城西区)"
                }
            }
        ]
    },
    "aggregations": {
        "temp_avg": {
            "value": 22.142857142857142
        },
        "pm10_avg": {
            "value": 35
        },
        "pa_avg": {
            "value": 0.31614285787301405
        },
        "pm25_avg": {
            "value": 67.5
        },
        "rh_avg": {
            "value": 37.714285714285715
        },
        "floor_avg": {
            "value": 3.75
        }
    }

}
```

API Deployment: 
``` 
http://9.186.91.114:9200/deep_breathing/Measurement/_search
```