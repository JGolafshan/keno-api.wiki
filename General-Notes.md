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
{'_href': ' https://api-info-nsw.keno.com.au/v2/info/hotcold?jurisdiction=NSW',
 '_type': 'application/vnd.tabcorp.keno.hotcold',
 'coldNumbers': [32, 28, 45, 62, 43, 65, 42, 19, 36, 47],
 'hotNumbers': [78, 16, 57, 56, 31, 68, 61, 6, 26, 15],
 'secondsSinceLastReceived': 20}
~~~