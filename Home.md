# REST API

Introduction

```
Exchange API is an interface provided by Coinsuper for external developers.
```

------

Update Log

| Version   | modify date | comment               | Author  |
| --------- | ----------- | --------------------- | ------- |
| v1.0.1(R) | 20180626    | Create document       | liyong  |
| v1.0.1(R) | 20180627    | Translated to English | joelchi |

------

## 1. General Information


#### API Request URI Prefix

- API Request URI Prefix: https://api.coinsuper.com
- API Request URI example(Personal Asset Information): https://api.coinsuper.com/api/v1/asset/userAssetInfo

#### API Specifications

- Access using HTTPS.
- All API requests are made as REST POST requests.
- Bodies of POST requests should be formatted as JSON.
- Return values will be formatted in JSON.
- Interfacing with our API requires encryption. This will be described in detail below.
- All POST headers must specify Content-Type=application/json

##### POST Body Format

Sample JSON POST Body:

```
{
    "common":{
        "accesskey" : "1900000109",            // Personal Accesskey
        "sign":"sdfsdfa1231231sdfsdfsd"        // MD5 Encrypted Secret Key
        "timestamp":"1500000000000",        //UTC Time (Milliseconds)
    },
    "data":{
        ......                                //Data Specific to Request
    }
}

```

Sample JSON Response:

```
{
        "code":"1000",    // Status Code
        "msg":"success",    // Message Corresponding With Status Code
        "data":{
                    "timestamp":"1500000000000", //System UTC Time (Milliseconds)
                    "result":{
                                ....
                             }                  //Returned Data Specific to Request
                ..... 
               }    // Return Data
}
```

Parameter Details 

```
1. Parameter Descriptions：
   1.1 Request Parameters：
   Request parameters can be split into the "common" and "data" categories. Every request from 
a user needs the same "common" parameters to be transmitted. These "common" parameters include 
the "accesskey", "sign" and "timestamp". The "data" category will be specific to the type of 
request being made. The "data" field must always be included in the JSON, even if it is left 
empty for that type of request.
   1.2 Response Parameters：
   The response parameters "code" and "msg" will be returned every time. After a successful 
request, "code" should be equal to "1000". If the code is not "1000", refer to the provided 
table to find out what exception has occurred.
2. Quotation Accuracy：
   2.1 For crypto-crypto transactions, the price is accurate to 8 decimal places. quantity is 
accuate to 4 decimal places.
   2.2 For crypto-fiat transactions, the price is accurate to 2 decimal places and the quantity 
is accurate to 4 decimal places.
   2.3 The API servers will always use this degree of accuracy, regardless of decimal places of 
request inputs in the "data" field.
3. Signature :
   All requests must contain a valid signature. The signature generation method is detailed 
below.
4. Timestamp:
   All timestamps recieved or sent must use UTC time, specified down to atomic milliseconds.
5. To see which transaction pair symbols are supported, check the interface under section 3.5

```

Signature Generation

##### Signature Generation Method 

```
Our API requires a signature to be generated, to verify that information has not been tampered 
with or falsified by bad actors.

a. Sort all request parameters along with "accesskey" and "secretkey" according to the ASCII 
code of the parameter key (small to large). Next, express these sorted parameters as a URL key-
value pair collection (key1=value1&key2=value2…). This will be the pre-encryption signature string.

b. Apply MD5 encryption to the string. The final 32 bits will become the sign: XXXXXXXXXX...;
```

#####  Signature Generation Sample 

```
Let us suppose there is a request with these parameters:

Request Parameters：
symbol : BTC/USD
num    : 50

Common Request Parameters:
accesskey : zhangsan
secretkey : zhangsan
timestamp : 1500000000000

i：The sorted pre-encryption signature string then is:
accesskey=zhangsan&num=50&secretkey=zhangsan&symbol=BTC/USD&timestamp=1500000000000

ii：Finally, we encrypt the raw signature string and assign it to signValue. This will be the 
"sign" for the actual request body.

signValue = md5(string);

signValue == acd1761b47fb5d65c1ef9e644adba4fc

Complete Request Body :

{	
  "common":{	
    "accesskey":"zhangsan",
    "sign":"acd1761b47fb5d65c1ef9e644adba4fc",
    "timestamp":"1500000000000"
  },
  "data":{
    "symbol":"BTC/USD",
    "num"   :"50"
  }
}
```

####  Status Code Table 

