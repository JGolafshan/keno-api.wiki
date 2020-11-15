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
### _**In Development**_
## Historical Data
### _**In Development**_
