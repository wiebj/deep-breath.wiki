## Measurement
Measurement specifies air quality measurement results provided by users. It includes the id, timestamp, source, contributed user, indoor location, measurement results. 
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

## User
User specifies users in Deep Breading system who provide and/or consume air quality measurement results. 
```
{
    "id": "dp001",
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