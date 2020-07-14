#### 合约相关接口

###### 需要access_token

> 公共参数


| 参数名 | 类型 | 是否必填 | 默认值 | 描述 |
| --- | --- | --- | --- |--- |
| access_token | String | yes | --- |--- |


* GET /platform/swap/trade/{symbol} `获取合约交易记录`

> 参数

| 参数名 | 类型 | 是否必填 | 默认值 | 描述 |
| --- | --- | --- | --- |--- |
| symbol | String | yes | --- | path param |
| page | int | no | 1 | get param |
| size | int | no | 10 | get param |


> 响应 (json)

> http://127.0.0.1:7091/platform/swap/trade/swap-usd-btc?access_token=a18672d5-f3fc-447a-b893-442999f3f386
```
{
    "data": {
        "pageData": [
            {
                "symbol": "swap-usd-btc", 
                "entrustId": "2422",
                "time": 1583224362864,  //成交时间
                "dealPrice": "10274.5", //成交价格
                "dealVolume": 100,      //成交量
                "fee": "0.0000058397002287", //手续费
                "execType": "1", //T：taker M：maker
                "side": "1",     //买卖方向 1买/2卖
                "type": "1",   //1限价/2市价/3强平订单
                "liqPrice": null //强平价格
            }
        ],
        "currentPage": 1,
        "pageSize": 10,
        "totalCount": 1
    },
    "code": "200",
}

```


* GET /platform/swap/account/sumFound `获取合约的账户信息`

> 参数

| 参数名 | 类型 | 是否必填 | 默认值 | 描述 |
| --- | --- | --- | --- |--- |


> 响应 (json)

> http://127.0.0.1:7091/platform/swap/account/sumFound?access_token=a18672d5-f3fc-447a-b893-442999f3f386
```
{
    "data": {
        "equitySum": 0.49999515, //折合btc
        "accounts": {
            "swap-usd-btc": {
                "equity": 0.49999515,
                "accb": 0.49999416,
                "breakevened": -0.00000584,
                "frozen": 0,
                "positionMargin": 0.00010316,
                "availableBalance": 0.499891,
                "canWithdrawAmount": 0.499891,
                "unrealisedPNL": 9.9454291e-7,
                "bonusAmount": 0
            },
            "swap-usd-eth": {
                "equity": 0,
                "accb": 0,
                "breakevened": 0,
                "frozen": 0,
                "positionMargin": 0,
                "availableBalance": 0,
                "canWithdrawAmount": 0,
                "unrealisedPNL": 0,
                "bonusAmount": 0
            },
          ......
        }
    },
    "code": "200",
}

主要参数说明：	
	
	/**
     * 账户权益
     */
    private BigDecimal equity;//

    /**
     * 账户余额
     */
    private BigDecimal accb;//

    /**
     * 已实现盈亏
     */
    private BigDecimal breakevened;

    /**
     *  委托保证金
     */
    private BigDecimal frozen;

    /**
     * 持仓保证金
     */
    private BigDecimal positionMargin;
     /**
     * 可用余额
     */
    private BigDecimal availableBalance
```


* GET /platform/swap/position/{symbol} `获取合约的持仓信息`

> 参数

| 参数名 | 类型 | 是否必填 | 默认值 | 描述 |
| --- | --- | --- | --- |--- |
| symbol | String | yes | --- | path param |


> 响应 (json)

> http://127.0.0.1:7091/platform/swap/position/swap-usd-btc?access_token=a18672d5-f3fc-447a-b893-442999f3f386
```
{
    "data": {
        "symbol": "swap-usd-btc",
        "currentPosition": "100",
        "availPosition": "100",
        "avgCostPrice": "10274.5000000000000000",
        "markPrice": "10275.55",
        "realizedPnl": "-0.00000584",
        "liquidationPrice": "196.32",
        "margin": "0.0001031680373741",
        "side": "1",
        "leverage": 100,
        "isClose": false,
        "closeOrderId": null,
        "closeOrderPrice": null,
        "closeOrderVolume": null
    },
    "code": "200",
}
 @ApiModelProperty(value ="合约" )
    private String symbol;
    @ApiModelProperty(value ="持仓仓位" )
    private String currentPosition;
    @ApiModelProperty(value ="可平仓位" )
    private String availPosition;
    @ApiModelProperty(value ="开仓均价" )
    private String avgCostPrice;
    @ApiModelProperty(value ="标记价格")
    private String markPrice;
    @ApiModelProperty(value ="已实现盈亏" )
    private String realizedPnl;
    @ApiModelProperty(value ="预估强平价" )
    private String liquidationPrice;
    @ApiModelProperty(value ="保证金" )
    private String margin;
    @ApiModelProperty(value ="方向1 多，2空")
    private String side;
    @ApiModelProperty(value ="当前杠杆倍数")
    private Integer leverage;

    @ApiModelProperty(value ="是否有平仓单")
    private Boolean isClose;
    @ApiModelProperty(value ="平仓单ID")
    private String closeOrderId;
    @ApiModelProperty(value ="平仓单价格")
    private String closeOrderPrice;
    @ApiModelProperty(value ="平仓单数量")
    private Integer closeOrderVolume;

```



