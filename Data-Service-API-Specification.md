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
### ``` /deep_breathing/Measurement/_search ```
### Method: ``` POST```
### Request body: 
```
{
    "query": {
        "bool": {
            "must": [
                {
                    "match": {
                        "buildingId": "B000A8UU5X"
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
    "size": 0,
    "aggs": {
        "buildingId": {
            "terms": {
                "field": "buildingId"
            },
            "aggs": {
                "floor": {
                    "terms": {
                        "field": "floor"
                    },
                    "aggs": {
                        "shopId": {
                            "terms": {
                                "field": "shopId"
                            },
                            "aggs": {
                                "name": {
                                    "terms": {
                                        "field": "name"
                                    },
                                    "aggs": {
                                        "location": {
                                            "geo_centroid": {
                                                "field": "location"
                                            }
                                        },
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
                            }
                        }
                    }
                }
            }
        }
    }
}
```
### Response Body 

```
{

    "took": 13,
    "timed_out": false,
    "_shards": {
        "total": 5,
        "successful": 5,
        "failed": 0
    },
    "hits": {
        "total": 6,
        "max_score": 0,
        "hits": [ ]
    },
    "aggregations": {
        "buildingId": {
            "doc_count_error_upper_bound": 0,
            "sum_other_doc_count": 0,
            "buckets": [
                {
                    "key": "B000A8UU5X",
                    "doc_count": 6,
                    "floor": {
                        "doc_count_error_upper_bound": 0,
                        "sum_other_doc_count": 0,
                        "buckets": [
                            {
                                "key": 4,
                                "doc_count": 4,
                                "shopId": {
                                    "doc_count_error_upper_bound": 0,
                                    "sum_other_doc_count": 0,
                                    "buckets": [
                                        {
                                            "key": "B000A8X1MM",
                                            "doc_count": 2,
                                            "name": {
                                                "doc_count_error_upper_bound": 0,
                                                "sum_other_doc_count": 0,
                                                "buckets": [
                                                    {
                                                        "key": "便宜坊(五彩城店)",
                                                        "doc_count": 2,
                                                        "temp_avg": {
                                                            "value": 33
                                                        },
                                                        "pm10_avg": {
                                                            "value": 80
                                                        },
                                                        "pa_avg": {
                                                            "value": 0.1818181797862053
                                                        },
                                                        "pm25_avg": {
                                                            "value": 80
                                                        },
                                                        "rh_avg": {
                                                            "value": 80
                                                        },
                                                        "location": {
                                                            "location": {
                                                                "lat": 40.03033499233425,
                                                                "lon": 116.33225994184613
                                                            }
                                                        },
                                                        "floor_avg": {
                                                            "value": 4
                                                        }
                                                    }
                                                ]
                                            }
                                        }
                                        ,
                                        {
                                            "key": "B0FFGYN57J",
                                            "doc_count": 2,
                                            "name": {
                                                "doc_count_error_upper_bound": 0,
                                                "sum_other_doc_count": 0,
                                                "buckets": [
                                                    {
                                                        "key": "jnby by JNBY(华润·五彩城东区)",
                                                        "doc_count": 2,
                                                        "temp_avg": {
                                                            "value": 26
                                                        },
                                                        "pm10_avg": {
                                                            "value": 73
                                                        },
                                                        "pa_avg": {
                                                            "value": 0.1659090891480446
                                                        },
                                                        "pm25_avg": {
                                                            "value": 73
                                                        },
                                                        "rh_avg": {
                                                            "value": 73
                                                        },
                                                        "location": {
                                                            "location": {
                                                                "lat": 40.03043691627681,
                                                                "lon": 116.33480586111546
                                                            }
                                                        },
                                                        "floor_avg": {
                                                            "value": 4
                                                        }
                                                    }
                                                ]
                                            }
                                        }
                                    ]
                                }
                            }
                            ,
                            {
                                "key": 6,
                                "doc_count": 2,
                                "shopId": {
                                    "doc_count_error_upper_bound": 0,
                                    "sum_other_doc_count": 0,
                                    "buckets": [
                                        {
                                            "key": "B000A9JIRR",
                                            "doc_count": 2,
                                            "name": {
                                                "doc_count_error_upper_bound": 0,
                                                "sum_other_doc_count": 0,
                                                "buckets": [
                                                    {
                                                        "key": "眉州东坡酒楼(华润五彩城)",
                                                        "doc_count": 2,
                                                        "temp_avg": {
                                                            "value": 25
                                                        },
                                                        "pm10_avg": {
                                                            "value": 72
                                                        },
                                                        "pa_avg": {
                                                            "value": 0.16363636404275894
                                                        },
                                                        "pm25_avg": {
                                                            "value": 72
                                                        },
                                                        "rh_avg": {
                                                            "value": 72
                                                        },
                                                        "location": {
                                                            "location": {
                                                                "lat": 40.02980098128319,
                                                                "lon": 116.33614998310804
                                                            }
                                                        },
                                                        "floor_avg": {
                                                            "value": 6
                                                        }
                                                    }
                                                ]
                                            }
                                        }
                                    ]
                                }
                            }
                        ]
                    }
                }
            ]
        }
    }

}
```

API Deployment: 
``` 
http://9.186.91.114:9200/deep_breathing/Measurement/_search
```