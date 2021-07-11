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
print(app.jackpot())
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
print(app.hot_cold())
~~~

Output:
~~~
{'_href': ' https://api-info-nsw.keno.com.au/v2/info/hotcold?jurisdiction=NSW',
 '_type': 'application/vnd.tabcorp.keno.hotcold',
 'coldNumbers': [28, 32, 42, 43, 62, 36, 45, 65, 19, 9],
 'hotNumbers': [78, 16, 57, 56, 31, 6, 68, 26, 20, 15],
 'secondsSinceLastReceived': 58}
~~~

## Historical Draws
Retrieves the past draws from a selected range
~~~
app = keno_app.KenoAPI("NSW")
print(app.historical_draws("2021-06-01","2021-06-04").head(4))
~~~

Output:
~~~
 Game_Number                      Closed  Draw_1  Draw_2  Draw_3  Draw_4  Draw_5  Draw_6  Draw_7  Draw_8  Draw_9  Draw_10  Draw_11  Draw_12  Draw_13  Draw_14  Draw_15  Draw_16  Draw_17  Draw_18  Draw_19  Draw_20 Result  Heads  Tails Roulette Bonus
0          402  2021-05-31 23:58:40.000000      61      53      13      56      14      10      26      23      15       34       62       71       12       60       32       54        1       74       68       76  evens     10     10       21   reg
1          403  2021-06-01 00:01:20.000000      73      37      79      66      64      54      77      21      70       31       10       72       34       13       57       16       41       15       28       52  tails      9     11       33   reg
2          404  2021-06-01 00:04:00.000000      33      10      18      69      51      64      34      78       8        1       43        5        7       53       28       68       40       71       38        3  heads     12      8       33   reg
3          405  2021-06-01 00:06:40.000000      76      55      11      71       5      27      58      16      68       13       54       50       65       28       80       22       49       43       35       38  tails      9     11       36    x2

~~~