* GET /platform/swap/ledger/{ledgerType}`获取合约用户流水（转出流水或者转入流水）`

> 参数

| 参数名 | 类型 | 是否必填 | 默认值 | 描述 |
| --- | --- | --- | --- |--- |
| ledgerType | long | yes | -- | path param; decrease:资产流出; increase：资产转入|
| minId | long | no | 0 | get param: 查询大于这个id的数据 |
| maxId | long | no | 0 | get param: 查询小于等于这个id的数据 |
| limit | long | no | 10 | get param |


> 响应 (json)

> https://capp.bitforex.com/platform/swap/ledger/decrease?access_token=b8edf98a-6c8b-4d3f-877a-22511526b65e
```
{
    "data": [
        {
            "id": 1198692684827729062,
            "amount": -0.00000611,
            "type": "taker_fee",
            "time": "1583313424275",
            "symbol": "swap-usd-btc"
        },
        {
            "id": 1198692684827729063,
            "amount": -0.00000611,
            "type": "taker_fee",
            "time": "1583313449865",
            "symbol": "swap-usd-btc"
        }
    ],
    "code": "200",
    "message": "成功"
}



    @ApiModelProperty(value ="主键Id" )
    long id;
    @ApiModelProperty(value ="变动金额，流入为正。留出为负" )
    BigDecimal amount;
    
    @ApiModelProperty(value ="流水类别" )
    String type;
    
    @ApiModelProperty(value ="变动时间" )
    Long time;
    
    @ApiModelProperty(value ="币对" )
    String symbol;

    流水类别：
    TAKER_FEE("taker_fee", "taker手续费", 1),
    MAKER_FEE("maker_fee", "maker手续费", 1),
    COLLECT_FUND_RATE("collectFundRate", "资金费用", 1),
    LIQ_PNL("liq_pnl", "强平平仓盈亏", 1),
    LIQ_TAKER_FEE("liq_taker_fee", "强平手续费", 1),
    LIQ_SYSTEM_ACCEPT("liq_system_accept", "强平系统收益", 1),
    TRADE("trade", "平仓盈亏", 1),
    MAIN2FUN("Main2Fun", "钱包转永续", 2),
    COMMISSION_CHANNEL("commission_channel", "渠道返佣", 2),
    COMMISSION_AGENT("commission_agent", "代理返佣", 2),
    COMPENSATE("compensate", "用户补偿", 2),
    SYSTEM_FIX("system_fix", "虚增资产", 2),
    TRANSFER_TRADE_OUT_PERPETUAL_IN("transferTradeOutPerpetualIn", "币币转永续", 2),
    TRANSFER_PERPETUAL_OUT_TRADE_IN("transferPerpetualOutTradeIn", "永续转币币", 2),
    FUN2MAIN("Fun2Main", "永续转钱包", 2),
    SYSTEM_CURRENCY("system_currency", "活动赠币", 4),
    SYSTEM_RECOVERY("system_recovery", "活动增币回收", 5),
    INCREASE_BONUS("increase_bonus", "赠金不可提现", 6),
    RECYCLE_BONUS("recycle_bonus", "回收赠金", 7),
    RECYCLE_BONUS_BY_ADMIN("recycle_bonus_by_admin", "回收赠金（手动回收）", 7),;

```





* GET /platform/swap/leverage/{symbol} `获取用户杠杠等级信息`

> 参数

| 参数名 | 类型 | 是否必填 | 默认值 | 描述 |
| --- | --- | --- | --- |--- |
| symbol | String | yes | --- | path param |


> 响应 (json)

