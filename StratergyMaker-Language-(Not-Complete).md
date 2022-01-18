# How to start
In order to use strategy maker you need to open a text editor on your computer, no special software is required, if you read this page completly you may be able to write your strategy easily at the end.

All functions in this language used # at their start and accept different types of arguments

THIS PAGE IS SUBJECT TO CHANGE WHEN A NEW UPDATE TO THE LANGUAGE IS RELEASED, PLEASE BE SURE TO CHECK THIS PAGE WHEN EVER AN UPDATE IS PUBLISHED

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
