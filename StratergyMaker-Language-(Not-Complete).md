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
#### List of current available indicators with their variables:
#### MACD(fastLine,SlowLine,SignalSmoothing)
- Objects are MACD signal histogram