> https://capp.bitforex.com/platform/swap/leverage/swap-usd-btc?access_token=b8edf98a-6c8b-4d3f-877a-22511526b65e
```
 @ApiModelProperty(value = "用户id")
    private Long uid;

    @ApiModelProperty(value = "合约id")
    private Long contractId;

    @ApiModelProperty(value = "杠杆倍数")
    private Integer leverageLevel;

    @ApiModelProperty(value = "最大可开张数")
    private Integer maxVolume;

    @ApiModelProperty(value = "当前仓位保证金")
    private BigDecimal positionMargin;

    @ApiModelProperty(value = "当前委托冻结金")
    private BigDecimal frozenMargin;

    @ApiModelProperty(value = "冻结金额")
    private BigDecimal margin;

    @ApiModelProperty(value = "当前风险等级")
    private Integer riskLevel;

    @ApiModelProperty(value = "起始保证金率")
    private BigDecimal initMargins;

    @ApiModelProperty(value = "维持保证金率")
    private BigDecimal maintenanceMargins;

    @ApiModelProperty(value = "最大可调整杠杆倍数")
    private Integer maxUserleverage;

```


###### 开放接口(不需要认证)

* GET https://www.bitforex.com/contract/swap/contract/commonInfo/{symbol} `获取合约的各种价格信息`

> 参数

| 参数名 | 类型 | 是否必填 | 默认值 | 描述 |
| --- | --- | --- | --- |--- |
| symbol | String | yes | --- | path param |


> 响应 (json)

> https://www.bitforex.com/contract/swap/contract/commonInfo/swap-usd-btc?v=1583240279353
```
{
	"data": {
		"symbol": "swap-usd-btc",
		"indexPrice": "8794.64",
		"flagPrice": "8795.61",
		"fundRate": "0.00029",
		"nextFundTime": 1583251200000,
		"loanRate": 0.000100,
		"thirdPriceWeight": "BitStamp,33.33;CoinbasePro,33.33;GEMINI,33.34"
	},
	"code": "200",
}

 @ApiModelProperty(value ="合约代码" )
    private String symbol;

    @ApiModelProperty(value ="指数价格" )
    private String indexPrice;

    @ApiModelProperty(value ="标记价格" )
    private String flagPrice;

    @ApiModelProperty(value ="资金费率" )
    private String fundRate;


    @ApiModelProperty(value ="下次收取时间" )
    private Long nextFundTime;

    @ApiModelProperty(value ="当前费率" )
    private BigDecimal loanRate;

    @ApiModelProperty(value ="当前权重" )
    private String thirdPriceWeight;
```


* GET https://www.bitforex.com/contract/swap/contract/list `获取平台支持的合约列表`

> 参数

| 参数名 | 类型 | 是否必填 | 默认值 | 描述 |
| --- | --- | --- | --- |--- |


> 响应 (json)

> https://www.bitforex.com/contract/swap/contract/list
```
{
	"data": {
		"contractItemVOs": [{
			"symbol": "swap-usd-btc",
			"alias": "BTC/USD"
		}, {
			"symbol": "swap-usd-eth",
			"alias": "ETH/USD"
		}, {
			"symbol": "swap-usd-ltc",
			"alias": "LTC/USD"
		}, {
			"symbol": "swap-usd-bch",
			"alias": "BCH/USD"
		}, {
			"symbol": "swap-usd-trx",
			"alias": "TRX/USD"
		}, {
			"symbol": "swap-usd-eos",
			"alias": "EOS/USD"
		}, {
			"symbol": "swap-usd-xrp",
			"alias": "XRP/USD"
		}, {
			"symbol": "swap-usd-bsv",
			"alias": "BSV/USD"
		}, {
			"symbol": "swap-usd-beam",
			"alias": "BEAM/USD"
		}, {
			"symbol": "swap-usd-grin",
			"alias": "GRIN/USD"
		}, {
			"symbol": "swap-usd-atom",
			"alias": "ATOM/USD"
		}, {
			"symbol": "swap-usd-bnb",
			"alias": "BNB/USD"
		}]
	},
	"code": "200",
}
```

* GET /platform/swap/leverage/update/{symbol} `更新合约杠杆倍数`

> 参数

| 参数名 | 类型 | 是否必填 | 默认值 | 描述 |
| --- | --- | --- | --- |--- |
| symbol | String | yes | --- | 币对 |
| userLeverage| String | yes | --- | 调整的杠杆倍数 |


> 响应 (json)

