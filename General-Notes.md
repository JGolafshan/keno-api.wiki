## Introduction
The goal of the Keno-API is to be able to retrieve data from the Keno website 

The main features are:
* Real-time Data
  * Monitor Draws in real-time
  * Game Status - Feature not supported 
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

## API Endpoints
### Base URL
The Base url is: "https://api-info-{state}.keno.com.au"
Where state can take 7 values "ACT", "NSW", "QLD", "VIC", "WA", "NT", "SA", "TAS" 

### Live Draw And Next Draw
the URL is 
~~~ 
/v2/games/kds
~~~
With no addional parmeters 

### Jackpot
the URL is 
~~~ 
/v2/info/jackpots
~~~
With no addional parmeters 

### Hot and Cold Numbers
~~~ 
/v2/info/hotCold
~~~
With no addional parmeters 

### Trends
the URL is 
~~~ 
/v2/info/trends
~~~
With no addional parmeters

### History
the URL is 
~~~ 
/v2/info/history&starting_game_number={initial_draw}&number_of_games={total_draws}"&date={start_date}&page_size={page_size}&page_number={page_number}
~~~
Where:
* initial_draw: the first game number
* total_draws: how many games you want to select
* start_date: which date you would like to get the games from
* page_size: how many games are on each page
* page_number: if you page size is less than the total draws the games will be split amount multiple pages

