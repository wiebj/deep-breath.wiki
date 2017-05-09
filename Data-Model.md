## Measurement
Measurement specifies air quality measurement results provided by users. It includes the id, timestamp, source, contributed user, indoor location, measurement results. 
```
{
    "id": "b7fad9e0-2bb5-11e7-93ae-92361f002671",
    "timestamp": "1493292468",
    "img_path": "img001.jpg",
    "userId": "dp001",
    "location": {
        "lan": 50.3,
        "lng": 30,
        "indoor": {
            "lan": 50.3,
            "lng": 30
        },
        "buildingid": "0010",
        "floor": 2,
        "shopid": "0023343",
        "typecode": "01",
        "amap_type": "1",
        "name_cn": "kfc"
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

## User
User specifies users in Deep Breading system who provide and/or consume air quality measurement results. 
```
{
    "id": "dp001",
    "name": "WIE",
    "type": "individual",
    "register-time": "1493292468",
    "last-login-time": "1493292468",
    "credit": 100,
    "contribution": 10,
    "we-chat-id": "WIE-BJ"
}
```