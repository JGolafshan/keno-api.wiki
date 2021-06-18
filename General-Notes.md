## Introduction
The goal of the Keno-API is to be able to retrieve data from the Keno website 

The main features are:
* Real-time Data
  * Monitor Draws in real-time
  * Game Status
  * Jackpot's
  * Hot And Cold Numbers
* Retrieve Historical Draws

 
## Getting Started
`pip install kenoAPI`

Requirements:
* Python 3.6 or higher;
* An internet connection 
## Example
This is a complete script to download hot-cold numbers:

~~~
from keno import keno_app

app = keno_app.KenoAPI("NSW")  # choose the state you would like you to get data from
trending_numbers = app.hot_cold()
print(trending_numbers)
~~~
Output:
~~~
{'cold': [35, 64, 38, 41, 37, 43, 58, 80, 16, 27],
 'hot': [5, 74, 29, 53, 57, 72, 47, 31, 7, 50],
 'last_updated': 44,
 'state': 'NSW'}
~~~

## Dev Notes
The code for getting historical data is a bit frustrating due to the way keno handles historical data. I am currently working on a solution where you select two dates and it retrieves the games in between those dates. this feature will be added as soon as possible, so please be patient. 