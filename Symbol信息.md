> 接口地址：https://www.bitforex.com/api/v1/market/symbols  

> 请求格式：GET

> 请求频率：1次/10s/IP

> 参数  无

> 示例
```
# request
GET https://www.bitforex.com/api/v1/market/symbols
# Response
{
    "success": true,
    "data": [
        {
            "symbol": "coin-cnyt-lvt",
            "pricePrecision": 4,
            "amountPrecision": 4,
            "minOrderAmount":100     
        },
        {
            "symbol": "coin-usdt-btc",
            "pricePrecision": 2,
            "amountPrecision": 4,
            "minOrderAmount":0.002   
        }
    ]
}
```
> 返回值说明  

| 参数名 | 类型 | 描述 |
  | --- | --- |--- |
  | symbol | String | 交易对类型 |
  | pricePrecision | int | 价格精度（小数点后几位） |
  | amountPrecision | int | 数量精度（小数点后几位） |
  | minOrderAmount | double | 最小下单量 |