> https://test112.bitforex.com/platform/swap/leverage/update/swap-usd-btc?access_token=862-115-135%7ccontract-client&userLeverage=20
```
{
    "data": {
        "contractId": 10002,
        "leverageLevel": 20,
        "maxVolume": 186313,
        "positionMargin": "0.00002728204022212680000000000000",
        "frozenMargin": "0",
        "margin": "0.00002728204022212680000000000000",
        "riskLevel": 1,
        "initMargins": "0.0500000000000000",
        "maintenanceMargins": "0.0050000000000000",
        "maxUserleverage": 100
    },
    "code": "200",
    "message": "成功"
}
```

* GET /platform/swap/order/swap-usd-btc/{symbol}/{orderId} `订单详情`

> 参数

| 参数名 | 类型 | 是否必填 | 默认值 | 描述 |
| --- | --- | --- | --- |--- |
| symbol | String | yes | --- | 币对 |
| orderId | String | yes | --- | 订单ID |


> 响应 (json)

> https://test112.bitforex.com/platform/swap/order/swap-usd-btc/20677?access_token=862-115-135%7ccontract-client
```
{
    "data": {
        "entrustId": "20677", //订单ID
        "symbol": null, //币对
        "volume": 1, //下单数量
        "side": "1",//下单方向 1做多 2做空
        "action": "2",
        "price": "9273.5000000000000000",//委托价格
        "avgPrice": null, //成交均价
        "dealVolume": 0, //成交均价
        "status": "1",//订单状态：0init，1new，2filled，3part_filled，4canceled，5pending_cancel，6expired，7part_filled_canceled
        "type": "1",
        "ctime": 1590631152758 //下单时间,
        "leverageLevel": 100//杠杆倍数
    },
    "code": "200",
    "message": "成功"
}
```

* GET /platform/swap/order `下单`

> 参数

| 参数名 | 类型 | 是否必填 | 默认值 | 描述 |
| --- | --- | --- | --- |--- |
| symbol | String | yes | --- | 币对 |
| side | int | yes | --- | 下单方向：1多 2空 |
| source | int | yes| --- | 订单来源：1web，2app，3api 4 H5 5 合约洞察|
| type | int | yes| --- | 1 limit  2 market 3 liq 4 limit_close  5 market_close |
| transactionPin | int | no| --- | 交易密码 |
| orderQty | int | yes | --- | 下单数量 |
| price | int | no | --- | 价格 |
| future | int | no | --- | 订单特色，负责订单时候使用，预留，参考OrderFeature类 |


> 响应 (json)

> https://test112.bitforex.com/platform/swap/order?access_token=862-115-135%7ccontract-client
```
{
    "data": {
        "orderId": "40",
        "hasCancelPopup": false
    },
    "code": "200",
    "message": "成功"
}
```

* GET /platform/swap/account/getAccessForbidden `查询永续禁止交易状态`

> 参数

| 参数名 | 类型 | 是否必填 | 默认值 | 描述 |
| --- | --- | --- | --- |--- |

> 响应 (json)

> https://test112.bitforex.com/platform/swap/account/getAccessForbiddenaccess_token=862-115-135%7ccontract-client
```
{
    "data": false,
    "code": "200",
    "message": "成功"
}
```

* GET /platform/swap/trade/pnlRate `查询用户盈利率`

> 参数

| 参数名 | 类型 | 是否必填 | 默认值 | 描述 |
| --- | --- | --- | --- |--- |
| startTime| Long| yes | --- | 查询开始时间(时间戳格式ms) |
| endTime| Long| yes | --- | 查询截至时间(时间戳格式ms) |

> 响应 (json)

> https://test112.bitforex.com/platform/swap/trade/pnl/rate?access_token=862-115-135%7ccontract-client&startTime=1588262400000&endTime=1590940800000
```
{
    "data": "0.05", //盈利率
    "code": "200",
    "message": "成功"
}
```
* DELETE /platform/swap/order `撤销订单`

> 参数

| 参数名 | 类型 | 是否必填 | 默认值 | 描述 |
| --- | --- | --- | --- |--- |
| orderId| String| yes | --- | 订单ID |
| source | String| yes| --- | 订单来源：1web，2app，3api 4 H5 5 合约洞察|
| symbol| String| yes | --- | 币对 |


> 响应 (json)

> https://test112.bitforex.com/platform/swap/order?access_token=862-115-135%7ccontract-client
```
{
    "data": "撤单成功", 
    "code": "200",
    "message": "成功"
}

```
* GET /platform/swap/trade/pnl/{symbol} `平仓盈亏`