| Code Number | Code Message                             |
| ----------- | ---------------------------------------- |
| 1000        | success                                  |
| 1001        | asynchronous success                     |
| 2001        | system internal error                    |
| 2002        | interface is unavailability              |
| 2003        | request is too frequently                |
| 2004        | fail to check sign                       |
| 2005        | parameter is invalid                     |
| 2006        | request failure                          |
| 2007        | accesskey has been forbidden             |
| 2008        | user not exist                           |
| 3001        | account balance is not enough            |
| 3002        | orderNo is not exist                     |
| 3003        | price is invalid                         |
| 3004        | symbol is invalid                        |
| 3005        | quantity is invalid                      |
| 3006        | ordertype is invalid                     |
| 3007        | action is invalid                        |
| 3008        | state is invalid                         |
| 3009        | num is invalid                           |
| 3010        | amount is invalid                        |
| 3011        | cancel order failure                     |
| 3012        | create order failure                     |
| 3013        | orderList is invalid                     |
| 3014        | symbol not trading                       |
| 3015        | order amount or quantity less than min setting |
| 3016        | price greater than max setting           |
| 3017        | user account forbidden                   |
| 3018        | order has execute                        |
| 3019        | orderNo num is more than the max setting |
| 3020        | price out of range                       |
| 3021        | order has canceled                       |

------



## 2. API Endpoint Details

### List of API Endpoints

```
1. User Asset Queries

1.1 Personal Asset Information

2. Transactions

2.1 Place a Buy Order

2.2 Place a Sell Order

2.3 Cancel Order

2.4 Return Order List

2.5 Return Order Details

2.6 Pending Order List

3. Quotes

3.1 Detailed Market Quotes (Top 10%)

3.2 Detailed Market Quotes (Top 1-50)

3.3 Real Time Price Quotes

3.4 Real-Time Transaction Quotes

3.5 Supported Currency Pairs List

```

### API Endpoint Definition

#### 1.User Asset Queries

##### 1.1 Personal Asset Information

Description: 

Obtain your own personal asset information.

Endpoint Path:

```
/api/v1/asset/userAssetInfo
```

Endpoint Details:

```
POST
```

Request parameters:

 Only common parameters must be included.

Response Parameters:

| Parameter | Description           |
| --------- | --------------------- |
| userNo    | User's Account Number |
| email     | User Email            |
| timestamp | System Timestamp      |
| result    | Return Results        |
| total     | Total Balance         |
| available | Available Balance     |

Request Sample：  

```
{
    "common":{
        "accesskey" : "1900000109",            // Accesskey
        "timestamp": "1500000000000",            // Timestamp
        "sign":"sdfsdfa1231231sdfsdfsd"        // MD5 Signature
    },
    "data":{

    }
}
```

  Response Sample: 

```
{
    "code":"1000",
    "msg":"success",
    "data":{

            "timestamp":"1500000000000",
            "result":{
                        "userNo":"12345",
                        "email":"demouser@demo.domain",
                        "asset"{
                                "USD":
                                    {
                                        "total":"123",
                                        "available": "12"
                                    },
                                "BTC": 
                                    {
                                        "total":"1234",
                                        "available": "123"
                                    }
                                ...
                             }
                    }
            }
}
```

------

#### 2. Transactions

##### 2.1 Place a Buy Order

 Description: 

Place a buy order.

 Endpoint Path: 

```
/api/v1/order/buy
```

 Endpoint Details: 

```
POST
```

 Request Parameters: 

| Parameter  | Mandatory | Description                              |
| ---------- | --------- | ---------------------------------------- |
| symbol     | Yes       | Transaction Pair Symbol                  |
| priceLimit | Yes       | Price Limit(String type)                 |
| orderType  | Yes       | Order Type MKT- "Market Price"，LMT- "Limit Price" |
| quantity   | Yes       | Buy Quantity(String type)                |
| amount     | Yes       | Amount(String type)                      |

```
Explanation：
1. If order type is LMT, the API will use "priceLimit" and "quantity". "amount" should be 
equal to "0" and will not be used.
2. If order type is MKT, the API will only use "amount". "priceLimit' and "quantity" should 
be "0" and will not be used.
```

 Response Parameters: 

| Parameter | Description     |
| --------- | --------------- |
| timestamp | Timestamp       |
| result    | Results         |
| orderNo   | Order Number ID |

Request Sample：  

```
{
    "common":{
        "accesskey" : "1900000109",            // Accesskey
        "timestamp": "1500000000000",            // Timestamp
        "sign":"sdfsdfa1231231sdfsdfsd"        // MD5 Signature
    },
    "data":{
        "orderType"："LMT",
        "symbol":"ETC/BTC",
        "priceLimit":"12345.67", 
        "amount":"0",
        "quantity":"2.34"
    }
}
```

 Response Sample: 

