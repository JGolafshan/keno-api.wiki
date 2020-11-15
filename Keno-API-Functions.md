#

## Game Status
Retrieves information about the current and next game

~~~
app = keno.RealTime("NSW")
pprint(app.game_status())
~~~

Output:
~~~
{'current_game': {'game_number': 714,
                  'starting_time': '2020-11-15 00:56:00.000000'},
 'next_game': {'game_number': 715,
               'starting_time': '2020-11-15 00:58:40.000000'},
 'state': 'NSW'}
~~~

## Live Draw
Retrieves data from the current draw 
~~~
app = keno.RealTime("NSW")
pprint(app.live_draw())
~~~

Output:
~~~
{'bonus': 'x2',
 'draw_numbers': [16,
                  63,
                  52,
                  2,
                  75,
                  3,
                  43,
                  39,
                  36,
                  79,
                  7,
                  9,
                  45,
                  73,
                  11,
                  40,
                  34,
                  26,
                  27,
                  76],
 'game_number': 715,
 'heads': 12,
 'is_finished': True,
 'result': 'heads',
 'started_at': '2020-11-15 00:58:40.000000',
 'state': 'NSW',
 'status': 'complete',
 'tails': 8}
~~~


## Jackpot
Retrieves MegaMillions(leveraged) and Regular jackpots
~~~
app = keno.RealTime("NSW")
pprint(app.jackpot())
~~~

Output:
~~~
{'leveraged': {'eight_spot': '83293.44',
               'nine_spot': '598817.03',
               'seven_spot': '13850.42',
               'ten_spot': '6688700.77'},
 'regular': {'eight_spot': '36295.28',
             'nine_spot': '409614.63',
             'seven_spot': '8581.76',
             'ten_spot': '1182995.75'},
 'state': 'NSW'}
~~~
## Hot and Cold Numbers
Retrieves information about the current and next game
~~~
app = keno.RealTime("NSW")
pprint(app.hot_cold())
~~~

Output:
~~~
{'cold': [35, 64, 38, 41, 58, 37, 80, 54, 16, 18],
 'hot': [29, 5, 74, 57, 53, 72, 7, 45, 31, 47],
 'last_updated': 98,
 'state': 'NSW'}
~~~
## Trends
Retrieves draw results from the past 'x' games

~~~
app = HistoricalData(state="nsw", start_date=None, end_date=None)
print(app.recent_trends(look_back=10))
~~~

Output:
~~~
   game_number                      time  ball-1  ...  heads  tails  winner
0          866  2020-11-15T07:41:20.183Z      15  ...      7     13   tails
1          865  2020-11-15T07:38:40.359Z      75  ...     10     10   evens
2          864  2020-11-15T07:36:00.220Z      57  ...      7     13   tails
3          863  2020-11-15T07:33:20.395Z      43  ...     10     10   evens
4          862  2020-11-15T07:30:40.342Z      60  ...      6     14   tails
5          861  2020-11-15T07:28:00.344Z      69  ...     11      9   heads
6          860  2020-11-15T07:25:20.126Z      56  ...      7     13   tails
7          859  2020-11-15T07:22:40.286Z      17  ...      9     11   tails
8          858  2020-11-15T07:20:00.185Z      76  ...     11      9   heads
9          857  2020-11-15T07:17:20.363Z      40  ...     12      8   heads
~~~
## Historical Data
### _**In Development**_