> 参数

| 参数名 | 类型 | 是否必填 | 默认值 | 描述 |
| --- | --- | --- | --- |--- |
| symbol| String| yes | --- | 币对 |
| timestamp| String| yes| --- | 统计开始时间,时间戳格式|
| page| String| yes | --- | 页码 |
| size| String| yes | --- | 每页数量 |


> 响应 (json)

> https://test112.bitforex.com/platform/swap/trade/pnl/swap-usd-btc?access_token=a83481f0-9240-4d84-a6bb-89ced9a36f55
```
{
    "data": {
        "pageData": [
            {
                "uid": 2194472, //UID
                "contractId": 10002,//合约ID
                "side": "2",//平仓方向:1 买入平空，2卖出平多
                "type": "1",//委托类型:1：limit，2：market 3：liq 4：limit_close 5：market_close
                "volume": 1052, //平仓数量
                "price": "9450.0000", //平仓价格
                "positionAvgPrice": "9469.99999999999539810000",//持仓价格
                "pnlAmount": "-0.0002351061273975", //平仓盈亏
                "mtime": 1593003743518, //平仓时间
                "refId": "10324",//产生平仓行为的订单id
                "source": "1"//1 普通平仓盈亏，2 强平盈亏
            },
            {
                "uid": 2194472,
                "contractId": 10002,
                "side": "2",
                "type": "1",
                "volume": 300,
                "price": "9450.0000",
                "positionAvgPrice": "9469.99999999999539810000",
                "pnlAmount": "-0.0000670454735924",
                "mtime": 1592998524636,
                "refId": "10318",
                "source": "1"
            }
        ],
        "currentPage": 1,
        "pageSize": 2,
        "totalCount": 9
    },
    "code": "200",
    "message": "成功"
}
```

* GET /platform/swap/trade/pnl/details/{symbol} `平仓盈亏详情`

> 参数

| 参数名 | 类型 | 是否必填 | 默认值 | 描述 |
| --- | --- | --- | --- |--- |
| symbol| String| yes | --- | 币对 |
| refId| String| yes| --- | 订单ID|
| page| String| yes | --- | 页码 |
| size| String| yes | --- | 每页数量 |

> 响应 (json)

> https://test112.bitforex.com/platform/swap/trade/pnl/details/swap-usd-btc?access_token=ca007d05-035e-4799-b63a-5b8ab5adc636&refId=10&page=1&size=10
```
{
    "data": {
        "pageData": [
            {
                "id": 1275647871269601282, //平仓盈亏ID
                "contractId": 10002, //合约ID
                "side": "2", //平仓方向:1 买入平空，2卖出平多
                "uid": 2194470,
                "type": "1",//委托类型:1：limit，2：market 3：liq 4：limit_close 5：market_close
                "volume": 1,//平仓数量
                "price": "9318.0000000000000000",//平仓价格
                "positionAvgPrice": "9319.0000000000000000",//持仓价格
                "pnlAmount": "-0.0000000115161678",//平仓盈亏
                "refId": "10",//订单ID
                "status": "1",
                "source": "1",//1 普通平仓盈亏，2 强平盈亏
                "ctime": 1592973127538,//创建时间
                "mtime": 1592973127572,//更新时间
                "avgPrice": "9318.00000000"//平仓均价
            }
        ],
        "currentPage": 1,
        "pageSize": 10,
        "totalCount": 1
    },
    "code": "200",
    "message": "成功"
}
```

* GET /platform/swap/ledger/transaction`用户转账流水`

> 参数

| 参数名 | 类型 | 是否必填 | 默认值 | 描述 |
| --- | --- | --- | --- |--- |
| startTime| Long| yes | --- | 开始时间 时间戳|
| endTime| Long| yes | --- | 截至时间 时间戳|

> 响应 (json)

> https://test112.bitforex.com/platform/swap/ledger/transactionaccess_token=ca007d05-035e-4799-b63a-5b8ab5adc636&startTime=1593849826902&endTime=1593763426000
```
{
  "data": [
    {
      "id": "1201444883333549702",
      "amount": 1,
      "type": "transferTradeOutPerpetualIn",
      "time": 1593777177059,
      "symbol": "swap-usd-btc"
    },
    {
      "id": "1211444883393599720",
      "amount": -0.00413679,
      "type": "Fun2Main",
      "time": 1593777177059,
      "symbol": "swap-usd-eth"
    }
  ],
  "code": "200",
  "message": "成功"
}
```