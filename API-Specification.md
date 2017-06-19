## GetBuilding
### Get building id given shop info
### Method: ``` Get ```
### Request body: 
```
{
  "location" : "116.336152,40.029801", 
  "address" : "清河中街68号华润五彩城2期6层L655(近橡树湾、力度家园)", 
  "pname" : "北京市", 
  "adname" : "海淀区",
  "name" : "眉州东坡酒楼(华润五彩城)",
}
```
### Response Body (a building matched): 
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
### Response Body(no building matched): 
```
{
  "buildingid" : "000000", 
}
```