```
{
    "code":"1000",
    "msg":"success",
    "data":{
            "timestamp":"1500000000000",
            "result":{
                        "orderNo":"2134123412" 
                     }
            }
}
```

------

##### 2.2 Place a Sell Order

 Description: 

Place a sell order.

 Endpoint Path: 

```
/api/v1/order/sell
```

 Endpoint Details: 

```
POST
```

 Request Pararmeters: 

| Parameter  | Mandatory | Description                              |
| ---------- | --------- | ---------------------------------------- |
| symbol     | Yes       | Transaction Pair Symbol                  |
| priceLimit | Yes       | Price Limit(String type)                 |
| orderType  | Yes       | Order Type MKT- "Market Price"，LMT- "Limit Price" |
| quantity   | Yes       | Buy Quantity(String type)                |
| amount     | Yes       | Amount(String type)                      |

```
Explanation：
1. For sell orders, "amount" should be equal to "0".
```

 Response Pararmeters: 

| Parameter | Description     |
| --------- | --------------- |
| timestamp | Timestamp       |
| result    | Results         |
| orderNo   | Order Number ID |

Request Sample：  

```
{
    "common":{
        "accesskey" : "1900000109",            // Accesskey
        "timestamp": "1500000000000",            // Timestamp
        "sign":"sdfsdfa1231231sdfsdfsd"        // MD5 Signature
    },
    "data":{
        "orderType"："LMT",
        "symbol":"ETC/BTC",
        "priceLimit":"12345.67", 
        "amount":"0",
        "quantity":"2.34"
    }
}
```

 Response Sample: 

```
{
    "code":"1000",
    "msg":"success",
    "data":{
            "timestamp":"1500000000000",
            "result":{
                        "orderNo":"2134123412"
                     }
           }
}
```

------

##### 2.3 Cancel Order

 Description: 

Cancel a previously placed order.

 Endpoint Path: 

```
/api/v1/order/cancel
```

 Endpoint Details: 

```
POST
```

 Request Pararmeters: 

| Parameter | Mandatory | Description     |
| --------- | --------- | --------------- |
| orderNo   | Yes       | Order Number ID |

 Response Pararmeters: 

| Parameter | Description                              |
| --------- | ---------------------------------------- |
| timestamp | Timestamp                                |
| result    | Results                                  |
| operate   | Result Description : "success" or "failure" |

Request Sample：  

```
{
    "common":{
        "accesskey" : "1900000109",            // Accesskey
        "timestamp": "1500000000000",            // Timestamp
        "sign":"sdfsdfa1231231sdfsdfsd"        // MD5 Signature
    },
    "data":{
        "orderNo": "12341235123412"           //  Order Number
    }
}
```

 Response Sample: 

```
{
    "code":"1000",
    "msg":"success",
    "data":{
            "timestamp":"1500000000000",
            "result":{
                        "operate":"success"
                     }
            }
}
```

------

##### 2.4 批量取消委托

 功能描述: 

用户取消委托单

 请求路径: 

```
/api/v1/order/batchCancel
```

 请求方式: 

```
POST
```

 请求参数: 

| 字段名     | 填写类型 | 描述       |
| ------- | ---- | -------- |
| orderNo | 必填   | 要取消的委托单号 |

 响应参数: 

| 字段名       | 描述                           |
| --------- | ---------------------------- |
| timestamp | 系统时间戳(毫秒数)                   |
| result    | 返回结果                         |
| operate   | 操作结果 : success-成功，failure-失败 |

 请求示例： 

```
{
    "common":{
        "accesskey" : "1900000109",            // 通行证
        "timestamp": "1500000000000",            // 时间戳
        "sign":"sdfsdfa1231231sdfsdfsd"        // MD5加密签名
    },
    "data":{
        "orderNoList":"1612930403329875969,1612930403329875970"           //  委托单号
    }
}
```

 返回示例: 

```
{
    "code":"1000",
    "msg":"success",
    "data":{
            "timestamp":"1500000000000",
            "result":{
                        "failResultList": [
                            {
                                "errMsg": "orderNo is invalid",
                                "orderNo": "1612930403329875969"
                            }
                        ],
                        "successNoList": ["1612930403329875970"]
                     }
            }
}
```

------

##### 2.5 Return Order List

 Description: 

Obtain a list of order information (maximum 50 at one time). The user passes in the Order IDs for the orders they wish to check.

 Endpoint Path: 

```
/api/v1/order/list
```

 Endpoint Details: 

