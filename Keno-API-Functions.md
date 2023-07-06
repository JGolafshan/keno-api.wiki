## Live Draw
Retrieves data from the current draw 
~~~
app = keno_app.KenoAPI("NSW")
live_draw = app.live_draw()
print(live_draw)
~~~

Output:
~~~
{'game-number': 2, 'closed': '2023-07-06T06:01:20.096Z', 
'draw': [22, 69, 53, 46, 78, 6, 54, 57, 33, 4, 43, 45, 80, 2, 26, 41, 35, 49, 30, 37], 
'variants_heads-or-tails_result': 'tails', 
'variants_heads-or-tails_heads': 9, 
'variants_heads-or-tails_tails': 11, 
'variants_roulette': '22', 
'variants_bonus': 'x2', 
'receivedCompleteAt': '2023-07-06T06:02:21.637Z', 
'_type': 'application/vnd.tabcorp.keno.game.complete'}

~~~

## Next Draw
Retrieves information the next game

~~~
app = keno_app.KenoAPI("NSW")
next_draw = app.next_draw
print(next_draw)
~~~

Output:
~~~
{_type': 'application/vnd.tabcorp.keno.game.selling',
 'closing': '2023-07-06T06:04:00.096Z',
 'game-number': 3,
 'opened': '2023-07-06T06:01:20.096Z',
 'receivedSellingAt': '2023-07-06T06:01:20.096Z'}
~~~

## Jackpot
Retrieves MegaMillions(leveraged) and Regular jackpots
~~~
app = keno_app.KenoAPI("NSW")
jackpot = app.jackpot()
print(jackpot)
~~~

Output:
~~~
{'_self': 'https://api-info-nsw.keno.com.au/v2/info/jackpots?jurisdiction=NSW',
 '_type': 'application/vnd.tabcorp.keno.jackpots',
 'jackpots_eight-spot-mm_base': '81626.82',
 'jackpots_eight-spot_base': '27231.76',
 'jackpots_nine-spot-mm_base': '795768.09',
 'jackpots_nine-spot_base': '127396.47',
 'jackpots_seven-spot-mm_base': '12000.08',
 'jackpots_seven-spot_base': '7050.23',
 'jackpots_ten-spot-mm_base': '5457318.72',
 'jackpots_ten-spot_base': '1037250.45'}
~~~
## Hot and Cold Numbers
Retrieves the trending numbers 
~~~
app = keno_app.KenoAPI("NSW")
hot_cold = app.hot_cold()
print(hot_cold)
~~~

Output:
~~~
{'_href': ' https://api-info-nsw.keno.com.au/v2/info/hotcold?jurisdiction=NSW',
 '_type': 'application/vnd.tabcorp.keno.hotcold',
 'coldNumbers': [28, 32, 42, 43, 62, 36, 45, 65, 19, 9],
 'hotNumbers': [78, 16, 57, 56, 31, 6, 68, 26, 20, 15],
 'secondsSinceLastReceived': 58}
~~~

## Trending
Retrieves the data for the last 8 games
~~~
app = keno_app.KenoAPI("NSW")
trending = app.trending()
print(trending)
~~~

Output (only has one game shown for readability):
~~~
'_type': 'application/vnd.tabcorp.keno.collection;content=application/vnd.tabcorp.keno.game.complete',
 'items': [{'_type': 'application/vnd.tabcorp.keno.game.complete',
            'closed': '2021-08-12T00:36:00.258Z',
            'draw': [33, 6, 34, 27, 23, 77, 52, 65, 31, 56, 7, 44, 20, 10, 18, 64, 29, 11, 21, 60],
            'game-number': 444,
            'variants': {'bonus': 'reg',
                         'heads-or-tails': {'heads': 12,
                                            'result': 'heads',
                                            'tails': 8},
                         'roulette': '20'}},
~~~


## Historical Draws
Retrieves the draws between two dates
~~~
app = keno_app.KenoAPI("NSW")
historical = app.historical("2023-05-03", "2023-05-05")
print(historical)
~~~

#### Output (only has one game shown for readability):
~~~
[{'_type': 'application/vnd.tabcorp.keno.game.complete', 
'closed': '2023-05-04T00:01:20.951Z', 'game_number': 737, 
'draw-1': 32, 'draw-2': 76, 'draw-3': 35, 'draw-4': 40, 'draw-5': 34, 'draw-6': 7, 'draw-7': 63, 'draw-8': 62, 'draw-9': 6, 'draw-10': 50, 
'draw-11': 61, 'draw-12': 45, 'draw-13': 41, 'draw-14': 14, 'draw-15': 44, 'draw-16': 23, 'draw-17': 29, 'draw-18': 59, 'draw-19': 46, 'draw-20': 21, 
'heads-or-tails-results': 'evens', 
'heads-or-tails-heads': 10,
'heads-or-tails-tails': 10, 
'roulette': '32', 
'bonus': 'reg'}, 
...,]
~~~
