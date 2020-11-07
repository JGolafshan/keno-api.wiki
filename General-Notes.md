## Introduction
The goal of the Keno-API is to be able to retrieve data from the Keno website 

The main features are:
* Real-time data
* Download Historial Draw Intervals
 
## Getting Started
`pip install keno-api`

Requirements:
* Python 3.6 or higher;
* An internet connection 
## Example
This is a complete script to download hot-cold numbers:

~~~
from KenoAPI import KenoAPI

keno = KenoAPI("NSW") #choose the state you would like you to get data from
trending_numbers = keno.hot_cold()
pprint(trending_numbers)
~~~
Output:
~~~
{'cold': [45, 76, 16, 8, 11, 66, 26, 54, 39, 68],
 'hot': [61, 59, 36, 10, 27, 73, 56, 24, 21, 7],
 'last_updated': 109}
~~~

## Dev Notes
The code for getting historical data is a bit frustrating due to the way keno handles historical data. I am currently working on a solution where you select two dates and it retrieves the games in between those dates. this feature will be added as soon as possible, so please be patient. 