```
POST
```

 Request Pararmeters: 

| Parameter   | Mandatory | Description                              |
| ----------- | --------- | ---------------------------------------- |
| orderNoList | Yes       | Pass in comma separated order numbers. Maximum 50 at one time. |

 Response Pararmeters: 

| Parameter         | Description                              |
| ----------------- | ---------------------------------------- |
| timestamp         | Timestamp                                |
| result            | Results                                  |
| orderNo           | Order Number                             |
| action            | Order Type (Buy/Sell)                    |
| orderType         | Order Sub-type MKT-Market Price，LMT-Limit Price |
| priceLimit        | Price Limit                              |
| state             | Order Status  UNDEAL:Not Executed，PARTDEAL:Partially Executed，DEAL:Order Complete，CANCEL: Canceled |
| quantity          | Order Quantity                           |
| quantityRemaining | Remaining Quantity                       |
| amount            | Order Amount                             |
| amountRemaining   | Remaining Amount                         |
| fee               | Transaction Fee                          |
| symbol            | Trade Pair                               |
| utcUpdate         | Timestamp of Last Transaction            |
| utcCreate         | Timestamp on Order Creation              |

Request Sample：  

```
{
    "common":{
        "accesskey" : "1900000109",            // Accesskey
        "timestamp": "1500000000000",            // Timestamp
        "sign":"sdfsdfa1231231sdfsdfsd"        // MD5 Signature
    },
    "data":{
        "orderNoList":"1234123412,1234223452"  //  Order Number List
    }
}
```

 Response Sample: 

```
{
    "code":"1000",
    "msg":"success",
    "data":{
            "timestamp": "1500000000"123,
            "result":[ 
                        {
                            "orderNo":"123412313",                 //Order Number
                            "action":"SELL",                     //Order Type
                            "orderType":"MKT",                   //Order Subtype  
                            "priceLimit":"0.00000000",           //Price Limit
                            "symbol":"ETC/BTC",                  //Trade Pair
                            "quantity" :"0.00010000",            //Order Quantity
                            "quantityRemaining":"0.00010000",    //Remaining Quantity
                            "amount":"0.00000000",               //Order Amount
                            "amountRemaining":"0.00000000",      //Remaining Amount
                            "fee":"0.00000000",                  //Transaction Fee
                            "utcUpdate":"1500000000000",           //Timestamp of Last Transaction
                            "utcCreate":"1500000000000",           //Timestamp of Order Creation
                            "state":"CANCEL"                  //Order Status
                        },
                        ...

                    ]
            }
}
```

------

##### 2.6 Return Detailed Order List

 Description: 

```
Returns a list of information for up to 50 Orders. This information is more detailed than 2.4 
and includes individual transactions related to the order.
```

 Endpoint Path: 

```
/api/v1/order/details
```

 Endpoint Details: 

```
POST
```

 Request Pararmeters: 

| Parameter   | Mandatory | Description                              |
| ----------- | --------- | ---------------------------------------- |
| orderNoList | Yes       | Pass in comma separated order numbers. Maximum 50 at one time. |

 Response Pararmeters: 

| Parameter         | Description                              |
| ----------------- | ---------------------------------------- |
| timestamp         | Timestamp                                |
| result            | Results                                  |
| orderNo           | Order Number                             |
| priceLimit        | Price Limit                              |
| price             | Transaction Price                        |
| quantity          | Order Quantity                           |
| quantityRemaining | Remaining Quantity                       |
| amount            | Order Amount                             |
| amountRemaining   | Remaining Amount                         |
| volume            | Volume of Transaction                    |
| action            | Order Type (Buy/Sell)                    |
| orderType         | Order Sub-type MKT-Market Price，LMT-Limit Price |
| fee               | Transaction Fee                          |
| state             | Order Status  UNDEAL:Not Executed，PARTDEAL:Partially Executed，DEAL:Order Complete，CANCEL: Canceled |
| matchType         | Transaction Type：PASSIVE-Passive Match，ACTIVE-Active Match |
| symbol            | Trade Pair                               |
| detail            | Detailed Transaction Information         |
| utcDeal           | Timestamp of Transaction                 |

 Request Sample：  

```
{
    "common":{
        "accesskey" : "1900000109",            // Accesskey
        "timestamp": "1500000000000",            // Timestamp
        "sign":"sdfsdfa1231231sdfsdfsd"        // MD5 Signature
    },
    "data":{
        "orderNoList":"1234123412,1234223452"  //  Order Number List
    }
}

```

 Response Sample: 

