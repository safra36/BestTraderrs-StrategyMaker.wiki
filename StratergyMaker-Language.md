# How to start
In order to use strategy maker you need to open a text editor on your computer, no special software is required, if you read this page completly you may be able to write your strategy easily at the end.

All functions in this language used # at their start and accept different types of arguments

THIS PAGE IS SUBJECT TO CHANGE WHEN A NEW UPDATE TO THE LANGUAGE IS RELEASED, PLEASE BE SURE TO CHECK THIS PAGE WHEN EVER AN UPDATE IS PUBLISHED
# Strategy Defention
- Before you start your script, in the first line you have to declare your strategy name and how it's going to work (Example as belew:)
- #STRATEGY MyStrategy 4H YES LOOP/EXECUTE ALL
- #STRATEGY is always there, it's an operator for strategy defenition.
- MyStrategy is the strategy Name which can be anything and used to activate, deactivate strategy on bot
- 4H is the time frame which can be these values: **1H** **4H** **1D**
- 3rd parameter which is YES is to tell the bot if you need the last open candle to be included in your strategy if you don't want the last open candle just pass it as NO
- 4th parameter is execution type, if you set it to LOOP then the script will run at 1 minute interval (Only 1 LOOP strategy is allowed to be active at any time), if you set it to EXECUTE, the script will only run when a candle is closed which by the lowest time frame currently it's set to be once per hour
- 5th parameter is the asset to run the script on, it's either ALL or an asset name (ex: BTC-USDT-SWAP), in LOOP mode you can't use ALL but in EXECUTE mode you can use both ALL and asset name
# Operators
## #GET
- Used to execute functions and store their values into variables
- Syntax: #GET MACD(12,26,9) TO myMacd
- There are no spaces allowed in function params abd variable name can be anything you want.
- Some functions generate object which are accessible using DOTs.
- Ex: myMacd.signal
- In the example above we retrived signal value of MACD indicator.
### List of current available indicators with their variables:
#### MACD(fastLine,SlowLine,SignalSmoothing)
- Get MACD value using this function
- Objects are MACD signal histogram
#### RSI(period)
- Get RSI of specific period using this function
#### PIVOTS(power)
- This function retrieves Pivot highs and lows all at once
- **power** means the number of candles that should be lower than the top candle (not ATR Based)
- It has three sub object (like obj1.obj2.ob3 should be specified)
- 1st object is **highs**, **lows**, **all**
- 2nd object is pivot index, 0 means the latest, 1 means the one before latest and so on.
- 3rd object is **candle**, **index**, **type** which are listed as below:
- candle consist of **high**, **low**, **open**, **close**, **time (timestamp)**
- index is the candle index in candles list (ranges form 0 to 499)
- type can be **high** or **low**
- Ex: PivotPoints.highs.0.candle.low (first candle's low on the pivot highs)
#### ICHIMOKU()
- calculates ichimoku cloud and returns the last ichimoku object which consists of:
- **base**, **conversion**, **spanA**, **spanB**, **laggingSpan** (Spelling is important)
- Ex: IchiCloud.spanA
#### CADNLE(index)
- Get nth candle from the last which these data can be fetched from the variable (0 to 499 indexes)
- close, open, high, low, time (timestamp)
- Ex: lastCandleOpen.open
#### SMA(period)
- Get simple moving average of period and returns the latest value
#### EMA(period) 
- Get exponetial moving average of period and returns the latest value
## #DEFINE
- Used to define a local variable and assign a spesific value to it
- It's structure is as below:
- #DEFINE variableName value DataType
- variableName --> can be anything (Ex: MyVariable, MamadRsixMacd, etc)
- value --> Can either be a fixed value like a number or a text, or a predefined value received by #GET function
- DataType --> should be decleard to tell the translator where to look, values are: **NUMBER**, **FLOAT**, **VARIABLE**, **GLOBAL** or nothing at all which indicates a **string**
- **NUMBER** means an integer like 1 2 3
- **FLOAT** means a number with floating points like 2.34 1.52
- **VARIABLE** means that the value is not a fixed variable and is going to be fetched using a already stored variable like lastCandleOpen.open
- **GLOBAL** is used when you want to access a global stored variable which then you need to convert it into local variable using #DEFINE with **GLOBAL** datatype

## #GLOBAL
- Since all strategy calculations and variables are on the go, data is not stored anywhere and is not accessible
- Therefore if you want your strategy to remember something you'll have to store the data you need as a global variable
- Which then should be converted into a local variable if needed
- Global variables are cleared on BOT restart or upgrade.
- #GLOBAL variableName value dataType
- **variableName** --> can be anything (Ex: MyVariable, MamadRsixMacd, etc)
- **value** --> Can either be a fixed value like a number or a text, or a predefined value received by #GET function
- **DataType** --> should be declared to tell the translator where to look, values are: **NUMBER**, **FLOAT**, **VARIABLE** or nothing at all which indicates a string
- **NUMBER** means an integer like 1 2 3
- **FLOAT** means a number with floating points like 2.34 1.52
- **VARIABLE** means that the value is not a fixed variable and is going to be fetched using a already stored variable like lastCandleOpen.open
- Using #GLOBAL on a existing GLOBAL function will replace it's value
## #IF
- If is used to compare two variables to proceed with the strategy which then let you to execute orders or alerts
- Or perform small mathematical actions
- #IF 1stVariable Condition 2ndVaribale THEN {ACTIONS}
- 1stVariable --> Can either be a fixed value like a number or a text, or a predefined value received by #GET function
-- Condition --> Can be BELOW, ABOVE, EQUAL, IS_UNDEFINED
- 2ndVaribale --> Can either be a fixed value like a number or a text, or a predefined value received by #GET function
- THEN --> MUST ALWAYS BE THEN (Constant part of the code)
### #IF Actions
#### **REMOVEFROM** **Variable**:
- **REMOVEFROM** --> Remove 1 from a Variable, the variable should be either a float or number (can also be a #GET value but must be some numbers)
- **Variable** --> Can only be local variable
#### **ADDTO** **Variable**:
- **ADDTO** --> Adds 1 to a Variable, the variable should be either a float or number (can also be a #GET value but must be some numbers)
- **Variable** --> Can only be local variable
#### **SET** **1stVariable** **TO** **2ndVariable**
- **SET** --> Change the value of a local variable directly to a different variable
- **1stVariable** --> Name of the local variable
- **TO** --> MUST ALWAYS BE TO (Constant part of the code)
- **2ndVariable** --> Can either be a fixed value like a number or a text, or a predefined value received by #GET function
#### **ALERT** **alertName**
- ALERT --> Send an alert to the bot (This will send a text to your bot chat)
- alertName --> the created alertName.
#### **ORDER** **orderName**
- ORDER --> Send an order to the bot
- orderName --> the created orderName.
#### **BREAK**
- Break code execution (discontinue)
#### **SKIPTO**
- Skip the code to a part where you defined, like SKIPTO ShortCalc then you add a line with only ShortCalc text and the code will not execute till that text
#### **SET_GLOBAL 1stVariable TO 2ndVariable**
- Set a global variable when a condition is met
- **1stVariable** --> Name of the global variable
- **TO** --> MUST ALWAYS BE TO (Constant part of the code)
- **2ndVariable** --> Can either be a fixed value like a number or a text, or a predefined value received by #GET function
#### Examples:
```
    #IF myMacd.MACD ABOVE 25 THEN SET conditions TO myMacd.MACD
    #IF myMacd.MACD BELOW 20 THEN REMOVEFROM conditions
    #IF rsiVariable ABOVE 15 THEN ADDTO conditions
    #IF rsiVariable BELOW 100 THEN ALERT myAlert
    #IF lastCandleOpen.open BELOW 42000 THEN ALERT secondAlert
    #IF lastCandleOpen.open BELOW 42000 THEN ORDER MyShortOrder
    #IF lastMACDValue IS_UNDEFINED THEN SET isFirstTime TO YES
    #IF lastMACDValue IS_UNDEFINED THEN BREAK
    #IF Bruh IS_UNDEFINED THEN SKIPTO Boom
    #IF lastMACDValue IS_UNDEFINED THEN SET_GLOBAL lastMACDValue TO 1.3
```

## #CALC
- It's used to perform mathematical actions in order to calculate something if needed.
- #CALC 1stVariable {ACTIONS} 2ndVariable TO resultVariable
- 1stVariable --> Can either be a fixed value like a number or a text, or a predefined value received by #GET function
- 2ndVariable --> Can either be a fixed value like a number or a text, or a predefined value received by #GET function
- TO --> MUST ALWAYS BE TO (Constant part of the code)
- resultVariable --> Can only be a local variable (can be defined or undefined)
#### Actions
- MULTIPLE
- SUM
- SUBTRACT
- DEVIDE
- PERCENTOF --> percent of another value
- Ex: #CALC 25 PERCENTOF myMacd.MACD TO macdQuarterValue

## #ALERT
- Create an alert and pass it to #IF to get executed.
- #ALERT alertName alertText
- alertName --> Can be any name, just the identifier of alert to be called afterwards.
- alertText --> Can be any text
- Ex: #ALERT myAlert RSI Level has reached above 45

## #ORDER
- Create an order and pass it to #IF to get executed.
- #ORDER orderName orderType ENTRY entryValue TP Target1 Target2 Target3 Target4 SL StopLoss
- orderName --> Can be any name, just the identifer of order be called afterwards.
- orderType --> Can be either SHORT or LONG
- ENTRY --> MUST ALWAYS BE ENTRY (Constant part of the code)
- entryValue --> Can either be a fixed value like a number or a text, or a predefined value received by #GET function
- TP --> MUST ALWAYS BE TP (Constant part of the code)
- Target1 --> Can either be a fixed value like a number or a text, or a predefined value received by #GET function
- Target2 --> Can either be a fixed value like a number or a text, or a predefined value received by #GET function
- Target3 --> Can either be a fixed value like a number or a text, or a predefined value received by #GET function
- Target4 --> Can either be a fixed value like a number or a text, or a predefined value received by #GET function
- SL --> MUST ALWAYS BE SL (Constant part of the code)
- StopLoss --> Can either be a fixed value like a number or a text, or a predefined value received by #GET function

## #CONFIG
- Set strategy execution level configs, this does not refer to bot config it self but rather pre-defined configurations you can set for the bot
### List of configs available (Spelling is important)
- `endOnExecution` : Values can be `1` or `0`, if `1` the strategy will stop being executed after an alert or order.
- Ex: `#CONFIG endOnExecution 1`