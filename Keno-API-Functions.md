## Game Status
Retrieves information about the current and next game

~~~
app = keno_app.KenoAPI("NSW")
game_status = app.game_status()
print(game_status)
~~~

Output:
~~~
{'_self': 'https://api-info-nsw.keno.com.au/v2/games/kds?jurisdiction=NSW',
 '_type': 'application/vnd.tabcorp.keno.kds',
 'current__type': 'application/vnd.tabcorp.keno.game.complete',
 'current_closed': '2021-07-11T02:01:20.346Z',
 'current_draw': [19, 37, 20, 32, 51, 75, 48, 56, 47, 71, 45, 12, 39, 5, 2, 67, 28, 53, 21, 59],
 'current_game-number': 630,
 'current_receivedCompleteAt': '2021-07-11T02:02:21.717Z',
 'current_variants_bonus': 'x3',
 'current_variants_heads-or-tails_heads': 10,
 'current_variants_heads-or-tails_result': 'evens',
 'current_variants_heads-or-tails_tails': 10,
 'current_variants_roulette': '19',
 'selling__type': 'application/vnd.tabcorp.keno.game.selling',
 'selling_closing': '2021-07-11T02:04:00.346Z',
 'selling_game-number': 631,
 'selling_opened': '2021-07-11T02:01:20.346Z',
 'selling_receivedSellingAt': '2021-07-11T02:01:20.346Z'}
~~~

## Live Draw
Retrieves data from the current draw 
~~~
app = keno_app.KenoAPI("NSW")
live_draw = app.live_draw()
print(live_draw)
~~~

Output:
~~~
{'_self': 'https://api-info-nsw.keno.com.au/v2/games/kds?jurisdiction=NSW',
 '_type': 'application/vnd.tabcorp.keno.kds',
 'current__type': 'application/vnd.tabcorp.keno.game.complete',
 'current_closed': '2021-07-11T02:06:40.324Z',
 'current_draw': [33, 6, 34, 27, 23, 77, 52, 65, 31, 56, 7, 44, 20, 10, 18, 64, 29, 11, 21, 60],
 'current_game-number': 632,
 'current_receivedCompleteAt': '2021-07-11T02:07:41.695Z',
 'current_variants_bonus': 'reg',
 'current_variants_heads-or-tails_heads': 9,
 'current_variants_heads-or-tails_result': 'tails',
 'current_variants_heads-or-tails_tails': 11,
 'current_variants_roulette': '35',
 'selling__type': 'application/vnd.tabcorp.keno.game.selling',
 'selling_closing': '2021-07-11T02:09:20.324Z',
 'selling_game-number': 633,
 'selling_opened': '2021-07-11T02:06:40.324Z',
 'selling_receivedSellingAt': '2021-07-11T02:06:40.324Z'}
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