```
{
    "code":1000,
    "msg":"success",
    "data":{
            "timestamp": "1500000000",
            "result":[
                        { 
                                    "orderNo":"213412341",                       //Order Number
                                    "priceLimit": "0.00000000",                //Price Limit
                                    "quantity": "1.00000000",                  //Order Quantity
                                    "symbol":"ETC/BTC",                        //Trade Pair
                                    "action":"SELL",                           //Order Type
                                    "orderType":"MKT",                         //Order subtype
                                    "fee":"0.23",                                //Transaction Fee  
                                    "quantityRemaining": "0.00000000",         //Quantity Remaining
                                    "amount": "0.00000000",                    //Amount
                                    "amountRemaining": "0.00000000",           //Amount Remaining
                                    "state":"DEAL",                            //Order Status
                                    "detail":[
                                                {
                                                    "matchType":"PASSIVE",        //Transaction Type
                                                    "price": "0.00213640",        //Transaction Price
                                                    "volume": "0.42220000",       //Transaction Volume
                                                    "utcDeal":"123123412"           //Transaction Timestamp
                                                },
                                                ...
                                            ]    
                        }

                        ...
                    ]
            }
}

```

------

##### 2.7 Pending Order List

 Description: 

Obtain a list of pending orders (up to 1000) for a trade pair.

 Endpoint Path: 

```
/api/v1/order/openList
```

 Endpoint Details: 

```
POST
```

 Request Pararmeters: 

| Parameter | Mandatory | Description                              |
| --------- | --------- | ---------------------------------------- |
| symbol    | No        | Trade Pair (Querries all Trade Pairs if unfilled) |
| num       | Yes       | Number of results to return (Max 1000)   |

 Response Pararmeters: 

| Parameter | Description                |
| --------- | -------------------------- |
| timestamp | Timestamp                  |
| result    | Results, List of order IDs |

 Request Sample：  

```
{
	"common":{
		"accesskey" : "1900000109", // Access Key
		"timestamp": "1500000000000", // Timestamp
		"sign":"sdfsdfa1231231sdfsdfsd" // MD5 Signature
	},
	"data":{
		"symbol":"ETC/BTC", // Trade Pair
	"num":"1000" // Number of Results
	}
}
```

 Response Sample: 

```
{
	"code":"1000",
	"msg":"success",
	"data":{
		"timestamp":"1500000000000",
		"result":[
			"1603147161792831491",
			"1603147093327106049",
			"1603147072028430337",
			...
		]
	}
}
```

------

##### 2.8 查询个人历史委托单列表

 功能描述: 

请求个人历史委托单列表

 请求路径: 

```
/api/v1/order/history
```

 请求方式: 

```
POST
```

 请求参数: 

| 字段名          | 填写类型 | 描述                                      |
| ------------ | ---- | --------------------------------------- |
| symbol       | 必填   | 交易对                                     |
| utcStart     | 必填   | 查询开始时间(查询下单时间≥该时间的委托单，毫秒时间戳)            |
| utcEnd       | 非必填  | 查询结束时间(查询下单时间≤该时间的委托单，毫秒时间戳)            |
| startOrderNo | 非必填  | 起始委托单号（查询结果中不含该单号的数据，不传则表示查第一页数据）       |
| withTrade    | 非必填  | 是否需要返回对应委托单的交易明细（true-返回，false-不返回（小写）） |
| size         | 非必填  | 查询条数(取值范围暂定为1~100)                      |

 响应参数: 

| 字段名               | 描述                                       |
| ----------------- | ---------------------------------------- |
| timestamp         | 时间戳(毫秒数)                                 |
| result            | 返回结果                                     |
| orderNo           | 委托单号                                     |
| action            | 买卖类型 SELL-卖，BUY-买                        |
| orderType         | 委托单类型 MKT-市价，LMT-限价                      |
| priceLimit        | 委托价格                                     |
| priceAverage      | 成交均价                                     |
| state             | 委托单状态  UNDEAL:未成交，PARTDEAL:部分成交，DEAL:完全成交，CANCEL: 已撤销 |
| quantity          | 委托数量                                     |
| quantityRemaining | 剩余数量                                     |
| amount            | 委托金额                                     |
| amountRemaining   | 剩余金额                                     |
| fee               | 手续费                                      |
| symbol            | 交易对                                      |
| utcUpdate         | 最后成交时间戳(毫秒级)                             |
| utcCreate         | 委托时间戳(毫秒级)                               |
| detail            | 交易明细                                     |
| matchType         | 匹配类型：PASSIVE-被动匹配，ACTIVE-主动匹配            |
| dealNo            | 交易单号                                     |
| volume            | 成交数量                                     |
| price             | 交易价格                                     |
| utcDeal           | 交易时间戳(毫秒级)                               |

 请求示例： 

