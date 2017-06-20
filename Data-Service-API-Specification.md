## GetBuilding: Get building id given shop info
### ``` /getBuilding?jsonString={} ```
### Method: ``` Get ```
### Request body: 
```
{
  "location" : "116.336152,40.029801", 
  "address" : "清河中街68号华润五彩城2期6层L655(近橡树湾、力度家园)", //mandatory
  "pname" : "北京市", //mandatory
  "adname" : "海淀区", //mondatory
  "name" : "眉州东坡酒楼(华润五彩城)",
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
  "adname" : "海淀区",
  "name" : "华润五彩城"
}
```
for no building matched: 
```
{
  "buildingid" : "000000", 
}
```

API Deployment: 
``` 
http://9.186.91.114:8080/deep-breathing-ds/getBuilding?jsonString={   "location" : "116.336152,40.029801",    "address" : "清河中街68号华润五彩城2期6层L655(近橡树湾、力度家园)",    "pname" : "北京市",    "adname" : "海淀区",   "name" : "眉州东坡酒楼(华润五彩城)", }{   "location" : "116.336152,40.029801",    "address" : "清河中街68号华润五彩城2期6层L655(近橡树湾、力度家园)",    "pname" : "北京市",    "adname" : "海淀区",   "name" : "眉州东坡酒楼(华润五彩城)", }
```
Response Example:
```
{"location":"40.030202,116.334441","buildingId":"bld000001","address":"清河中街68号","pname":"北京市","adname":"海淀区","name":"华润·五彩城"}
```