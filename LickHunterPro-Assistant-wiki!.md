> ### Trading futures is very high risk and involves a risk of loss. Please consider carefully if such trading is appropriate for you. Past performance is not indicative of future results. Software and data on this page are for research purposes only and do not constitute investment recommendations or advice. Do your own research!

## LickHunterPro-Assistant Setup
Download the latest version from *https://github.com/AtsutaneDotNet/LickHunterPro-Assistant/releases*. Extract and put it inside LHP folders

![LHA setup](https://user-images.githubusercontent.com/6040550/134997297-3d252a2c-0874-4c9b-a9b6-b1d448b11e7f.PNG)

Just change *control.json* suitable to your need and run *LickHunterAssistant.exe*
```json
{
    "tradingSettings": {
        "maxPairs": "100",
        "maxPositions": "5",
        "IsoPercentage": "10",
        "PrimaryProfit": "1.06",
        "SecondaryProfit": "0.795",
        "EmergencyExit": "false",
        "EmergencyTrigger": "25",
        "EmergencyProfit": "0.5",
        "OverrideLongOffset": "0",
        "OverrideShortOffset": "0"
    },
    "tradingPairs": {
        "whitelist": "",
        "CurrentPairs": "",
        "LastUsedPairs": "",
        "blacklist": ""
    },
    "tradingAI": {
        "autoPbal": "true",
        "autoMaxPos": "true",
        "LickValueType": "mean",
        "IsoLickValue": "median",
        "MaxPerPos": "400",
        "nominalValue": "6",
        "MaxMin": "false",
        "maxVwap": "8",
        "minVwap": "4"
    },
    "autoTransfer": {
        "status": "false",
        "limit": "1000",
        "percentage": "10"
    },
    "misc": {
        "bot_name": "Assistant",
        "standalone": "false",
        "verbose": "false",
        "botRestart": "0",
        "sleep": "15"
    }
}
```
### maxPairs
- Maximum number of pairs you want the bot to trade
### maxPositions
- Maximum number of open positions at one time
### IsoPercentage
- Treshold limit for isolation mode. If margin reach above this value the assistant will enter isolation mode
### PrimaryProfit
- The default take profit value the bot and assistant will use
### SecondaryProfit
- Take profit value the assistant and the bot will use under isolation mode
### EmergencyExit
- Take profit value the assistant and the bot will use when margin is over EmergencyTrigger value
### OverrideLongOffset & OverrideShortOffset
- Use this to override long & short offset value. While MinMax do the trick this gonna allow more refine control.
To use it: ```"OverrideLongOffset": "99",``` To disable it: ```"OverrideLongOffset": "0",```
### whitelist
- Manualy listed any pair you want to trade
### blacklist
- Manualy listed any pairs you don't want to trade
### autoPbal & autoMaxPos
- To enable auto calculate percentBal and maxPositions value base on available balance, nominal value and maximum trade per post
- nominalValue is there to auto calculate percentBal. Binance has a $5 minimal value order, so your percentbal after leverage should be above that or similar.
```
How to calculate percentBal: (nominal value / (balance x leverage)) * 100 = percentBal
```
```
How to calculate maxPositions: (100 / percentBal) / MaxPerPos = maxPositions
```
>MaxPerPos is in number only. How many trades/buy you predicted for each post. I'm taking the idea from the old LH days where is the rule of thumb is to have at least 250 buys to be safe from rekt. The idea is like this... Let's said u have 0.01 percentBal... That give u 10000 number of buy before max margin (this not include DCA calc). Let's said u plan to only have 4 open position at one time. That will give MaxPerPos 2500 value. (10000/4=2500)
- To manually control percentBal. You need to set `"autoPbal": "false"` and specify percentBal value inside settings.json
- To manually control maxPositions . You need to set `"autoMaxPos": "false"` and specify maxPositions value inside control.json
- By default percentBal above `0.25` will set maxPositions value into `0`. This will make the bot not taking any new order.
- Only for Binance Exchange
### LickValueType
- Choose between Mean, Median & Mode for lick value. Check real time value from https://liquidation.atsutane.net
### IsoLickValue
- Choose between Mean, Median & Mode for lick value when in Isolation Mode. Check real time value from https://liquidation.atsutane.net
### MaxMin
- To control the minimum and maximum value of short and long offset receive from https://liquidation.atsutane.net
> MaxMin option is to overwrite offset value from website by defining the Min value and max value. By setting it to true, the offset value cannot go below the min and above the max. For example if offset for BTC is long 3 short 5 and min is set to 4 and max to 8. The script will write on the coin JSON as long 4 and short 5.
### autoTransfer
- To enable auto balance transfer from future to spot after balance reach the limit.
- When the balance exceed the limit value, it will transfer out according to percentage. Transfer done every hours at 00 & 30 minutes when there is no open position.
### standalone
- Debug mode to use the assistant without the bot. It just need *control.json* and *settings.json*
### verbose
- To enable more info being show in the console.
### bot_name
- Multi bot support. Use to name Websocket and Profit bot process
### botRestart
- Schedule restart for LickHunterPro bot. Use 0 to disable it.