```
{
    "common":{
        "accesskey" : "1900000109",            // 通行证
        "timestamp": "1500000000000",            // 时间戳
        "sign":"sdfsdfa1231231sdfsdfsd"        // MD5加密签名
    },
    "data":{
        "symbol":"ETC/BTC",                    //  交易对
      	"utcStart":"1536818874583",            //  起始委托单号
      	"withTrade":"true"                     //  是否需要返回对应委托单的交易明细
    }
}
```

 返回示例: 

```
{
    "code":"1000",
    "msg":"success",
    "data":{
            "timestamp":1500000000123,
            "result":[ 
                        {
                            "orderNo":"123412313",                 //委托订单号
                            "action":"SELL",                     //买卖类型  
                            "orderType":"MKT",                   //委托单类型
                            "priceAverage": "0.00000000",
                            "priceLimit":"0.00000000",           //委托价格
                            "symbol":"ETC/BTC",                  //交易对
                            "quantity" :"0.00010000",            //委托数量
                            "quantityRemaining":"0.00010000",    //剩余数量
                            "amount":"0.00000000",               //委托金额
                            "amountRemaining":"0.00000000",      //剩余金额
                            "fee":"0.00000000",                  //手续费
                            "utcUpdate":"1500000000000",           //最后成交时间
                            "utcCreate":"1500000000000",           //委托时间
                            "state":"CANCEL",                  //委托单状态
                            "detail": [
                                  {
                                      "dealNo": "234234114241",
                                      "matchType": "ACTIVE",
                                      "price": "0.00001000",
                                      "utcDeal": "1500000000000",
                                      "volume": "1.4266"
                                  },
                                  {
                                      "dealNo": "24234212312",
                                      "matchType": "PASSIVE",
                                      "price": "0.00001000",
                                      "utcDeal": "1500000000000",
                                      "volume": "0.00001000"
                                  }
                              ],
                        },
                        ...

                    ]
            }
}
```

##### 2.9 查询个人历史成交列表

 功能描述: 

请求个人历史成交列表

 请求路径: 

```
/api/v1/order/tradeHistory
```

 请求方式: 

```
POST
```

 请求参数: 

| 字段名         | 填写类型 | 描述                                       |
| ----------- | ---- | ---------------------------------------- |
| utcStart    | 必填   | 查询开始时间(查询下单时间≥该时间的委托单，毫秒时间戳)             |
| symbol      | 非必填  | 交易对                                      |
| utcEnd      | 非必填  | 查询结束时间(查询下单时间≤该时间的委托单，毫秒时间戳)             |
| startDealNo | 非必填  | 起始交易单号（查询结果中不包含该单号的数据，不传则表示查第一页数据）       |
| size        | 非必填  | 查询条数（若最后一条数据和第size+1条数据的dealNo相同，则会将第size+1条数据一起返回，此时返回结果条数为size+1） |

 响应参数: 

| 字段名       | 描述                            |
| --------- | ----------------------------- |
| timestamp | 时间戳(毫秒数)                      |
| result    | 返回结果                          |
| orderNo   | 委托单号                          |
| action    | 买卖类型 SELL-卖，BUY-买             |
| orderType | 委托单类型 MKT-市价，LMT-限价           |
| symbol    | 交易对                           |
| matchType | 匹配类型：PASSIVE-被动匹配，ACTIVE-主动匹配 |
| dealNo    | 交易单号                          |
| volume    | 成交数量                          |
| price     | 交易价格                          |
| utcDeal   | 交易时间戳(毫秒级)                    |

 请求示例： 

```
{
    "common":{
        "accesskey" : "1900000109",            // 通行证
        "timestamp": "1500000000000",            // 时间戳
        "sign":"sdfsdfa1231231sdfsdfsd"        // MD5加密签名
    },
    "data":{
        "symbol":"ETC/BTC",                    //  交易对
      	"utcStart":"1536818874583",            //  起始委托单号
      	"withTrade":"true"                     //  是否需要返回对应委托单的交易明细
    }
}
```

 返回示例: 

