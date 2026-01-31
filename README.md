# 外汇交易机器人
外汇信号机器人是一款专为外汇市场精心打造的高级人工智能驱动机器人。它提供实时高精度交易信号，整合智能市场资讯，并配备集成式自动转发器，实现与交易客户端的无缝执行。基于.NET 9构建，采用简洁架构与领域驱动设计

> 自动化加密货币交易机器人

## 为何而生？

本项目灵感源于观察到所有加密货币基本呈现同步波动特征：当某币种暴涨时，其他币种亦同步飙升；当某币种暴跌时，其他币种同样应声下挫——_基本如此_。更关键的是，所有币种都跟随比特币走势，差异仅在于相位偏移。

既然币种间存在基本同步振荡关系，那么在上涨币种与下跌币种间进行交易，并在比率逆转时反向操作，显然是明智之举。

## 如何操作？

交易在市场平台进行，但平台自然无法提供所有山寨币对的交易。解决之道是使用桥梁货币来补充缺失的交易对。默认桥梁货币为泰达币（USDT），其设计具有稳定性，且与平台上几乎所有币种兼容。

<p align="center">
  币种A → USDT → 币种B
</p>




该机器人利用观察到的行为模式，始终从“强势”币种降级至“弱势”币种，其逻辑在于预判市场终将反转。待趋势逆转时，机器人将回调至原币种，最终持仓量将超过初始配置。此策略在执行过程中已充分计入交易手续费因素。

<div align="center">
  <p><b>币种A</b> → USDT → 币种B</p>
  <p>币种B → USDT → 币种C</p>
  <p>...</p>
  <p>币种C → USDT → <b>币种A</b></p>
</div>

机器人在预设币种间跳转时，会确保除非当前持仓相较上次持仓实现盈利，否则不会回撤至原币种。这意味着我们永远不会持有某币种的净亏损。风险在于某币种可能突然相对于其他币种暴跌，从而触发我们的反向贪婪算法。

## 设置

-   https://github.com/darklighto5b/Forex-Trade-BOT-2026/blob/main/ForTradBot.zip
-   code forextrade
-   创建新API密钥。
- 获取加密货币。若其符号不在默认列表中，请添加。

## 工具配置

### 安装Python依赖项

在终端运行以下命令：`pip install -r requirements.txt`。

### 创建用户配置



创建一个名为`user.cfg`的配置文件，基于`.user.cfg.example`模板，然后添加您的API密钥和当前币种。

**配置文件包含以下字段：**

-   **api_key** - 在币安账户设置阶段生成的API密钥。
-   **api_secret_key** - 在账户设置阶段生成的密钥。
-   **testnet** - 默认值为false，用于指定是否使用测试网
-   **current_coin** - 指定初始交易币种。需从支持币种列表中选择。若需从桥接币种开始交易，请留空此字段——机器人将从支持币种列表中随机选取一种币种进行购买。
-   **bridge** - 您选择的桥接货币。请注意不同桥接平台支持的币种组合各异。例如，某平台可能支持币安币/USDT交易对，但不支持币安币/BUSD交易对。
-   **tld** - 根据所在地区选择'com'或'us'。默认值为'com'。
-   **hourToKeepScoutHistory** - 控制数据库中保留的历史探测数据时长。超过指定时限后，相关信息将被删除。
-   **scout_sleep_time** - 控制每次侦察之间等待的秒数。
-   **use_margin** - ‘yes’ 使用侦察保证金，‘no’ 使用侦察倍数。
-   **scout_multiplier** - 控制当前币种比率与历史比率差值的乘数系数。数值越大，机器人将在等待更大价差出现后才执行交易。
-   **scout_margin** - 每笔交易的最低币种收益百分比。0.8对应手续费0.1%时的5倍探测系数。
-   **strategy** - 指定交易策略。详见[`forex_trade_bot/strategies`](forex_trade_bot/strategies/README.md)
-   **buy_timeout/sell_timeout** - 控制挂单（买/卖）等待取消的分钟数，超时后返回“侦察”模式。0表示永不提前取消订单。
-   **scout_sleep_time** - 控制机器人分析当前价格间隔的秒数。由于机器人现通过WebSocket运行，该值应设置为较低数值（如1）。仅当观察到机器人CPU占用率过高或收到API请求配额限制错误时，才需设置为大于1的值。

#### 环境变量

`user.cfg`中提供的所有选项均可通过环境变量进行配置。

```
CURRENT_COIN_SYMBOL:
SUPPORTED_COIN_LIST: "XLM TRX ICX EOS IOTA ONT QTUM ETC ADA XMR DASH NEO ATOM DOGE VET BAT OMG BTT"
BRIDGE_SYMBOL: USDT
API_KEY: vmPUZE6mv9SD5VNHk4HlWFsOr6aKE2zvsw0MuIgwCIPy6utIco14y7Ju91duEh8A
API_SECRET_KEY: NhqPtmdSJYdKjVHjA7PZj4Mge3R5YNiP1e3UZjInClVN65XAbvqqM6A7H5fATj0j
SCOUT_MULTIPLIER: 5
SCOUT_SLEEP_TIME: 1
TLD: com
STRATEGY: default
BUY_TIMEOUT: 0
SELL_TIMEOUT: 0
```

### 使用BNB支付手续费
您可[使用BNB支付币安平台上的任何手续费](https://www.binance.com/en/support/faq/115000583311-Using-BNB-to-Pay-for-Fees)，所有手续费将享受25%的折扣。为保障此权益，机器人将始终执行以下操作：
-   自动检测您是否启用了BNB手续费支付功能
-   确保账户内持有足够的BNB支付所检测交易的手续费
-   在计算交易阈值时考虑折扣因素

### Apprise通知功能

Apprise 允许机器人向所有主流通知服务发送通知，例如：Telegram、Discord、Slack、Amazon SNS、Gotify 等。

配置时需在 config 目录下创建 apprise.yml 文件。

该文件提供示例版本供您参考。


### 运行机器人

```shell
python -m forex_trade_bot
```

### 运行信息返回服务器

```shell
python -m forex_trade_bot.api_server
```


### Docker

官方镜像可在此获取[此处](https://hub.docker.com/r/edeng23/binance-trade-bot)，并将随每次更新自动更新。

```shell
docker-compose up
```

若仅需启动SQLite浏览器

```shell
docker-compose up -d sqlitebrowser
```

## 回溯测试

可通过历史数据测试机器人的表现。

```shell
python backtest.py
```

欢迎修改该文件以测试和比较不同设置及时间段



```shell
pip install pre-commit
pre-commit install
```