```
{
    "code":"1000",
    "msg":"success",
    "data":{
            "timestamp": "1500000000",
            "result":[ 
                        {
                          "dealNo":"12312312312312",    //交易单号
                          "symbol": "BTC/USD",          //交易对
                          "matchType":"PASSIVE",        //匹配类型
                          "orderNo":"32423412412",      //委托单号
                          "orderType":"MKT",            //匹配类型
                          "action":"SELL",              //买卖类型
                          "price": "0.00213640",        //交易价格
                          "volume": "0.42220000",       //成交数量
                          "utcDeal": "123123412"        //交易时间
                        },
                        ...

                    ]
            }
}
```

------



#### 3.Quotes

##### 3.1 Detailed Market Quote (10%)

 Description: 

Obtain top 10% bids and asks for a trade pair.

 Endpoint Path: 

```
/api/v1/market/depth
```

 Endpoint Details: 

```
POST
```

 Request Pararmeters: 

| Parameter | Mandatory | Description |
| --------- | --------- | ----------- |
| symbol    | Yes       | Trade Pair  |

 Response Pararmeters: 

| Parameter  | Description       |
| ---------- | ----------------- |
| timestamp  | Timestamp         |
| result     | Results           |
| asks       | Ask Offers        |
| bids       | Bid Offers        |
| limitPrice | Price Limit       |
| quantity   | Quantity on Offer |

 Request Sample：  

```
{
    "common":{
        "accesskey" : "1900000109",            // Accesskey
        "timestamp": "1500000000000",            // Timestamp
        "sign":"sdfsdfa1231231sdfsdfsd"        // MD5 Signature
    },
    "data":{
        "symbol":"ETC/BTC"                  // Trade Pair
    }
}
```

 Response Sample: 

```
{
    "code":"1000",
    "msg":"success",
    "data":{
        "timestamp":"1500000000000",
        "result":{
                    "asks":[
                        {
                          "limitPrice":"123.000000000000000000000000000000",
                          "quantity":"15.990000000000000000000000000000"
                        },
                        ...
                    ],
                    "bids":[
                        {
                          "limitPrice":"621.000000000000000000000000000000",
                          "quantity":"0.110000000000000000000000000000"
                        },
                        ...
                    ],
                   }
    }
}
```

------

##### 3.2 Detailed Market Quote (1-50)

 Description: 

Return top 1-50 asks and bids for a trade pair.

 Endpoint Path: 

```
/api/v1/market/orderBook
```

 Endpoint Details: 

```
POST
```

 Request Pararmeters: 

| Parameter | Mandatory | Description                 |
| --------- | --------- | --------------------------- |
| num       | Yes       | Number of results to return |
| symbol    | Yes       | Trade Pair                  |

 Response Pararmeters: 

| Parameter  | Description       |
| ---------- | ----------------- |
| timestamp  | Timestamp         |
| result     | Results           |
| asks       | Ask Offers        |
| bids       | Bid Offers        |
| limitPrice | Price Limit       |
| quantity   | Quantity on Offer |

 Request Sample：  

```
{
    "common":{
        "accesskey" : "1900000109",            // Accesskey
        "timestamp": "1500000000000",            // Timestamp
        "sign":"sdfsdfa1231231sdfsdfsd"        // MD5 Signature
    },
    "data":{
        "symbol":"ETC/BTC",                  //  Trade Pair
        "num":"50"                             //  Number of Results
    }
}
```

 Response Sample: 

```
{
    "code":"1000",
    "msg":"success",
    "data":{
        "timestamp":"1500000000000",
        "result":{
                    "asks":[{"limitPrice":"123.00000000","quantity":"161.1300"},...],
                    "bids":[{"limitPrice":"86.06000000","quantity":"0.7800"},..],
                   }
    }
}
```

------

##### 3.3 Real Time Price Quotes

 Description: 

Returns 5 minutes of "kline" data for a trade pair (Up to 300 latest data points in 5 minute increments.)

 Endpoint Path: 

```
/api/v1/market/kline
```

 Endpoint Details: 

```
POST
```

 Request Pararmeters: 

| Parameter | Mandatory | Description                              |
| --------- | --------- | ---------------------------------------- |
| symbol    | Yes       | Trade Pair                               |
| num       | Yes       | Data Point Count                         |
| range     | No        | Kline range(available values:5min,15min,30min,1hour,6hour,12hour,1day),default value:5min |
 Response Pararmeters: 

| Parameter | Description   |
| --------- | ------------- |
| timestamp | Timestamp     |
| result    | Results       |
| volume    | Volume Traded |
| high      | Highest Price |
| low       | Lowest Price  |
| open      | Opening Price |
| close     | Closing Price |

 Request Sample：  

```
{
    "common":{
        "accesskey" : "1900000109",            // Accesskey
        "timestamp": "1500000000000",            // Timestamp
        "sign":"sdfsdfa1231231sdfsdfsd"        // MD5 Signature
    },
    "data":{
        "symbol":"ETC/BTC",                  //  Trade Piar
        "num":"300"                            //  Data Points
    }
}
```

 Response Sample: 

```
{
    "code":"1000",
    "msg":"success",
    "data":{
            "timestamp":"1500000000000",
            "result":[
                            {
                              "close": "0.00205900",
                              "high": "0.00206080",
                              "low": "0.00205340",
                              "open": "0.00205660",
                              "volume": "100.1218",
                              "timestamp": "1500000000000"
                            },
                            ...
                      ]
            }
}
```

------

##### 3.4 Real-Time Transaction Quotes

 Description: 

Return 50 of the latest transactions for a currency pair.

 Endpoint Path: 

```
/api/v1/market/tickers
```

 Endpoint Details: 

```
POST
```

 Request Pararmeters: 

| Parameter | Mandatory | Description |
| --------- | --------- | ----------- |
| symbol    | Yes       | Trade Pair  |

 Response Pararmeters: 

| Parameter | Description                         |
| --------- | ----------------------------------- |
| timestamp | Timestamp                           |
| result    | Results                             |
| volume    | Volume Traded                       |
| dealTime  | Transaction Timestamp               |
| price     | Transaction Price                   |
| action    | Order Type (BUY - Buy, SELL - Sell) |

 Request Sample：  

```
{
    "common":{
        "accesskey" : "1900000109",            // Accesskey
        "timestamp": "1500000000000",            // Timestamp
        "sign":"sdfsdfa1231231sdfsdfsd"        // MD5 Signature
    },
    "data":{
        "symbol":"ETC/BTC"                  // Trade Pair
    }
}
```

 Response Sample: 

```
{
    "code":"1000",
    "msg":"success",
    "data":{
            "timestamp":"1500000000000",
            "result":[
                  {
                  "price": "0.00212320",
                  "tradeType": "SELL",
                  "volume": "0.3499",
                  "timestamp": "1500000000000"
                  },
                  ...
             ]
    }
}
```

------

##### 3.5 Supported Currency Pairs List

 Description: 

Returns a list of all supported currency pairs, as well as some currency pair specific trading information.

 Endpoint Path: 

```
/api/v1/market/symbolList
```

 Endpoint Details: 

```
POST
```

 Request Parameters: 

  Only uses common parameters.

 Response Parameters: 

| Parameter      | Description                              |
| -------------- | ---------------------------------------- |
| timestamp      | Timestamp                                |
| result         | Results                                  |
| symbol         | Trade Pair                               |
| quantityMin    | Minimum Transaction Quantity             |
| quantityMax    | Maximum Transaction Quantity             |
| priceMin       | Minimum Transaction Price                |
| priceMax       | Maximum Transaction Price                |
| deviationRatio | Maximum Deviation Ratio in Transaction Price |

 Request Sample： 

```
{
    "common":{
        "accesskey" : "1900000109",            // Access Key
        "timestamp": "1500000000000",            // Timestamp
        "sign":"sdfsdfa1231231sdfsdfsd"        // MD5 Signature
    },
  "data":{
    
  }
}
```

 Response Sample: 

```
{
    "code":"1000",
    "msg":"success",
    "data":{
            "timestamp":"1500000000000",
            "result":[
                {
                  "symbol": "BTC/USD",				//Trade Pair
                  "quantityMin": "0.00100000000",		//Minimum Transaction Quantity
                  "quantityMax": "5000.00000000000",		//Maximum Transaction Quantity
                  "priceMin": "0.00100000000",			//Minimum Transaction Price
                  "priceMax": "9999.00000000000",		//Maximum Transaction Price
                  "deviationRatio": "0.3"			//Maximum Deviation Ratio in Transaction Price
            	},
              	{
                  "symbol": "ETH/BTC",				//Trade Pair
                  "quantityMin": "0.00001000000",		//Minimum Transaction Quantity
                  "quantityMax": "8000.00000000000",		//Maximum Transaction Quantity
                  "priceMin": "0.00001000000",			//Minimum Transaction Price
                  "priceMax": "8000.00000000000",		//Maximum Transaction Price
                  "deviationRatio": "0.3"			//Maximum Deviation Ration in Transaction Price
            	},
                  ...
             ]
    }
}
```



------

## Contact Us

```
You can join the following API communication groups with comment of API + your coinsuper account email:
1.QQ group 472488338 
2.Telegram group https://t.me/joinchat/HEgiSxBKVx6nwQ33otJ3Zg
```

